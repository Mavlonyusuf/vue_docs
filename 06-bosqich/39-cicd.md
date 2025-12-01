# 📘 39-Kun: CI/CD va DevOps - Avtomatik Deploy

## 🎯 Bugungi Maqsad

Bugun CI/CD va deployment ni o'rganamiz:
- CI/CD tushunchasi
- GitHub Actions
- Docker containerization
- Deployment strategiyalari
- Monitoring va logging

---

## 🤔 CI/CD Nima?

### CI (Continuous Integration)

```
Developer kod yozdi
       ↓
Git ga push qildi
       ↓
┌─────────────────────────────────────┐
│         CI Pipeline                 │
│  ┌─────────────────────────────┐    │
│  │ 1. Kodni yuklab olish       │    │
│  │ 2. Dependencies o'rnatish   │    │
│  │ 3. Lint tekshiruvi          │    │
│  │ 4. Unit testlar             │    │
│  │ 5. Build                    │    │
│  └─────────────────────────────┘    │
└─────────────────────────────────────┘
       ↓
Hammasi yashil ✅ → Merge mumkin
Biror narsa qizil ❌ → Xatoni to'g'rilash kerak
```

### CD (Continuous Deployment)

```
Main branch ga merge bo'ldi
       ↓
┌─────────────────────────────────────┐
│         CD Pipeline                 │
│  ┌─────────────────────────────┐    │
│  │ 1. Production build         │    │
│  │ 2. Docker image yaratish    │    │
│  │ 3. Staging ga deploy        │    │
│  │ 4. E2E testlar              │    │
│  │ 5. Production ga deploy     │    │
│  └─────────────────────────────┘    │
└─────────────────────────────────────┘
       ↓
Foydalanuvchilar yangi versiyani ko'radi 🎉
```

---

## ⚙️ GitHub Actions

### Asosiy CI Workflow

```yaml
# .github/workflows/ci.yml
name: CI

on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main]

jobs:
  # Lint va Type Check
  lint:
    name: Lint & Type Check
    runs-on: ubuntu-latest
    
    steps:
      - name: Checkout code
        uses: actions/checkout@v4
      
      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: 20
          cache: 'npm'
      
      - name: Install dependencies
        run: npm ci
      
      - name: Run ESLint
        run: npm run lint
      
      - name: Run Type Check
        run: npm run type-check
  
  # Unit Tests
  test:
    name: Unit Tests
    runs-on: ubuntu-latest
    
    steps:
      - uses: actions/checkout@v4
      
      - uses: actions/setup-node@v4
        with:
          node-version: 20
          cache: 'npm'
      
      - run: npm ci
      
      - name: Run tests with coverage
        run: npm run test:coverage
      
      - name: Upload coverage report
        uses: codecov/codecov-action@v3
        with:
          token: ${{ secrets.CODECOV_TOKEN }}
          files: ./coverage/lcov.info
  
  # Build
  build:
    name: Build
    runs-on: ubuntu-latest
    needs: [lint, test]  # lint va test muvaffaqiyatli bo'lsa
    
    steps:
      - uses: actions/checkout@v4
      
      - uses: actions/setup-node@v4
        with:
          node-version: 20
          cache: 'npm'
      
      - run: npm ci
      
      - name: Build
        run: npm run build
        env:
          VITE_API_URL: ${{ secrets.VITE_API_URL }}
      
      - name: Upload build artifact
        uses: actions/upload-artifact@v4
        with:
          name: dist
          path: dist/
          retention-days: 7
```

### E2E Tests Workflow

```yaml
# .github/workflows/e2e.yml
name: E2E Tests

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  e2e:
    name: E2E Tests
    runs-on: ubuntu-latest
    
    steps:
      - uses: actions/checkout@v4
      
      - uses: actions/setup-node@v4
        with:
          node-version: 20
          cache: 'npm'
      
      - run: npm ci
      
      - name: Install Playwright
        run: npx playwright install --with-deps
      
      - name: Build app
        run: npm run build
      
      - name: Run E2E tests
        run: npx playwright test
      
      - name: Upload report
        uses: actions/upload-artifact@v4
        if: always()
        with:
          name: playwright-report
          path: playwright-report/
```

### Deploy Workflow

```yaml
# .github/workflows/deploy.yml
name: Deploy

on:
  push:
    branches: [main]

jobs:
  deploy:
    name: Deploy to Production
    runs-on: ubuntu-latest
    
    # Environment protection
    environment:
      name: production
      url: https://myapp.com
    
    steps:
      - uses: actions/checkout@v4
      
      - uses: actions/setup-node@v4
        with:
          node-version: 20
          cache: 'npm'
      
      - run: npm ci
      
      - name: Build
        run: npm run build
        env:
          VITE_API_URL: ${{ secrets.PROD_API_URL }}
          VITE_SENTRY_DSN: ${{ secrets.SENTRY_DSN }}
      
      # Vercel ga deploy
      - name: Deploy to Vercel
        uses: amondnet/vercel-action@v25
        with:
          vercel-token: ${{ secrets.VERCEL_TOKEN }}
          vercel-org-id: ${{ secrets.VERCEL_ORG_ID }}
          vercel-project-id: ${{ secrets.VERCEL_PROJECT_ID }}
          vercel-args: '--prod'
```

---

## 🐳 Docker

### Dockerfile

```dockerfile
# Dockerfile

# ============================================
# Build Stage
# ============================================
FROM node:20-alpine AS build

# Working directory
WORKDIR /app

# Copy package files
COPY package*.json ./

# Install dependencies
RUN npm ci

# Copy source code
COPY . .

# Build arguments (environment variables)
ARG VITE_API_URL
ARG VITE_SENTRY_DSN

# Build the app
RUN npm run build

# ============================================
# Production Stage
# ============================================
FROM nginx:alpine AS production

# Copy nginx config
COPY nginx.conf /etc/nginx/nginx.conf

# Copy built files from build stage
COPY --from=build /app/dist /usr/share/nginx/html

# Expose port
EXPOSE 80

# Health check
HEALTHCHECK --interval=30s --timeout=3s --start-period=5s --retries=3 \
  CMD wget --quiet --tries=1 --spider http://localhost/ || exit 1

# Start nginx
CMD ["nginx", "-g", "daemon off;"]
```

### Nginx Config

```nginx
# nginx.conf
events {
    worker_connections 1024;
}

http {
    include /etc/nginx/mime.types;
    default_type application/octet-stream;
    
    # Logging
    log_format main '$remote_addr - $remote_user [$time_local] "$request" '
                    '$status $body_bytes_sent "$http_referer" '
                    '"$http_user_agent" "$http_x_forwarded_for"';
    
    access_log /var/log/nginx/access.log main;
    error_log /var/log/nginx/error.log warn;
    
    # Gzip compression
    gzip on;
    gzip_vary on;
    gzip_min_length 1024;
    gzip_proxied any;
    gzip_types text/plain text/css text/xml text/javascript 
               application/javascript application/json application/xml;
    
    server {
        listen 80;
        server_name localhost;
        root /usr/share/nginx/html;
        index index.html;
        
        # Security headers
        add_header X-Frame-Options "SAMEORIGIN" always;
        add_header X-Content-Type-Options "nosniff" always;
        add_header X-XSS-Protection "1; mode=block" always;
        
        # SPA routing - all routes to index.html
        location / {
            try_files $uri $uri/ /index.html;
        }
        
        # Cache static assets
        location ~* \.(js|css|png|jpg|jpeg|gif|ico|svg|woff|woff2)$ {
            expires 1y;
            add_header Cache-Control "public, immutable";
        }
        
        # Don't cache HTML
        location ~* \.html$ {
            expires -1;
            add_header Cache-Control "no-store, no-cache, must-revalidate";
        }
        
        # Health check endpoint
        location /health {
            access_log off;
            return 200 "OK";
            add_header Content-Type text/plain;
        }
    }
}
```

### Docker Compose

```yaml
# docker-compose.yml
version: '3.8'

services:
  app:
    build:
      context: .
      dockerfile: Dockerfile
      args:
        VITE_API_URL: ${VITE_API_URL}
    ports:
      - "80:80"
    restart: unless-stopped
    healthcheck:
      test: ["CMD", "wget", "-q", "--spider", "http://localhost/health"]
      interval: 30s
      timeout: 10s
      retries: 3
      start_period: 10s

  # Development with hot reload
  dev:
    image: node:20-alpine
    working_dir: /app
    volumes:
      - .:/app
      - /app/node_modules
    ports:
      - "5173:5173"
    command: npm run dev -- --host
    environment:
      - VITE_API_URL=${VITE_API_URL}
```

### Docker Commands

```bash
# Build image
docker build -t my-vue-app .

# Run container
docker run -p 80:80 my-vue-app

# Docker Compose
docker-compose up -d

# View logs
docker-compose logs -f app

# Stop
docker-compose down
```


---

## 🚀 Deployment Strategiyalari

### 1. Vercel (Tavsiya - Vue uchun)

```bash
# Vercel CLI o'rnatish
npm i -g vercel

# Login
vercel login

# Deploy (preview)
vercel

# Deploy (production)
vercel --prod
```

```json
// vercel.json
{
  "buildCommand": "npm run build",
  "outputDirectory": "dist",
  "framework": "vue",
  "rewrites": [
    { "source": "/(.*)", "destination": "/index.html" }
  ],
  "headers": [
    {
      "source": "/assets/(.*)",
      "headers": [
        { "key": "Cache-Control", "value": "public, max-age=31536000, immutable" }
      ]
    }
  ]
}
```

### 2. Netlify

```toml
# netlify.toml
[build]
  command = "npm run build"
  publish = "dist"

[[redirects]]
  from = "/*"
  to = "/index.html"
  status = 200

[[headers]]
  for = "/assets/*"
  [headers.values]
    Cache-Control = "public, max-age=31536000, immutable"
```

### 3. AWS S3 + CloudFront

```yaml
# .github/workflows/aws-deploy.yml
name: Deploy to AWS

on:
  push:
    branches: [main]

jobs:
  deploy:
    runs-on: ubuntu-latest
    
    steps:
      - uses: actions/checkout@v4
      
      - uses: actions/setup-node@v4
        with:
          node-version: 20
      
      - run: npm ci
      - run: npm run build
      
      - name: Configure AWS credentials
        uses: aws-actions/configure-aws-credentials@v4
        with:
          aws-access-key-id: ${{ secrets.AWS_ACCESS_KEY_ID }}
          aws-secret-access-key: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
          aws-region: us-east-1
      
      - name: Sync to S3
        run: |
          aws s3 sync dist/ s3://${{ secrets.S3_BUCKET }} \
            --delete \
            --cache-control "max-age=31536000" \
            --exclude "index.html"
          
          aws s3 cp dist/index.html s3://${{ secrets.S3_BUCKET }}/index.html \
            --cache-control "no-cache"
      
      - name: Invalidate CloudFront
        run: |
          aws cloudfront create-invalidation \
            --distribution-id ${{ secrets.CLOUDFRONT_ID }} \
            --paths "/*"
```

---

## 📊 Monitoring va Logging

### Sentry Integration

```typescript
// src/main.ts
import * as Sentry from '@sentry/vue'

if (import.meta.env.PROD) {
  Sentry.init({
    app,
    dsn: import.meta.env.VITE_SENTRY_DSN,
    integrations: [
      Sentry.browserTracingIntegration({ router }),
      Sentry.replayIntegration()
    ],
    tracesSampleRate: 0.1,
    replaysSessionSampleRate: 0.1,
    replaysOnErrorSampleRate: 1.0,
    environment: import.meta.env.MODE,
    release: import.meta.env.VITE_APP_VERSION
  })
}
```

### Health Check Endpoint

```typescript
// src/utils/health.ts
export async function checkHealth() {
  const checks = {
    app: true,
    api: false,
    timestamp: new Date().toISOString(),
    version: import.meta.env.VITE_APP_VERSION || 'unknown'
  }
  
  try {
    const response = await fetch(`${import.meta.env.VITE_API_URL}/health`)
    checks.api = response.ok
  } catch {
    checks.api = false
  }
  
  return {
    status: checks.api ? 'healthy' : 'degraded',
    checks
  }
}
```

### Performance Monitoring

```typescript
// src/utils/performance.ts
import { onLCP, onFID, onCLS } from 'web-vitals'

export function initPerformanceMonitoring() {
  onLCP((metric) => {
    sendToAnalytics('LCP', metric.value)
  })
  
  onFID((metric) => {
    sendToAnalytics('FID', metric.value)
  })
  
  onCLS((metric) => {
    sendToAnalytics('CLS', metric.value)
  })
}

function sendToAnalytics(name: string, value: number) {
  // Google Analytics
  if (window.gtag) {
    window.gtag('event', name, {
      value: Math.round(value),
      event_category: 'Web Vitals'
    })
  }
  
  // Custom analytics
  fetch('/api/analytics', {
    method: 'POST',
    body: JSON.stringify({ name, value, timestamp: Date.now() })
  }).catch(() => {})
}
```

---

## 🔐 Secrets Management

### GitHub Secrets

```yaml
# Repository Settings > Secrets and variables > Actions

# Required secrets:
VITE_API_URL=https://api.example.com
VITE_SENTRY_DSN=https://xxx@sentry.io/xxx
VERCEL_TOKEN=xxx
VERCEL_ORG_ID=xxx
VERCEL_PROJECT_ID=xxx
AWS_ACCESS_KEY_ID=xxx
AWS_SECRET_ACCESS_KEY=xxx
```

### Environment Files

```bash
# .env.development (git tracked)
VITE_API_URL=http://localhost:3000/api
VITE_APP_NAME=My App (Dev)

# .env.production (git tracked)
VITE_API_URL=https://api.example.com
VITE_APP_NAME=My App

# .env.local (git ignored - local overrides)
VITE_API_URL=http://localhost:8080/api

# .env.production.local (git ignored - production secrets)
VITE_SENTRY_DSN=https://xxx@sentry.io/xxx
```

---

## 📋 CI/CD Checklist

```
✅ CI Pipeline
  □ Lint (ESLint)
  □ Type check (TypeScript)
  □ Unit tests (Vitest)
  □ Build
  □ E2E tests (Playwright)

✅ CD Pipeline
  □ Build for production
  □ Deploy to staging
  □ Run smoke tests
  □ Deploy to production
  □ Invalidate CDN cache

✅ Monitoring
  □ Error tracking (Sentry)
  □ Performance monitoring
  □ Health checks
  □ Alerting

✅ Security
  □ Secrets in GitHub Secrets
  □ Environment protection
  □ Branch protection rules
  □ Dependency scanning
```

---

## 🎯 Xulosa

| Tushuncha | Tavsif |
|-----------|--------|
| CI | Continuous Integration - avtomatik test |
| CD | Continuous Deployment - avtomatik deploy |
| GitHub Actions | CI/CD platform |
| Docker | Containerization |
| Vercel/Netlify | Easy deployment |
| Sentry | Error tracking |
| Web Vitals | Performance monitoring |

---

## 🔗 Keyingi Mavzu

[40-Kun: Best Practices →](./40-best-practices.md)
