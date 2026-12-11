# Curriculum

A path from zero through containers, orchestration, CI/CD and IaC. Each module: key concepts, lab ideas, and a capstone. Labs build on a single tiny web app (e.g. a Node or Python "hello" API) so the learner watches one project grow from a container to a pipeline-deployed Kubernetes service.

## 0. Foundations (only as needed)
Just enough shell, ports, processes and HTTP to make Docker make sense. Skip if the placement check shows they have it.
- Concepts: processes, ports, localhost, environment variables, exit codes, `curl`.
- Labs: run the app directly, hit it with `curl`, kill it, change its port with an env var.

## 1. Docker basics
- Concepts: why containers (vs "works on my machine" and VMs), image vs container, registries, `run`/`ps`/`logs`/`exec`/`stop`/`rm`, port mapping, detached mode.
- Labs: run nginx and reach it in the browser; a container that exits immediately — find out why from `docker logs`; exec into a running container and look around.
- Capstone: run a public image with the right port and env var, and explain each flag.

## 2. Building images
- Concepts: Dockerfile instructions (FROM, WORKDIR, COPY, RUN, CMD vs ENTRYPOINT, EXPOSE), layers and build cache, `.dockerignore`, tags, image size, multi-stage builds, not running as root.
- Labs: containerize the hello app; fix a Dockerfile that reinstalls dependencies on every code change (cache ordering); shrink a 1 GB image with multi-stage.
- Capstone: production-ish Dockerfile for the app, under a size target, non-root.

## 3. Volumes, networks and Compose
- Concepts: container filesystem is ephemeral, volumes vs bind mounts, container networking and DNS by service name, `docker compose` up/down/logs, depends_on and healthchecks.
- Labs: lose database data on restart, then fix it with a volume; app can't reach the DB at `localhost` — why?; write a compose file for app + Postgres.
- Capstone: app + DB + Redis in Compose with persistent data and healthchecks.

## 4. Kubernetes fundamentals
- Concepts: why orchestration, cluster/node/pod, desired state and reconciliation, `kubectl` get/describe/logs/apply, Deployments and ReplicaSets, Services (ClusterIP, NodePort), labels and selectors. Use `kind` locally.
- Labs: create a kind cluster; deploy the app; delete a pod and watch it come back; a Service that routes to nothing (selector mismatch); `ImagePullBackOff` and `CrashLoopBackOff` debugging.
- Capstone: app running with 3 replicas behind a Service, reachable from the host.

## 5. Kubernetes in practice
- Concepts: ConfigMaps and Secrets, resource requests/limits, liveness/readiness probes, rolling updates and rollback, namespaces, Ingress, intro to Helm.
- Labs: move config to a ConfigMap; a pod OOMKilled by a too-low limit; a broken rollout and `kubectl rollout undo`; package the app as a small Helm chart.
- Capstone: zero-downtime update of the app with probes, then a rollback.

## 6. CI/CD with GitHub Actions
- Concepts: CI vs CD, workflows/jobs/steps, triggers, runners, secrets, caching, matrix builds, artifacts, building and pushing images to a registry (GHCR).
- Labs: workflow that runs tests on push; a failing pipeline to debug from logs; build and push the image tagged with the commit SHA. Use a throwaway GitHub repo or `act` locally.
- Capstone: pipeline that tests, builds, pushes the image, and (optionally) deploys to the kind cluster or validates the manifests.

## 7. Infrastructure as Code with Terraform
- Concepts: why IaC, declarative vs imperative, providers, resources, variables and outputs, plan/apply/destroy, state and why it matters, drift, modules. Stay local and free: `local`, `docker` and `kubernetes` providers.
- Labs: create a file with the `local` provider and inspect the state; run containers with the `docker` provider; cause drift by hand and see `plan` catch it; refactor into a module.
- Capstone: Terraform that stands up the app's containers (or K8s resources on kind) from scratch, parameterized by variables.

## 8. Putting it together
- Capstone project: commit → GitHub Actions tests and builds → image pushed → Terraform/Helm deploys to the local cluster. Then a "game day": the tutor breaks something and the learner diagnoses it.
- Afterwards, suggest next areas: cloud providers, observability (Prometheus/Grafana), GitOps (Argo CD), security scanning.
