# InvoicesApi Microservice

Invoice generation and management microservice for the E-Invoicing system.

## Getting Started

### Prerequisites
- .NET 8.0 SDK
- Docker (optional)

### Running Locally

#### Using .NET CLI
```bash
dotnet restore
dotnet run
```

The API will be available at:
- HTTP: `http://localhost:5003`
- HTTPS: `https://localhost:7003`

#### Using Docker
```bash
docker build -t invoices-api .
docker run -p 5003:8080 invoices-api
```

### Project Structure
```
InvoicesApi/
├── Controllers/        # API controllers
├── Models/            # Data models
├── Routes/            # Route configurations
├── config/            # Configuration files
├── logs/              # Application logs
├── docs/              # Documentation
├── InvoicesApi.sln    # Solution file
└── Dockerfile         # Container configuration
```

### Building and Testing
```bash
dotnet build
dotnet test
```

## API Endpoints

- `GET /weatherforecast` - Sample weather forecast endpoint
- Additional invoice endpoints to be implemented

## Configuration

Configuration files are stored in the `config/` directory.
Logs are written to the `logs/` directory.
