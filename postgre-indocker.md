# PostgreSQL + pgAdmin with Docker (Core Guide)

## Core Concepts

| Word | Meaning |
| :--- | :--- |
| **Image** | A template. You **build** or **pull** it. |
| **Container** | A running copy of an image. You **run** it. |
| **Docker Hub** | Online storage for images. You **push** to it and **pull** from it. |
| **Network** | Lets containers reach each other **by name**. |
| **Volume** | Where database data is saved. It survives deleting the container. |
| **`-p HOST:CONTAINER`** | Opens a port from your laptop into the container. For Postgres the right side is always `5432`. |

**The flow:**

```
Dockerfile ──build──► Image ──push──► Docker Hub ──pull──► Image ──run──► Container
```

**How to connect:**

| From | Host | Port |
| :--- | :--- | :--- |
| Your laptop / app | `localhost` | `5433` (left side of `-p`) |
| pgAdmin container | `my-postgres` | `5432` |

---

## 1. Make Your Own Postgres Image

Project folder:

```
postgre-docker/
├── Dockerfile
└── init.sql
```

**`init.sql`** runs automatically the **first time** the database starts:

```sql
CREATE TABLE students (
    id SERIAL PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    age INT
);

INSERT INTO students (name, age) VALUES
    ('Jingpo', 20),
    ('Dara', 21),
    ('Sokha', 19);
```

**`Dockerfile`:**

```dockerfile
FROM postgres:latest

ENV POSTGRES_USER=jingpo
ENV POSTGRES_PASSWORD=your_password
ENV POSTGRES_DB=mydb

COPY init.sql /docker-entrypoint-initdb.d/
```

> ⚠️ A public image on Docker Hub lets anyone see this password. That's fine for practice, but never put a real password in a public image.

Build it:

```bash
docker build -t jingpophai/my-postgres:v1 .
```

The tag format is `DOCKERHUB_USERNAME/IMAGE_NAME:TAG`. The `.` means "use the Dockerfile in this folder".

---

## 2. Push to Docker Hub

```bash
docker login
docker push jingpophai/my-postgres:v1
```

Check it at `https://hub.docker.com/r/jingpophai/my-postgres`.

---

## 3. Pull and Run (on any computer)

```bash
docker pull jingpophai/my-postgres:v1
docker pull dpage/pgadmin4

docker network create pg-net

docker run -d --name my-postgres --network pg-net \
  -p 5433:5432 -v pgdata:/var/lib/postgresql \
  jingpophai/my-postgres:v1

docker run -d --name my-pgadmin --network pg-net \
  -p 5050:80 \
  -e PGADMIN_DEFAULT_EMAIL=admin@example.com \
  -e PGADMIN_DEFAULT_PASSWORD=admin \
  dpage/pgadmin4
```

The user, password, database and table are already in the image, so `docker run` stays short.

---

## 4. Test

**Terminal:**

```bash
docker exec -it my-postgres psql -U jingpo -d mydb -c "SELECT * FROM students;"
```

You should see the 3 students.

**pgAdmin:** open `http://localhost:5050`, log in, then go to **Register → Server**:

| Field | Value |
| :--- | :--- |
| Name | `Docker Postgres` |
| Host | `my-postgres` |
| Port | `5432` |
| Username | `jingpo` |
| Password | `your_password` |

---

## 5. Update Your Image

Edit `init.sql`, then:

```bash
docker build -t jingpophai/my-postgres:v2 .
docker push jingpophai/my-postgres:v2
```

> `init.sql` only runs when the volume is **empty**. To test a new version from scratch:
> ```bash
> docker rm -f my-postgres
> docker volume rm pgdata      # ⚠️ deletes all data
> ```

> The image contains the **setup** (user, database, starting table). The data you add later lives in the **volume** on your computer and is **not** pushed to Docker Hub.

---

## 6. Everyday Commands

```bash
docker ps -a                          # list containers
docker logs my-postgres               # see errors
docker stop my-postgres my-pgadmin    # stop (data kept)
docker start my-postgres my-pgadmin   # start again
docker rm -f my-postgres              # remove container (data kept in volume)
```

**psql:** `\l` list DBs · `\c db` switch DB · `\dt` list tables · `\r` clear stuck `-#` prompt · `\q` quit

---

## 7. Recommended Extra Commands

### 7.1 Docker Compose: start everything with one command ⭐

Docker Compose replaces steps 3's long commands. Create **`docker-compose.yml`** in the same folder:

```yaml
services:
  my-postgres:
    image: jingpophai/my-postgres:v1
    container_name: my-postgres
    ports:
      - "5433:5432"
    volumes:
      - pgdata:/var/lib/postgresql
    restart: unless-stopped

  my-pgadmin:
    image: dpage/pgadmin4
    container_name: my-pgadmin
    ports:
      - "5050:80"
    environment:
      PGADMIN_DEFAULT_EMAIL: admin@example.com
      PGADMIN_DEFAULT_PASSWORD: admin
    volumes:
      - pgadmin_data:/var/lib/pgadmin
    depends_on:
      - my-postgres
    restart: unless-stopped

volumes:
  pgdata:
  pgadmin_data:
```

Compose creates the network for you, so you don't need `pg-net`.

> If you already started `my-postgres` and `my-pgadmin` by hand, remove them first with `docker rm -f my-postgres my-pgadmin`, or Compose will report a name conflict.

```bash
docker compose up -d        # pull + create + start everything
docker compose ps           # status
docker compose logs -f      # logs of all services (Ctrl+C to exit)
docker compose stop         # stop (data kept)
docker compose start        # start again
docker compose down         # remove containers + network (data kept)
docker compose down -v      # ⚠️ also delete volumes = delete all data
docker compose pull         # get newer image versions
```

### 7.2 Backup & restore your data

The data in the volume is not on Docker Hub, so back it up yourself:

```bash
# Backup mydb to a file on your laptop
docker exec my-postgres pg_dump -U jingpo mydb > backup.sql

# Restore into mydb
docker exec -i my-postgres psql -U jingpo -d mydb < backup.sql

# Backup ALL databases
docker exec my-postgres pg_dumpall -U jingpo > all_backup.sql
```

> Tip: put the date in the name: `backup_$(date +%F).sql`

### 7.3 Get inside the container

```bash
docker exec -it my-postgres psql -U jingpo -d mydb    # straight into psql
docker exec -it my-postgres bash                      # a Linux shell inside
docker cp backup.sql my-postgres:/tmp/                # copy laptop → container
docker cp my-postgres:/tmp/backup.sql .               # copy container → laptop
```

### 7.4 Inspect & debug

```bash
docker logs --tail 50 my-postgres     # last 50 log lines
docker logs -f my-postgres            # follow live
docker inspect my-postgres            # full details (ports, env, volumes)
docker port my-postgres               # just the port mapping
docker stats                          # live CPU / RAM usage (Ctrl+C to exit)
docker network inspect pg-net         # which containers are on the network
sudo ss -ltnp | grep 5433             # what is using a port on your laptop
```

### 7.5 Images & Docker Hub

```bash
docker images                                   # list local images
docker search postgres                          # search Docker Hub
docker tag jingpophai/my-postgres:v1 jingpophai/my-postgres:latest   # add another tag
docker push jingpophai/my-postgres:latest       # push that tag
docker rmi jingpophai/my-postgres:v1            # delete a local image
docker logout
```

> Push both a version tag (`v1`, `v2`) and `latest`. `latest` is what people get if they don't write a tag.

### 7.6 Clean up disk space

```bash
docker system df            # how much space Docker uses
docker container prune      # remove all stopped containers
docker image prune          # remove unused (dangling) images
docker volume ls            # list volumes
docker volume prune         # ⚠️ remove volumes not used by any container
docker system prune         # remove stopped containers + unused networks + dangling images
```

> ⚠️ Be careful with `volume prune` and `system prune --volumes`: they can delete your database data.

### 7.7 Useful SQL in psql / pgAdmin

```sql
SELECT version();                           -- PostgreSQL version
SELECT current_database(), current_user;    -- where am I / who am I
\d students                                 -- columns of a table
\x                                          -- toggle vertical output (good for wide rows)
\timing                                     -- show how long each query takes
ALTER USER jingpo WITH PASSWORD 'new_pass'; -- change password
SELECT pg_size_pretty(pg_database_size('mydb'));  -- database size
```

---

## 8. Common Errors

| Error | Fix |
| :--- | :--- |
| `address already in use` | Use another host port: `-p 5434:5432` |
| `container name already in use` | `docker rm -f my-postgres` |
| `denied: requested access to the resource is denied` (push) | Run `docker login`; the tag must start with **your** Docker Hub username |
| pgAdmin can't connect | Host `my-postgres`, port `5432`, and both containers on `pg-net` |
| Table missing in psql | Wrong database. In pgAdmin, open the Query Tool **on** that database |
