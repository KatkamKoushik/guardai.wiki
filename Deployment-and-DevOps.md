# Deployment & DevOps

GuardAI is containerized using a 4-stage multi-stage Docker build, orchestrated with Docker Compose, and verified by an automated CI/CD pipeline on every commit.

---

## Container Build Pipeline

```mermaid
flowchart LR
    subgraph Stage1["Stage 1: Base"]
        BaseNode["node:22-alpine<br/>libc6-compat + openssl + curl"]
    end

    subgraph Stage2["Stage 2: Deps"]
        NpmCI["npm ci<br/>Clean lockfile install"]
    end

    subgraph Stage3["Stage 3: Builder"]
        PrismaGen["npx prisma generate"]
        NextBuild["npm run build<br/>Turbopack production build"]
    end

    subgraph Stage4["Stage 4: Runner"]
        NonRootUser["User: nextjs (UID 1001)"]
        DistCopy["Static Assets + .next"]
        Healthcheck["HEALTHCHECK: /api/health"]
    end

    Stage1 --> Stage2
    Stage2 --> Stage3
    Stage3 --> Stage4
```

---

## Docker Compose Quickstart

The entire platform, including database and background adapters, can be spun up with a single command:

```bash
# Clone the repository
git clone https://github.com/KatkamKoushik/guardai.git
cd guardai

# Build and start services in background
docker compose up --build -d

# Check running status and health probe
docker compose ps
```

### Container Services

| Service | Image | Internal Port | External Port | Healthcheck |
| :--- | :--- | :---: | :---: | :--- |
| **`guardai-app`** | Custom Multi-Stage | `3000` | `3000` | `curl -f http://localhost:3000/api/ready` |
| **`guardai-db`** | `postgres:16-alpine` | `5432` | `5432` | `pg_isready -U guardai_user -d guardai_db` |

---

## Continuous Integration (`.github/workflows/ci.yml`)

Every pull request and push to `master` and `main` executes automated validation:

1. **Dependency Audit:** Checks for CVEs using clean lockfiles (`npm audit`).
2. **Typecheck:** Static analysis across all files (`tsc --noEmit`).
3. **Security Test Suite:** Runs all 72 security and regression tests with Vitest.
4. **Production Build:** Compiles all 27 App Router routes.

