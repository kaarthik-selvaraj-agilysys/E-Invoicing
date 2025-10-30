# ProductsApi Microservice

Product catalog and inventory microservice for the E-Invoicing system.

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
- HTTP: `http://localhost:5002`
- HTTPS: `https://localhost:7002`

#### Using Docker
```bash
docker build -t products-api .
docker run -p 5002:8080 products-api
```

### Project Structure
```
ProductsApi/
├── Controllers/        # API controllers
├── Models/            # Data models
├── Routes/            # Route configurations
├── config/            # Configuration files
├── logs/              # Application logs
├── docs/              # Documentation
├── ProductsApi.sln    # Solution file
└── Dockerfile         # Container configuration
```

### Building and Testing
```bash
dotnet build
dotnet test
```

## API Endpoints

- `GET /weatherforecast` - Sample weather forecast endpoint
- Additional product endpoints to be implemented

## Configuration

Configuration files are stored in the `config/` directory.
Logs are written to the `logs/` directory.
