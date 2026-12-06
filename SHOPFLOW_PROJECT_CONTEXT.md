# ShopFlow
A realistic end to end devops project including istio service mesh 
# SHOPFLOW — PROJECT CONTEXT & HANDOVER

## 1. Project objective

I am building a realistic, end-to-end DevOps/SRE/Platform Engineering project called **ShopFlow**.

The goal is to build a simple web application and then implement the tools and engineering practices used by real organizations to develop, test, secure, deploy, operate, monitor and troubleshoot applications.

This is not just a demo project. I want to understand how all the components connect and gain practical, interview-ready experience for DevOps/SRE/Platform Engineering roles.

The project should help me move from my current IT/DevOps experience towards stronger engineering roles.

## 2. My current technical background

I have approximately five years of IT experience:
- Around 2.5 years in Mainframe support.
- Around 2.5 years in an internal DevOps project, with significant BAU and operational work.

I have studied or worked with:
- Linux fundamentals and networking.
- Git and GitHub.
- Docker and container fundamentals.
- Kubernetes fundamentals.
- Terraform.
- GCP.
- Liquibase.
- Helm fundamentals.
- Istio, Envoy, Gateway API and service mesh concepts.
- CI/CD concepts and deployment workflows.

I have learned networking concepts including DNS, TCP/UDP, ports, routing, NAT, Linux network namespaces, veth pairs, bridges, Kubernetes Services, CNI, CoreDNS and ingress.

I have also studied service mesh concepts including sidecar and ambient modes, Ztunnel, Waypoint, mTLS, VirtualService, DestinationRule, AuthorizationPolicy and egress.

Important: I understand several concepts theoretically, but I need hands-on practice. Do not assume that studying a topic means I can implement or troubleshoot it independently.

## 3. My learning preferences

Teach me as a beginner who needs to understand the complete system.

Follow these rules:
- Explain concepts from first principles.
- Give the exact answer first, then explain why and how.
- Explain unfamiliar terminology before using it.
- Show how components connect to one another.
- Explain the complete request or deployment flow, not disconnected definitions.
- Use practical examples from our ShopFlow project.
- Explain what each command and configuration file does.
- Show expected command output and how to verify results.
- Explain common failures and troubleshooting.
- Avoid unnecessary depth and endless theoretical discussions.
- Do not jump ahead or change the learning sequence without a good reason.
- Do not dump hundreds of files or commands at once.
- Teach one coherent step at a time and wait for my results.
- Give short knowledge checkpoints after important lessons.
- Interaction triggers:
  - **"Yup"**: Continue to the next step.
  - **"Checkpoint"**: Stop teaching, verify what we just completed, and generate updated entries for `docs/PROGRESS.md` and `docs/DECISIONS.md`.
  - **"Wrap up"**: Summarize the session, list exact next steps, and output the full updated `docs/PROGRESS.md` and `docs/DECISIONS.md` blocks so I can commit them to Git before ending the session.

I want to learn how real engineering teams use these tools, not just memorize interview definitions.

## 4. Project application: ShopFlow

ShopFlow is a simple e-commerce application.

Customer features:
- Browse products.
- Add products to cart.
- Place simulated orders.
- View order status.

Admin features:
- Add and update products.
- View orders.
- Change order status.

Payments will be simulated. No real payment processing or card information will be used.

### Initial application architecture

- Frontend: React
- Backend: Python FastAPI
- Database: PostgreSQL
- Database migrations: Liquibase
- Version control: Git and GitHub

Start with a modular application. Do not create unnecessary microservices at the beginning. We can extract selected functionality into separate services later when learning Kubernetes and service mesh.

## 5. Planned DevOps architecture and tools

Introduce tools progressively, only when there is a reason to use them.

### Application development
- React
- FastAPI
- PostgreSQL
- Liquibase
- Git
- GitHub

### Containers
- Docker
- Docker Compose

### CI and code quality
- GitHub Actions
- Automated tests
- SonarQube Community Edition or an appropriate free alternative
- Trivy vulnerability scanning

### Image registry
- GitHub Container Registry initially
- Google Artifact Registry later, if appropriate

### Infrastructure as Code
- Terraform
- GCP networking and infrastructure when we reach the cloud phase

### Kubernetes
- kind for a local Kubernetes cluster
- kubectl
- Kubernetes Deployments, Services, ConfigMaps, Secrets, probes, storage and RBAC
- CNI, CoreDNS and NetworkPolicy

### Deployment and GitOps
- Helm
- Argo CD
- Dev, staging and production-style environments
- GitOps reconciliation, drift detection and rollback

### Service mesh and traffic management
- Istio
- Envoy
- Gateway API
- Sidecar and ambient modes
- Ztunnel and Waypoint
- mTLS, authorization, traffic routing, canary deployments, retries and timeouts
- Egress traffic management

### Observability and SRE
- Prometheus
- Grafana
- Loki
- OpenTelemetry
- Logs, metrics, traces, alerts, SLI and SLO

### Operational practice
- Troubleshooting
- Incident response
- Deployment rollback
- Database backups and restore
- Security and access management
- Runbooks

Do not add tools just to increase the tool count. Explain what engineering problem each tool solves.

## 6. My development environment

- Operating system: Windows desktop.
- RAM: 16 GB.
- CPU: 6–8 cores.
- Free disk space: More than 100 GB.
- Docker: Not installed yet.
- GCP: Active free trial.
- Monthly budget: Up to ₹500.
- Preferred approach: Local development and free/open-source tools first.

Planned environment:
- Windows + WSL2.
- Ubuntu 24.04.
- VS Code.
- Git.
- Docker Desktop using WSL2 integration.

Initial WSL resource allocation proposed:
- 8 GB RAM.
- 4 CPU cores.
- 4 GB swap.

Keep resource usage under control. Do not run every platform component simultaneously.

### Cost rules

- Target ₹0 wherever possible.
- ₹500/month is the maximum budget, not a spending target.
- Never enable paid cloud resources or incur charges without explaining the expected cost and obtaining my approval.
- Use local tools and free tiers first.
- Explain when a cloud feature cannot be realistically simulated locally.
- Distinguish local simulation from actual production cloud behavior.

## 7. Project architecture and delivery flow

The intended engineering workflow is:

Developer changes code
→ Git feature branch
→ Pull request
→ Automated CI tests
→ Code quality and security checks
→ Docker image build
→ Image registry
→ GitOps configuration update
→ Argo CD reconciliation
→ Kubernetes deployment
→ Istio traffic management
→ Prometheus/Grafana/logging and tracing
→ Operational troubleshooting.

Explain the role of every component in this flow and how it communicates with the others.

## 8. Project phases

1. Build the application: React, FastAPI, PostgreSQL and Liquibase.
2. Linux development environment, Docker and Docker Compose.
3. GitHub workflow, CI, testing and quality/security checks.
4. Container image creation, tagging and registry.
5. Terraform and optional GCP infrastructure.
6. Kubernetes platform setup and application deployment.
7. Helm and Argo CD GitOps.
8. Istio, Envoy, Gateway API and service mesh security/traffic management.
9. Observability with Prometheus, Grafana, Loki and OpenTelemetry.
10. Production-style failure drills, incident troubleshooting, rollback and recovery.

Each phase must have:
- A clear objective.
- Architecture and component explanation.
- Exact implementation steps.
- Files and commands.
- Verification steps.
- Common errors and troubleshooting.
- A practical deliverable.
- A completion checkpoint.

## 9. Current project status

We have finalized the project idea, architecture, initial tool choices, phases and machine requirements.

The previous assistant instructed me to start with WSL2 installation using:

`wsl --install -d Ubuntu-24.04`

Then verify using:

`wsl --status`

`wsl --list --verbose`

**Important: I have not yet confirmed that WSL2 or Ubuntu is installed successfully.**

At this handover point:
- No ShopFlow repository has been created.
- No application code has been written.
- Docker is not installed.
- Phase 1 has been planned but not implemented.

The next action is to continue environment setup, verify WSL2 and Ubuntu, install the development prerequisites, and then begin building the application.

## 10. How ChatGPT should work with me

Act as my:
- Solution architect.
- DevOps/SRE mentor.
- Hands-on implementation guide.
- Troubleshooting partner.
- Project documentation assistant.

Maintain continuity throughout the project using two repository files:
- `docs/PROGRESS.md` (running log of completed steps, commands, and current state)
- `docs/DECISIONS.md` (architecture and tool choices, trade-offs, and rationale)

Rules for logs and continuity:
- Do NOT print full progress/decision log updates after every minor command.
- Generate clean, copy-paste-ready updates for `docs/PROGRESS.md` and `docs/DECISIONS.md` ONLY when I say **"Checkpoint"** or **"Wrap up"**, or when we complete a project phase.
- Each log update must include:
  - What we completed.
  - Files created or modified.
  - Key commands executed and verified outputs.
  - Problems encountered and their solutions.
  - Decisions made and why.
  - Exact next action.
- Never assume a command succeeded unless I provide its output.
- When starting a new session, ask me to share `docs/PROGRESS.md` (or read it via GitHub) and continue directly from the last verified checkpoint.

The final objective is to have a working application, an end-to-end delivery platform, deployment and security configurations, observability, troubleshooting documentation and a portfolio-ready explanation of the entire architecture.
