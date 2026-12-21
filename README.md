# Cinema Booking – AWS Deployment Package

This package contains **only** the frontend and backend code used for the AWS deployment.

## Structure

```
├── SOP-AWS-Cinema-Booking.md    ← Pure AWS architecture & networking SOP
├── frontend/                    ← React + Vite
├── backend/                     ← Node.js + Express + Prisma
└── k8s-aws/                     ← Minimal AWS-oriented example manifests
```

## Frontend Build for AWS

The API base URL is baked in at build time:

```bash
cd frontend
echo "VITE_API_BASE_URL=http://your-internal-alb-dns-name" > .env
npm install
npm run build
```

Upload the contents of `dist/` to the S3 bucket.

## Backend Secret Requirements

The Kubernetes Secret `cinema-backend-secret` must contain at least:

- `DATABASE_URL`
- `REDIS_URL`
- `JWT_SECRET`
- `JWT_REFRESH_SECRET`
- `JWT_EXPIRES_IN`          (example: `1d`)
- `JWT_REFRESH_EXPIRES_IN`  (example: `7d`)
- `NODE_ENV=production`

Missing the JWT expires values caused a 500 error on login.
