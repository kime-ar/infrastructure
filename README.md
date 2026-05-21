# kime-xyz infrastructure

Self-hosted dev infrastructure using Docker Compose — PostgreSQL, Redis, MinIO & Mailpit on Ubuntu Server.

Built for a dedicated Ubuntu development server with a 1.8TB HDD mounted at `/data` for persistent storage. Designed to run headlessly and survive reboots and power cuts.

## Stack

| Service | Purpose | Port(s) |
|---|---|---|
| PostgreSQL 16 | Primary database | 5432 |
| Redis 7 | Cache / queues | 6379 |
| MinIO | S3-compatible object storage | 9000, 9001 |
| Mailpit | Local SMTP + email UI | 1025, 8025 |

## Requirements

- Ubuntu Server 22.04+
- Docker 24+
- A secondary disk mounted at `/data` (or adjust volume paths)

## Directory structure

```
/data/docker/
├── postgres/
├── redis/
├── minio/
└── mailpit/
```

## Setup

### 1. Prepare the data disk

```bash
sudo fdisk /dev/sda       # g → n → Enter×3 → w
sudo mkfs.ext4 /dev/sda1
sudo mkdir -p /data
sudo mount /dev/sda1 /data

# Auto-mount on boot
sudo blkid /dev/sda1      # copy UUID
sudo nano /etc/fstab
# Add: UUID=<your-uuid>  /data  ext4  defaults  0  2
```

### 2. Create volume directories

```bash
sudo mkdir -p /data/docker/{postgres,redis,minio,mailpit}
sudo chown -R $USER:$USER /data/docker
```

### 3. Clone and start

```bash
git clone git@github.com:kime-ar/infrastructure.git ~/infrastructure
cd ~/infrastructure
docker compose up -d
```

### 4. Verify

```bash
docker compose ps
```

All four services should show `running`.

## Access

| Service | URL |
|---|---|
| MinIO console | http://localhost:9001 |
| Mailpit UI | http://localhost:8025 |
| PostgreSQL | localhost:5432 |
| Redis | localhost:6379 |

## Environment

Default credentials are set for local development only. For production, replace values in `docker-compose.yml` or use a `.env` file.

| Variable | Default |
|---|---|
| `POSTGRES_USER` | kime-ar |
| `POSTGRES_PASSWORD` | kime-ar |
| `POSTGRES_DB` | kime-ar |
| `MINIO_ROOT_USER` | kime-ar |
| `MINIO_ROOT_PASSWORD` | kime-ar1234 |

## License

MIT
