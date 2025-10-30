# PaymentsApi Microservice

Payment processing and tracking microservice for the E-Invoicing system.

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
- HTTP: `http://localhost:5004`
- HTTPS: `https://localhost:7004`

#### Using Docker
```bash
docker build -t payments-api .
docker run -p 5004:8080 payments-api
```

### Project Structure
```
PaymentsApi/
├── Controllers/        # API controllers
├── Models/            # Data models
├── Routes/            # Route configurations
├── config/            # Configuration files
├── logs/              # Application logs
├── docs/              # Documentation
├── PaymentsApi.sln    # Solution file
└── Dockerfile         # Container configuration
```

### Building and Testing
```bash
dotnet build
dotnet test
```

## API Endpoints

- `GET /weatherforecast` - Sample weather forecast endpoint
- Additional payment endpoints to be implemented

## Configuration

Configuration files are stored in the `config/` directory.
Logs are written to the `logs/` directory.
