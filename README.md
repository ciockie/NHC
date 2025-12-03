# NHC Service - Network Health Check System

A full-stack real-time network health monitoring system with interactive blueprint visualization, drag & drop functionality, and multi-interface support for ISP monitoring.

![Status](https://img.shields.io/badge/status-active-success.svg)
![License](https://img.shields.io/badge/license-MIT-blue.svg)

---

## 📋 Table of Contents

-   [Overview](#overview)
-   [Features](#features)
-   [System Architecture](#system-architecture)
-   [Project Structure](#project-structure)
-   [Database Schema](#database-schema)
-   [Installation & Setup](#installation--setup)
-   [Configuration](#configuration)
-   [API Documentation](#api-documentation)
-   [WebSocket Events](#websocket-events)
-   [Health Checker System](#health-checker-system)
-   [Frontend Components](#frontend-components)
-   [Production Deployment](#production-deployment)
-   [Troubleshooting](#troubleshooting)
-   [Roadmap & TODOs](#roadmap--todos)
-   [License](#license)

---

## 🎯 Overview

NHC Service is a real-time network device health monitoring system with interactive blueprint visualization. Monitor your network infrastructure with automatic health checks via Ping or HTTPS, visualize device locations on custom floor plans, and receive instant status updates through WebSocket connections.

**Perfect for:**

-   Network Operations Centers (NOC)
-   Security Operations Centers (SOC)
-   Data centers and server rooms
-   Office buildings with network infrastructure
-   ISP monitoring across multiple connections
-   Any environment requiring device monitoring

**Key Capabilities:**

-   🔄 Real-time device health monitoring (every 10 seconds)
-   🗺️ Interactive blueprint view with drag & drop positioning
-   🏢 Multi-floor support with customizable floor plans
-   🌐 Multi-interface/ISP monitoring with gateway routing
-   🗄️ Rack-based device organization
-   ⚡ WebSocket live updates
-   🎨 Device grouping with visual icons
-   📊 Status aggregation for racks

---

## 🚀 Features

### ✅ Device Management

-   Full CRUD operations for devices
-   Search and filter by name or IP
-   Multiple device types: firewall 🛡️, server 🖥️, switch 🔀, access point 📡, IPS 🔒, rack 🗄️, ISP 🌏
-   ISP provider grouping: NT, 3BB, CAT, AIS, TRUE (with custom icons)
-   Gateway configuration for interface-specific monitoring
-   Validation: Gateway required when interface is specified

### ✅ Interactive Blueprint View

-   Drag & drop device positioning
-   Custom background image support
-   Multi-floor support: 1F, 2F, Rooftop
-   Adjustable icon size and grid display
-   Zoom, pan, and fullscreen controls
-   Click empty space to add new devices
-   Drag devices into racks

### ✅ Real-time Monitoring

-   Automatic health checks every 10 seconds (configurable)
-   Ping (ICMP) protocol support
-   HTTPS GET request support (full URL support)
-   Interface-specific routing for ISP monitoring
-   Sequential health checks for devices with gateways (prevents route conflicts)
-   Parallel checks for devices without gateways (faster performance)
-   Visual status indicators: online (green), offline (red), unknown (gray)

### ✅ Advanced Features

-   Rack-based device organization with drag & drop
-   Device table with grouping by rack
-   Collapsible rack groups with status aggregation
-   Status calculation: rack shows offline if any device inside is offline
-   Network interface selection from system interfaces
-   Custom gateway routing per device
-   WebSocket real-time synchronization

---

## 🏗️ System Architecture

```
┌─────────────────────────────────────────────────────────┐
│                     Frontend Layer                      │
│        React 18 + Vite + TypeScript + Tailwind          │
│                                                         │
│  Components:                                            │
│  ├── FloorPlanView (Canvas with Drag & Drop)            │
│  ├── DeviceTable (Search, Filter, Rack Groups)          │
│  ├── DeviceModal (Add/Edit Form with Validation)        │
│  ├── RackDetailsModal (Rack Device List)                │
│  └── SettingsModal (Blueprint Configuration)            │
│                                                         │
│  Hooks:                                                 │
│  ├── useWebSocket (Real-time Connection)                │
│  ├── useDeviceSync (Automatic State Updates)            │
│  └── useDevices (Device State Management)               │
└─────────────────────────────────────────────────────────┘
                            ↕
              WebSocket (Real-time) + REST API
                            ↕
┌─────────────────────────────────────────────────────────┐
│                     Backend Layer                       │
│           Fastify 4 + TypeScript + WebSocket            │
│                                                         │
│  Services:                                              │
│  ├── HealthChecker (Ping/HTTPS with Route Management)   │
│  ├── DeviceService (CRUD Operations)                    │
│  └── NetworkService (Interface Discovery)               │
│                                                         │
│  Routes:                                                │
│  ├── /api/devices (CRUD + Search)                       │
│  ├── /api/network/interfaces (Interface Discovery)      │
│  └── /api/settings (Blueprint Settings)                 │
└─────────────────────────────────────────────────────────┘
                            ↕
                   SQLite Database
                            ↕
┌─────────────────────────────────────────────────────────┐
│                    Data Layer                           │
│                   SQLite (better-sqlite3)               │
│                                                         │
│  Tables:                                                │
│  ├── devices (Core device information)                  │
│  └── settings (Application configuration)               │
└─────────────────────────────────────────────────────────┘
```

---

## 📁 Project Structure

```
NHC/
├── backend/              # Fastify + TypeScript backend
│   ├── data/            # SQLite database storage
│   │   └── nhc.db       # Main database file
│   ├── src/
│   │   ├── db/          # Database initialization
│   │   │   ├── database.ts    # SQLite connection
│   │   │   └── init.ts        # Schema & seed data
│   │   ├── routes/      # API endpoints
│   │   │   ├── devices.ts     # Device CRUD
│   │   │   ├── network.ts     # Network interfaces
│   │   │   └── settings.ts    # Settings management
│   │   ├── services/    # Business logic
│   │   │   ├── deviceService.ts    # Device operations
│   │   │   ├── healthChecker.ts    # Health monitoring
│   │   │   └── networkService.ts   # Network utilities
│   │   ├── types/       # TypeScript definitions
│   │   │   └── index.ts        # Shared types
│   │   └── index.ts     # Application entry point
│   ├── package.json
│   ├── tsconfig.json
│   └── ecosystem.config.js    # PM2 configuration
│
├── frontend/            # React + Vite frontend
│   ├── src/
│   │   ├── components/  # React components
│   │   │   ├── AppHeader.tsx         # Navigation
│   │   │   ├── DeviceTable.tsx       # Device list
│   │   │   ├── FloorPlanView.tsx     # Blueprint canvas
│   │   │   ├── DeviceModal.tsx       # Add/Edit form
│   │   │   ├── DeviceDetailsModal.tsx
│   │   │   ├── RackDetailsModal.tsx  # Rack contents
│   │   │   └── SettingsModal.tsx     # Blueprint settings
│   │   ├── hooks/       # Custom hooks
│   │   │   ├── useDevices.ts         # Device state
│   │   │   ├── useWebSocket.ts       # WS connection
│   │   │   ├── useDeviceSync.ts      # Real-time sync
│   │   │   ├── useModals.ts          # Modal state
│   │   │   └── useSettings.ts        # Settings state
│   │   ├── services/
│   │   │   └── api.ts                # HTTP client
│   │   ├── types/
│   │   │   └── index.ts              # TypeScript types
│   │   ├── config/
│   │   │   └── index.ts              # API URLs
│   │   ├── images/      # Static assets
│   │   │   ├── 3BB.png              # ISP provider icons
│   │   │   ├── AIS.svg
│   │   │   ├── CAT.svg
│   │   │   ├── NT.svg
│   │   │   └── TRUE.svg
│   │   ├── App.tsx      # Main application
│   │   ├── main.tsx     # Entry point
│   │   └── vite-env.d.ts  # Image type declarations
│   ├── package.json
│   ├── vite.config.ts
│   ├── tailwind.config.js
│   └── postcss.config.cjs
│
├── README.md            # This file (comprehensive documentation)
├── PROJECT_README.md    # Detailed technical explanation
└── SETUP.md             # Quick setup guide
```

---

## 🗄️ Database Schema

### `devices` Table

```sql
CREATE TABLE devices (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    ip TEXT NOT NULL UNIQUE,
    name TEXT NOT NULL,
    group_name TEXT NOT NULL,
    protocol TEXT NOT NULL DEFAULT 'ping',
    iface TEXT,           -- Network interface (ens18, ens19, etc.)
    gateway TEXT,         -- Gateway IP for routing (10.254.1.1, etc.)
    location TEXT,        -- JSON: {x, y, floor}
    description TEXT,     -- Includes rack: "rack:5 Description"
    status TEXT NOT NULL DEFAULT 'unknown',
    created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
    updated_at DATETIME DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_devices_status ON devices(status);
CREATE INDEX idx_devices_group ON devices(group_name);
CREATE INDEX idx_devices_ip ON devices(ip);
```

**Device Groups:**

-   `firewall` 🛡️ - Firewall devices
-   `server` 🖥️ - Servers
-   `switch` 🔀 - Network switches
-   `accesspoint` 📡 - WiFi access points
-   `ips` 🔒 - Intrusion prevention systems
-   `rack` 🗄️ - Server racks (containers for devices)
-   `isp` 🌏 - ISP connections
-   ISP providers: `NT`, `3BB`, `CAT`, `AIS`, `TRUE`

**Protocols:**

-   `ping` - ICMP echo request
-   `https` - HTTPS GET request (supports full URLs)

**Location JSON:**

```json
{
    "x": 240,
    "y": 410,
    "floor": "1F"
}
```

**Rack Assignment:**
Devices are assigned to racks via description field:

```
"rack:5 Core network switch"
```

### `settings` Table

```sql
CREATE TABLE settings (
    key TEXT PRIMARY KEY,
    value TEXT NOT NULL,
    updated_at DATETIME DEFAULT CURRENT_TIMESTAMP
);
```

Stores blueprint configuration (background URL, canvas dimensions, icon size, etc.)

---

## 🛠️ Installation & Setup

### Prerequisites

-   **Node.js** 18+ and npm
-   **OS**: Windows, Linux, or macOS
-   **(Linux only)** Sudo access for interface-specific routing

### Quick Start

#### 1. Backend Setup

```powershell
cd backend
npm install
npm run init-db
npm run dev
```

Backend runs on: **http://localhost:3000**

#### 2. Frontend Setup

```powershell
cd frontend
npm install
npm run dev
```

Frontend runs on: **http://localhost:5173**

#### 3. Linux-Specific Setup (for interface routing)

```bash
sudo visudo

# Add this line (replace 'username' with your actual username):
username ALL=(ALL) NOPASSWD: /usr/sbin/ip route add *, /usr/sbin/ip route del *, /usr/sbin/ip route show *
```

This allows the health checker to add/remove temporary routes without password prompts.

### Test the Application

1. Open browser: http://localhost:5173
2. View sample devices on blueprint
3. Click "Add Device" or click empty space on blueprint
4. Drag devices to reposition them
5. Switch to "Table" view to see all devices
6. Watch status updates happen automatically

---

## ⚙️ Configuration

### Backend Environment Variables

Create `backend/.env`:

```env
NODE_ENV=development
PORT=3000
HOST=0.0.0.0
DB_PATH=./data/nhc.db
HEALTH_CHECK_INTERVAL=10000
NETWORK_INTERFACE=
```

-   `NODE_ENV`: Set to `dev` for debug logging
-   `PORT`: Backend server port
-   `HOST`: Bind address (0.0.0.0 for all interfaces)
-   `DB_PATH`: SQLite database file path
-   `HEALTH_CHECK_INTERVAL`: Milliseconds between health checks
-   `NETWORK_INTERFACE`: Default network interface (optional)

### Frontend Configuration

Edit `frontend/src/config/index.ts`:

```typescript
export const APP_URL = "http://10.254.4.4";
export const API_BASE_URL = "http://10.254.4.4/api";
export const WS_URL = "ws://10.254.4.4/ws";
```

Update these URLs to match your deployment environment.

---

## 📡 API Documentation

### Device Endpoints

#### `GET /api/devices`

Get all devices

**Response:**

```json
[
    {
        "id": 1,
        "ip": "10.0.0.1",
        "name": "Main Firewall",
        "group_name": "firewall",
        "protocol": "ping",
        "iface": "ens18",
        "gateway": "10.254.1.1",
        "location": "{\"x\":100,\"y\":200,\"floor\":\"1F\"}",
        "description": "Main network firewall",
        "status": "online",
        "updated_at": "2025-11-28T10:30:00.000Z"
    }
]
```

#### `GET /api/devices/search?q=<query>`

Search devices by name or IP

**Query Parameters:**

-   `q` - Search term

#### `POST /api/devices`

Create a new device

**Request Body:**

```json
{
    "ip": "10.0.0.20",
    "name": "AP-Lobby",
    "group": "accesspoint",
    "protocol": "ping",
    "iface": "ens18",
    "gateway": "10.254.1.1",
    "description": "Lobby WiFi"
}
```

**Validation:**

-   `ip` must be unique
-   If `iface` is specified, `gateway` is required

#### `POST /api/devices/from-blueprint`

Create device from blueprint click

**Request Body:**

```json
{
    "x": 210,
    "y": 380,
    "floor": "1F",
    "name": "Switch-01",
    "ip": "10.0.0.3",
    "group": "switch",
    "protocol": "ping",
    "iface": "ens19",
    "gateway": "10.254.4.4"
}
```

#### `PUT /api/devices/:id`

Update device

**Request Body:** Same as POST

**Validation:**

-   If `iface` is specified, `gateway` is required

#### `PUT /api/devices/:id/location`

Update device location (drag & drop)

**Request Body:**

```json
{
    "x": 180,
    "y": 460,
    "floor": "1F"
}
```

#### `DELETE /api/devices/:id`

Delete device

### Network Endpoints

#### `GET /api/network/interfaces`

Get available network interfaces

**Response:**

```json
{
    "interfaces": [
        { "name": "ens18", "ip": "10.254.1.14", "type": "ethernet" },
        { "name": "ens19", "ip": "10.254.4.4", "type": "ethernet" }
    ]
}
```

#### `GET /api/network/racks`

Get all rack devices

**Response:**

```json
[
    {
        "id": 5,
        "name": "Rack A1",
        "location": "{\"x\":300,\"y\":400,\"floor\":\"1F\"}"
    }
]
```

### Settings Endpoints

#### `GET /api/settings/:key`

Get setting value

#### `PUT /api/settings/:key`

Update setting

**Request Body:**

```json
{
    "value": "{\"canvasWidth\":2000,\"canvasHeight\":2000}"
}
```

---

## 🔌 WebSocket Events

**WebSocket URL:** `ws://localhost:3000/ws`

Events broadcast to all connected clients:

### `device:update`

Device status changed

```json
{
    "type": "device:update",
    "id": 15,
    "status": "offline",
    "device": {
        /* full device object */
    }
}
```

### `device:location`

Device moved on blueprint

```json
{
    "type": "device:location",
    "id": 4,
    "location": { "x": 310, "y": 280, "floor": "1F" }
}
```

### `device:created`

New device added

```json
{
    "type": "device:created",
    "device": {
        /* full device object */
    }
}
```

### `device:deleted`

Device removed

```json
{
    "type": "device:deleted",
    "id": 15
}
```

---

## 🏥 Health Checker System

Runs automatically every 10 seconds (configurable).

### How It Works

1. **Load devices** from database
2. **Separate by gateway presence:**
    - Devices with `iface`/`gateway` → **Sequential** checks (one by one)
    - Devices without → **Parallel** checks (faster)
3. **For each device:**
    - If `protocol = "ping"` → ICMP ping
    - If `protocol = "https"` → HTTPS GET
4. **Linux interface-specific routing:**
    - Add temporary route: `sudo /usr/sbin/ip route add <target> via <gateway> dev <iface>`
    - Perform check
    - Remove route: `sudo /usr/sbin/ip route del <target>`
5. **Update status** if changed
6. **Broadcast** via WebSocket

### Why Sequential for Gateway Devices?

Prevents route conflicts when multiple devices use different gateways.

**Example scenario:**

-   NT device: `1.1.1.1` via gateway `10.254.1.1` on `ens18`
-   3BB device: `8.8.8.8` via gateway `10.254.1.3` on `ens18`

If checked in parallel, routes would conflict. Sequential ensures clean route addition → check → removal.

### Ping Check

**Windows:**

```powershell
ping -S <source_ip> -n 1 -w 3000 <target>
```

**Linux:**

```bash
ping -I <interface> -c 1 -W 3 <target>
```

### HTTPS Check

```bash
curl -k -o /dev/null -s -m 5 -w "%{http_code}" --interface <iface> <url>
```

Status codes < 500 = "online"

### Debug Logging

Set `NODE_ENV=dev` for detailed logs:

```
[HealthCheck] Checking device: NT (1.1.1.1) via ping [ens18] gateway:10.254.1.1
[HealthCheck] Using gateway: 10.254.1.1
[HealthCheck] Adding route: sudo /usr/sbin/ip route add 1.1.1.1 via 10.254.1.1 dev ens18
[HealthCheck] Route added successfully
[HealthCheck] Executing ping: ping -I ens18 -c 1 -W 3 1.1.1.1
[HealthCheck] Result: NT -> online
[HealthCheck] Removing route: sudo /usr/sbin/ip route del 1.1.1.1
```

---

## 🎨 Frontend Components

### FloorPlanView

Interactive canvas with device visualization

-   Drag & drop positioning
-   Zoom and pan controls
-   Click to add devices
-   Custom background image
-   Adjustable icon sizes
-   Multi-floor support

### DeviceTable

Device list with search and grouping

-   Search by name or IP
-   Group by rack
-   Collapsible groups
-   Status aggregation for racks
-   Sort columns
-   Quick edit/delete actions

### DeviceModal

Add/Edit device form

-   All device fields
-   Network interface dropdown
-   Gateway input (required with interface)
-   ISP provider selection
-   Floor selection
-   Validation

### RackDetailsModal

View devices inside a rack

-   List all rack devices
-   Device status indicators
-   Quick access to device details

### SettingsModal

Blueprint configuration

-   Background image URL
-   Canvas dimensions
-   Icon size adjustment
-   Grid toggle

---

## 🚀 Production Deployment

### Build Backend

```powershell
cd backend
npm run build
npm start
```

Or use PM2 for process management:

```bash
npm install -g pm2
pm2 start ecosystem.config.js
pm2 save
pm2 startup
```

### Build Frontend

```powershell
cd frontend
npm run build
```

Serve `dist` folder with nginx or static file server.

### Recommended Stack

-   **Reverse Proxy**: NGINX
-   **Process Manager**: PM2
-   **Database**: SQLite (or PostgreSQL for high load)
-   **DNS & Firewall**: Cloudflare
-   **SSL**: Let's Encrypt

### Example NGINX Configuration

```nginx
server {
    listen 80;
    server_name nhc.example.com;

    # Frontend
    location / {
        root /var/www/nhc/frontend/dist;
        try_files $uri /index.html;
    }

    # Backend API
    location /api {
        proxy_pass http://localhost:3000;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_cache_bypass $http_upgrade;
    }

    # WebSocket
    location /ws {
        proxy_pass http://localhost:3000;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "Upgrade";
        proxy_set_header Host $host;
    }
}
```

---

## 🐛 Troubleshooting

### WebSocket not connecting

-   Ensure backend is running on port 3000
-   Check `vite.config.ts` proxy configuration
-   Verify firewall allows WebSocket connections
-   Check browser console for errors

### Ping not working (Windows)

-   Run PowerShell as Administrator
-   Check Windows Firewall settings

### Ping not working (Linux)

-   Ensure ICMP is allowed in firewall
-   Configure passwordless sudo (see Setup)
-   Verify interfaces: `ip addr show`

### Interface routing fails

-   Check sudo configuration
-   Verify gateway addresses are correct
-   Enable debug logging: `NODE_ENV=dev`
-   Check routes: `ip route show`

### "Gateway is required when interface is specified"

-   Both `iface` AND `gateway` must be set together
-   This is intentional validation to ensure proper routing

### Database errors

-   Delete `backend/data/nhc.db`
-   Run `npm run init-db`
-   Check file permissions

### Devices show "unknown"

-   Wait 10 seconds for first health check
-   Verify device is reachable
-   Check protocol setting
-   Review backend logs

---

## 📈 Roadmap & TODOs

### Completed ✅

-   ✅ Multi-floor support (1F, 2F, Rooftop)
-   ✅ ISP provider grouping with custom icons
-   ✅ Interface-specific routing with gateway support
-   ✅ Rack-based device organization
-   ✅ Drag & drop devices into racks
-   ✅ Sequential health checks for gateway devices
-   ✅ Real-time WebSocket synchronization
-   ✅ Adjustable icon and label sizes
-   ✅ Device validation (gateway required with interface)
-   ✅ Rack status aggregation
-   ✅ Table grouping by rack only (removed floor grouping)

### In Progress 🚧

-   🚧 Performance optimization for 100+ devices
-   🚧 Enhanced error handling

### Planned 📋

**Authentication & Security**

-   [ ] User authentication (JWT)
-   [ ] Role-based access control
-   [ ] API rate limiting
-   [ ] Audit logging

**Monitoring & Alerts**

-   [ ] Historical uptime tracking
-   [ ] Uptime percentage graphs
-   [ ] Alert notifications (Email, LINE, Slack)
-   [ ] Custom alert thresholds per device
-   [ ] Scheduled maintenance windows
-   [ ] SNMP monitoring support

**UI/UX Improvements**

-   [ ] Mobile-responsive design
-   [ ] Dark/light theme toggle
-   [ ] Network topology view
-   [ ] Device grouping by tags/labels
-   [ ] Advanced search filters
-   [ ] Bulk device operations

**Data & Reporting**

-   [ ] Export functionality (PDF, Excel, CSV)
-   [ ] Performance monitoring dashboard
-   [ ] Historical data retention
-   [ ] Backup and restore

**DevOps & Deployment**

-   [ ] Docker containerization
-   [ ] docker-compose setup
-   [ ] Kubernetes manifests
-   [ ] PostgreSQL migration option
-   [ ] Database replication
-   [ ] High availability setup

**Developer Experience**

-   [ ] API documentation (Swagger/OpenAPI)
-   [ ] Comprehensive test suite
    -   [ ] Unit tests
    -   [ ] Integration tests
    -   [ ] E2E tests
-   [ ] CI/CD pipeline
-   [ ] Code coverage reporting

**Advanced Features**

-   [ ] Multi-user collaboration
-   [ ] MTR (My Traceroute) integration
-   [ ] Bandwidth monitoring
-   [ ] Multi-language support (i18n)
-   [ ] Custom device types
-   [ ] Device templates
-   [ ] Configuration backup for devices

---

## 🔒 Security Best Practices

-   ✅ Input validation on all API endpoints
-   ✅ Parameterized SQL queries (prevents injection)
-   ✅ Gateway/interface validation
-   ✅ Limited sudo access (only specific route commands)
-   ⚠️ **TODO**: Implement authentication before production
-   ⚠️ **TODO**: Add API rate limiting
-   ⚠️ **TODO**: Use HTTPS/WSS in production
-   ⚠️ **TODO**: Configure CORS policies
-   ⚠️ **TODO**: Restrict management interface access

---

## 📝 License

MIT License - See LICENSE file for details

---

## 👥 Authors & Contributors

Network Operations Team

---

## 🙏 Acknowledgments

-   **React** & **Vite** - Modern frontend tooling
-   **Fastify** - High-performance backend framework
-   **TailwindCSS** - Utility-first CSS
-   **Lucide** - Beautiful icon library
-   **better-sqlite3** - Fast SQLite driver

---

## 📚 Additional Documentation

-   **[PROJECT_README.md](PROJECT_README.md)** - Detailed technical explanation
-   **[SETUP.md](SETUP.md)** - Quick setup guide

---

**Happy Monitoring! 🎉📡**

For questions or support, please open an issue on the repository.
