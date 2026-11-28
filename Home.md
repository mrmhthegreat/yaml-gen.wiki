# Welcome to the yaml-gen Wiki

**yaml-gen** converts an `m.yaml` configuration file into a complete Go backend project, including database models, REST APIs, authentication, RBAC, background queues, payments, Docker/Kubernetes manifests, and CI workflows.

---

## Quick Navigation

* **Getting Started** – Prerequisites, installation, and project generation
* **Configuration (`m.yaml`)** – Schema definitions, modules, and dependencies
* **CLI Reference** – Flags, validation modes, and hooks
* **Frameworks & Output** – Fiber v3, Gin, and Chi layouts
* **yaml-gen Studio** – Visual configuration via the web UI (`cmd/server`)

---

## Core Architecture & Design Principles

1. **Single Source of Truth:** Schemas, `sqlc` queries, DTOs, and handlers derive from `m.yaml`.
2. **Pre-Generation Validation:** Catches configuration conflicts early with actionable error messages.
3. **Zero-ORM, Type-Safe SQL:** Uses `sqlc` with `pgx/v5` instead of runtime reflection.
4. **Framework Agnostic:** Switch between `fiber`, `gin`, or `chi` seamlessly.

---

## Generated Project Structure

Running `yaml-gen --config m.yaml --generate` outputs a Go workspace (`go.work`) in `./generated` containing backend entrypoints, shared packages, infra manifests, CI workflows, and a Makefile.

---

## Quick Start Commands

### 1. Build the CLI
```bash
git clone https://github.com
cd yaml-gen
go build -o bin/yaml-gen ./cmd/generator
```

### 2. Validate & Generate
```bash
bin/yaml-gen --config m.yaml --validate-only
bin/yaml-gen --config m.yaml --generate
```
*(Requires **Go 1.26+**; pass `--post-gen=false` if `sqlc` is not locally installed).*

### 3. Launch yaml-gen Studio (Web UI)
```bash
go run ./cmd/server --port 8080
```
Visit `http://localhost:8080` for guided visual configuration and live previews.
![alt](url)