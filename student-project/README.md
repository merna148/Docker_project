# Dockerized Node.js + MySQL Project

This project runs a simple Task Manager API in Docker and connects it to a MySQL database container.

## Project goal

The app is a Node.js/Express service with the following endpoints:

- `GET /` → shows API information
- `GET /health` → checks database connectivity
- `GET /tasks` → returns all tasks
- `POST /tasks` → creates a new task

## Prerequisites

Before running the project, make sure Docker and Docker Compose are installed on your machine.

## Folder structure

student-project/
├── server.js
├── db.js
├── package.json
├── Dockerfile
├── docker-compose.yml
├── .env
├── db/
│   └── init.sql
└── README.md

## Setup and run

1. Navigate to the project directory:

```bash
cd student-project
```

2. Build and start the containers:

```bash
docker compose up --build
```

3. Check the app health:

```bash
curl http://localhost:3000/health
```

## Expected output

### Healthy app response

```json
{"status":"ok","db":"connected"}
```

### Task list before insert

```bash
curl http://localhost:3000/tasks
```

Expected output:

```json
[]
```

### Create a new task

```bash
curl -X POST http://localhost:3000/tasks \
  -H "Content-Type: application/json" \
  -d '{"title":"Finish Docker assignment"}'
```

Example output:

```json
{"id":1,"title":"Finish Docker assignment"}
```

### Tasks after insert

```bash
curl http://localhost:3000/tasks
```

Example output:

```json
[
  {
    "id": 1,
    "title": "Finish Docker assignment",
    "created_at": "2026-08-29T12:00:00.000Z"
  }
]
```

## Persistence test

Stop the containers without removing the database volume:

```bash
docker compose down
```

Start them again:

```bash
docker compose up
```

Then check:

```bash
curl http://localhost:3000/tasks
```
output:
```json
[
  {
    "id": 1,
    "title": "Finish Docker assignment",
    "created_at": "2026-08-29T12:00:00.000Z"
  }
]
```

Expected result: the previously created task is still present.

## Reset database volume test

To remove the saved database data completely:

```bash
docker compose down -v
```

Then start it again:

```bash
docker compose up
```

Check:

```bash
curl http://localhost:3000/tasks
```

Expected result:

```json
[]
```


## Final verification checklist

- [done] Docker app builds successfully
- [done] MySQL container starts successfully
- [done] `GET /health` returns `{ "status": "ok", "db": "connected" }`
- [done] `POST /tasks` creates a row
- [done] `GET /tasks` returns saved tasks
- [done] Restart keeps data when using `docker compose down`
- [done] Reset removes data when using `docker compose down -v`

