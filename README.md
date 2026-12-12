# Ecommerce Store

A full-stack ecommerce application with customer and administration interfaces. It supports account registration and authentication, product discovery, favorites, cart management, checkout, order history, product administration, and order administration.

## Features

### Customer experience

- User registration and login
- Product browsing, search, category filtering, and featured products
- Favorites and persistent shopping cart
- Checkout and order history
- Responsive React interface

### Administration

- Separate React admin interface
- Admin authentication
- Product creation, editing, and deletion
- Product image uploads
- Order listing and status management
- Dashboard statistics

### Backend

- Versioned REST API
- JWT-based authentication
- SQLAlchemy models and PostgreSQL integration
- Pydantic configuration and request validation
- Interactive Swagger and ReDoc documentation
- Docker and Google Cloud deployment configuration

## Technology

| Layer | Technology |
| --- | --- |
| Customer frontend | React 18, React Router, Axios, Tailwind CSS |
| Admin frontend | React 18, React Router, Axios, Tailwind CSS |
| API | Python, FastAPI, SQLAlchemy, Pydantic |
| Database | PostgreSQL |
| Authentication | JWT, bcrypt |
| Infrastructure | Docker, Docker Compose, Google Cloud Run |

## Architecture

```text
React customer frontend ─┐
                          ├── FastAPI backend ── PostgreSQL
React admin frontend ────┘          │
                                    └── Google Cloud Storage / local uploads
```

## Repository structure

```text
frontend/          Customer-facing React application
admin-frontend/    React administration application
backend/           FastAPI application
docker-compose.yml Multi-service local development stack
cloudbuild*.yaml   Google Cloud Build deployment definitions
```

## Local setup

### Prerequisites

- Docker Desktop or Docker Engine
- Docker Compose

### Start the application

```bash
git clone https://github.com/Clvtch720/ecommerce-store.git
cd ecommerce-store
docker compose up --build
```

The services are available at:

| Service | URL |
| --- | --- |
| Customer frontend | http://localhost:3000 |
| Admin frontend | http://localhost:5030 |
| API | http://localhost:8000 |
| Swagger documentation | http://localhost:8000/docs |
| ReDoc documentation | http://localhost:8000/redoc |

To stop the stack:

```bash
docker compose down
```

## Configuration

Copy the example environment file before customizing local configuration:

```bash
cp env.example .env
```

Important variables include:

| Variable | Purpose |
| --- | --- |
| `POSTGRES_USER` | PostgreSQL user |
| `POSTGRES_PASSWORD` | PostgreSQL password |
| `POSTGRES_DB` | PostgreSQL database name |
| `DATABASE_URL` | Backend database connection string |
| `JWT_SECRET_KEY` | JWT application secret |
| `JWT_ALGORITHM` | JWT signing algorithm |
| `JWT_ACCESS_TOKEN_EXPIRE_MINUTES` | Access-token lifetime |
| `REACT_APP_API_URL` | Frontend API base URL |

Use a strong, unique secret outside local development.

## API overview

The API is grouped under `/api/v1`:

| Area | Base path |
| --- | --- |
| Authentication | `/api/v1/auth` |
| Products | `/api/v1/products` |
| Cart | `/api/v1/cart` |
| Favorites | `/api/v1/favorites` |
| Orders | `/api/v1/orders` |
| Administration | `/api/v1/admin` |
| Image uploads | `/api/v1/upload` |

Health and API metadata are available at:

- `GET /health`
- `GET /api/version`
- `GET /docs`

## Screenshots

<p align="center">
  <img src="frontend/public/screenshots/homepage.png" alt="Customer homepage" width="32%">
  <img src="frontend/public/screenshots/listing.png" alt="Product listing" width="32%">
  <img src="frontend/public/screenshots/product-detail.png" alt="Product detail" width="32%">
</p>

<p align="center">
  <img src="frontend/public/screenshots/cart-drawer.png" alt="Shopping cart" width="32%">
  <img src="frontend/public/screenshots/checkout.png" alt="Checkout" width="32%">
  <img src="admin-frontend/public/screenshots/admin-dashboard.png" alt="Admin dashboard" width="32%">
</p>

## Development

Run each application directly if Docker is not preferred.

### Backend

```bash
cd backend
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
uvicorn app.main:app --reload --port 8000
```

PostgreSQL must be running and `DATABASE_URL` must point to it.

### Customer frontend

```bash
cd frontend
npm install
npm start
```

### Admin frontend

```bash
cd admin-frontend
npm install
npm start
```

The customer and admin projects use Create React App. Set `REACT_APP_API_URL` to the backend URL when it differs from `http://localhost:8000`.

## Testing

Run the frontend test suites from their directories:

```bash
cd frontend && npm test
cd ../admin-frontend && npm test
```

Test the running API with:

```bash
curl http://localhost:8000/health
curl http://localhost:8000/api/version
```

## Deployment

Cloud Build and Docker configuration are included for Google Cloud Run. Deployment still requires a Google Cloud project, a configured database, and the required runtime environment variables.

Review the files in `cloudbuild.yaml`, `cloudbuild-customer-frontend.yaml`, and `cloudbuild-admin-frontend.yaml` before deploying.

## Contributing

1. Create a focused feature branch.
2. Make and test your changes.
3. Keep configuration and documentation in sync.
4. Submit a pull request with a clear description.

## License

Licensed under the MIT License. See [LICENSE](LICENSE).
