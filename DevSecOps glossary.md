# DevSecOps glossary

Dec 21, 2026 (updated Dec 27, 2026) · @Bonny

## How to use this glossary

This glossary defines about 110 DevSecOps terms covering application security testing, supply-chain security, cloud and container security, identity, threat management and compliance, listed A–Z. General delivery terms such as CI/CD, containers and IaC are in the companion [DevOps glossary](<DevOps glossary.md>). AI and machine learning terms are in the [AI glossary](<AI glossary.md>), and general IT terms are in the [IT glossary](<IT glossary.md>).

## A–C

| Term | Definition |
| --- | --- |
| **ABAC** | Attribute-Based Access Control: granting access by evaluating attributes of the user, resource and context, such as department, data sensitivity or time of day; finer-grained than RBAC. |
| **Access control** | Rules that decide who or what can use a resource and what they can do with it. |
| **Admission controller** | A Kubernetes component that checks or changes requests before objects are created, used to enforce security policies; examples are OPA Gatekeeper and Kyverno. |
| **AI/LLM security** | Protecting applications built on AI and large language models from risks such as prompt injection, sensitive data leakage, poisoned models or training data, and excessive agent permissions; OWASP publishes a Top 10 for LLM applications. |
| **API security** | Protecting APIs from abuse through authentication, authorization, input validation and rate limiting. |
| **Application Security (AppSec)** | The practice of finding, fixing and preventing security flaws in software. |
| **ASPM** | Application Security Posture Management: tools that gather findings from many scanners into one prioritized view of application risk. |
| **Attack surface** | All the points where an attacker could try to enter or extract data from a system. |
| **Audit trail** | A tamper-evident record of who did what and when, used for investigations and compliance. |
| **Authentication (AuthN)** | Verifying the identity of a user, service or device. |
| **Authorization (AuthZ)** | Deciding what an authenticated identity is allowed to do. |
| **Bill of materials** | See SBOM. |
| **Breach** | A security incident in which data is confirmed to have been accessed, disclosed or stolen without authorization. |
| **Bug bounty** | A program that rewards outside researchers for responsibly reporting vulnerabilities. |
| **CIA triad** | The three core security goals: confidentiality, integrity and availability. |
| **CIEM** | Cloud Infrastructure Entitlement Management: tools that find and reduce excessive or unused permissions across cloud accounts. |
| **CISA KEV** | Known Exploited Vulnerabilities: a catalog kept by the US Cybersecurity and Infrastructure Security Agency of vulnerabilities confirmed to be exploited in the wild; used with CVSS and EPSS to prioritize fixes. |
| **CIS Benchmarks** | Consensus configuration-hardening guides from the Center for Internet Security for operating systems, cloud and Kubernetes. |
| **Cloud Security Posture Management (CSPM)** | Tools that continuously check cloud accounts for misconfigurations and compliance gaps. |
| **CNAPP** | Cloud-Native Application Protection Platform: a unified product combining CSPM, CWPP, CIEM (Cloud Infrastructure Entitlement Management) and related cloud-security functions. |
| **Code signing** | Digitally signing code or artifacts so users can verify who produced them and that they were not altered. |
| **Compliance as Code** | Expressing regulatory and policy requirements as automated, testable checks in the pipeline. |
| **Container image scanning** | Checking container images for vulnerable packages, secrets and misconfigurations, with tools such as Trivy or Grype. |
| **Container security** | Protecting containers across build, registry, deployment and runtime. |
| **Cosign** | A Sigstore tool for signing and verifying container images and other artifacts. |
| **Cross-site scripting (XSS)** | An attack that injects malicious scripts into a web page so they run in other users’ browsers; prevented mainly by output encoding, with Content Security Policy as an extra layer. |
| **CVE** | Common Vulnerabilities and Exposures: a public catalog that gives each known vulnerability a unique ID, such as CVE-2021-44228. |
| **CVSS** | Common Vulnerability Scoring System: a 0–10 score of a vulnerability’s severity. |
| **CWE** | Common Weakness Enumeration: a catalog of software weakness types, such as CWE-79 for cross-site scripting. |
| **CWPP** | Cloud Workload Protection Platform: security for running workloads such as VMs, containers and serverless functions. |

## D–F

| Term | Definition |
| --- | --- |
| **DAST** | Dynamic Application Security Testing: testing a running application from the outside by sending attack-like requests, as OWASP ZAP or Burp Suite do. |
| **Defense in depth** | Layering several independent security controls so that one failure does not expose the system. |
| **Dependency confusion** | An attack where a malicious public package with the same name as an internal one is pulled in by the build, often because its higher version number makes the package manager prefer it. |
| **Dependency scanning** | Checking third-party libraries for known vulnerabilities; part of SCA. |
| **DevSecOps** | Integrating security practices and automated checks into every stage of the DevOps lifecycle, making security a shared responsibility. |
| **Distroless image** | A minimal container image that holds only the application and its runtime, with no shell or package manager, to shrink the attack surface. |
| **EDR** | Endpoint Detection and Response: tools that monitor endpoints for threats and help investigate and contain them. |
| **Encryption at rest** | Encrypting stored data on disks, databases and backups. |
| **Encryption in transit** | Encrypting data as it moves across networks, usually with TLS. |
| **EPSS** | Exploit Prediction Scoring System: an estimate of how likely a CVE is to be exploited in the next 30 days, used to prioritize fixes. |
| **Exploit** | Code or a technique that takes advantage of a vulnerability. |
| **False positive** | A security finding flagged as a problem that is not actually exploitable or real. |
| **FIDO2** | An open authentication standard, made up of WebAuthn and CTAP, that uses public-key cryptography for phishing-resistant sign-in with security keys or passkeys. |
| **Fuzzing** | Feeding a program large amounts of random or malformed input to find crashes and security bugs. |

## G–L

| Term | Definition |
| --- | --- |
| **GDPR** | The EU General Data Protection Regulation, which governs how personal data of people in the EU is collected and processed. |
| **Guardrails** | Automated, non-blocking or blocking controls that keep developers on secure defaults without slowing them down. |
| **Hardening** | Reducing a system’s attack surface by removing unneeded software, closing ports and applying secure settings. |
| **HSM** | Hardware Security Module: a tamper-resistant device that stores cryptographic keys and performs crypto operations. |
| **IaC scanning** | Checking Infrastructure as Code files for misconfigurations before they are deployed, with tools such as Trivy (which absorbed tfsec), Checkov or KICS. |
| **IAM** | Identity and Access Management: the policies and tools that manage identities and their permissions. |
| **IAST** | Interactive Application Security Testing: instrumenting an application while it runs tests to detect vulnerabilities from the inside. |
| **Incident response (IR)** | The organized process of preparing for, detecting, containing, eradicating and recovering from security incidents. |
| **Indicator of compromise (IoC)** | Evidence that a system may have been breached, such as a known malicious IP address or file hash. |
| **Injection** | A class of attack where untrusted input is run as code or commands, such as SQL injection. |
| **ISO/IEC 27001** | An international standard for setting up and certifying an information security management system. |
| **JWT** | JSON Web Token: a compact, signed token format used to pass identity and claims between services; the payload is usually readable rather than encrypted, so it should not hold secrets. |
| **Key management (KMS)** | Creating, storing, rotating and retiring encryption keys, often through a cloud KMS. |
| **Lateral movement** | An attacker moving from a first compromised system to others inside the network. |
| **Least privilege** | Giving every user and service only the minimum access it needs, for no longer than needed. |
| **License compliance** | Checking that open-source licenses in your dependencies allow your intended use; often part of SCA. |

## M–R

| Term | Definition |
| --- | --- |
| **Malware** | Software designed to damage, disrupt or gain unauthorized access to systems. |
| **MFA** | Multi-factor authentication: requiring two or more kinds of proof of identity, such as a password and a hardware key. |
| **MITRE ATT&CK** | A public knowledge base of real-world attacker tactics and techniques, used for threat modeling and detection. |
| **mTLS** | Mutual TLS: both client and server present certificates to authenticate each other, common in service meshes. |
| **Network policy** | Rules that control which pods or services may talk to each other, for example Kubernetes NetworkPolicy. |
| **NIST CSF** | The US National Institute of Standards and Technology Cybersecurity Framework, organized around Govern, Identify, Protect, Detect, Respond and Recover. |
| **OIDC** | OpenID Connect: an identity layer on OAuth 2.0; in CI/CD it lets pipelines get short-lived cloud credentials without stored secrets. |
| **OPA** | Open Policy Agent: a general-purpose policy engine that evaluates rules written in the Rego language. |
| **OWASP** | The Open Worldwide Application Security Project, a nonprofit that publishes free security guides and tools. |
| **OWASP Top 10** | OWASP’s regularly updated list of the ten most critical web application security risks. |
| **Passkey** | A FIDO2 credential that replaces a password with a cryptographic key pair, unlocked by a device PIN or biometric; it resists phishing because it is bound to the legitimate site. |
| **Patch management** | Finding, testing and applying software updates that fix vulnerabilities. |
| **PCI DSS** | The Payment Card Industry Data Security Standard, required for organizations that handle card data. |
| **Penetration testing** | An authorized, simulated attack by security experts to find exploitable weaknesses. |
| **Policy as Code** | Writing security and governance rules as code so they can be versioned, tested and enforced automatically. |
| **Privilege escalation** | Gaining higher access rights than intended, for example a container breaking out to root on the host. |
| **Prompt injection** | An attack in which crafted text, entered directly or hidden in content the model reads, makes an AI model ignore its intended instructions or misuse its tools. |
| **Provenance** | Verifiable metadata about how, where and from what an artifact was built. |
| **RASP** | Runtime Application Self-Protection: security built into a running application that detects and blocks attacks from the inside. |
| **RBAC** | Role-Based Access Control: granting permissions to roles and assigning roles to users or services. |
| **Reachability analysis** | Checking whether an application can actually call the vulnerable code in a dependency, to cut noise from SCA findings and prioritize fixes. |
| **Remediation** | Fixing a vulnerability or misconfiguration once it is found. |
| **Risk assessment** | Identifying threats and vulnerabilities and rating their likelihood and impact to decide what to address first. |
| **Runtime security** | Detecting and blocking threats in running workloads, for example with Falco watching system calls. |

## S–Z

| Term | Definition |
| --- | --- |
| **SAST** | Static Application Security Testing: analyzing source code without running it to find security flaws, with tools such as Semgrep, CodeQL or SonarQube. |
| **SBOM** | Software Bill of Materials: a machine-readable list of every component and dependency in a piece of software, in formats such as SPDX or CycloneDX. |
| **SCA** | Software Composition Analysis: finding open-source components in your code and flagging known vulnerabilities and license issues, as Snyk or Dependabot do. |
| **Secrets management** | Securely storing, distributing and rotating credentials such as API keys and passwords, with tools like HashiCorp Vault or cloud secret managers. |
| **Secrets scanning** | Detecting credentials accidentally committed to code or logs, with tools such as Gitleaks or TruffleHog. |
| **Secure SDLC** | A software development lifecycle with security activities built into each phase, from requirements to maintenance. |
| **Security champion** | A developer on a product team who acts as the go-to person for security and links the team to the security group. |
| **Security gate** | A pipeline checkpoint that blocks a build or deployment if security criteria are not met. |
| **Shift left (security)** | Moving security testing and design reviews earlier in development, where flaws are cheaper to fix. |
| **Shift right (security)** | Adding security monitoring and testing in production to catch what earlier checks missed. |
| **SIEM** | Security Information and Event Management: a system that gathers and correlates security logs to detect threats. |
| **Sigstore** | An open-source project that provides free tools and services for signing and verifying software artifacts. |
| **SLSA** | Supply-chain Levels for Software Artifacts: a framework of graded requirements for build integrity and provenance. |
| **SOAR** | Security Orchestration, Automation and Response: tools that automate security incident workflows. |
| **SOC** | Security Operations Center: the team that monitors and responds to threats. Not related to SOC 2. |
| **SOC 2** | An independent audit report on a service provider’s controls for security and, optionally, availability, processing integrity, confidentiality and privacy. |
| **Software supply chain security** | Protecting everything that goes into building and delivering software: code, dependencies, build systems and artifacts. |
| **SSRF** | Server-Side Request Forgery: an attack that tricks a server into sending requests to unintended destinations, such as internal services or a cloud metadata endpoint. |
| **STRIDE** | A threat-modeling model covering Spoofing, Tampering, Repudiation, Information disclosure, Denial of service and Elevation of privilege. |
| **Threat modeling** | Systematically identifying how a system could be attacked and planning mitigations, usually during design. |
| **Typosquatting** | Publishing malicious packages with names close to popular ones to trick developers into installing them. |
| **VEX** | Vulnerability Exploitability eXchange: a statement saying whether a known vulnerability actually affects a specific product. |
| **Vulnerability** | A weakness that an attacker could exploit to compromise a system. |
| **Vulnerability management** | The ongoing cycle of finding, prioritizing, fixing and verifying vulnerabilities. |
| **WAF** | Web Application Firewall: a filter that inspects HTTP traffic and blocks common web attacks. |
| **Zero-day** | A vulnerability that is unknown to the vendor or has no fix available yet; a zero-day exploit is an attack that uses one. |
| **Zero Trust** | A security model that never trusts by network location and verifies every user, device and request continuously. |
