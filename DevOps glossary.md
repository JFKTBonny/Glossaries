# DevOps glossary

Dec 21, 2026 (updated Dec 27, 2026) · @Bonny

## How to use this glossary

This glossary defines about 115 core DevOps terms covering delivery pipelines, infrastructure, cloud-native platforms, observability and reliability, listed A–Z. Each entry gives a plain definition and, where useful, an example tool or related term. Security-specific terms are in the companion [DevSecOps glossary](<DevSecOps glossary.md>). AI and machine learning terms are in the [AI glossary](<AI glossary.md>), and general IT terms are in the [IT glossary](<IT glossary.md>).

## A–C

| Term | Definition |
| --- | --- |
| **Agile** | An iterative way of building software in short cycles with frequent feedback; DevOps extends its ideas past development into operations. |
| **Ansible** | An agentless configuration-management and automation tool that runs YAML playbooks over SSH. |
| **Argo CD** | An open-source GitOps tool that continuously syncs a Kubernetes cluster to the state declared in Git, with a web UI for viewing and managing applications. |
| **Artifact** | A versioned build output (binary, container image, package) stored for deployment. |
| **Artifact repository** | A store for build artifacts and dependencies, such as Nexus, Artifactory or a container registry. |
| **Auto-scaling** | Automatically adding or removing compute capacity as load changes. |
| **Blameless postmortem** | A review after an incident that looks for system causes and fixes rather than individuals to blame. |
| **Blue-green deployment** | Running two identical environments and switching traffic from the old (blue) to the new (green) at release, which makes rollback near-instant, though database changes can complicate it. |
| **Branching strategy** | The team rules for how code branches are created and merged, such as GitFlow or trunk-based development. |
| **Build** | Compiling and packaging source code into a runnable artifact. |
| **Build pipeline** | The automated sequence of steps that turns a commit into a tested artifact; the first part of a deployment pipeline. |
| **Canary release** | Rolling a new version out to a small share of users first and widening it only if metrics stay healthy. |
| **Change failure rate** | A DORA metric: the share of deployments that cause a failure in production. |
| **Chaos engineering** | Deliberately injecting failures into a system to prove it can withstand them. |
| **ChatOps** | Running operational tasks and getting alerts through a chat tool such as Slack or Teams. |
| **CI/CD** | Continuous integration and continuous delivery or deployment: the practices and pipelines that automatically build, test and release code. |
| **Cloud-native** | Software designed for cloud platforms, typically containerized, microservice-based and dynamically orchestrated. |
| **Cluster** | A group of machines (nodes) managed together, for example a Kubernetes cluster. |
| **Configuration drift** | When a running system’s configuration slowly diverges from its defined, intended state. |
| **Configuration management** | Keeping servers and software in a known, consistent state through code, with tools like Ansible, Puppet or Chef. |
| **Container** | A lightweight, isolated package of an application and its dependencies that shares the host operating system kernel. |
| **Container orchestration** | Automating the deployment, scaling and networking of containers, most commonly with Kubernetes. |
| **Container registry** | A repository for storing and distributing container images, such as Docker Hub, ECR or GHCR. |
| **Continuous delivery** | Keeping code always in a releasable state so any version can be deployed with one approval. |
| **Continuous deployment** | Releasing every change that passes the pipeline to production automatically, with no manual gate. |
| **Continuous integration** | Merging code into a shared branch often, with each merge automatically built and tested. |

## D–F

| Term | Definition |
| --- | --- |
| **Dark launch** | Deploying a feature to production while keeping it hidden from users, often behind a feature flag. |
| **Declarative configuration** | Describing the desired end state of a system and letting a tool work out how to reach it, as Kubernetes and Terraform do. |
| **Deployment** | Installing a new version of software into an environment. |
| **Deployment (Kubernetes)** | A Kubernetes object that keeps a set number of identical pods running and handles rolling updates and rollbacks; distinct from the general act of deployment. |
| **Deployment frequency** | A DORA metric: how often a team successfully releases to production. |
| **Deployment pipeline** | The full automated path a change takes from commit through build and test stages to production; see also Build pipeline and CI/CD. |
| **DevOps** | A culture and set of practices that unite development and operations to deliver software faster and more reliably through automation, shared ownership and feedback. |
| **Docker** | The most widely used tool for building and running containers. |
| **Dockerfile** | A text file of instructions for building a container image. |
| **DORA metrics** | Five delivery-performance measures from the DevOps Research and Assessment program: deployment frequency, lead time for changes, change failure rate, failed deployment recovery time (formerly time to restore service) and deployment rework rate. |
| **eBPF** | A Linux kernel technology that runs small, verified programs inside the kernel without changing its source code; used for networking, observability and security by tools such as Cilium and Falco. |
| **Environment** | A distinct place where software runs, such as development, test, staging or production. |
| **Ephemeral environment** | A short-lived, on-demand environment created for one branch or pull request and destroyed afterwards. |
| **Error budget** | The amount of unreliability an SLO allows over a period; while budget remains, teams can ship faster. |
| **Feature flag** | A runtime switch that turns functionality on or off without redeploying code. |
| **Feedback loop** | The cycle by which information from testing, monitoring or users flows back to developers. |
| **FinOps** | A practice in which engineering, finance and business teams share responsibility for understanding and optimizing cloud spending. |
| **Flow** | The smooth movement of work from idea to production, the first of the “Three Ways” of DevOps. |
| **Flux** | An open-source GitOps toolkit whose controllers keep Kubernetes clusters in sync with configuration stored in Git and other sources. |

## G–L

| Term | Definition |
| --- | --- |
| **Gateway API** | A newer set of Kubernetes APIs for routing traffic into and within a cluster; more expressive than Ingress, with separate roles for infrastructure operators and application developers. |
| **Git** | The distributed version-control system behind most modern software delivery. |
| **GitOps** | Managing infrastructure and deployments by declaring the desired state in Git, with an agent such as Argo CD or Flux syncing the live system to it. |
| **Golden image** | A pre-built, approved machine or container image used as the standard base for new instances. |
| **Golden path** | A recommended, supported way to build and ship a service, offered by a platform team. |
| **Helm** | A package manager for Kubernetes that bundles manifests into reusable, configurable charts. |
| **High availability (HA)** | Designing a system to stay operational despite component failures, usually through redundancy. |
| **Horizontal scaling** | Adding more instances to share load, rather than making one instance bigger. |
| **Idempotency** | The property that running an operation several times gives the same result as running it once; key for automation scripts. |
| **Immutable infrastructure** | Replacing servers or containers with new ones for every change instead of modifying them in place. |
| **Incident** | An unplanned interruption or degradation of a service. |
| **Incident management** | The process of detecting, responding to, resolving and learning from incidents. |
| **Infrastructure as Code (IaC)** | Defining and provisioning infrastructure through versioned code files, with tools such as Terraform, Pulumi or CloudFormation. |
| **Ingress** | A Kubernetes object that routes external HTTP and HTTPS traffic to services in the cluster and needs an ingress controller to work; Gateway API is its recommended successor. |
| **Internal developer platform (IDP)** | A self-service layer of tools and workflows, built by a platform team, that developers use to create, deploy and run services; in security contexts, IDP usually means identity provider. |
| **Jenkins** | A long-established open-source automation server used to run CI/CD pipelines. |
| **Kubernetes (K8s)** | An open-source platform that orchestrates containers across a cluster: scheduling, scaling, networking and self-healing. |
| **Lead time for changes** | A DORA metric: the time from a commit to that code running in production. |
| **Linting** | Automated checking of code for style errors and common mistakes. |
| **Load balancer** | A component that spreads incoming traffic across several servers. |
| **Logging** | Recording timestamped events from applications and systems for troubleshooting and audit. |

## M–R

| Term | Definition |
| --- | --- |
| **Manifest** | A file, usually YAML, that declares the resources to deploy, for example a Kubernetes manifest. |
| **Mean time between failures (MTBF)** | The average running time between one failure and the next. |
| **Mean time to recovery (MTTR)** | The average time to restore service after a failure; the R can also stand for repair, restore or resolve, so agree on a definition. The related DORA metric is failed deployment recovery time. |
| **Microservices** | An architecture that splits an application into small, independently deployable services that communicate over APIs. |
| **Monitoring** | Collecting and watching predefined metrics and health checks to detect known problems. |
| **Monolith** | An application built and deployed as a single unit. |
| **Namespace** | A logical partition inside a Kubernetes cluster used to separate teams or workloads. |
| **Observability** | How well you can understand a system’s internal state from its outputs, built on the three pillars of logs, metrics and traces. |
| **OCI** | Open Container Initiative: the project that maintains open standards for container image formats, runtimes and distribution, so images work across tools such as Docker, Podman and containerd. |
| **On-call** | A rotation in which engineers are responsible for responding to alerts outside normal hours. |
| **OpenTelemetry** | An open standard and toolkit for generating and collecting traces, metrics and logs. |
| **Orchestration** | Coordinating many automated tasks or components into one workflow. |
| **Pipeline as code** | Defining CI/CD pipelines in version-controlled files, such as a Jenkinsfile or GitHub Actions workflow. |
| **Platform engineering** | Building internal self-service platforms and tools that let developers ship without managing infrastructure directly. |
| **Pod** | The smallest deployable unit in Kubernetes: one or more containers sharing network and storage. |
| **Production** | The live environment that serves real users. |
| **Prometheus** | An open-source monitoring system and time-series database, often paired with Grafana dashboards. |
| **Provisioning** | Creating and setting up infrastructure resources such as servers, networks and databases. |
| **Pull request (PR)** | A request to merge a branch, used for code review and automated checks; GitLab calls it a merge request. |
| **Release** | Making a deployed version available to users; deployment and release can be separated with feature flags. |
| **Rollback** | Returning to the previous working version after a bad release. |
| **Rolling deployment** | Replacing instances of the old version with the new one gradually, a few at a time. |
| **RPO** | Recovery point objective: the maximum amount of data loss, measured in time, that is acceptable after a failure; it determines how often to back up or replicate. |
| **RTO** | Recovery time objective: the maximum acceptable time to restore a service after a disruption. |
| **Runbook** | A documented procedure for carrying out a routine operation or responding to a known problem. |

## S–Z

| Term | Definition |
| --- | --- |
| **Self-healing** | A system’s ability to detect failures and recover automatically, such as Kubernetes restarting a crashed pod. |
| **Serverless** | A cloud model where the provider runs and scales code on demand and you pay per execution, such as AWS Lambda. |
| **Service (Kubernetes)** | A Kubernetes object that gives a changing set of pods one stable network address and spreads traffic across them. |
| **Service mesh** | An infrastructure layer that handles service-to-service traffic, retries and encryption, such as Istio or Linkerd. |
| **Shift left** | Moving testing, quality and security checks earlier in the development lifecycle. |
| **Site Reliability Engineering (SRE)** | A discipline, started at Google, that applies software engineering to operations to run reliable systems. |
| **SLA** | Service level agreement: a contractual promise to customers about availability or performance, often with penalties. |
| **SLI** | Service level indicator: a measured value of service health, such as request latency or error rate. |
| **SLO** | Service level objective: an internal target for an SLI, such as 99.9% of requests succeeding over 30 days. |
| **Smoke test** | A quick, basic check that a build or deployment works before deeper testing. |
| **Staging** | A pre-production environment that mirrors production for final testing. |
| **Technical debt** | The future cost of rework caused by choosing a quick solution now. |
| **Terraform** | A widely used Infrastructure as Code tool from HashiCorp for provisioning resources across many cloud providers; source-available under the Business Source License since 2023, with OpenTofu as its open-source fork. |
| **Test automation** | Running tests automatically in the pipeline instead of by hand. |
| **Toil** | Manual, repetitive operational work that could be automated and does not add lasting value. |
| **Tracing (distributed)** | Following a single request as it travels across many services to find latency and errors. |
| **Trunk-based development** | A branching model where developers merge small changes into one main branch at least daily. |
| **Uptime** | The share of time a service is available, often expressed in “nines” such as 99.99%. |
| **Value stream mapping** | Visualizing every step from idea to delivery to find delays and waste. |
| **Version control** | Tracking and managing changes to code and configuration over time, usually with Git. |
| **Vertical scaling** | Adding CPU, memory or storage to an existing machine. |
| **Virtual machine (VM)** | An emulated computer with its own operating system running on a hypervisor. |
| **Webhook** | An HTTP callback that one system sends to another when an event happens, such as a push triggering a pipeline. |
| **YAML** | A human-readable data format widely used for configuration, pipelines and Kubernetes manifests. |
| **Zero-downtime deployment** | Releasing a new version without interrupting service for users. |
