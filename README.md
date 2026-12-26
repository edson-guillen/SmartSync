# SmartSync

Smart home REST API built with .NET 8. It manages homes, rooms and devices, and uses RabbitMQ to send on/off commands to one device, a whole room or an entire home.

## Features

- CRUD for users, homes, rooms, devices and device types
- On/off commands per device, room or home, routed through RabbitMQ fanout exchanges
- Retry queue and dead-letter queue for failed messages
- OData queries (`$filter`, `$select`, `$expand`, `$orderby`)
- Health checks for the database and RabbitMQ
- Swagger UI

## Tech stack

C#, ASP.NET Core 8, Entity Framework Core, PostgreSQL, RabbitMQ, OData, Docker

## How commands are routed

```mermaid
flowchart LR
    API[API] --> H[home exchange]
    API --> R[room exchange]
    API --> Q[device queue]
    H --> R
    R --> Q
    Q --> C[Consumer]
    C --> DB[(PostgreSQL)]
```

Each home and room has its own exchange, and each device has its own queue. A command sent to a home reaches every room, and then every device in it.

## Project structure

| Project | Responsibility |
|---|---|
| `SmartSync.API` | Controllers, health checks, Swagger and startup |
| `SmartSync.Application` | Services and exchange/queue setup |
| `SmartSync.Domain` | Entities and events |
| `SmartSync.Infraestructure` | EF Core persistence and RabbitMQ messaging |

## Running locally

Requires Docker.

```bash
git clone https://github.com/edson-guillen/SmartSync.git
cd SmartSync
docker compose up --build
```

- Swagger UI: http://localhost:5000
- Health check: http://localhost:5000/health
- RabbitMQ management: http://localhost:15672 (`guest` / `guest`)

Migrations run on startup. The credentials in this repository are for local development only.

## Example

```bash
# Turn on every device in a room
curl -X POST "http://localhost:5000/api/comodo/{id}/acao?acao=Ligar"

# List the devices that are on
curl "http://localhost:5000/api/dispositivo?\$filter=ligado%20eq%20true"
```

Entity names and actions are in Portuguese: `residencia` (home), `comodo` (room), `dispositivo` (device), `Ligar` (turn on) and `Desligar` (turn off).

## Known limitations

- Device consumers are created at startup, so a new device only processes commands after the API restarts.
- The API has no authentication.

## License

[MIT](LICENSE.txt)
