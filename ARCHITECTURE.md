# NHC Service - Architecture & Data Flow

## System Architecture

**สถาปัตยกรรมระบบ** - แสดงภาพรวมของระบบทั้งหมด แบ่งเป็น Frontend (React), Backend (Fastify), และระบบภายนอก (อุปกรณ์เครือข่าย)

```mermaid
---
config:
  theme: neo
  layout: elk
---
graph TB
    subgraph "Frontend (React + Vite)"
        UI["User Interface"]
        APP["App.tsx<br/>Main Router"]
        HOOKS["Custom Hooks"]
        COMPONENTS["Components"]

        subgraph "Views"
            FLOOR["FloorPlanView<br/>Blueprint Canvas"]
            TABLE["DeviceTable<br/>List View"]
            DOCS["DocumentationView<br/>README Viewer"]
        end

        subgraph "Modals"
            DEVMODAL["DeviceModal<br/>Add/Edit Device"]
            DETAILMODAL["DeviceDetailsModal<br/>View Details"]
            RACKMODAL["RackDetailsModal<br/>Rack Management"]
        end

        subgraph "Custom Hooks"
            USEDEV["useDevices<br/>Device CRUD"]
            USEWS["useWebSocket<br/>Real-time Updates"]
            USESYNC["useDeviceSync<br/>Auto Sync"]
            USESETTINGS["useSettings<br/>Config Management"]
        end
    end

    subgraph "Backend (Fastify + Node.js)"
        SERVER["Fastify Server<br/>Port 3001"]
        ROUTES["API Routes"]
        SERVICES["Services"]
        DB["SQLite Database"]

        subgraph "API Endpoints"
            DEVROUTE["devices.ts<br/>Device CRUD"]
            NETROUTE["network.ts<br/>Network Interfaces"]
            SETROUTE["settings.ts<br/>Settings CRUD"]
        end

        subgraph "Background Services"
            HEALTH["healthChecker.ts<br/>Monitor Devices"]
            DEVSERV["deviceService.ts<br/>Business Logic"]
            NETSERV["networkService.ts<br/>Interface Discovery"]
        end
    end

    subgraph "External Systems"
        DEVICES["Network Devices<br/>Firewalls, Servers, etc."]
        OS["Linux System<br/>Route Commands"]
    end

    UI --> APP
    APP --> FLOOR
    APP --> TABLE
    APP --> DOCS
    APP --> DEVMODAL
    APP --> DETAILMODAL
    APP --> RACKMODAL

    FLOOR --> USEDEV
    TABLE --> USEDEV
    DEVMODAL --> USEDEV

    USEDEV --> USEWS
    USEWS --> USESYNC

    USEDEV -- "HTTP REST API" --> DEVROUTE
    USESETTINGS -- "HTTP REST API" --> SETROUTE
    NETROUTE -- "awk command" --> OS

    DEVROUTE --> DEVSERV
    DEVROUTE --> DB
    SETROUTE --> DB

    HEALTH -- "Ping / HTTPS" --> DEVICES
    HEALTH -- "ip route add/del" --> OS
    HEALTH --> DEVSERV
    HEALTH -- "WebSocket Broadcast" --> SERVER

    SERVER -- "WebSocket Events" --> USEWS

    DEVSERV --> DB
```

## Data Flow - Device Health Check

**การไหลของข้อมูล - การตรวจสอบสถานะอุปกรณ์** - แสดงขั้นตอนการตรวจสอบสุขภาพอุปกรณ์แบบ Sequential (มี gateway) และ Parallel (ไม่มี gateway) พร้อมการอัปเดตสถานะผ่าน WebSocket

```mermaid
---
config:
  theme: neo
  layout: elk
---
sequenceDiagram
    participant TIMER as Health Check Timer
    participant HEALTH as healthChecker.ts
    participant DB as SQLite Database
    participant OS as Linux System
    participant DEVICE as Network Device
    participant WS as WebSocket
    participant CLIENT as Frontend Client

    TIMER->>HEALTH: checkAllDevices()
    HEALTH->>DB: getDevices()
    DB-->>HEALTH: Return device list

    Note over HEALTH: Separate devices by gateway presence

    rect rgb(187, 142, 208)
        Note over HEALTH,DEVICE: Sequential Check with gateway
        loop For each device with gateway
            HEALTH->>OS: sudo ip route add via gateway dev interface
            OS-->>HEALTH: Route added
            HEALTH->>DEVICE: ping or https request
            DEVICE-->>HEALTH: Response or Timeout
            HEALTH->>OS: sudo ip route del
            OS-->>HEALTH: Route removed
        end
    end

    rect rgb(224, 168, 168)
        Note over HEALTH,DEVICE: Parallel Check no gateway
        par Check all simultaneously
            HEALTH->>DEVICE: ping or https request
            DEVICE-->>HEALTH: Response or Timeout
        end
    end

    HEALTH->>DB: updateDeviceStatus()
    HEALTH->>WS: Broadcast health update
    WS->>CLIENT: Update UI status
    CLIENT->>CLIENT: Re-render with new status
```

## Data Flow - Device Management

**การไหลของข้อมูล - การจัดการอุปกรณ์** - แสดงขั้นตอนการสร้าง/แก้ไข/ลบอุปกรณ์ ตั้งแต่ User กรอกฟอร์ม ผ่าน API ไปยัง Database และการแจ้งเตือนผู้ใช้คนอื่นผ่าน WebSocket

```mermaid
---
config:
  theme: neo
  layout: elk
---
sequenceDiagram
    participant USER as User
    participant UI as DeviceModal
    participant HOOK as useDevices Hook
    participant API as API Service
    participant BACKEND as devices.ts Route
    participant SERVICE as deviceService.ts
    participant DB as SQLite Database
    participant WS as WebSocket
    participant OTHER as Other Clients

    USER->>UI: Fill device form
    UI->>UI: Client-side validation
    USER->>UI: Click Save

    UI->>HOOK: saveDevice data
    HOOK->>API: POST api devices

    API->>BACKEND: Create device request
    BACKEND->>BACKEND: Validate gateway required when interface specified

    alt Validation Failed
        BACKEND-->>API: 400 Error
        API-->>HOOK: Throw error
        HOOK-->>UI: Show error message
    else Validation Passed
        BACKEND->>SERVICE: createDevice
        SERVICE->>DB: INSERT INTO devices
        DB-->>SERVICE: Device created
        SERVICE-->>BACKEND: Return device

        BACKEND->>WS: Broadcast devices updated
        BACKEND-->>API: 201 Created

        WS->>OTHER: Notify all clients
        OTHER->>OTHER: Refresh device list

        API-->>HOOK: Success response
        HOOK->>HOOK: Update local state
        HOOK-->>UI: Close modal
        UI->>UI: Refresh view
    end
```

## Component Hierarchy

**ลำดับชั้นของ Component** - แสดงโครงสร้างของ React Components ทั้งหมด แบ่งเป็น Views, Modals, และ Sub-components พร้อมความสัมพันธ์ระหว่างกัน

```mermaid
---
config:
  theme: neo
  layout: elk
---
graph TB
    APP["App.tsx<br/>Root Component"]

    subgraph "Layout"
        HEADER["AppHeader<br/>Navigation & Status"]
    end

    subgraph "Main Views"
        FLOOR["FloorPlanView"]
        TABLE["DeviceTable"]
        DOCS["DocumentationView"]
    end

    subgraph "FloorPlanView Components"
        CANVAS["Canvas Container<br/>Drag & Drop"]
        DEVICE_ICON["Device Icons<br/>ISP Provider Icons"]
        SETTINGS_BTN["Settings Button"]
        ZOOM["Zoom Controls"]
    end

    subgraph "DeviceTable Components"
        SEARCH["Search Bar"]
        ALL_DEVICES["All Devices Table"]
        RACK_GROUPS["Rack Groups<br/>Collapsible"]
    end

    subgraph "DocumentationView Components"
        DOC_SIDEBAR["DocumentationSidebar<br/>Table of Contents"]
        MARKDOWN["MarkdownContent<br/>README Renderer"]
    end

    subgraph "Shared Modals"
        DEVMODAL["DeviceModal<br/>Add/Edit Device"]
        DETAILMODAL["DeviceDetailsModal<br/>View Details"]
        RACKMODAL["RackDetailsModal<br/>Rack Devices"]
        SETTINGSMODAL["SettingsModal<br/>Blueprint Config"]
    end

    APP --> HEADER
    APP --> FLOOR
    APP --> TABLE
    APP --> DOCS

    FLOOR --> CANVAS
    FLOOR --> DEVICE_ICON
    FLOOR --> SETTINGS_BTN
    FLOOR --> ZOOM

    TABLE --> SEARCH
    TABLE --> ALL_DEVICES
    TABLE --> RACK_GROUPS

    DOCS --> DOC_SIDEBAR
    DOCS --> MARKDOWN

    APP --> DEVMODAL
    APP --> DETAILMODAL
    APP --> RACKMODAL
    FLOOR --> SETTINGSMODAL

    FLOOR -.->|"Click device"| DETAILMODAL
    TABLE -.->|"Edit button"| DEVMODAL
    CANVAS -.->|"Click empty space"| DEVMODAL
    DETAILMODAL -.->|"Edit button"| DEVMODAL
    RACK_GROUPS -.->|"Click rack"| RACKMODAL
```

---

## Database Schema

**โครงสร้างฐานข้อมูล** - แสดง Entity Relationship Diagram ของตาราง DEVICES และ SETTINGS พร้อมความสัมพันธ์ระหว่างอุปกรณ์และ Rack

```mermaid
---
config:
  theme: neo
  layout: elk
---
erDiagram
    DEVICES {
        int id PK
        string ip
        string name
        string group_name
        string protocol
        string iface
        string gateway
        string location
        string description
        string status
        datetime created_at
        datetime updated_at
    }

    SETTINGS {
        string key PK
        text value
    }

    DEVICES ||--o{ DEVICES : "rack contains"

    DEVICES }o--|| SETTINGS : "uses background_url"
```

## WebSocket Event Flow

**การไหลของ Event ผ่าน WebSocket** - แสดงการส่ง Event แบบ Real-time จาก Backend ไปยัง Frontend ผ่าน WebSocket (devices:updated, health:update) และการอัปเดต UI

```mermaid
---
config:
  theme: neo
  layout: elk
---
graph LR
    subgraph "Backend Events"
        BACKEND["Backend Server"]

        EVENT1["devices:updated<br/>Device CRUD operations"]
        EVENT2["health:update<br/>Health check results<br/>(every 10s)"]
    end

    subgraph "Frontend Handlers"
        WS_HOOK["useWebSocket Hook"]
        SYNC_HOOK["useDeviceSync Hook"]

        HANDLER1["Handle devices:updated<br/>Refresh device list"]
        HANDLER2["Handle health:update<br/>Update device status"]
    end

    subgraph "UI Updates"
        FLOOR_UI["FloorPlanView<br/>Update device colors"]
        TABLE_UI["DeviceTable<br/>Update status badges"]
        RACK_UI["RackDetailsModal<br/>Aggregate rack status"]
    end

    BACKEND --> EVENT1
    BACKEND --> EVENT2

    EVENT1 -->|"WebSocket"| WS_HOOK
    EVENT2 -->|"WebSocket"| WS_HOOK

    WS_HOOK --> HANDLER1
    WS_HOOK --> HANDLER2

    HANDLER1 --> SYNC_HOOK
    HANDLER2 --> SYNC_HOOK

    SYNC_HOOK --> FLOOR_UI
    SYNC_HOOK --> TABLE_UI
    SYNC_HOOK --> RACK_UI
```

## Network Interface Routing Flow

**การไหลของ Network Interface Routing** - แสดงกระบวนการเพิ่ม/ลบ route บน Linux ด้วยคำสั่ง ip route เมื่อมีการระบุ interface และ gateway สำหรับการตรวจสอบอุปกรณ์

```mermaid
---
config:
  theme: neo
  layout: elk
---
flowchart TB
    START["Start Health Check"]
    GET_DEV["Get Device from DB"]
    CHECK_IFACE{"Has Interface<br/>& Gateway?"}

    subgraph "With Gateway (Sequential)"
        ADD_ROUTE["Execute:<br/>sudo ip route add<br/>{ip} via {gateway}<br/>dev {interface}"]
        DETECT_GW{"Gateway<br/>Specified?"}
        AUTO_GW["Auto-detect gateway:<br/>ip route show dev {iface}<br/>| grep default"]
        PERFORM_CHECK1["Perform Health Check<br/>Ping or HTTPS"]
        DEL_ROUTE["Execute:<br/>sudo ip route del {ip}"]
    end

    subgraph "Without Gateway (Parallel)"
        PERFORM_CHECK2["Perform Health Check<br/>Ping or HTTPS"]
    end

    UPDATE_STATUS["Update Device Status<br/>online/offline/unknown"]
    BROADCAST["Broadcast via WebSocket<br/>health:update event"]
    END["End"]

    START --> GET_DEV
    GET_DEV --> CHECK_IFACE

    CHECK_IFACE -->|"Yes"| DETECT_GW
    CHECK_IFACE -->|"No"| PERFORM_CHECK2

    DETECT_GW -->|"Yes"| ADD_ROUTE
    DETECT_GW -->|"No"| AUTO_GW
    AUTO_GW --> ADD_ROUTE

    ADD_ROUTE --> PERFORM_CHECK1
    PERFORM_CHECK1 --> DEL_ROUTE
    DEL_ROUTE --> UPDATE_STATUS

    PERFORM_CHECK2 --> UPDATE_STATUS

    UPDATE_STATUS --> BROADCAST
    BROADCAST --> END
```

## ISP Provider Selection Flow

**การไหลของการเลือก ISP Provider** - แสดงขั้นตอนการเลือกผู้ให้บริการ ISP (NT, 3BB, CAT, AIS, TRUE) และการโหลดไอคอนที่เหมาะสม หรือใช้ Emoji สำหรับอุปกรณ์ประเภทอื่น

```mermaid
---
config:
  theme: neo
  layout: elk
---
flowchart TB
    START["User Opens DeviceModal"]
    SELECT_GROUP["Select Device Group"]
    IS_ISP{"Group = ISP?"}

    subgraph "ISP Provider Flow"
        SHOW_SUBGROUP["Show Sub-group Dropdown"]
        SELECT_PROVIDER["Select Provider:<br/>NT / 3BB / CAT / AIS / TRUE"]
        LOAD_ICON["Load Provider Icon<br/>from images folder"]
        SET_GROUP["Set group_name = provider<br/>(e.g., 'nt', '3bb')"]
    end

    subgraph "Other Device Types"
        USE_GROUP["Use selected group<br/>(firewall, server, etc.)"]
        LOAD_EMOJI["Load Emoji Icon<br/>🛡️ 🖥️ 🔀 📡 🔒"]
    end

    SAVE["Save Device to Database"]
    RENDER["Render on FloorPlan<br/>with appropriate icon"]
    END["End"]

    START --> SELECT_GROUP
    SELECT_GROUP --> IS_ISP

    IS_ISP -->|"Yes"| SHOW_SUBGROUP
    SHOW_SUBGROUP --> SELECT_PROVIDER
    SELECT_PROVIDER --> LOAD_ICON
    LOAD_ICON --> SET_GROUP
    SET_GROUP --> SAVE

    IS_ISP -->|"No"| USE_GROUP
    USE_GROUP --> LOAD_EMOJI
    LOAD_EMOJI --> SAVE

    SAVE --> RENDER
    RENDER --> END
```

## Drag & Drop on Blueprint Flow

**การไหลของ Drag & Drop บนพิมพ์เขียว** - แสดง State Diagram ของการลากวางอุปกรณ์บนพิมพ์เขียว รวมถึงการวางลงใน Rack หรือบน Canvas และการบันทึกลง Database

```mermaid
---
config:
  theme: neo
  layout: elk
---
stateDiagram-v2
    [*] --> Idle

    Idle --> Dragging: "MouseDown on Device"
    Dragging --> HoveringRack: "Mouse over Rack device"
    HoveringRack --> Dragging: "Mouse leaves Rack"
    HoveringRack --> DroppedInRack: "MouseUp on Rack"
    Dragging --> DroppedOnCanvas: "MouseUp on Canvas"

    DroppedInRack --> UpdateDB1: "Save device with rack description"
    DroppedOnCanvas --> UpdateDB2: "Save device location on floor"

    UpdateDB1 --> BroadcastWS1: "Broadcast devices updated"
    UpdateDB2 --> BroadcastWS2: "Broadcast devices updated"

    BroadcastWS1 --> RefreshUI: "All clients refresh"
    BroadcastWS2 --> RefreshUI: "All clients refresh"

    RefreshUI --> Idle

    note right of Dragging
        draggingDevice state set
        Calculate offset from cursor
        Update cursor position
    end note

    note right of HoveringRack
        hoveredRack state set
        Visual highlight on rack
    end note
```

## Technology Stack

**เทคโนโลยีที่ใช้** - แสดง Stack ทั้งหมดที่ใช้ในโปรเจค แบ่งเป็น Frontend (React, Vite, TypeScript), Backend (Fastify, SQLite), System (Linux, Sudo), และ Development Tools (PM2, NGINX)

```mermaid
---
config:
  theme: neo
  layout: elk
---
graph TB
    subgraph "Frontend Stack"
        REACT["React 18<br/>UI Framework"]
        VITE["Vite<br/>Build Tool"]
        TS["TypeScript<br/>Type Safety"]
        TAILWIND["Tailwind CSS<br/>Styling"]
        LUCIDE["Lucide React<br/>Icons"]
        MARKDOWN["react-markdown<br/>Documentation"]
    end

    subgraph "Backend Stack"
        FASTIFY["Fastify v4<br/>Web Server"]
        SQLITE["better-sqlite3<br/>Database"]
        WEBSOCKET["@fastify/websocket<br/>Real-time"]
        CORS["@fastify/cors<br/>CORS Support"]
    end

    subgraph "System Dependencies"
        NODE["Node.js v18+"]
        LINUX["Linux OS<br/>Route Commands"]
        SUDO["Passwordless Sudo<br/>ip route commands"]
    end

    subgraph "Development Tools"
        PM2["PM2<br/>Process Manager"]
        NGINX["NGINX<br/>Reverse Proxy"]
    end

    REACT --> VITE
    REACT --> TS
    REACT --> TAILWIND
    REACT --> LUCIDE
    REACT --> MARKDOWN

    FASTIFY --> SQLITE
    FASTIFY --> WEBSOCKET
    FASTIFY --> CORS

    FASTIFY --> NODE
    FASTIFY --> LINUX
    LINUX --> SUDO

    FASTIFY -.->|"Production"| PM2
    VITE -.->|"Production"| NGINX
```
