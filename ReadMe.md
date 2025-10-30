# E-Invoicing API - Independent Microservices

A .NET Web API project for E-Invoicing functionality built with **completely independent microservices architecture**. Each microservice is a separate solution with its own repository structure.

## Independent Microservices

This project consists of 5 independent microservices, each with its own solution file:

1. **CustomersApi** - Customer management and profiles (Port: 5001)
2. **ProductsApi** - Product catalog and inventory (Port: 5002)  
3. **InvoicesApi** - Invoice generation and management (Port: 5003)
4. **PaymentsApi** - Payment processing and tracking (Port: 5004)
5. **EInvoicingApi** - Main gateway/orchestration service (Port: 5260)

## Getting Started

### Prerequisites
- .NET 8.0 SDK
- Docker & Docker Compose (optional)

### Running Locally

#### Option 1: Using .NET CLI (Individual Services)
```bash
# Customers API
cd src/CustomersApi && dotnet run

# Products API  
cd src/ProductsApi && dotnet run

# Invoices API
cd src/InvoicesApi && dotnet run

# Payments API
cd src/PaymentsApi && dotnet run

# Main Gateway
cd src/EInvoicingApi && dotnet run
```

Services will be available at:
- **Customers**: `http://localhost:5001`
- **Products**: `http://localhost:5002`
- **Invoices**: `http://localhost:5003`
- **Payments**: `http://localhost:5004`
- **Gateway**: `http://localhost:5260`

#### Option 2: Using Docker Compose (All Services)
```bash
docker-compose up --build
```

Services will be available at:
- **Customers**: `http://localhost:5001`
- **Products**: `http://localhost:5002`
- **Invoices**: `http://localhost:5003`
- **Payments**: `http://localhost:5004`
- **Gateway**: `http://localhost:5000`

#### Option 3: Building Individual Solutions
```bash
# Build specific microservice
cd src/CustomersApi && dotnet build CustomersApi.sln
cd src/ProductsApi && dotnet build ProductsApi.sln
cd src/InvoicesApi && dotnet build InvoicesApi.sln
cd src/PaymentsApi && dotnet build PaymentsApi.sln
cd src/EInvoicingApi && dotnet build EInvoicingApi.sln

# Or build all services (PowerShell)
Get-ChildItem src -Directory | ForEach-Object { 
    cd $_.FullName; dotnet build *.sln; cd .. 
}
```

### Development

#### Project Structure
```
├── src/                        # Independent microservices
│   ├── CustomersApi/          # Customer management service (Independent)
│   │   ├── Controllers/       # Customer API controllers
│   │   ├── Models/           # Customer data models
│   │   ├── Routes/           # Customer route configurations
│   │   ├── config/           # Customer-specific configuration
│   │   ├── logs/             # Customer service logs
│   │   ├── docs/             # Customer service documentation
│   │   ├── CustomersApi.sln  # **Independent solution file**
│   │   ├── Dockerfile        # Customer service container
│   │   ├── .gitignore        # Customer service git rules
│   │   └── README.md         # Customer service documentation
│   ├── ProductsApi/          # Product catalog service (Independent)
│   │   ├── Controllers/      # Product API controllers
│   │   ├── Models/           # Product data models
│   │   ├── Routes/           # Product route configurations
│   │   ├── config/           # Product-specific configuration
│   │   ├── logs/             # Product service logs
│   │   ├── docs/             # Product service documentation
│   │   ├── ProductsApi.sln   # **Independent solution file**
│   │   ├── Dockerfile        # Product service container
│   │   ├── .gitignore        # Product service git rules
│   │   └── README.md         # Product service documentation
│   ├── InvoicesApi/          # Invoice management service (Independent)
│   │   ├── Controllers/      # Invoice API controllers
│   │   ├── Models/           # Invoice data models
│   │   ├── Routes/           # Invoice route configurations
│   │   ├── config/           # Invoice-specific configuration
│   │   ├── logs/             # Invoice service logs
│   │   ├── docs/             # Invoice service documentation
│   │   ├── InvoicesApi.sln   # **Independent solution file**
│   │   ├── Dockerfile        # Invoice service container
│   │   ├── .gitignore        # Invoice service git rules
│   │   └── README.md         # Invoice service documentation
│   ├── PaymentsApi/          # Payment processing service (Independent)
│   │   ├── Controllers/      # Payment API controllers
│   │   ├── Models/           # Payment data models
│   │   ├── Routes/           # Payment route configurations
│   │   ├── config/           # Payment-specific configuration
│   │   ├── logs/             # Payment service logs
│   │   ├── docs/             # Payment service documentation
│   │   ├── PaymentsApi.sln   # **Independent solution file**
│   │   ├── Dockerfile        # Payment service container
│   │   ├── .gitignore        # Payment service git rules
│   │   └── README.md         # Payment service documentation
│   └── EInvoicingApi/        # Gateway service (Independent)
│       ├── Controllers/      # Gateway controllers
│       ├── Models/           # Gateway models
│       ├── Routes/           # Gateway routes
│       ├── config/           # Gateway-specific configuration
│       ├── logs/             # Gateway service logs
│       ├── docs/             # Gateway service documentation
│       ├── EInvoicingApi.sln # **Independent solution file**
│       ├── Dockerfile        # Gateway service container
│       ├── .gitignore        # Gateway service git rules
│       └── README.md         # Gateway service documentation
├── config/                    # Global configuration files
├── logs/                      # Global application logs
├── docs/                      # Global documentation
├── docker-compose.yml         # Multi-service container orchestration
└── .gitignore                # Global git ignore rules
```

#### Building the Project
```bash
dotnet build src/EInvoicingApi/EInvoicingApi.csproj
```

#### Running Tests
```bash
dotnet test
```

---

## User Stories Progress

### Epic 1 — Project setup & scaffolding
Goal: Create repo, scaffold API project, CI baseline (lint), basic logging, README.

#### ✅ Story 1.1 — Create repo & project skeleton (ENHANCED - Microservices)
Desc: Initialize Git repo and create project skeleton (stack:.NET Web API). Add README with run instructions.
 **Implementation**: Enhanced to full microservices architecture with 4 services + gateway
 
 Acceptance criteria:
- ✅ Repo created with README containing run and dev instructions.
- ✅ Basic folder layout: src/, config/, logs/, docs/ (Enhanced with microservices structure)
- ✅ .gitignore added.
- ✅ **BONUS**: Complete microservices architecture implemented
- ✅ **BONUS**: Docker Compose orchestration
- ✅ **BONUS**: Solution file for all services
- ✅ **BONUS**: Individual service containerization

 **Independent Services Created**:
- CustomersApi (Port 5001) - Customer management **[Independent Solution]**
- ProductsApi (Port 5002) - Product catalog **[Independent Solution]**
- InvoicesApi (Port 5003) - Invoice management **[Independent Solution]**
- PaymentsApi (Port 5004) - Payment processing **[Independent Solution]**
- EInvoicingApi (Port 5260) - Gateway service **[Independent Solution]**

 **Architecture Enhancement**: Each service is completely independent with:
- ✅ Own solution file (`[ServiceName].sln`)
- ✅ Own folder structure (`config/`, `logs/`, `docs/`)
- ✅ Own Dockerfile and .gitignore
- ✅ Own README.md documentation
- ✅ Individual deployability and scalability

 Estimate: 1 SP → **Delivered: 8+ SP** (Independent microservices architecture)
 Labels: infra, setup, copilot, microservices, docker, independent-solutions


Story 1.2 — Add logging & request logging middleware
Desc: Integrate structured logging (e.g., Winston/Loguru/Serilog) and a middleware to log incoming requests and responses (status). Logs written to console and file.
 Acceptance criteria:
Logs show timestamp, level, message, request path, method, status, and latency.


Log files rotate or append to logs/app.log.
 Estimate: 2 SP
 Labels: infra, logging
 Copilot prompt: Add request logging middleware using <logging lib> that logs timestamp, method, path, status, latency, and writes to console and logs/app.log.
