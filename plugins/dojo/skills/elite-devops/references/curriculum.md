# Curriculum

A path from zero through the learner's work stack: Docker, CI/CD (Jenkins and GitHub Actions), Terraform and AWS, with Kubernetes as a lighter later module. Each module: key concepts, lab ideas, and a capstone. Labs build on a single tiny web app (e.g. a Node or Python "hello" API) so the learner watches one project grow from a container to a pipeline that deploys it to AWS (Lambda behind API Gateway).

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
- Capstone: app + DB in Compose with persistent data and healthchecks.

## 4. CI/CD with GitHub Actions
- Concepts: CI vs CD, workflows/jobs/steps, triggers, runners, secrets, caching, matrix builds, artifacts, building and pushing images.
- Labs: workflow that runs tests on push; a failing pipeline to debug from logs; build the image tagged with the commit SHA. Use a throwaway GitHub repo or `act` locally.
- Capstone: pipeline that tests, builds and pushes the app image.

## 5. CI/CD with Jenkins
- Concepts: controller and agents, jobs vs pipelines, declarative Jenkinsfile (agent, stages, steps, post), credentials, plugins, Docker agents, multibranch pipelines, shared libraries (intro). Run Jenkins locally in Docker.
- Labs: start `jenkins/jenkins:lts` and create a first pipeline; port the GitHub Actions workflow to a Jenkinsfile; a build failing on missing credentials; run stages inside a Docker agent.
- Compare with GitHub Actions throughout: where config lives, who runs the runners, secrets, cost of maintenance.
- Capstone: Jenkinsfile that tests, builds and pushes the image, with a `post` block for failures.

## 6. Infrastructure as Code with Terraform
- Concepts: why IaC, declarative vs imperative, providers, resources, variables and outputs, plan/apply/destroy, state and why it matters, remote state (S3 + locking), drift, modules.
- Labs: create a file with the `local` provider and inspect the state; run containers with the `docker` provider; cause drift by hand and see `plan` catch it; refactor into a module.
- Capstone: Terraform that stands up the app's containers from scratch, parameterized by variables.

## 7. AWS foundations: IAM, STS, S3, CloudWatch Logs
These are the work services; teach them deeply, other services only for contrast. Use LocalStack first; real AWS only in the learner's own free-tier account.
- Concepts: regions and AZs, the AWS CLI and profiles; IAM users vs roles, policies (identity vs resource), least privilege, policy evaluation (explicit deny wins); STS: temporary credentials, `assume-role`, `get-caller-identity`, cross-account access, OIDC from GitHub Actions/Jenkins instead of long-lived keys; S3 buckets, policies, versioning, encryption, static hosting; CloudWatch Logs groups, streams, retention, Logs Insights queries.
- Labs: `aws sts get-caller-identity` and assume a role with the CLI; S3 bucket + bucket policy with Terraform; debug an AccessDenied from the policy; query a log group with Logs Insights.
- Capstone: Terraform for an S3 bucket and a least-privilege role that a CI pipeline assumes through STS/OIDC.

## 8. AWS serverless and traffic: Lambda, API Gateway, ELB, Route 53, ACM
- Concepts: Lambda (handlers, runtimes, execution role, env vars, timeouts, cold starts, container-image Lambdas, logs to CloudWatch); API Gateway (REST vs HTTP APIs, routes, stages, Lambda proxy integration, auth, throttling); ELB types (ALB vs NLB), listeners, target groups, health checks, ALB → Lambda targets; Route 53 hosted zones, record types (A, CNAME, alias), routing policies, health checks; ACM certificates, DNS validation through Route 53, attaching certs to ALB and API Gateway custom domains (region rules, us-east-1 for edge).
- Labs: deploy a Lambda with Terraform and invoke it; put API Gateway in front and `curl` it; a Lambda timing out — find why in CloudWatch Logs; ALB with a Lambda target and a failing health check; custom domain with a Route 53 record and ACM cert (own account and domain only, or simulated).
- Capstone: Terraform that serves the app at `https://api.<domain>`: Route 53 → API Gateway (ACM cert) → Lambda → S3, logs in CloudWatch, least-privilege IAM. Then `terraform destroy`.

## 9. Putting it together
- Capstone project: commit → Jenkins or GitHub Actions tests and packages the Lambda → pipeline assumes an AWS role through STS → Terraform deploys Lambda, API Gateway, Route 53 and ACM. Do it once with each CI tool. Then a "game day": the tutor breaks something and the learner diagnoses it.

## 10. Kubernetes (lighter, later)
Background knowledge, not part of the work stack. Keep it short unless the learner asks for more.
- Concepts: why orchestration, pod/Deployment/Service, desired state, `kubectl` get/describe/logs/apply, ConfigMaps and Secrets, probes, how it compares to Lambda and ELB. Use `kind` locally.
- Labs: deploy the app to kind; delete a pod and watch it come back; debug `CrashLoopBackOff`.

Afterwards, suggest next areas: CloudWatch metrics and alarms, X-Ray tracing, security scanning, GitOps.
