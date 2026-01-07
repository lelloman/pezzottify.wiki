# Getting Started

## Prerequisites

- Docker and Docker Compose (recommended)
- Git
- At least 1GB RAM for the server
- Storage for your music files

## Quick Start (Docker)

### 1. Clone the Repository

```bash
git clone https://github.com/lelloman/pezzottify
cd pezzottify
```

### 2. Configure OIDC Authentication

Copy the example environment file and configure your OIDC provider:

```bash
cp web/.env.example web/.env.local
```

Edit `web/.env.local` with your OIDC settings:

```env
VITE_OIDC_AUTHORITY=https://your-oidc-provider.com
VITE_OIDC_CLIENT_ID=your-client-id
VITE_OIDC_REDIRECT_URI=http://localhost:3000/auth/callback
```

### 3. Create Development Directories

```bash
mkdir -p dev-data
```

### 4. Configure the Server

Copy the example configuration:

```bash
cp catalog-server/config.example.toml catalog-server/config.toml
```

Edit `catalog-server/config.toml` with your settings:

```toml
[server]
host = "0.0.0.0"
port = 3001

[paths]
db_dir = "../dev-data"
media_path = "../dev-data"
```

### 5. Start with Docker Compose

```bash
docker compose up --build
```

The server will be available at http://localhost:3001
The web frontend will be available at http://localhost:3000

## Development Setup

### Catalog Server (Rust)

```bash
cd catalog-server

# Install dependencies
cargo build

# Run with default settings
cargo run -- --db-dir ../dev-data --media-path ../dev-data

# Run with config file
cargo run -- --config ./config.toml
```

### Web Frontend (Vue 3)

```bash
cd web

# Install dependencies
npm install

# Start development server
npm run dev

# Build for production
npm run build
```

### Android App

```bash
cd android

# Build debug APK
./gradlew assembleDebug

# Run tests
./gradlew test
```

## Next Steps

1. [Import your music](https://github.com/lelloman/pezzottify/tree/main/catalog-server#catalog-import)
2. [Configure users and permissions](Permissions)
3. [Set up monitoring](Deployment)
4. [Explore the API](API-Reference)

## Production Deployment

For production deployment, see the [Deployment](Deployment) guide and the [homelab](https://github.com/lelloman/homelab) repository which contains the full deployment configuration including monitoring stack.
