# LazyLoadingCrash - Docker Setup

This project is configured to run with PostgreSQL in Docker containers.

## Running the Application with Docker Compose

To start both the application and PostgreSQL database:

```bash
cd LazyLoadingCrash
docker-compose up --build
```

This will:
- Start a PostgreSQL 16 container with the database `lazyloading`
- Build and start the ASP.NET Core application
- Wait for PostgreSQL to be healthy before starting the app
- Expose the app on ports 8080 and 8081
- Expose PostgreSQL on port 5432

## Accessing the Application

- Application: http://localhost:8080
- PostgreSQL: localhost:5432
  - Database: `lazyloading`
  - Username: `postgres`
  - Password: `rainmaking`

## Configuration

The connection string is configured via environment variable in `docker-compose.yml`:
```
ConnectionStrings__DefaultConnection=Host=postgres;Database=lazyloading;Username=postgres;Password=rainmaking;
```

For local development (without Docker), the application falls back to connecting to `localhost:5432`.

## Stopping the Containers

```bash
docker-compose down
```

To also remove the database volume:
```bash
docker-compose down -v
```

## Database Persistence

The PostgreSQL data is persisted in a Docker volume named `postgres_data`. This means your data will survive container restarts.
