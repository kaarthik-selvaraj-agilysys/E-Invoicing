# CustomersApi Microservice

Customer management and profiles microservice for the E-Invoicing system.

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
- HTTP: `http://localhost:5001`
- HTTPS: `https://localhost:7001`

#### Using Docker
```bash
docker build -t customers-api .
docker run -p 5001:8080 customers-api
```

### Project Structure
```
CustomersApi/
├── Controllers/        # API controllers
├── Models/            # Data models
├── Routes/            # Route configurations
├── config/            # Configuration files
├── logs/              # Application logs
├── docs/              # Documentation
├── CustomersApi.sln   # Solution file
└── Dockerfile         # Container configuration
```

### Building and Testing
```bash
dotnet build
dotnet test
```

## API Endpoints

- `GET /weatherforecast` - Sample weather forecast endpoint
- Additional customer endpoints to be implemented

## Configuration

Configuration files are stored in the `config/` directory.
Logs are written to the `logs/` directory.
