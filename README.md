# Redis HA Cluster in Docker

This directory contains a single Docker-first Redis Cluster setup with two storage options.

## Files

- `docker-compose.yaml`
- `docker-compose-bind.yaml`
- `docker-compose-volumes.yaml`
- `redis-cluster.env`
- `redis.conf`
- `certs/`

## Included Services

- six Redis Cluster nodes
- one cluster bootstrap container
- one Redis Insight container on the same Docker network

## Env File Note

The commands below use `--env-file redis-cluster.env` on purpose.

- `env_file:` in `docker-compose.yaml` passes variables into the containers
- Compose still needs `--env-file` to resolve `${...}` values while reading the Compose files
- if you rename `redis-cluster.env` to `.env`, you can omit `--env-file`

## Redis Insight TLS

Redis Insight is configured to use HTTPS for its web UI.

Place these files in [certs/README.md](/Users/mpavlakovic/Documents/Codex/Redis-HA/certs/README.md):

- `certs/certificate.cer`
- `certs/certificate.key`

Important:

- Redis Insight expects PEM-formatted certificate material.
- If your `.cer` file is not PEM-formatted, convert it before starting the container.

## Behavior

- Redis nodes are only available on the dedicated Docker network
- Redis nodes advertise Docker hostnames such as `redis-node-1`
- all nodes listen internally on `6379`
- cluster-aware application clients should run on the same Docker network
- Redis Insight is the only service exposed on the host by default

## Storage Options

### Option A: Host bind mounts

This uses `REDIS_DATA_ROOT` from [redis-cluster.env](/Users/mpavlakovic/Documents/Codex/Redis-HA/redis-cluster.env).

Prepare storage folders:

```bash
mkdir -p ./redis-cluster-storage/node1
mkdir -p ./redis-cluster-storage/node2
mkdir -p ./redis-cluster-storage/node3
mkdir -p ./redis-cluster-storage/node4
mkdir -p ./redis-cluster-storage/node5
mkdir -p ./redis-cluster-storage/node6
mkdir -p ./redis-insight-storage/data
```

Start:

```bash
docker compose --env-file redis-cluster.env \
  -f docker-compose.yaml \
  -f docker-compose-bind.yaml \
  up -d
```

Stop:

```bash
docker compose --env-file redis-cluster.env \
  -f docker-compose.yaml \
  -f docker-compose-bind.yaml \
  down
```

### Option B: Docker-managed volumes

Start:

```bash
docker compose --env-file redis-cluster.env \
  -f docker-compose.yaml \
  -f docker-compose-volumes.yaml \
  up -d
```

Stop:

```bash
docker compose --env-file redis-cluster.env \
  -f docker-compose.yaml \
  -f docker-compose-volumes.yaml \
  down
```

Remove with Docker volumes:

```bash
docker compose --env-file redis-cluster.env \
  -f docker-compose.yaml \
  -f docker-compose-volumes.yaml \
  down -v
```

## Verify

```bash
docker exec -it redis-node-1 redis-cli -a "$(grep '^REDIS_PASSWORD=' redis-cluster.env | cut -d= -f2-)" -p 6379 cluster info
```

Redis Insight:

- open `https://localhost:5540` on the Docker host, or replace `localhost` with your server IP/DNS
- inside Redis Insight, add the cluster using Docker node names such as `redis-node-1:6379`, `redis-node-2:6379`, and `redis-node-3:6379`
- use the same password from `redis-cluster.env`

## Notes

- Run only one storage variant at a time from this directory.
- Use `docker-compose-bind.yaml` for host-folder persistence.
- Use `docker-compose-volumes.yaml` for Docker-managed named volumes.
- Redis Insight uses host port `5540` by default, configurable through `REDIS_INSIGHT_HOST_PORT`.
- Redis node ports are not published to the host.
- Redis Insight HTTPS uses `certs/certificate.cer` and `certs/certificate.key`.
- Edit the password in [redis-cluster.env](/Users/mpavlakovic/Documents/Codex/Redis-HA/redis-cluster.env) before starting.
