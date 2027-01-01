# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

This is a RunPod serverless worker that runs ComfyUI for image generation. Models are baked into the Docker image at build time. The worker receives ComfyUI API-format workflow payloads, executes them, and returns generated images as base64 strings or S3 URLs.

## Build

Builds run on Google Cloud Build — there is no local build command for the full image. To trigger a build:

```bash
cp .env.example .env   # once, then set GCP_PROJECT_ID in .env
set -a; source .env; set +a
```

```bash
gcloud builds submit \
  --project="$GCP_PROJECT_ID" \
  --config=comfy-worker/cloudbuild.yaml \
  .
```

The build uses a 500 GB disk and pushes to Artifact Registry. Timeout is 6 hours. To publish to Docker Hub, trigger `docker-publish/cloudbuild.yaml` separately.

## Local Testing

Use `test_input.json` as a sample job payload. The handler can be invoked directly:

```bash
python handler.py
```

Set `SERVE_API_LOCALLY=true` to expose the RunPod handler REST API on `0.0.0.0` (useful for local HTTP testing without a RunPod account).

## Architecture

### Two-image build

- **`model-base/`** — downloads all models into `/models-cache` (rebuilt rarely). Pushes to Artifact Registry. Update the digest in `comfy-worker/Dockerfile` when this changes.
- **`comfy-worker/Dockerfile`** — single-stage build used by Cloud Build (config: `comfy-worker/cloudbuild.yaml`). Uses `model-base` as the `FROM` image (models already present at `/models-cache`), then installs ComfyUI via `comfy-cli` into `/comfyui`, installs handler runtime deps (`runpod`, `requests`, `websocket-client`), and copies `handler.py`, `start.sh`, `network_volume.py`. `extra_model_paths.yaml` points ComfyUI at `/models-cache`.
- **`docker-publish/cloudbuild.yaml`** — separate pipeline that uses `crane copy` to transfer the built image from Artifact Registry to Docker Hub without re-downloading layers.

### Request/Response Flow

1. `src/start.sh` starts ComfyUI (`/comfyui/main.py`) in the background, writes its PID to `/tmp/comfyui.pid`, then launches `handler.py`
2. `handler.py` receives a RunPod job, validates input, waits for ComfyUI HTTP at `127.0.0.1:8188` to be ready
3. Uploads any input images via `POST /upload/image`
4. Queues the workflow via `POST /prompt`, then listens on a WebSocket (`/ws?clientId=...`) for execution events
5. On completion, fetches output images via `GET /view`, returns them as `base64` strings (or uploads to S3 if `BUCKET_ENDPOINT_URL` is set)

### Job Input Format

```json
{
  "input": {
    "workflow": {/* ComfyUI API-format node graph */},
    "images": [{ "name": "input.png", "image": "data:image/png;base64,..." }],
    "comfy_org_api_key": "optional"
  }
}
```

### Key Environment Variables

| Variable                       | Default | Purpose                                                     |
| ------------------------------ | ------- | ----------------------------------------------------------- |
| `COMFY_LOG_LEVEL`              | `DEBUG` | ComfyUI log verbosity                                       |
| `REFRESH_WORKER`               | `false` | Restart worker container after each job                     |
| `SERVE_API_LOCALLY`            | —       | Expose RunPod handler API on 0.0.0.0                        |
| `BUCKET_ENDPOINT_URL`          | —       | S3 endpoint; if set, outputs upload to S3 instead of base64 |
| `COMFY_ORG_API_KEY`            | —       | Comfy.org API key (can also be passed per-request)          |
| `NETWORK_VOLUME_DEBUG`         | `false` | Print diagnostics about `/runpod-volume` model paths        |
| `WEBSOCKET_RECONNECT_ATTEMPTS` | `5`     | Reconnect attempts if WS drops mid-job                      |
| `WEBSOCKET_TRACE`              | `false` | Low-level websocket frame logging                           |

### Supported Models (baked into image)

| Workflow        | File                                     | Location                   |
| --------------- | ---------------------------------------- | -------------------------- |
| Flux Dev        | `flux1-dev-fp8.safetensors`              | `models/checkpoints/`      |
| Qwen-Image 2512 | `qwen_image_2512_fp8_e4m3fn.safetensors` | `models/diffusion_models/` |
| Qwen-Image 2511 | `qwen_image_edit_2511_bf16.safetensors`  | `models/diffusion_models/` |

Qwen workflows use shared VAE (`qwen_image_vae.safetensors`), text encoder (`qwen_2.5_vl_7b_fp8_scaled.safetensors`), Lightning LoRAs, and four custom LoRAs from `comfy-kappa-files-001.s3.us-east-1.amazonaws.com`.

### ComfyUI Python Path

`comfy-cli` may install ComfyUI into its own venv (`/comfyui/venv`) rather than the system venv. The actual Python path is discovered at build time and written to `/comfy_python.txt`. `start.sh` reads this file to launch ComfyUI with the correct interpreter.
