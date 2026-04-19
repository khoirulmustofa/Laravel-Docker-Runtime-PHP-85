# Laravel Docker Runtime (PHP 8.5)

This repository provides a high-performance, production-ready Docker image for Laravel applications. It is optimized for the latest PHP 8.5 release and includes Nginx and Supervisor to manage processes efficiently.

## Features

- **PHP 8.5** (Ondřej Surý PPA)
- **Nginx** (Optimized for Laravel)
- **Node.js 24** (Latest LTS/Current)
- **Package Managers**: npm, yarn, pnpm, bun
- **Supervisor**: Manages PHP-FPM, Nginx, and Queue Workers
- **Database Clients**: MySQL and PostgreSQL 18
- **Extensions**: swoop, redis, imagick, mongodb, and more.

## How to Run

### 1. Build the Image
Clone this repository and run the following command to build the image:

```bash
docker build -t laravel-runtime:8.5 .
```

### 2. Run the Container
To run your Laravel application using this image:

```bash
docker run -d \
  --name my-laravel-app \
  -p 80:80 \
  -v $(pwd):/var/www/html \
  laravel-runtime:8.5
```

Your application will be accessible at `http://localhost`.

## GitHub Container Registry (GHCR) Upload

Follow these steps to upload this image to your GitHub Container Registry.

### 1. Authenticate with GHCR
Create a Personal Access Token (PAT) with `write:packages` scope, then login:

```bash
echo "YOUR_PAT" | docker login ghcr.io -u YOUR_GITHUB_USERNAME --password-stdin
```

### 2. Tag the Image
Tag your local image with the GHCR repository path:

```bash
docker tag laravel-runtime:8.5 ghcr.io/YOUR_GITHUB_USERNAME/laravel-runtime:8.5
```

### 3. Push the Image
Push the tagged image to GHCR:

```bash
docker push ghcr.io/YOUR_GITHUB_USERNAME/laravel-runtime:8.5
```

### 4. Visibility
By default, pushed images are private. You can change the visibility to public in your GitHub profile under **Packages**.