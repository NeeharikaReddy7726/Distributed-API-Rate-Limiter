# Distributed API Rate Limiter

A distributed, Redis-backed API rate limiter built with FastAPI and Docker Compose. It uses a token bucket algorithm and a Lua script so requests across multiple API instances share the same per-client limits.

## Features

- Shared rate-limit state across all API instances
- Atomic token-bucket operations in Redis
- 5 tokens per client IP
- One token refilled every 10 seconds
- `429 Too Many Requests` when the bucket is empty
- Three-container load-balancing demonstration
- Lightweight Python load test included

## Architecture

```text
                +------------------+
Client ----> 8000| FastAPI server 1 |
                +---------+--------+
                          |
                +---------v---------+
                |       Redis       |
                |  shared counters  |
                +---------+---------+
                          |
+------------------+      |
| FastAPI server 2 |<-----+
8001
+------------------+
                          |
+------------------+
| FastAPI server 3 |<-----+
8002
+------------------+
```

For each client IP, Redis stores:

- `<ip>:tokens` — the number of tokens currently available
- `<ip>:last_time` — the last refill timestamp

The Lua script refills the bucket based on elapsed time and consumes a token atomically. Because all application containers execute the same Redis script, limiting is consistent even when requests reach different instances.

## Token Bucket Behavior

| Setting | Value |
|---|---:|
| Bucket capacity | 5 tokens |
| Refill rate | 0.1 tokens/second |
| Tokens added | 1 token every 10 seconds |

A request is allowed while at least one token remains. Once the bucket is empty, subsequent requests return HTTP `429` until enough tokens have refilled.

## Getting Started

### Prerequisites

- Docker
- Docker Compose

### Run with Docker Compose

```bash
docker compose up --build
```

The services are available on:

| Service | URL |
|---|---|
| API instance 1 | http://localhost:8000 |
| API instance 2 | http://localhost:8001 |
| API instance 3 | http://localhost:8002 |
| Redis | localhost:6379 |

The root endpoint can be tested directly:

```bash
curl http://localhost:8000/
```

Example allowed response:

```json
{"message":"Welcome to Distributed Rate Limiter"}
```

After exhausting a client's bucket:

```json
{"message":"Too Many Requests"}
```

Stop the services with:

```bash
docker compose down
```

## Run Locally

Start Redis locally and install the Python dependencies:

```bash
pip install -r requirements.txt
redis-server
```

In a second terminal, start the FastAPI application:

```bash
uvicorn app.main:app --host 0.0.0.0 --port 8000 --reload
```

Set `REDIS_HOST` if Redis does not run on `localhost`:

```bash
REDIS_HOST=redis.example.com uvicorn app.main:app --host 0.0.0.0 --port 8000
```

## API

### `GET /`

Returns a welcome message. All HTTP requests are evaluated by the rate-limit middleware before the endpoint is called.

**Responses**

| Status | Description |
|---:|---|
| `200` | Request allowed |
| `429` | Client IP bucket is empty |

## Load Test

With Docker Compose running, execute:

```bash
python load_test.py
```

The script sends 50 requests with 20 concurrent workers across ports `8000`, `8001`, and `8002`. It prints the number of successful and rate-limited responses.

Install the test dependency locally if needed:

```bash
pip install requests
```

## Project Structure

```text
.
├── app/
│   ├── main.py          # FastAPI app and rate-limit middleware
│   └── token_bucket.lua # Atomic Redis token-bucket script
├── Dockerfile           # Python/FastAPI container image
├── docker-compose.yml   # Redis and three API instances
├── load_test.py         # Concurrent load test
└── requirements.txt     # Python dependencies
```

## Configuration

Rate-limit settings are currently constants in `app/main.py`:

```python
BUCKET_SIZE = 5
REFILL_RATE = 0.1
```

Redis connection settings can be configured with environment variables:

| Variable | Default | Description |
|---|---|---|
| `REDIS_HOST` | `localhost` | Redis hostname |

The Redis port is fixed to `6379` in `app/main.py` and Docker Compose.
