# MatesUp - Modernized .NET 8 Core REST API (`Matesup_Core_Api`)

## Overview

**MatesUp Core API** (`Matesup_Core_Api`) is the core backend application driving the modernized **MatesUp** social networking and real-time community messaging platform. Developed on **.NET 8 (C# 12)** and **ASP.NET Core Web API**, this project is the direct modernization successor to the legacy .NET Framework 4.6.1 monolith (`Matesup_dotnet_legacy`).

It provides clean RESTful API contracts, high-concurrency database persistence via **Entity Framework Core 8**, asynchronous real-time message broadcasting via **Microsoft SignalR (`ChatHub`)**, and robust multi-provider authentication (JWT Bearer tokens and OAuth 2.0).

---

## Architectural Diagram

```mermaid
flowchart TD
    subgraph ClientApplications ["Client Applications"]
        AngularApp["MatesUp Angular 19 SPA (app.matesup.com)"]
        MobileApps["Mobile & Cross-Platform Clients"]
    end

    subgraph ApiGateway ["ASP.NET Core 8 Web API Pipeline"]
        CORS["CORS Middleware (Allowed Origins)"]
        AuthMiddleware["Authentication & JWT Bearer Middleware"]
        NLogMiddleware["NLog Diagnostic & Audit Logging"]
        Swagger["OpenAPI / Swagger Documentation"]
    end

    subgraph ControllersLayer ["API Controllers & SignalR Hubs"]
        ChatCtrl["ChatController"]
        ChatRoomCtrl["ChatRoomController"]
        LockerCtrl["LockerController"]
        CommonCtrl["CommonController"]
        HomeCtrl["HomeController"]
        SignalRHub["ChatHub (SignalR WebSockets)"]
    end

    subgraph ServiceLayer ["Domain Services (Business Logic)"]
        ChatSvc["ChatService"]
        RoomSvc["ChatRoomService"]
        UserSvc["UserService"]
        ContextSvc["ContextService"]
        DBSvc["DBContextService"]
        CommonSvc["CommonService"]
    end

    subgraph DataAccessLayer ["Persistence & Data Access"]
        Mapper["AutoMapper 14.0 (DTO <-> Entity)"]
        EFCore["Entity Framework Core 8 (ApplicationDbContext)"]
        SQLServer[("Microsoft SQL Server")]
    end

    AngularApp -->|HTTPS REST| CORS
    AngularApp <==>|WSS SignalR| SignalRHub
    MobileApps -->|HTTPS REST| CORS

    CORS --> AuthMiddleware --> NLogMiddleware
    AuthMiddleware --> ControllersLayer

    ChatCtrl --> ChatSvc
    ChatRoomCtrl --> RoomSvc
    LockerCtrl --> UserSvc
    CommonCtrl --> CommonSvc
    SignalRHub --> RoomSvc
    SignalRHub --> ChatSvc

    ServiceLayer --> Mapper
    ServiceLayer --> EFCore
    EFCore --> SQLServer
```

---

## Solution Structure & Projects

The solution (`IPROGS.MATESUP.CoreAPI.sln`) organizes the clean architectural layers of the platform:

```
Matesup_Core_Api/
├── azure-pipelines.yml              # CI pipeline with packaging & artifact creation
├── azure-pipelines-1.yml            # Multi-stage CI/CD pipeline with FTPS upload
├── IPROGS.MATESUP.CoreAPI.sln       # Visual Studio 2022 Solution
├── Iprogs.Matesup.Models/           # Class Library project for shared contracts
└── Iprogs.Matesup.CoreAPI/          # ASP.NET Core 8 Web API Project
    ├── Controllers/                 # RESTful Endpoints
    │   ├── ChatController.cs        # One-on-one and group messaging operations
    │   ├── ChatRoomController.cs    # Chat room creation, moderation, and discovery
    │   ├── CommonController.cs      # Geographic lookups (Country, State, City)
    │   ├── HomeController.cs        # Service heartbeat and diagnostics
    │   └── LockerController.cs      # User photo locker and profile biography
    ├── Services/                    # Domain Logic Implementation
    │   ├── ChatService.cs           # Message routing, validation, and attachment processing
    │   ├── ChatRoomService.cs       # Room privacy, membership, and user blacklists
    │   ├── UserService.cs           # Account profiles, following graph, and presence
    │   ├── ContextService.cs        # HttpContext accessor and user identity claims
    │   ├── DBContextService.cs      # Database transaction coordination
    │   └── CommonService.cs         # System constants and reference tables
    ├── Models/                      # Entity Framework Core Entities
    │   ├── ActiveUsers.cs           # Online user presence tracking
    │   ├── AspNetUsers.cs           # Identity user accounts
    │   ├── ChatMaster.cs            # Chat messages and metadata
    │   ├── ChatMasterAttachments.cs # Binary file attachments and image previews
    │   ├── ChatRoomMaster.cs        # Room settings, privacy flags, and ownership
    │   ├── ChatRoomUserMapping.cs   # Room membership mappings
    │   ├── FollowersMaster.cs       # Social follower graph relationships
    │   ├── MegaPhoneMaster.cs       # Platform-wide broadcast announcements
    │   └── UserProfileMaster.cs     # Detailed user biographical profiles
    ├── ViewModels/                  # Strongly-typed API Request & Response Contracts
    │   ├── ChatModels.cs            # Chat DTOs and messaging payloads
    │   ├── ChatRoomModels.cs        # Room configuration DTOs
    │   ├── CommonModels.cs          # Reference data transfer objects
    │   └── UserModels.cs            # Profile and locker data transfer models
    ├── Data/                        # EF Core Data Context
    │   └── ApplicationDbContext.cs  # DbContext mapping with model configurations
    ├── Dockerfile                   # Multi-stage Docker containerization
    ├── Program.cs                   # Application bootstrapping, DI, and middleware
    └── appsettings.json             # Environment configuration and connection strings
```

---

## Technology Stack

| Layer / Concern | Technology | Description |
| :--- | :--- | :--- |
| **Language & Runtime** | C# 12 / .NET 8.0 | High-performance, modern cross-platform runtime. |
| **API Framework** | ASP.NET Core Web API | RESTful controller architecture with nullable reference types. |
| **Data Access / ORM** | Entity Framework Core 8 | Modern ORM with code-first migrations and optimized SQL queries. |
| **Database** | Microsoft SQL Server | Relational storage for user accounts, messages, and rooms. |
| **Real-Time Communication** | Microsoft SignalR | Persistent bidirectional WebSockets connection for live messaging. |
| **Object Mapping** | AutoMapper 14.0 | Automated mapping between entities and ViewModels. |
| **Authentication & Auth** | ASP.NET Identity & JWT | Bearer tokens for SPA clients and OAuth social providers. |
| **Logging** | NLog (NLog.Web.AspNetCore) | Structured file and console logging with automatic rotation. |
| **Documentation** | Swagger / OpenAPI | Interactive API exploration and client generation. |
| **Containerization** | Docker | Linux containerization via multi-stage `Dockerfile`. |

---

## Core Domain Capabilities

1. **High-Performance Messaging**:
   * Rich HTML message processing sanitized via `HtmlAgilityPack`.
   * Message threading, quote replies, and binary image attachments (`ChatMasterAttachments`).
2. **Chat Room Orchestration**:
   * Public, private, and moderated community chat rooms.
   * Access control lists, user banning/blocking (`ChatRoomBlockedUsers`), and owner permissions.
3. **MatesUp Arena & Announcements**:
   * Platform-wide announcement distribution (`MegaPhoneMaster`) and event broadcasts.
4. **User Profile & Locker**:
   * Cloud storage for avatar pictures, cover photos, and gallery images (`UserPics`).
   * Granular user settings, demographic matching, and social relationship graph (`FollowersMaster`).
5. **Real-Time Presence Tracking**:
   * Dynamic presence heartbeats tracking active users (`ActiveUsers`), idle states, and last-seen timestamps.

---

## Getting Started & Execution

### Prerequisites
* [.NET 8.0 SDK](https://dotnet.microsoft.com/download/dotnet/8.0)
* Microsoft SQL Server (LocalDB, SQL Express, or Azure SQL Database)

### Local Configuration
1. Clone the repository:
   ```bash
   git clone https://github.com/promodhvkumar/Matesup_Core_Api.git
   cd Matesup_Core_Api
   ```
2. Update the `DefaultConnection` string in `Iprogs.Matesup.CoreAPI/appsettings.Development.json`:
   ```json
   {
     "ConnectionStrings": {
       "DefaultConnection": "Server=(localdb)\\mssqllocaldb;Database=MatesupDb;Trusted_Connection=True;MultipleActiveResultSets=true"
     }
   }
   ```
3. Run database migrations and launch the service:
   ```bash
   cd Iprogs.Matesup.CoreAPI
   dotnet run
   ```
4. Access Swagger API documentation at: `https://localhost:7082/swagger` or `http://localhost:5082/swagger`.

### Docker Containerization
Build and run the Linux container locally:
```bash
docker build -t matesup-core-api:latest -f Iprogs.Matesup.CoreAPI/Dockerfile .
docker run -d -p 8080:8080 --name matesup-api matesup-core-api:latest
```