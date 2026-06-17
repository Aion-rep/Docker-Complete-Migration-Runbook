# Docker Application Migration Runbook

## Overview

This guide covers the complete migration of Docker applications between VMs, including:

1. Bind Mount Migration
2. Docker Volume Migration
3. Docker Image Migration
4. Database Migration (MySQL/PostgreSQL)
5. Rollback Plan
6. Pre/Post Migration Validation Checklist

---


# Scenario 1: Bind Mount Migration

## Example

```yaml
services:
  app:
    image: my-app
    volumes:
      - ./data:/data
```

Host Path:

```text
/docker/myapp/data
```

## Step 1: Stop Application

```bash
cd /docker/myapp
docker compose down
```

## Step 2: Verify Data

```bash
ls -lah /docker/myapp/data
```

## Step 3: Transfer Project

### Using RSYNC

```bash
rsync -avz -e "ssh -p 2026" \
/docker/myapp/ \
user@DESTINATION_IP:/docker/myapp/
```

### Using SCP

```bash
scp -r -P 2026 \
/docker/myapp \
user@DESTINATION_IP:/docker/
```

## Step 4: Verify Data

```bash
ls -lah /docker/myapp/data
```

## Step 5: Start Application

```bash
docker compose up -d
```

---

# Scenario 2: Docker Volume Migration

## Example

```yaml
services:
  mysql:
    volumes:
      - mysql-data:/var/lib/mysql

volumes:
  mysql-data:
```

## Identify Volume

```bash
docker volume ls
```

```bash
docker inspect <container>
```

## Backup Volume

```bash
mkdir -p /tmp/volume-backup

docker run --rm \
-v mysql-data:/source \
-v /tmp/volume-backup:/backup \
busybox \
tar czf /backup/mysql-data.tar.gz -C /source .
```

## Transfer Backup

```bash
rsync -avz -e "ssh -p 2026" \
mysql-data.tar.gz \
user@DESTINATION_IP:/tmp/
```

## Restore Volume

Create volume:

```bash
docker volume create mysql-data
```

Restore:

```bash
docker run --rm \
-v mysql-data:/restore \
-v /tmp:/backup \
busybox \
sh -c "cd /restore && tar xzf /backup/mysql-data.tar.gz"
```

## Verify

```bash
docker volume inspect mysql-data
```

---

# Scenario 3: Docker Image Migration

## List Images

```bash
docker images
```

## Export Images

```bash
docker save -o app.tar my-app:latest
docker save -o mysql8.tar mysql:8
```

## Verify

```bash
ls -lh *.tar
```

## Transfer Images

### RSYNC

```bash
rsync -avz -e "ssh -p 2026" \
app.tar mysql8.tar \
user@DESTINATION_IP:/tmp/docker-images/
```

### SCP

```bash
scp -P 2026 \
app.tar mysql8.tar \
user@DESTINATION_IP:/tmp/docker-images/
```

## Import Images

```bash
docker load -i app.tar
docker load -i mysql8.tar
```

## Verify

```bash
docker images
```

---

# Scenario 4: Database Migration

## Option A: MySQL Dump

### Backup

```bash
docker exec mysql-container \
mysqldump -u root -pPASSWORD --all-databases > all.sql
```

### Transfer

```bash
scp -P 2026 all.sql \
user@DESTINATION_IP:/tmp/
```

### Restore

```bash
cat all.sql | docker exec -i mysql-container \
mysql -u root -pPASSWORD
```

---

## Option B: MySQL Docker Volume Backup

Recommended for Dockerized MySQL.

Backup volume:

```bash
docker run --rm \
-v mysql-data:/source \
-v $(pwd):/backup \
busybox \
tar czf /backup/mysql-data.tar.gz -C /source .
```

Restore volume on destination.

---

## PostgreSQL Migration

### Backup

```bash
docker exec postgres-container \
pg_dumpall -U postgres > postgres.sql
```

### Restore

```bash
cat postgres.sql | docker exec -i postgres-container \
psql -U postgres
```

---

# Complete Migration Workflow

## Source Server

### Stop Application

```bash
docker compose down
```

### Backup

- Application Files
- Bind Mount Data
- Docker Volumes
- Database Dumps
- Docker Images

### Transfer

```bash
rsync
```

or

```bash
scp
```

---

## Destination Server

### Restore

- Project Files
- Bind Mount Data
- Docker Volumes
- Database Dumps
- Docker Images

### Start

```bash
docker compose up -d
```

---

# Rollback Plan

## Keep Source Server Intact

Do NOT delete:

- Containers
- Images
- Volumes
- Data directories

Until validation is completed.

## If Migration Fails

Stop destination:

```bash
docker compose down
```

Start source:

```bash
docker compose up -d
```

Update DNS/IP/Proxy back to source server.

---

# Pre-Migration Checklist

## Source Server

- [ ] Verify application is healthy
- [ ] Verify compose file
- [ ] Verify bind mount paths
- [ ] Verify Docker volumes
- [ ] Verify database access
- [ ] Verify disk space
- [ ] Verify destination connectivity
- [ ] Create backups
- [ ] Document container names
- [ ] Document ports

---

# Post-Migration Checklist

## Destination Server

- [ ] Docker running
- [ ] Images loaded
- [ ] Volumes restored
- [ ] Bind mount data present
- [ ] Containers running
- [ ] No container restart loops
- [ ] Database accessible
- [ ] Application accessible
- [ ] API responding
- [ ] Logs clean
- [ ] DNS/IP updated
- [ ] Users can access application

---

# Troubleshooting

## Container Not Starting

```bash
docker ps -a
docker logs <container>
```

## Volume Missing

```bash
docker volume ls
docker volume inspect <volume>
```

## Bind Mount Empty

```bash
ls -lah /path/to/data
docker inspect <container>
```

## Image Missing

```bash
docker images
docker load -i image.tar
```

## Database Not Accessible

```bash
docker logs mysql
docker exec -it mysql mysql -uroot -p
```

## Network/IP Issue

```bash
docker ps
ss -tulpn
curl http://localhost:PORT
```

---

# Best Practices

1. Always backup before migration.
2. Use rsync for large transfers.
3. Use scp when rsync is unavailable.
4. Keep source server online until validation completes.
5. Test application before DNS cutover.
6. Verify database contents after migration.
7. Document every step.
8. Have a rollback plan before starting.
