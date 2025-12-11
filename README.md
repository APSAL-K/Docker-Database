# Database Docker Compose Setup

A complete Docker Compose configuration for running multiple database systems simultaneously: PostgreSQL, MySQL, and MSSQL (Azure SQL Edge).

## Overview

This project provides a containerized multi-database environment perfect for development, testing, and local database management. It includes:

- **PostgreSQL** - Latest version
- **MySQL** - Latest version
- **MSSQL** - Azure SQL Edge (Latest)
- **Adminer** - Web-based database management tool

## Prerequisites

- Docker Desktop (or Docker Engine)
- Docker Compose
- macOS/Linux/Windows with Terminal access

## Quick Start

### 1. Start All Services

```bash
docker-compose up -d
```

### 2. Verify Services are Running

```bash
docker-compose ps
```

### 3. Access the Databases

#### PostgreSQL
- **Host:** localhost
- **Port:** 5432
- **Username:** admin
- **Password:** C0mplex
- **Database:** mydatabase

#### MySQL
- **Host:** localhost
- **Port:** 3306
- **Root Password:** C0mplex
- **Username:** user
- **Password:** C0mplex
- **Database:** mydatabase

#### MSSQL (Azure SQL Edge)
- **Host:** localhost
- **Port:** 1433
- **SA Password:** C0mplex
- **Database:** master

#### Adminer (Web UI)
- **URL:** http://localhost:1414
- **Design:** Filamentish theme

## Database Connection Strings

### PostgreSQL
```
postgresql://admin:C0mplex@localhost:5432/mydatabase
```

### MySQL
```
mysql://user:C0mplex@localhost:3306/mydatabase
```

### MSSQL
```
Server=localhost,1433;User Id=sa;Password=C0mplex;
```

## Common Commands

### View Logs
```bash
# All services
docker-compose logs -f

# Specific service
docker-compose logs -f postgres
docker-compose logs -f mysql
docker-compose logs -f mssql
```

### Stop Services
```bash
docker-compose down
```

### Stop and Remove Volumes
```bash
docker-compose down -v
```

### Restart a Service
```bash
docker-compose restart postgres
```

### Access Database CLI

#### PostgreSQL
```bash
docker-compose exec postgres psql -U admin -d mydatabase
```

#### MySQL
```bash
docker-compose exec mysql mysql -u user -p mydatabase
```

#### MSSQL
```bash
docker-compose exec mssql /opt/mssql-tools/bin/sqlcmd -S localhost -U sa -P C0mplex
```

## Volume Management

Data is persisted in local directories:

- **PostgreSQL Data:** `~/Workspace/database/postgres-data`
- **MySQL Data:** `~/Workspace/database/mysql-data`
- **MSSQL Data:** `~/Workspace/database/mssql-data`

These directories are bind-mounted to the containers, so data persists even after containers are stopped.

## Network

All services are connected via a custom bridge network called `db_network`, allowing inter-service communication.

## Useful Tools

### Using Adminer
1. Open http://localhost:1414 in your browser
2. Select your database system
3. Enter connection credentials
4. Manage databases visually

### Database Clients

Recommended tools for connecting to these databases:

- **PostgreSQL:** pgAdmin, DBeaver, DataGrip
- **MySQL:** MySQL Workbench, DBeaver, DataGrip
- **MSSQL:** SQL Server Management Studio (SSMS), Azure Data Studio, DBeaver

## Troubleshooting

### Services Won't Start
```bash
# Check Docker is running
docker ps

# View detailed logs
docker-compose logs
```

### Port Already in Use
```bash
# Find process using port
lsof -i :5432  # PostgreSQL
lsof -i :3306  # MySQL
lsof -i :1433  # MSSQL
```

### Database Connection Issues
```bash
# Verify containers are running
docker-compose ps

# Test connectivity
docker-compose exec postgres pg_isready
```

### Volume Permission Issues
```bash
# Fix permissions on data directories
sudo chown -R 999:999 ~/Workspace/database/postgres-data
sudo chown -R 999:999 ~/Workspace/database/mysql-data
sudo chown -R 999:999 ~/Workspace/database/mssql-data
```

## Security Notes

⚠️ **Important:** The credentials in this configuration are for development only.

- Change all default passwords in `docker-compose.yaml` before deploying to production
- Use environment variables or `.env` files for sensitive data
- Never commit credentials to version control

### Using .env File

Create a `.env` file in the project root:

```env
POSTGRES_PASSWORD=your_secure_password
POSTGRES_USER=admin
POSTGRES_DB=mydatabase
MYSQL_ROOT_PASSWORD=your_secure_password
MYSQL_PASSWORD=your_secure_password
MSSQL_SA_PASSWORD=your_secure_password
```

Then reference in `docker-compose.yaml`:
```yaml
environment:
  POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}
```

## Project Structure

```
database/
├── docker-compose.yaml          # Main configuration file
├── README.md                    # This file
├── postgres-data/               # PostgreSQL persistent data
├── mysql-data/                  # MySQL persistent data
└── mssql-data/                  # MSSQL persistent data
```

## Performance Tips

1. **Resource Allocation:** Adjust Docker resource limits based on your system
2. **Database Optimization:** Use appropriate indexes for your queries
3. **Monitoring:** Use `docker stats` to monitor container resource usage

```bash
docker stats
```

## Additional Resources

- [Docker Compose Documentation](https://docs.docker.com/compose/)
- [PostgreSQL Documentation](https://www.postgresql.org/docs/)
- [MySQL Documentation](https://dev.mysql.com/doc/)
- [SQL Server Documentation](https://docs.microsoft.com/sql/)
- [Adminer Documentation](https://www.adminer.org/)

## License

This configuration is provided as-is for development purposes.

## Support

For issues or questions:
1. Check Docker and Docker Compose are properly installed
2. Review the Troubleshooting section
3. Check service logs with `docker-compose logs`
4. Consult the official database documentation
