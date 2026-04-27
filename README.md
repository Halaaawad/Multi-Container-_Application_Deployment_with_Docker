# MULTI-CONTAINER APPLICATION DEPLOYMENT WITH DOCKER
## Overview
This lab's objective is understanding the principles of OS-level virtualization by containerizing a 3 tier web application. 
- **Database**: MySQL storing user data
- **Backend**: Node.js
- **Frontend**: React application using Vite

Users can add data via the frontend, which is stored in the database, and export it as a CSV file.

The docker-compose.yml provides a dedicated network for the services for communication.
Volumes are also used to ensure data survival even through the deletion of a container.
Host Access or Bind Mount also ensured that a folder on the local host machine is updated whenever new users are saved to the CSV file.

## File Hierarchy
├─ backend/ # contains Node.js backend code and Dockerfile
├─ frontend/ # contains React frontend code and Dockerfile
├─ db/ # Database initialization files
├─ downloads/ # Folder for exported CSV files (mapped to backend container)
├─ docker-compose.yml / to orchestrate communication
└─ REPORT.md

## Docker Services Provided

| Service   | Image                                | Container Name       | Ports    |
|-----------|-------------------------------------|--------------------|-------------|
| Database  | `halaahaythamm/db:latest`           | `db-container`      | 3306:3306   |
| Backend   | `halaahaythamm/backend:latest`      | `backend-container` | 3000:3000   |
| Frontend  | `halaahaythamm/frontend:latest`     | `frontend-container`| 5173:5173   |


## Docker Hub Image Links

The following Docker images for the project have been pushed to Docker Hub:

- **Database**: [halaahaythamm/db](https://hub.docker.com/r/halaahaythamm/db)
- **Backend**: [halaahaythamm/backend](https://hub.docker.com/r/halaahaythamm/backend)
- **Frontend**: [halaahaythamm/frontend](https://hub.docker.com/r/halaahaythamm/frontend)

## Usage instructions

1. Clone the repository:
```bash
git clone <repo-link>
cd <project-directory>
```
2. Start the docker compose stack
```bash
docker compose up --build
```