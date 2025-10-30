# E-Invoicing API - AI Coding Agent Instructions

## Project Overview
This is a .NET Web API project for E-Invoicing functionality currently in the setup phase. The project follows a structured approach with user stories defined in `ReadMe.md`.

## Architecture & Structure
- **Target Stack**: .NET Web API - **Independent Microservices Architecture**
- **Architecture Pattern**: Each microservice is a completely separate solution and separate Docker container
- **Microservices**:
  1. **CustomersApi** - Customer management and profiles (Independent solution)
  2. **ProductsApi** - Product catalog and inventory (Independent solution)
  3. **InvoicesApi** - Invoice generation and management (Independent solution)
  4. **PaymentsApi** - Payment processing and tracking (Independent solution)
  5. **EInvoicingApi** - Gateway service (Independent solution)

Each microservice is **completely independent** with:
- **Own Solution**: `[ServiceName].sln` in each service directory
- **Own Structure**: 
  - `Controllers/` - API controllers
  - `Models/` - Data models
  - `Routes/` - Route configurations
  - `config/` - Service-specific configuration files
  - `logs/` - Service-specific application logs
  - `docs/` - Service-specific documentation
  - `Dockerfile` - Individual container configuration
  - `.gitignore` - Service-specific git ignore rules
  - `README.md` - Service-specific documentation
- **Key Patterns**: Follow RESTful API conventions with independent deployability

## Development Workflow
- User stories are tracked in `ReadMe.md` with acceptance criteria and Copilot prompts
- Each story includes specific technical requirements and implementation guidance
- Follow the story-driven development approach outlined in the README

## Logging Requirements
When implementing logging (Story 1.2):
- Use Serilog for structured logging (.NET standard)
- Log format: timestamp, level, message, request path, method, status, latency
- Output destinations: console AND `logs/app.log`
- Include request logging middleware for all HTTP requests

## Project Setup Guidelines
When scaffolding the initial project (Story 1.1):
- Create folder structure: src/, config/, logs/, docs/
- Include Dockerfile for containerization
- Add comprehensive .gitignore for .NET projects
- Organize code with: controllers/, models/, routes/ folders
- Include local development run instructions in README

## Key Implementation Notes
- Follow the acceptance criteria exactly as specified in each user story
- Use the provided "Copilot prompt" sections as implementation guidance
- Maintain consistency with the planned .NET Web API architecture
- Ensure all logging requirements are met with proper structured format

## Microservice Ports
- **CustomersApi**: HTTP 5001, HTTPS 7001
- **ProductsApi**: HTTP 5002, HTTPS 7002  
- **InvoicesApi**: HTTP 5003, HTTPS 7003
- **PaymentsApi**: HTTP 5004, HTTPS 7004
- **EInvoicingApi** (Gateway): HTTP 5260, HTTPS 7260

## Docker & Orchestration
- Individual Dockerfiles: Each service has its own `Dockerfile` in its directory
- Docker Compose: `docker-compose.yml` for full stack orchestration (root level)
- Independent Solutions: Each service has its own `[ServiceName].sln` file
- Service Documentation: Each service has its own `README.md` with service-specific instructions

## Current Status
✅ **Story 1.1 ENHANCED Complete** - Independent microservices architecture implemented
- ✅ 5 independent microservices with separate solutions
- ✅ Each service has own folder structure (config/, logs/, docs/)
- ✅ Individual Dockerfiles per service
- ✅ Service-specific README and .gitignore files
- ✅ Complete independence - no shared dependencies
🔄 **Next Step** - Implement Story 1.2 (logging & request logging middleware with Serilog)
