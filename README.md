<div align="center">

# StyleLens

**An AI-powered fashion storefront with visual search and product recommendations**

![Python](https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-backend-009688?logo=fastapi&logoColor=white)
![React](https://img.shields.io/badge/React-Vite-61DAFB?logo=react&logoColor=black)
![Qdrant](https://img.shields.io/badge/Qdrant-vector%20DB-DC244C)
![SQLAlchemy](https://img.shields.io/badge/SQLAlchemy-2.0-D71F00)
![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker&logoColor=white)

</div>

StyleLens is a full-stack e-commerce demo for fashion. Shoppers can upload a photo and get the
most visually similar products back, browse similar items, and receive outfit suggestions. Images are
embedded with **Fashion-CLIP** into 512-dimensional vectors, searched by cosine similarity in
**Qdrant**, and orders are persisted in **SQLite** through the **SQLAlchemy ORM**.

> A personal project exploring how visual search and recommendation models fit into a real
> web application — from model inference and vector search to a production-style API and UI.
> The user interface is in Vietnamese.

---

## Table of Contents

- [Features](#features)
- [Performance](#performance)
- [Architecture](#architecture)
- [Tech Stack](#tech-stack)
- [Getting Started](#getting-started)
- [Loading Product Data](#loading-product-data)
- [Configuration](#configuration)
- [API Reference](#api-reference)
- [Testing](#testing)
- [Project Structure](#project-structure)
- [Known Limitations](#known-limitations)
- [Data and Licensing](#data-and-licensing)
- [Author](#author)

---

## Features

### For shoppers

| Feature | Description |
|---|---|
| **Visual search** | Drag and drop, paste (Ctrl+V) or select a JPG/PNG up to 5 MB; returns the top-K matches with rank and similarity score; filter by category and price range |
| **Similar items** | Products closest to the current one in embedding space |
| **Outfit suggestions** | Complementary items from other categories (e.g. top → trousers, jacket), each with a short explanation |
| **Text search** | Accent-insensitive Vietnamese search in the header (`ao khoac` matches `Áo khoác`) |
| **Sorting and paging** | Relevance, price, name (Vietnamese alphabetical order), newest; 24 items per page with "load more" |
| **Cart and checkout** | Size selection, coupon codes (`GIAM10`, `CHAO50K`, `FREESHIP`); **prices, shipping and discounts are computed server-side** |
| **Order tracking** | Look up an order by order code and phone number, with brute-force protection |
| **Extras** | Recently viewed items, light/dark theme, newsletter sign-up |

### For administrators (password-protected)

- Add or update products with an image — the image is embedded and becomes searchable immediately.
- Manage orders: filter by status, move orders through a validated state machine
  (New → Shipping → Completed, or → Cancelled), and view revenue.

---

## Performance

Measured on an AMD Ryzen 7 7800X3D · 32 GB RAM · NVIDIA RTX 5060 Ti 16 GB · Ubuntu 24.04, with
**100,000 vectors** (25,000 real H&M product images plus synthetic vectors). The full methodology is
in [`docs/NFR.md`](docs/NFR.md).

| Requirement | Target | Result | Status |
|---|---|---|:---:|
| **NFR-01** Latency | API < 300 ms, vector query < 50 ms | At 55 req/s: image search p95 **250 ms**, vector query p95 **20 ms** | ✅ |
| **NFR-02** Accuracy | Recall@10 ≥ 80% | **98.9%** (hand-crafted 88-dim baseline: 79.9%); Precision@10 74.3%; same product in another colour 73.1% | ✅ |
| **NFR-03** Scalability | 100,000+ vectors, ≥ 50 req/s | **55.1 req/s** within the latency target, 72.3 req/s peak, 0 errors | ✅ |
| **NFR-04** Deployability | Runs with `docker compose up` | Verified on a fresh Ubuntu install | ✅ |
| **NFR-05** Maintainability | Coverage ≥ 70%, lint clean | Backend **95%**, front-end `src/lib/` ≥ 84%; ruff and ESLint clean | ✅ |

At 72 req/s, image-search p95 rises to 420 ms; the next bottleneck is per-request image encoding.
The load generator ran on the same machine as the system under test.

---

## Architecture

```mermaid
flowchart TB
    UI["React SPA (Vite)<br/>7 pages · cart in localStorage"]
    API["FastAPI<br/>routers → core → store"]
    ENC["Fashion-CLIP encoder<br/>(CPU or GPU)"]
    VS["QdrantStore<br/>+ in-memory catalog index"]
    OS["OrderStore<br/>SQLAlchemy 2.0 ORM"]
    Q[("Qdrant<br/>HNSW · cosine")]
    S[("SQLite<br/>orders · order_items<br/>order_history · newsletter")]

    UI -- "HTTP /api/v1 (Nginx or Vite proxy)" --> API
    API --> ENC
    API --> VS --> Q
    API --> OS --> S
```

**Design principles**

- **Right store for each kind of data** — products and embeddings in Qdrant (similarity search);
  orders in SQLite (relational data with transactions and foreign keys); the guest cart in the browser.
- **Interfaces over implementations** — `ImageEncoder` (`FashionClipEncoder`, 512-dim, or
  `SimpleEncoder`, 88-dim) and `VectorStore` (`QdrantStore` or `MemoryStore`). Contract tests ensure
  both store implementations return identical results.
- **Layered backend** — HTTP routers, pure-Python business logic in `core/`, persistence in `store/`,
  with dependencies injected through FastAPI `Depends`.
- **In-memory catalog index** (`store/catalog_index.py`) — browsing, sorting and text filtering no
  longer scan the whole Qdrant collection on every request; the index is rebuilt in the background
  when it expires.
- **Never trust the client** — the server recomputes prices, validates coupons, enforces the order
  state machine and rate-limits failed logins and order lookups.

---

## Tech Stack

| Layer | Technologies |
|---|---|
| Front-end | React, Vite, React Router, `node:test` |
| Backend | Python 3.12, FastAPI, Pydantic, Uvicorn |
| AI model | Fashion-CLIP (`patrickjohncyh/fashion-clip`), PyTorch, Hugging Face Transformers |
| Vector search | Qdrant (HNSW index, cosine distance) |
| Relational data | SQLite via SQLAlchemy 2.0 ORM |
| Quality | pytest, coverage.py, ruff, ESLint, Locust (load testing) |
| Deployment | Docker Compose (Nginx, API, Qdrant) |

---

## Getting Started

### Prerequisites

- **Option A:** Docker and Docker Compose
- **Option B:** Python 3.12 and Node.js 20+ (an NVIDIA GPU is optional)

Both options require [loading product data](#loading-product-data) once.

```bash
git clone https://github.com/hotdua147/ThietKeWebNC.git
cd ThietKeWebNC
```

### Option A — Docker Compose

```bash
ADMIN_PASSWORD=<your-password> docker compose up --build -d
```

| URL | Service |
|---|---|
| http://localhost:5173 | Web application |
| http://localhost:8000/docs | Interactive API docs (Swagger UI) |

The `api` image uses the CPU build of PyTorch and downloads the model at build time (~2 GB image,
runs offline).

```bash
docker compose down        # stop and keep data
docker compose down -v     # stop and delete products and orders
```

### Option B — Run locally without Docker

Use three terminals.

**1. Qdrant**

```bash
mkdir -p ~/qdrant && cd ~/qdrant
wget https://github.com/qdrant/qdrant/releases/latest/download/qdrant-x86_64-unknown-linux-gnu.tar.gz
tar xzf qdrant-x86_64-unknown-linux-gnu.tar.gz
QDRANT__TELEMETRY_DISABLED=true ./qdrant          # listens on port 6333
```

**2. Backend**

```bash
cd backend
python3.12 -m venv .venv && source .venv/bin/activate
pip install torch --index-url https://download.pytorch.org/whl/cu128   # NVIDIA GPU; CPU only: .../whl/cpu
pip install -r requirements.txt -r requirements-ml.txt
export ENCODER=fashionclip ENCODER_DEVICE=cuda                          # CPU only: ENCODER_DEVICE=cpu
ADMIN_PASSWORD=<your-password> uvicorn app.main:app --host 0.0.0.0 --port 8000
```

> **Tip:** on low-spec machines, or without PyTorch, use `ENCODER=simple` (88-dim hand-crafted
> features). To run without Qdrant, use `STORE_BACKEND=memory` (products are kept in RAM and lost on
> restart).

**3. Front-end**

```bash
cd frontend
npm install
npm run dev                # http://localhost:5173 — Vite proxies /api to port 8000
```

---

## Loading Product Data

The store uses real product photos from the
[**H&M Personalized Fashion Recommendations**](https://www.kaggle.com/competitions/h-and-m-personalized-fashion-recommendations/data)
dataset on Kaggle. **Images are not included in this repository**, because the competition terms do
not allow redistribution.

1. Download the dataset (a Kaggle account and acceptance of the competition rules are required). You
   need `articles.csv` and the `images/` folder (~30 GB); `transactions_train.csv` is optional and
   provides real prices.
2. With Qdrant running, run the importer:

```bash
# Option A (Docker)
docker compose run --rm -v "/path/to/hm:/data/hm:ro" api \
    python -m app.import_hm --data /data/hm --per-category 200

# Option B (local, from backend/ with the virtual environment active)
python -m app.import_hm --data /path/to/hm --per-category 400 --batch-size 128 --workers 12
```

| Option | Description |
|---|---|
| `--per-category N` | Maximum products per category (T-shirts, shirts, dresses, trousers, jackets) |
| `--batch-size N` | Images per encoder batch (16 GB GPU: 128–256) |
| `--workers N` | Threads for parallel image decoding |
| `--transactions <file>` | Use average prices from the purchase history |
| `--dry-run` | Preview what would be imported without writing |

The importer maps H&M product types to the five store categories (shoes and accessories are
skipped), keeps one colour per product, pads images to a white square and encodes them in batches.
SKUs follow the form `HM-<10-digit article id>`, so re-running the import never creates duplicates.

---

## Configuration

| Variable | Default | Description |
|---|---|---|
| `ENCODER` | `fashionclip` | `fashionclip` (512-dim) or `simple` (88-dim) |
| `ENCODER_DEVICE` | `cpu` | `cuda` to run the model on an NVIDIA GPU |
| `FASHION_CLIP_MODEL` | `patrickjohncyh/fashion-clip` | Hugging Face model id |
| `STORE_BACKEND` | `qdrant` | `qdrant` or `memory` |
| `QDRANT_HOST` / `QDRANT_PORT` | `localhost` / `6333` | Qdrant connection |
| `CATALOG_INDEX_TTL` | `10` | Seconds before the in-memory catalog index is rebuilt; changes made by other processes appear within this time |
| `ORDERS_DB_PATH` | `data/stylelens.sqlite3` | SQLite file for orders and newsletter sign-ups |
| `ADMIN_PASSWORD` | `stylelens-admin` | Admin password — **must be changed before any public deployment** |
| `ADMIN_TOKEN_SECRET` | random per start | Token signing key; set a fixed value to keep sessions across restarts |
| `ADMIN_TOKEN_TTL` / `LOGIN_MAX_FAILURES` | `28800` / `5` | Token lifetime (seconds); failed logins before a 15-minute lockout |
| `LOOKUP_MAX_FAILURES` / `LOOKUP_WINDOW_SECONDS` | `10` / `900` | Rate limit for failed order lookups |
| `CORS_ORIGINS` | `*` | Origins allowed to call the API directly (not needed behind the proxy) |
| `VITE_BACKEND_PORT` (front-end) | `8000` | Backend port used by the Vite dev proxy |

---

## API Reference

All endpoints are prefixed with `/api/v1`, except `/health`. Errors are returned as
`{"detail": "<message>"}` (messages are in Vietnamese). Admin endpoints require
`Authorization: Bearer <token>`. Full interactive documentation is available at `/docs`.

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/health` | API status, Qdrant status and active encoder |
| `POST` | `/search/image` | Visual search (multipart `file`, `top_k`, `category`, `min_price`, `max_price`, `q`, `sort`) |
| `GET` | `/items` | Browse the catalog (`q`, `category`, `min_price`, `max_price`, `source`, `sort`, `offset`, `limit`, `skus`) |
| `GET` | `/items/{sku}` | Product details |
| `GET` | `/items/{sku}/similar` | Similar items |
| `GET` | `/items/{sku}/outfit` | Outfit suggestions, each with `match` score and `reason` |
| `POST` | `/orders` | Place an order — prices, shipping and discounts computed server-side |
| `POST` | `/orders/quote` | Price preview with coupon, without creating an order |
| `POST` | `/orders/lookup` | Look up an order by code and phone number |
| `POST` | `/newsletter` | Newsletter sign-up |
| `POST` | `/admin/login` | Sign in → `{token, expires_at}` |
| `GET` | `/admin/me` | Validate the current token |
| `POST` | `/admin/items` | Create or update a product with an image |
| `DELETE` | `/admin/items/{sku}` | Delete an admin-created product |
| `GET` | `/admin/orders` | Orders, counts by status and revenue |
| `PATCH` | `/admin/orders/{id}` | Change order status (`409` on an invalid transition) |
| `DELETE` | `/admin/orders/{id}` | Delete an order |

Supported `sort` values: `relevance` (default), `newest`, `price-asc`, `price-desc`, `name-asc`.

---

## Testing

```bash
# Backend — 129 tests; 3 tests that need the real model are skipped by default
cd backend
python -m pytest tests -q
python -m pytest tests --cov=app                                         # coverage report
RUN_FASHION_CLIP=1 HM_DATA_DIR=/path/to/hm python -m pytest tests/test_embedding.py -v   # real Fashion-CLIP

# Front-end — 52 tests
cd ../frontend
npm test
```

| Test file | Tests | Scope |
|---|---:|---|
| `test_core.py` | 32 | Upload validation, encoders, cosine ranking, filtering, `MemoryStore` |
| `test_shop_core.py` | 33 | Vietnamese text search, sorting, orders, state machine, ORM (transactions, foreign keys, migration), multi-process start-up, tokens, outfits, coupons |
| `test_api.py` | 28 | End-to-end HTTP tests through FastAPI `TestClient` |
| `test_catalog_index.py` | 8 | Catalog index equivalence on 3,000+ query combinations, TTL, background rebuild |
| `test_import_hm.py` | 8 | H&M importer; parallel loading yields identical results |
| `test_embedding.py` | 7 (+3) | Fashion-CLIP with a stub model; +3 tests with the real model on H&M images |
| `test_qdrant_store.py` | 5 | Contract tests: `QdrantStore` vs `MemoryStore` |
| `test_nfr.py` | 5 | Recall@K computation, synthetic vectors, Locust result aggregation |

Non-functional measurements (Recall@10, 100,000-vector load test with Locust) are documented in
[`docs/NFR.md`](docs/NFR.md).

---

## Project Structure

```
.
├── docker-compose.yml        # services: qdrant, api, web
├── backend/                  # FastAPI application (see backend/README.md)
│   ├── app/
│   │   ├── routers/          # HTTP endpoints
│   │   ├── core/             # pure-Python business logic: search, orders, outfits, encoders
│   │   ├── store/            # QdrantStore, MemoryStore, catalog index, OrderStore (ORM)
│   │   └── import_hm.py      # H&M dataset importer
│   ├── nfr/                  # NFR tooling: eval_recall, seed_vectors, locustfile
│   ├── tests/
│   └── Dockerfile
├── frontend/                 # React + Vite application (see frontend/README.md)
│   ├── src/                  # pages/, components/, context/, hooks/, lib/
│   ├── tests/
│   ├── Dockerfile
│   └── nginx.conf
└── docs/
    ├── NFR.md                # non-functional requirement measurements
    └── SPRINTS.md            # development iteration log
```

---

## Known Limitations

- **Single shared admin password** — no user accounts, roles or audit log. For any public deployment,
  set `ADMIN_PASSWORD`, serve over HTTPS and expose only the Nginx port.
- **Per-process rate limiting** — failed-login and lookup counters live in each process's memory; a
  multi-server deployment needs a shared store (e.g. Redis). SQLite suits a single server;
  PostgreSQL is recommended under heavier load.
- **Throughput ceiling** — above ~55 req/s, image-search latency exceeds 300 ms; text search over
  100,000 products is still a linear scan (~0.1 s).
- **Rule-based outfits** — suggestions use colour and pattern rules rather than a learned model; the
  catalog has no shoes or accessories.
- **Demo scope** — no real payments, inventory management or customer accounts.

---

## Data and Licensing

- Product images from the H&M dataset (Kaggle) may be used **for research and education only**,
  under the competition terms. They are not stored in this repository and must not be used
  commercially.
- [Fashion-CLIP](https://huggingface.co/patrickjohncyh/fashion-clip) — P. J. Chia et al.,
  *Contrastive language and vision learning of general fashion concepts*, *Scientific Reports*, 2022.

---

## Author

**Trần Công Thành Đạt** — [@hotdua147](https://github.com/hotdua147)
