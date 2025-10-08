# Cluster Demo App - Todo List

A full-stack todo list application designed for RKE2 cluster deployment.

## Stack

- **Backend**: Go with Gin framework
- **Database**: PostgreSQL
- **Frontend**: React + TypeScript + Tailwind CSS
- **Containerization**: Docker
- **Orchestration**: Kubernetes (Helm)

## Local Development with Docker Compose

### Prerequisites
- Docker
- Docker Compose

### Running Locally

```bash
# Start all services
docker-compose up --build

# Access the application
# Frontend: http://localhost:3000
# Backend API: http://localhost:8080
# Health check: http://localhost:8080/health
```

### Stop Services

```bash
docker-compose down

# Remove volumes (delete data)
docker-compose down -v
```

## API Endpoints

- `GET /api/todos` - Get all todos
- `POST /api/todos` - Create a new todo
- `GET /api/todos/:id` - Get a specific todo
- `PUT /api/todos/:id` - Update a todo
- `DELETE /api/todos/:id` - Delete a todo
- `GET /health` - Health check

## Development

### Backend (Go)

```bash
cd backend
go mod download
go run main.go
```

### Frontend (React)

```bash
cd frontend
npm install
npm run dev
```

## Kubernetes Deployment

Coming soon - Helm chart for RKE2 cluster deployment.
