# zfs-api

A read-only REST API for monitoring ZFS — pools, datasets, snapshots and
backup logs — with built-in Prometheus metrics and an OpenAPI/Swagger UI.
Designed for homelab and small-fleet use. The container cannot modify
pools, datasets or snapshots, but it has **no built-in authentication**:
put it behind a reverse proxy with TLS and auth, or keep it on a private
network.

## Key facts
- Python with pip (`requirements.txt`), FastAPI + uvicorn; entry point
  `main.py`, feature modules in `routers/` and `utils/`. No test suite.
- The image is published to `ghcr.io/awfulwoman/zfs-api:latest` for
  amd64 and arm64 (`docker.yaml` CI workflow).
- Running requires `privileged: true` and a read-only `/dev/zfs` mount —
  the container shells out to `zpool` and `zfs` for device access.
- Endpoints live under `/api/v1/…`; `/api/docs` renders the reference;
  `/metrics` exposes pool, dataset and snapshot metrics.

## Run
```bash
docker build -t zfs-api .            # or use the published image
docker compose up -d                 # requires the privileged + /dev/zfs setup in the README
```
