<p align="center">
  <img src="assets/hero.svg" alt="Audit Notes Service: a commit travels down a line through test, package and ship gates into a Kubernetes cluster. A second, broken commit fails the test gate and never reaches the cluster" width="100%">
</p>

A tiny note-taking app: write a note, read it back, check that it is online. **The app is not the point.** The point is shipping it the way real teams do: test it, package it, store it, deploy it and keep it running, all automatically.

Built with Flask, Docker, GitHub Actions, GHCR, Helm and Kubernetes (a temporary `kind` cluster inside CI).

## The pipeline

Every push to `main` wakes a robot that runs three checks, one after another. If one fails, the next ones never run.

| Step | The question | Tools |
| --- | --- | --- |
| **Test** | Does the code work? | pytest |
| **Package** | Does it run inside a container? | Docker, GHCR |
| **Ship** | Does it work on a real cluster? | Helm, kind |

Passing images are stored in GHCR, labeled with the exact commit, so it is always clear what is running.

## What one command sets up

<p align="center">
  <img src="assets/chart.svg" alt="What one helm command sets up: ConfigMap, Secret, RBAC, PVC, NetworkPolicy, Ingress, Probes, Sidecar, Job and CronJob" width="100%">
</p>

## Why I built it

I'm learning to become a DevOps engineer, so I built something that breaks in real ways and fixed each break by understanding why it happened. The Kubernetes design, the pipeline and the Helm chart were built and debugged by hand on my own machine first, then automated.

I used AI assistance for repetitive boilerplate (shell scripts, YAML scaffolding), so my time went into debugging and into understanding why each piece exists.

---

<details>
<summary><b>What the pipeline runs</b></summary>

<br>

```bash
# 1. A temporary cluster
kind create cluster

# 2. Log in to the registry and pull the freshly built image
docker login ghcr.io
docker pull ghcr.io/mihai-minascurta/audit-notes-service:latest

# 3. Everything is set up with one command
helm upgrade --install audit-release helm-chart/ \
  --namespace audit \
  --create-namespace \
  --set image.tag=sha-<commit-hash> \
  --wait

# 4. Check that it works, then tear the cluster down
```

All of this is triggered by `.github/workflows/`. Nobody runs it by hand.

</details>

<details>
<summary><b>Repo layout</b></summary>

<br>

```text
audit-notes-service/
├── image/               the app (Flask + Dockerfile)
├── helm-chart/          Chart.yaml, values.yaml, templates/
├── .github/workflows/   the pipeline: test, package, ship
├── screenshots/         the first local version
└── scripts/             early helper scripts
```

</details>

<details>
<summary><b>The first local version</b></summary>

<br>

Before the pipeline and the Helm chart existed, everything ran by hand with `kubectl`, just to prove the Kubernetes design worked.

| Starting up | Health check |
| --- | --- |
| ![Build](screenshots/build.png) | ![Health check](screenshots/healthcheck.png) |

| Full system view | Cleaning up |
| --- | --- |
| ![Debug](screenshots/debug.png) | ![Cleanup](screenshots/delete.png) |

</details>
