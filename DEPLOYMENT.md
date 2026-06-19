# RealWorld local and Kubernetes deployment

## Important database note

The backend is not a MongoDB application. It uses Prisma with `provider = "postgresql"` in `node-express-realworld-example-app/src/prisma/schema.prisma`.

Your local MongoDB on port `27017` cannot be used by this backend without rewriting the Prisma schema and parts of the data model. Use PostgreSQL locally and in Huawei Cloud.

## Run locally

### 1. Start PostgreSQL locally

With Docker:

```powershell
docker run --name realworld-postgres -e POSTGRES_USER=realworld -e POSTGRES_PASSWORD=realworld-password -e POSTGRES_DB=realworld -p 5432:5432 -d postgres:15-alpine
```

### 2. Backend

```powershell
cd node-express-realworld-example-app
npm install
$env:DATABASE_URL="postgresql://realworld:realworld-password@localhost:5432/realworld?schema=public"
$env:JWT_SECRET="local-dev-secret"
npx prisma generate --schema=src/prisma/schema.prisma
npx prisma migrate deploy --schema=src/prisma/schema.prisma
npm start
```

The API runs on `http://localhost:4001`. The RealWorld API routes are under `http://localhost:4001/api`.

Optional seed:

```powershell
npx prisma db seed
```

### 3. Frontend

In another terminal:

```powershell
cd react-redux-realworld-example-app
npm install
$env:REACT_APP_API_ROOT="http://localhost:4001/api"
npm start
```

The frontend runs on `http://localhost:4100`.

## Build Docker images

Replace `REGION` and `NAMESPACE` with your Huawei SWR values.

```powershell
docker build -t 23131232131231231/realworld-api:latest ./node-express-realworld-example-app
docker build --build-arg REACT_APP_API_ROOT=/api -t 23131232131231231/realworld-web:latest ./react-redux-realworld-example-app
```

Push images after logging in to Huawei SWR:

```powershell
docker push 23131232131231231/realworld-api:latest
docker push 23131232131231231/realworld-web:latest
```

## Deploy to Kubernetes / Huawei CCE

The Kubernetes manifests do not create PostgreSQL. The database must exist outside the cluster, for example in Huawei RDS for PostgreSQL or another PostgreSQL server reachable from CCE.

Make sure the database server allows network access from the CCE nodes or pods. In Huawei Cloud this usually means configuring the same VPC/subnet routing and security groups to allow TCP `5432` from the cluster to PostgreSQL.

Before applying, edit these files:

- `k8s/01-secret.yaml`: set `DATABASE_URL` with the external PostgreSQL endpoint and change `JWT_SECRET`.
- `k8s/03-api.yaml`: replace the API image placeholder.
- `k8s/04-web.yaml`: replace the web image placeholder.
- `k8s/05-ingress.yaml`: replace `realworld.example.com` and, if needed, `ingressClassName`.

External database URL format:

```text
postgresql://DB_USER:DB_PASSWORD@DB_HOST:5432/DB_NAME?schema=public
```

Apply:

```powershell
kubectl apply -f k8s/
kubectl get pods -n realworld
kubectl get ingress -n realworld
```
