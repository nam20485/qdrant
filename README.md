# Qdrant GPU Compose Stack

This project runs a single-node Qdrant instance with AMD GPU acceleration and persistent volumes for local development and semantic memory workloads.

## Prerequisites

- Windows 11 with WSL2 enabled.
- Docker Desktop 4.26 or newer with the WSL backend.
- AMD Radeon RX 6700 XT (or compatible RDNA2 GPU) with the latest AMD Preview driver that exposes ROCm to WSL.
- ROCm components available inside the WSL distribution (Ubuntu 22.04 is recommended). Follow AMD's [ROCm on WSL guide](https://rocm.docs.amd.com/projects/install-on-linux/en/latest/install/detailed-install.html#wsl) before starting the stack.
- Ensure `/dev/kfd` and `/dev/dri` are visible inside WSL (`ls /dev/kfd /dev/dri`).

## Directory layout

Create host directories inside your WSL distribution (avoid Windows-mounted paths to prevent data loss):

```bash
mkdir -p ~/qdrant/data ~/qdrant/snapshots
```

Run all commands from the project root (`~/qdrant`).

## Running the stack

Start Qdrant in the background:

```bash
docker compose up -d
```

Verify container health and GPU detection:

```bash
docker compose logs -f qdrant
```

Look for log lines similar to `Create GPU device AMD Radeon RX 6700 XT` to confirm Vulkan picked up the GPU.

The service exposes:

- REST API: <http://localhost:6333>
- gRPC API: `localhost:6334`

The persistent volumes map to `./data` for storage and `./snapshots` for backups.

## Autostart on Windows login

1. Open Docker Desktop and enable **Settings → General → Start Docker Desktop when you log in**.
2. Create a Windows Task Scheduler job that runs at logon with the action:
   ```
   wsl.exe -d <YourDistro> -- cd ~/qdrant && docker compose up -d
   ```
   Replace `<YourDistro>` with the name shown by `wsl -l -v`.
3. Ensure the task runs with highest privileges so that Docker commands succeed.

With `restart: unless-stopped` in `compose.yml`, the container restarts automatically if it exits unexpectedly after Docker becomes available.

## Customization tips

- Adjust `QDRANT__GPU__DEVICE_FILTER` in `compose.yml` if you have multiple GPUs or need a different substring match.
- Add a bind mount to `./config/production.yaml` if you need advanced Qdrant tuning (quantization, optimizer thresholds, etc.).
- Review [Qdrant optimization guidelines](https://qdrant.tech/documentation/guides/optimize/) to tune collection settings for your code indexing and semantic memory workloads.

## Intended usage

This setup supports:

1. Indexing codebases with Qdrant's vector search for IDE tooling such as Kilo Code.
2. Running an MCP-compatible semantic memory service backed by Qdrant.

For production deployments, consider Qdrant Cloud or Kubernetes with GPU-aware scheduling.
