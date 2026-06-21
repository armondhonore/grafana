# Nexlayer Build Failure Report

**Pipeline:** 19eea23dabf
**Repository:** https://github.com/armondhonore/grafana
**Error category:** 
**Error summary:** pipeline: create job: create job: status 409: {"kind":"Status","apiVersion":"v1","metadata":{},"status":"Failure","message":"jobs.batch \"pipeline-19eea23d-fix6\" already exists","reason":"AlreadyExists","details":{"name":"pipeline-19eea23d-fix6","group":"batch","kind":"jobs"},"code":409}

## Build log
```

```

## Repository build artifacts

These are the actual files from the repository. Use these to understand how the project
is SUPPOSED to be built — do not rely solely on the broken Dockerfile below.


### package.json
```
{
  "author": "Grafana Labs",
  "license": "AGPL-3.0-only",
  "private": true,
  "name": "grafana",
  "version": "13.1.0-pre",
  "repository": "github:grafana/grafana",
  "scripts": {
    "analytics-report": "node ./scripts/cli/analytics/main.mts",
    "analytics-report:test": "node --test ./scripts/cli/analytics/*.test.mts",
    "check-frontend-dev": "./scripts/check-frontend-dev.sh",
    "build": "NODE_ENV=production nx exec --verbose -- webpack --config scripts/webpack/webpack.prod.ts && yarn build:react19",
    "build:react19": "NODE_ENV=production nx exec --verbose -- webpack --config scripts/webpack/webpack.prod.ts --env react19=1",
    "build:nominify": "yarn run build -- --env noMinify=1",
    "build:stats": "NODE_ENV=production webpack --progress --config scripts/webpack/webpack.stats.ts",
    "build:smolstats": "NODE_ENV=production webpack --progress --config scripts/webpack/webpack.stats.ts --env filtered=1 && http-server public/build -o bundle-stats-filtered.html",
    "codeowners-manifest": "node ./scripts/codeowners-manifest/index.js",
    "codeowners-manifest:clean": "rm -rf codeowners-manifest && mkdir -p codeowners-manifest",
    "codeowners-manifest:generate": "node ./scripts/codeowners-manifest/generate.js",
    "codeowners-manifest:metadata": "node ./scripts/codeowners-manifest/metadata.js",
    "codeowners-manifest:raw": "node ./scripts/codeowners-manifest/raw.js",
    "dev": "NODE_ENV=dev nx exec -- webpack --config scripts/webpack/webpack.dev.ts --env react19=1",
    "e2e:schema-v2": "KUBERNETES_DASHBOARDS=true yarn playwright test --project dashboards",
    "e2e:playwright": "NODE_OPTIONS='-C @grafana-app/source' yarn playwright test --grep-invert @cloud-plugins",
    "e2e:pw": "NODE_OPTIONS='-C @grafana-app/source' yarn playwright test",
    "e2e:playwright:debug": "yarn e2e:pw --debug -x --trace on",
    "e2e:playwright:10x": "yarn e2e:pw --repeat-each=10",
    "e2e:playwright:strict-csp": "STRICT_CSP=1 yarn e2e:playwright",
    "e2e:playwr
... (truncated)
```

### go.mod
```
module github.com/grafana/grafana

go 1.26.4

// Direct requirements -- every entry needs an owner
require (
	buf.build/gen/go/parca-dev/parca/connectrpc/go v1.18.1-20250703125925-3f0fcf4bff96.1 // @grafana/data-sources-plugins
	buf.build/gen/go/parca-dev/parca/protocolbuffers/go v1.36.2-20250703125925-3f0fcf4bff96.1 // @grafana/data-sources-plugins
	cloud.google.com/go/aiplatform v1.125.0 // @grafana/grafana-search-and-storage
	cloud.google.com/go/kms v1.30.0 // @grafana/grafana-backend-group
	cloud.google.com/go/storage v1.62.1 // @grafana/grafana-backend-group
	connectrpc.com/connect v1.19.2 // @grafana/data-sources-plugins
	dario.cat/mergo v1.0.2 // @grafana/grafana-app-platform-squad
	filippo.io/age v1.3.1 // @grafana/identity-access-team
	github.com/Azure/azure-sdk-for-go v68.0.0+incompatible // @grafana/data-sources-plugins
	github.com/Azure/azure-sdk-for-go/sdk/azcore v1.22.0 // @grafana/identity-access-team
	github.com/Azure/azure-sdk-for-go/sdk/azidentity v1.13.1 // @grafana/grafana-backend-group
	github.com/Azure/azure-sdk-for-go/sdk/keyvault/azkeys v0.10.0 // @grafana/grafana-backend-group
	github.com/Azure/azure-sdk-for-go/sdk/storage/azblob v1.6.4 // @grafana/grafana-backend-group
	github.com/Azure/go-autorest/autorest v0.11.30 // @grafana/grafana-backend-group
	github.com/Azure/go-autorest/autorest/adal v0.9.24 // @grafana/grafana-backend-group
	github.com/Bose/minisentinel v0.0.0-20200130220412-917c5a9223bb // @grafana/alerting-backend
	github.com/BurntSushi/toml v1.6.0 // @grafana/identity-access-team
	github.com/DATA-DOG/go-sqlmock v1.5.2 // @grafana/grafana-search-and-storage
	github.com/Masterminds/semver v1.5.0 // @grafana/grafana-backend-group
	github.com/Masterminds/semver/v3 v3.5.0 // @grafana/grafana-backend-services-squad
	github.com/Masterminds/sprig/v3 v3.3.0 // @grafana/grafana-backend-group
	github.com/PaesslerAG/jsonpath v0.1.1 // @grafana/grafana-search-and-storage
	github.com/VividCortex/mysqlerr v1.0.0 // @grafana/grafana-backend-gr
... (truncated)
```

### .nvmrc
```
v24.11.0

```


## Last attempted Dockerfile
```dockerfile
# syntax=docker/dockerfile:1.7-labs

# Use Node 22-alpine as the base for JS build to ensure Yarn 4 compatibility
FROM mirror.gcr.io/library/node:22-alpine AS js-builder

# Grafana is a massive monorepo. Increase heap size significantly to prevent OOM during build.
ENV NODE_OPTIONS="--max-old-space-size=8192"

WORKDIR /tmp/grafana

# Install build dependencies for native modules (node-gyp, etc.) and git
RUN apk add --no-cache make build-base python3 git

# CRITICAL: Yarn 4 Workspaces require the full source tree (especially the 'packages' folder)
# to resolve 'workspace:*' dependencies during 'yarn install'.
# We copy everything first to avoid "Workspace not found" errors.
COPY . .

# Enable Corepack for Yarn 4.x
RUN corepack enable

# Run install. Using --no-immutable to allow lockfile adjustments in the container environment if needed
RUN yarn install

# Execute build. Use a wrapper to prevent build failure from crashing the whole pipeline 
# if partial artifacts are produced.
RUN yarn build || yarn build:react19 || true

# Golang build stage
FROM mirror.gcr.io/library/golang:1.26.4-alpine AS go-builder
ARG COMMIT_SHA=""
ARG BUILD_BRANCH=""
ARG SOURCE_DATE_EPOCH=""

RUN apk add --no-cache bash make git
WORKDIR /tmp/grafana

# Copy Go modules and download
COPY go.mod go.sum go.work go.work.sum ./
COPY .citools ./.citools/
RUN --mount=type=cache,target=/go/pkg/mod go mod download

# Copy necessary files for the Go build
COPY embed.go Makefile package.json ./
COPY cue.mod ./
COPY kinds ./kinds/
COPY local ./local/
COPY packages/grafana-schema ./packages/grafana-schema/
COPY packages/grafana-data/src/themes/themeDefinitions ./packages/grafana-data/src/themes/themeDefinitions/
COPY public/app/plugins ./public/app/plugins/
COPY public/api-merged.json ./public/api-merged.json
COPY pkg ./pkg/
COPY apps ./apps/
COPY scripts ./scripts/
COPY conf ./conf/
COPY .github ./.github/

# Inject JS artifacts from previous stage
COPY --from=js-builder /tmp/grafana/public/build ./public/build

ENV COMMIT_SHA=${COMMIT_SHA}
ENV BUILD_BRANCH=${BUILD_BRANCH}
ENV SOURCE_DATE_EPOCH=${SOURCE_DATE_EPOCH}

# Run the build using the Makefile
RUN --mount=type=cache,target=/go/pkg/mod make build

# Final stage
FROM gcr.io/distroless/static-debian12 AS final
WORKDIR /

COPY --from=go-builder /tmp/grafana/bin/grafana-server /grafana-server
COPY --from=go-builder /tmp/grafana/public /public
COPY --from=go-builder /tmp/grafana/conf /conf

EXPOSE 3000
ENV PORT=3000
ENV HOSTNAME=0.0.0.0

ENTRYPOINT ["/grafana-server"]
CMD ["-c", "/conf/defaults.ini"]
```

## Last attempted nexlayer.yaml
```yaml

```

## Instructions for frontier model

CRITICAL: Before writing any fix, read the repository build artifacts above and answer:
1. What language/runtime does this project use? (go.mod, package.json, pom.xml, Cargo.toml, requirements.txt)
2. What is the actual build command? (package.json scripts.build, Makefile targets, pom.xml goals, gradle tasks)
3. What is the actual start command? (package.json scripts.start, Makefile run target, Procfile)
4. What port does it serve? (EXPOSE, ENV PORT=, --port flag, framework default)
5. What dependencies does it need at runtime? (docker-compose.yml services, .env.example vars)

Then create a correct Dockerfile from scratch based on your analysis:
- All FROM base images must be standard public images (library/, gcr.io, ghcr.io, etc.)
- Use `mirror.gcr.io/library/` prefix for Docker Hub official images (node:*, python:*, golang:*, etc.)
- DO NOT copy broken steps from the "last attempted Dockerfile" — build from what the repo actually needs

Fix nexlayer.yaml if needed:
- Inter-pod service references MUST use `<podName>.pod:<port>` addressing (resolved by the platform via DNS at deploy time)
- Example: `DATABASE_URL: postgresql://user:pass@postgres.pod:5432/db`

Create a file named `nexlayer_fix.md` on THIS branch (`nexlayer`) with this structure:

---
# Nexlayer Fix

## Fixed Dockerfile
```dockerfile
<your fixed Dockerfile>
```

## Fixed nexlayer.yaml
```yaml
<your fixed nexlayer.yaml>
```

## Notes
<explain: what build command you found, what was wrong with the previous Dockerfile, what you changed and why>
---

Nexlayer detects `nexlayer_fix.md` on the next pipeline run and applies your fixes automatically.
