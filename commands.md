# Docker Commands Guide

Beginner friendly reference for Two-Tier Docker Project (Flask + MySQL).

---

## A) Basic Docker Commands

| Command                   | What it does              |
| ------------------------- | ------------------------- |
| `docker ps`               | Shows running containers  |
| `docker images`           | Lists downloaded images   |
| `docker network ls`       | Lists networks            |
| `docker volume ls`        | Lists volumes             |
| `docker logs <container>` | Shows container logs      |
| `docker stop <container>` | Stops a running container |
| `docker rm <container>`   | Removes a container       |

---

## B) Build and Run Flask Container

Build image from Dockerfile:

```bash
docker build -t flaskapp .
```

Run Flask app container:

```bash
docker run -d \
  --name flaskapp \
  --network=twotier \
  -e MYSQL_HOST=mysql \
  -e MYSQL_USER=root \
  -e MYSQL_PASSWORD=admin \
  -e MYSQL_DB=mydb \
  -p 5000:5000 \
  flaskapp:latest
```

This starts the app on port 5000.

---

## C) MySQL Container Setup

Create network:

```bash
docker network create twotier
```

Run MySQL:

```bash
docker run -d \
  --name mysql \
  -v mysql-data:/var/lib/mysql \
  --network=twotier \
  -e MYSQL_DATABASE=mydb \
  -e MYSQL_ROOT_PASSWORD=admin \
  -p 3306:3306 \
  mysql:5.7
```

The database name is `mydb` and password is `admin`.

---

## D) Login to MySQL

Open MySQL container shell:

```bash
docker exec -it mysql bash
```

Login to MySQL:

```bash
mysql -u root -p
```

Enter password: `admin`

Useful SQL commands:

```sql
SHOW DATABASES;
USE mydb;
SHOW TABLES;
SELECT * FROM messages;
```

Exit MySQL:

```sql
exit;
```

Exit container shell:

```bash
exit
```

---

## E) How Containers Communicate

Both containers are in same network: `twotier`.
Flask uses `MYSQL_HOST=mysql` to contact MySQL.

---

## F) Two Tier Architecture Overview

Frontend/Backend: Flask (Port 5000)
Database: MySQL (Port 3306)

They communicate through Docker network.

Simple Diagram:

```
[ Flask Container ] <-- network --> [ MySQL Container ]
```
