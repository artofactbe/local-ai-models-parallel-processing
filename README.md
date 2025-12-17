\# vLLM High‑Concurrency Coder Server (Windows + Docker)



This repository runs \*\*vLLM\*\* with \*\*request‑level parallelism\*\* and optional \*\*multi‑GPU tensor parallelism\*\*, exposed through an \*\*OpenAI‑compatible API\*\*.  

It is designed for \*\*Windows 10/11\*\*, \*\*Docker Desktop\*\*, and \*\*WSL2\*\*, and is tuned for \*\*many concurrent coding requests\*\* handled by a single performant model.



---



\## What this setup gives you



\- One model instance

\- Many parallel requests (continuous batching)

\- Optional multi‑GPU sharding

\- OpenAI‑compatible HTTP API

\- Works with VS Code Continue, Cursor, OpenAI SDKs, and custom tools



---



\## Requirements



\### Hardware

\- NVIDIA GPU (1 or more)

\- Sufficient VRAM for chosen model



\### Software

\- Windows 10 (22H2+) or Windows 11

\- WSL2 enabled

\- Docker Desktop (WSL2 backend)

\- NVIDIA drivers installed on Windows



---



\## Verify prerequisites



Open \*\*PowerShell\*\*:



```powershell

nvidia-smi

docker version

docker compose version



Inside WSL (Ubuntu):



nvidia-smi



If nvidia-smi works in both places, GPU passthrough is ready.





Project structure



vllm/

├── docker-compose.yml

└── .env





Configuration (.env)



Edit only this file to tune the system.



\# ==============================

\# Model

\# ==============================

MODEL\_NAME=Qwen/Qwen2.5-Coder-32B-Instruct



\# ==============================

\# Model parallelism (multi‑GPU)

\# ==============================

TENSOR\_PARALLEL\_SIZE=2

PIPELINE\_PARALLEL\_SIZE=1



\# ==============================

\# Context / KV cache

\# ==============================

MAX\_MODEL\_LEN=16384



\# ==============================

\# Request‑level parallelism

\# ==============================

MAX\_NUM\_SEQS=512

MAX\_NUM\_BATCHED\_TOKENS=16384



\# ==============================

\# Memory / performance

\# ==============================

GPU\_MEMORY\_UTILIZATION=0.92

DTYPE=auto



\# ==============================

\# Server

\# ==============================

HOST=0.0.0.0

PORT=8000



Key parameters



\- MAX\_NUM\_SEQS

Maximum concurrent requests handled in parallel.

\- MAX\_NUM\_BATCHED\_TOKENS

Controls how much work is batched per decoding step.

\- MAX\_MODEL\_LEN

Per‑request context length (higher = fewer concurrent users).

\- GPU\_MEMORY\_UTILIZATION

Higher values allow a larger KV cache but risk OOM.





Docker Compose (docker-compose.yml)



version: "3.9"



services:

&nbsp; vllm:

&nbsp;   image: vllm/vllm-openai:latest

&nbsp;   container\_name: vllm-server

&nbsp;   restart: unless-stopped



&nbsp;   deploy:

&nbsp;     resources:

&nbsp;       reservations:

&nbsp;         devices:

&nbsp;           - driver: nvidia

&nbsp;             count: all

&nbsp;             capabilities: \[gpu]



&nbsp;   environment:

&nbsp;     - NVIDIA\_DRIVER\_CAPABILITIES=compute,utility



&nbsp;   volumes:

&nbsp;     - ./huggingface:/root/.cache/huggingface

&nbsp;     - /dev/shm:/dev/shm



&nbsp;   ports:

&nbsp;     - "${PORT}:8000"



&nbsp;   ipc: host



&nbsp;   command: >

&nbsp;     python3 -m vllm.entrypoints.openai.api\_server

&nbsp;     --model ${MODEL\_NAME}

&nbsp;     --tensor-parallel-size ${TENSOR\_PARALLEL\_SIZE}

&nbsp;     --pipeline-parallel-size ${PIPELINE\_PARALLEL\_SIZE}

&nbsp;     --max-model-len ${MAX\_MODEL\_LEN}

&nbsp;     --max-num-seqs ${MAX\_NUM\_SEQS}

&nbsp;     --max-num-batched-tokens ${MAX\_NUM\_BATCHED\_TOKENS}

&nbsp;     --gpu-memory-utilization ${GPU\_MEMORY\_UTILIZATION}

&nbsp;     --dtype ${DTYPE}

&nbsp;     --trust-remote-code

&nbsp;     --host ${HOST}

&nbsp;     --port ${PORT}





Start the server



From PowerShell:



cd path\\to\\vllm

docker compose up -d



Follow logs:



docker compose logs -f



You should see:



\- GPU detected

\- Tensor parallel size confirmed

\- Continuous batching enabled

\- Server listening on port 8000





Test the API



List models:



curl http://localhost:8000/v1/models



Chat completion:



curl http://localhost:8000/v1/chat/completions ^

&nbsp; -H "Content-Type: application/json" ^

&nbsp; -d "{`"model`": `"Qwen/Qwen2.5-Coder-32B-Instruct`",

&nbsp;      `"messages`": \[{`"role`": `"user`", `"content`": `"Write a Python function.`"}],

&nbsp;      `"temperature`": 0.2}"





Test request concurrency



This sends many requests in parallel to confirm batching works.



1..50 | ForEach-Object {

&nbsp; Start-Job {

&nbsp;   curl http://localhost:8000/v1/chat/completions `

&nbsp;     -H "Content-Type: application/json" `

&nbsp;     -d '{

&nbsp;       "model": "Qwen/Qwen2.5-Coder-32B-Instruct",

&nbsp;       "messages": \[{"role":"user","content":"Generate a Go HTTP server example."}],

&nbsp;       "max\_tokens": 300

&nbsp;     }' | Out-Null

&nbsp; }

}



Your GPU should remain busy with no idle gaps.





Use with coder tools



Use the following settings:



\- Base URL: http://localhost:8000/v1

\- API key: any string

\- Model: same as MODEL\_NAME



Supported tools:



\- VS Code Continue

\- Cursor

\- OpenAI SDKs

\- Custom agents





Preset configurations



1× GPU (maximum concurrency, smaller model)



MODEL\_NAME=Qwen/Qwen2.5-Coder-7B-Instruct

MAX\_MODEL\_LEN=8192

MAX\_NUM\_SEQS=256

MAX\_NUM\_BATCHED\_TOKENS=8192

TENSOR\_PARALLEL\_SIZE=1



4× GPUs (very high traffic)



MODEL\_NAME=Qwen/Qwen2.5-Coder-32B-Instruct

MAX\_MODEL\_LEN=8192

MAX\_NUM\_SEQS=1024

MAX\_NUM\_BATCHED\_TOKENS=32768

TENSOR\_PARALLEL\_SIZE=4





Notes and best practices



\- One model instance + batching is better than multiple containers

\- Smaller contexts allow more parallel users

\- Avoid pipeline parallelism unless the model does not fit

\- Limit max\_tokens on the client side for stability





Troubleshooting



No GPU inside container



\- Docker Desktop → Settings → Use WSL2 backend

\- Enable WSL integration for Ubuntu

\- Restart Docker Desktop



Out‑of‑memory errors



\- Reduce MAX\_MODEL\_LEN

\- Lower MAX\_NUM\_SEQS

\- Decrease GPU\_MEMORY\_UTILIZATION



Low throughput



\- Increase MAX\_NUM\_BATCHED\_TOKENS

\- Allocate more RAM to Docker Desktop

\- Ensure model cache is on a fast disk





Summary



This setup runs a single high‑quality code model with excellent parallel throughput, efficiently serving many concurrent users on Windows using vLLM’s continuous batching.



Adjust only the .env file to scale up or down.

