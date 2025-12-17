# vLLM High‑Concurrency Coder Server (Windows + Docker)



This repository runs **vLLM** with **request‑level parallelism** and optional **multi‑GPU tensor parallelism**, exposed through an **OpenAI‑compatible API**.  

It is designed for **Windows 10/11**, **Docker Desktop**, and **WSL2**, and is tuned for **many concurrent coding requests** handled by a single performant model.



---



## What this setup gives you



- One model instance

- Many parallel requests (continuous batching)

- Optional multi‑GPU sharding

- OpenAI‑compatible HTTP API

- Works with VS Code Continue, Cursor, OpenAI SDKs, and custom tools



---



## Requirements

### Hardware
- NVIDIA GPU (1 or more)
- Sufficient VRAM for chosen model

### Software

- Windows 10 (22H2+) or Windows 11

- WSL2 enabled

- Docker Desktop (WSL2 backend)

- NVIDIA drivers installed on Windows



---



## Verify prerequisites



Open **PowerShell**:



```powershell

nvidia-smi

docker version

docker compose version
```


Inside WSL (Ubuntu):


```
nvidia-smi
```


If nvidia-smi works in both places, GPU passthrough is ready.

Project structure


```
vllm/

├── docker-compose.yml
└── .env
```


Configuration (.env)

Edit only this file to tune the system.


```
# ==============================
# Model
# ==============================
MODEL_NAME=Qwen/Qwen2.5-Coder-32B-Instruct

# ==============================
# Model parallelism (multi‑GPU)
# ==============================
TENSOR_PARALLEL_SIZE=2
PIPELINE_PARALLEL_SIZE=1

# ==============================
# Context / KV cache
# ==============================
MAX_MODEL_LEN=16384

# ==============================
# Request‑level parallelism
# ==============================
MAX_NUM_SEQS=512
MAX_NUM_BATCHED_TOKENS=16384

# ==============================
# Memory / performance
# ==============================
GPU_MEMORY_UTILIZATION=0.92
DTYPE=auto

# ==============================
# Server
# ==============================
HOST=0.0.0.0
PORT=8000
```


Key parameters
- MAX_NUM_SEQS
  Maximum concurrent requests handled in parallel.
  
- MAX_NUM_BATCHED_TOKENS
  Controls how much work is batched per decoding step.

- MAX_MODEL_LEN
  Per‑request context length (higher = fewer concurrent users).

- GPU_MEMORY_UTILIZATION
  Higher values allow a larger KV cache but risk OOM.

Docker Compose (docker-compose.yml)
```
version: "3.9"
services:
 vllm:
   image: vllm/vllm-openai:latest
   container_name: vllm-server
   restart: unless-stopped
   deploy:
     resources:
       reservations:
         devices:
           - driver: nvidia
             count: all
             capabilities: [gpu]
   environment:
     - NVIDIA_DRIVER_CAPABILITIES=compute,utility
   volumes:
     - ./huggingface:/root/.cache/huggingface
     - /dev/shm:/dev/shm
   ports:
     - "${PORT}:8000"
   ipc: host
   command: >
     python3 -m vllm.entrypoints.openai.api_server
     --model ${MODEL_NAME}
     --tensor-parallel-size ${TENSOR_PARALLEL_SIZE}
     --pipeline-parallel-size ${PIPELINE_PARALLEL_SIZE}
     --max-model-len ${MAX_MODEL_LEN}
     --max-num-seqs ${MAX_NUM_SEQS}
     --max-num-batched-tokens ${MAX_NUM_BATCHED_TOKENS}
     --gpu-memory-utilization ${GPU_MEMORY_UTILIZATION}
     --dtype ${DTYPE}
     --trust-remote-code
     --host ${HOST}
     --port ${PORT}
```

Start the server

From PowerShell:
```
cd pathtovllm
docker compose up -d
```

Follow logs:
```
docker compose logs -f
```

You should see:
- GPU detected
- Tensor parallel size confirmed
- Continuous batching enabled
- Server listening on port 8000

Test the API

List models:
```
curl http://localhost:8000/v1/models
```

Chat completion:
```
curl http://localhost:8000/v1/chat/completions ^
 -H "Content-Type: application/json" ^
 -d "{`"model`": `"Qwen/Qwen2.5-Coder-32B-Instruct`",
      `"messages`": [{`"role`": `"user`", `"content`": `"Write a Python function.`"}],
      `"temperature`": 0.2}"
```

Test request concurrency

This sends many requests in parallel to confirm batching works.
```
1..50 | ForEach-Object {
 Start-Job {
   curl http://localhost:8000/v1/chat/completions `
     -H "Content-Type: application/json" `
     -d '{
       "model": "Qwen/Qwen2.5-Coder-32B-Instruct",
       "messages": [{"role":"user","content":"Generate a Go HTTP server example."}],
       "max_tokens": 300
     }' | Out-Null
 }
}
```


Your GPU should remain busy with no idle gaps.

Use with coder tools

Use the following settings:

- Base URL: http://localhost:8000/v1
- API key: any string
- Model: same as MODEL_NAME

Supported tools:

- VS Code Continue
- Cursor
- OpenAI SDKs
- Custom agents

Preset configurations

1× GPU (maximum concurrency, smaller model)
```
MODEL_NAME=Qwen/Qwen2.5-Coder-7B-Instruct
MAX_MODEL_LEN=8192
MAX_NUM_SEQS=256
MAX_NUM_BATCHED_TOKENS=8192
TENSOR_PARALLEL_SIZE=1
```

4× GPUs (very high traffic)
```
MODEL_NAME=Qwen/Qwen2.5-Coder-32B-Instruct
MAX_MODEL_LEN=8192
MAX_NUM_SEQS=1024
MAX_NUM_BATCHED_TOKENS=32768
TENSOR_PARALLEL_SIZE=4
```

Notes and best practices

- One model instance + batching is better than multiple containers
- Smaller contexts allow more parallel users
- Avoid pipeline parallelism unless the model does not fit
- Limit max_tokens on the client side for stability


Troubleshooting

No GPU inside container

- Docker Desktop → Settings → Use WSL2 backend
- Enable WSL integration for Ubuntu
- Restart Docker Desktop

Out‑of‑memory errors

- Reduce MAX_MODEL_LEN
- Lower MAX_NUM_SEQS
- Decrease GPU_MEMORY_UTILIZATION

Low throughput

- Increase MAX_NUM_BATCHED_TOKENS
- Allocate more RAM to Docker Desktop
- Ensure model cache is on a fast disk


Summary
This setup runs a single high‑quality code model with excellent parallel throughput, efficiently serving many concurrent users on Windows using vLLM’s continuous batching.

Adjust only the .env file to scale up or down.


