# SOC CORE

> **SOC CORE adapts to the company's security ecosystem, not the other way around.**

**SOC CORE** is an information security and engineering platform focused on bringing together **security telemetry, event correlation, threat intelligence enrichment, automation, AI-assisted analysis and incident response** through an adaptable integration architecture.

This repository is the **public technical documentation and engineering portfolio** for SOC CORE. It intentionally does **not** contain production source code, credentials, operational secrets, customer data, internal network details or sensitive configurations.

[Português (Brasil)](README.pt-BR.md)

**Official website:** [https://soc-core.com/](https://soc-core.com/)

Explore the SOC CORE platform and its capabilities on our official website.

---

**SOC CORE — Unified Cybersecurity Operations Platform.** An integration-first platform for security operations, risk prioritization, threat intelligence, local AI-assisted analysis and controlled incident response. Microsoft Defender is the most extensively documented response integration today; vendor neutrality is an architectural objective, not a claim of validated support for every vendor. Complementary modules extend existing security tools rather than claiming full feature parity with dedicated products.

[Capability and validation matrix](docs/CAPABILITIES.md) · [SOC CORE AI architecture](docs/SOC-CORE-AI.md) · [Public documentation terms](TERMS.md)

## Conceptual Architecture

```mermaid
flowchart LR
    A[Cloud / SaaS] --> I[Integration Layer]
    B[SIEM / XDR / EDR] --> I
    C[Identity Platforms] --> I
    D[Network / Syslog] --> I
    E[Applications / APIs] --> I
    F[Threat Intelligence] --> I

    I --> N[Normalization]
    N --> C1[Correlation Engine]
    C1 --> E1[Context & Enrichment]
    E1 --> R[Risk Assessment]
    R --> AI[AI-Assisted Analysis]

    AI --> IR[Analyst review]
    R --> P[Deterministic policy and authorization]
    P --> SOAR[Controlled automation]
    AI --> D1[Dashboards & Operations]
```

The public architecture is intentionally conceptual. Production topology, credentials, internal addressing, customer information and implementation-specific details are not published.

---

## Why SOC CORE

Security environments are rarely built around a single vendor.

Organizations operate across combinations of:

- cloud and SaaS platforms;
- on-premises infrastructure;
- hybrid and multi-cloud environments;
- SIEM, XDR and EDR platforms;
- identity providers;
- firewalls, network devices and security appliances;
- vulnerability management platforms;
- threat intelligence sources;
- business and incident-management systems.

**SOC CORE** is designed around an integration-first model that can adapt to heterogeneous environments.

### Infrastructure-Agnostic Architecture

SOC CORE follows a **cloud, vendor and technology-agnostic design philosophy**.

Integrations may be implemented through mechanisms such as:

- REST APIs
- Webhooks
- Syslog
- Agents
- Log forwarding
- Databases
- Message queues
- File-based telemetry
- Other supported data interfaces

Whenever a technology provides an accessible mechanism for retrieving, collecting or forwarding security telemetry, SOC CORE can be extended with a dedicated integration layer to **ingest, normalize, correlate, enrich and process** that information.

> Integration feasibility always depends on what the source technology exposes, including API capabilities, authentication, permissions, licensing, data quality, connectivity, rate limits and other technical restrictions.

### Vulnerability Management

SOC CORE is designed to **adapt to the organization's existing vulnerability management ecosystem**. When a company already operates a vulnerability management or scanning platform, SOC CORE can consume the available findings and context through supported integration mechanisms and incorporate them into correlation, prioritization and security operations workflows.

When no dedicated vulnerability scanning solution is available, **SOC CORE also provides an integrated vulnerability scanning capability**, allowing the platform to identify technical exposures and feed vulnerability findings into the same operational context used for analysis, prioritization and response.

This means vulnerability management can operate as either an **integrated external capability or a native SOC CORE capability**, depending on the organization's infrastructure and existing security stack.

### Asset Inventory Management

**SOC CORE includes an integrated Asset Inventory Management capability** designed to consolidate security-relevant asset visibility from multiple authorized data sources into a unified operational view.

The inventory can combine information from endpoint/security platforms and network discovery capabilities, correlating observations to reduce duplicate records and preserve the source of each piece of evidence.

Available capabilities include:

- multi-source asset discovery and inventory consolidation;
- correlation of device identities across supported integrations;
- classification of endpoints, servers, network infrastructure, security appliances, printers, cameras, voice devices and other observed asset types;
- operational inventory views based on recent asset activity;
- visibility into hostname, IP address, MAC address, operating system, manufacturer and exposed services when available from the source;
- source provenance showing whether an asset was observed by one or multiple integrations;
- search and filtering by asset type and source;
- per-asset detail views with recent observations and identifiers;
- CSV export for operational reporting and audit support;
- identification of unknown or insufficiently classified assets for analyst review.

The asset inventory follows SOC CORE's integration-first architecture. Existing technologies can remain the authoritative source for their own data while SOC CORE acts as a **correlation, normalization and operational visibility layer** across them.

> Public documentation describes only the functional capability and conceptual behavior of Asset Inventory Management. Production asset lists, internal addresses, hostnames, device identifiers, correlation rules and operational configurations are not published.

### Cloud Security / CASB

**SOC CORE includes an integrated CASB (Cloud Access Security Broker) capability** focused on discovering, providing visibility into and governing the use of cloud applications and services across corporate environments.

The Cloud Security capability can consume telemetry from security integrations already available in the environment to identify applications used by users and devices, normalize that information and incorporate it into SOC CORE's operational security context.

Available capabilities include:

- **Cloud Discovery** to identify cloud applications and services observed in the environment;
- **Shadow IT** visibility for applications that are not yet reviewed, authorized or governed by the organization;
- application classification and categorization based on observed usage context;
- visibility into users, assets and event volume associated with discovered applications;
- risk assessment and prioritization for applications requiring review;
- governance workflows for **unreviewed, sanctioned, unsanctioned, blocked or organization-approved applications**;
- maintenance of a corporate approved-application list based on the organization's own decisions;
- separation between CASB-relevant applications and purely technical network, infrastructure or protocol telemetry;
- time-based audit views to support recurring reviews of cloud application usage.

The CASB capability follows the same SOC CORE integration principle: **governance decisions remain under human and organizational control**. The platform identifies, classifies, contextualizes and presents applications for review without replacing the company's formal approval process.

> Public documentation describes only the functional capability and conceptual architecture of CASB. Internal rules, production integrations, corporate application lists, users, addressing, credentials and operational configurations are not published.


### Network Exposure & Port Scanning

SOC CORE also supports **network exposure assessment through Nmap-based port scanning** as part of its security visibility capabilities.

This capability can be used to identify:

- open TCP/UDP ports on authorized assets;
- network services exposed by hosts;
- potential unnecessary or unexpected service exposure;
- information that can support asset validation and vulnerability analysis;
- network exposure context for security investigation and remediation workflows.

Port scanning results can complement vulnerability management by helping analysts understand **which services are reachable and potentially exposed**, providing additional context for prioritization and remediation.

> Port scanning is intended exclusively for assets and environments where the organization has authorization to perform security assessments. SOC CORE's public documentation does not expose production targets, internal addresses, scanning commands or operational configurations.

### Network Detection & Prevention (IDS/IPS)

**SOC CORE includes a modular Network Detection and Prevention capability (IDS/IPS)** designed to analyze authorized network telemetry and incorporate network detections into the same operational context used by the rest of the platform.

Available capabilities include:

- network traffic monitoring and analysis from supported sensors and integrations;
- detection of suspicious or malicious patterns using rules, signatures and contextual logic;
- normalization of network alerts for correlation with asset, identity, vulnerability and threat intelligence context;
- **IDS mode** for passive detection, visibility and alerting;
- **IPS mode** for preventive controls when the network architecture, integration method and organizational policy allow safe enforcement;
- prioritization of network detections using asset criticality, exposure and other security context available to SOC CORE;
- integration of network detections with incident investigation, automation and analyst workflows;
- auditable, organization-controlled prevention policies with human oversight for consequential actions.

IDS/IPS follows SOC CORE's integration-first approach and can operate as a native or integrated network-defense capability depending on the organization's environment.

> Prevention capabilities depend on sensor placement, network architecture, supported integration mechanisms and the organization's security policy. Public documentation does not expose production rules, signatures, internal topology, addresses, prevention policies or operational configurations.

---

### Active Response — Automated Threat Containment

SOC CORE includes an **Active Response** capability that connects network intrusion detection, threat intelligence validation and endpoint security enforcement through an auditable workflow.

**Conceptual response flow:**

```mermaid
flowchart LR
    IDS[Authorized security detection] --> TI[Threat intelligence enrichment]
    TI --> POLICY{Risk and safety policy evaluation}
    POLICY -->|Approved action| MDE[Endpoint security control]
    POLICY -->|Review required| MON[Analyst review and evidence retention]
    MDE --> AUDIT[Audit record]
```

- Network detections can be enriched with external reputation and contextual threat intelligence.
- Automated response decisions are governed by **internal risk thresholds, validation checks and exclusion controls**. Specific production criteria are intentionally not published.
- Where supported and authorized, eligible public IP indicators can be enforced through **Microsoft Defender for Endpoint**, subject to permissions and platform policy propagation.
- Indicator lifetime, duplicate handling, conflicting actions, private-address exclusions and allowlists are evaluated under internal response policies.
- Decisions and action outcomes are recorded for auditability. Intelligence scores indicate risk, not proven compromise.
- Endpoint indicator enforcement is distinct from network-perimeter filtering. Automated actions require validation and organizational authorization.

### SOAR — Automated Brute-Force Defense and Device Isolation

SOC CORE extends Active Response with **Security Orchestration, Automation and Response (SOAR)** workflows for two distinct containment scenarios:

- **Brute-force protection:** correlate repeated authentication failures and relevant security alerts, enrich eligible public-IP indicators with threat intelligence, and automatically apply authorized indicator-based blocking when predefined confidence and safety checks are satisfied. Low-confidence and ambiguous cases remain subject to analyst review.
- **Autonomous endpoint isolation:** for incidents that meet configured authorization and validation criteria, orchestrate device isolation through **Microsoft Defender for Endpoint (MDE)** to contain suspected compromise and reduce lateral-movement risk. The integration includes action tracking and an auditable incident/ticket linkage where supported.
- **Safety and governance:** enforce restricted target scope, device identity checks, permissions, exclusions, duplicate-action prevention, response-state verification and documented outcomes. Isolation is a consequential response that must be authorized by organizational policy; analysts retain oversight and recovery procedures.
- **Deployment scope:** device-isolation automation has been exercised in a **restricted, authorized validation scope**; this documentation does not imply fleet-wide autonomous enforcement or guarantee that every suspicious event results in isolation.

These response paths are separate: **IP-indicator blocking** does not imply full network perimeter blocking, and **endpoint isolation** is applied only to eligible, authorized devices. Detection and intelligence signals support risk-based decisions but do not alone prove compromise.

> Only high-level capabilities are disclosed. Exact triggers, confidence thresholds, allowlists, device identities, network details, credentials and operational playbooks remain private.

**Engineering direction:** Continue improving controlled incident-management integration and human review for ambiguous cases; deployment status, timing and internal implementation details are maintained privately.

> **Public security note:** This section intentionally excludes production IP addresses, identities, tenant details, credentials, exact detection rules and private deployment paths. Automatic blocking requires organizational authorization and carefully maintained exclusions.

### SOAR — SHA-256 File Indicator Protection (November 2026)

SOC CORE has added a **file-hash response workflow** integrating **Microsoft Defender for Endpoint**, **VirusTotal** threat intelligence and **DeskManager** incident management.

**Conceptual workflow:**

```mermaid
flowchart LR
    DET[Defender file alert] --> HASH[SHA-256 evidence extraction]
    HASH --> TI[Threat intelligence correlation]
    TI --> GATE{Policy and scope checks}
    GATE -->|Eligible| BLOCK[Scoped Defender file indicator]
    GATE -->|Ambiguous| REVIEW[Analyst review]
    BLOCK --> TICKET[Incident-management ticket]
    BLOCK --> AUDIT[Audit and rollback controls]
```

- **Evidence-driven classification:** correlates file evidence from Defender alerts with VirusTotal reputation; a detection ratio alone does not establish maliciousness or authorize enforcement.
- **Scoped indicator enforcement:** creates file-hash block indicators through Microsoft Defender for Endpoint only for a restricted, approved endpoint group. Infrastructure servers and the broader production fleet are **outside the current validation scope**.
- **Ticket and audit integration:** successfully validated creation of an incident-management ticket linked to a confirmed indicator, with contextual details for investigation and traceability.
- **Safety controls:** duplicate handling, persistent action tracking, an emergency stop for new writes and controlled rollback of indicators created by this workflow.
- **Validation status (November 9, 2026):** SHA-256 extraction and VirusTotal enrichment were tested with a harmless EICAR test file; creation of a scoped Microsoft Defender block indicator, ticket opening and indicator deletion were verified independently. Scheduled orchestration was installed, initialized and completed an initial cycle without new eligible evidence. **A fresh event traversing every step automatically remains to be validated** before broad deployment.

> Public documentation omits real hashes, ticket and incident IDs, endpoint names, organization-specific group names, internal authorization criteria, credentials and production configuration.

#### Ransomware containment safeguards and server protection (November 2026)

The SOAR endpoint-containment workflow has progressed from restricted validation to **scheduled, policy-gated monitoring** for an explicitly authorized Service Desk endpoint scope. Its first production monitoring cycle completed successfully; no eligible ransomware containment was triggered during that observed cycle. End-to-end ticket creation and isolation for a real qualifying ransomware incident remain **unverified in production**.

The defense-in-depth workflow includes:

- **High-confidence ransomware filtering:** Microsoft Defender for Endpoint alerts must satisfy severity, threat classification, device-identity and malicious process/file evidence requirements. Recent independent evidence and revalidation of the current alert state are used before requesting a consequential action.
- **Restricted target eligibility:** device IDs are checked against an approved endpoint scope; device identity, operating system, agent health and ambiguous identity records are evaluated before containment.
- **Server exclusion:** the endpoint-isolation design includes an additional independent server safety fence using a fixed authorization scope and server-role indicators. This safeguard is documented as a deployment hardening step; it should only be considered operational once the updated executor is installed and verified.
- **Service Desk integration:** for a qualifying event, the workflow is designed to create a normal incident ticket using the existing incident-management integration **before** submitting a Microsoft Defender isolation request. Failure or uncertainty during ticket creation stops the isolation request.
- **Idempotency and audit trail:** incident correlation and persistent action states prevent blind automatic retries; a Microsoft API acknowledgement is tracked separately from confirmed action completion.
- **Linux SOC server protection:** Microsoft Defender for Endpoint for Linux provides active real-time and behavioral protection on the SOC platform host. A separate alert-to-ticket monitor is prepared for critical detections, with **no automatic server isolation**. Its deployment state is verified separately.

**Operational boundary:** automatic isolation is limited to eligible authorized endpoints; infrastructure servers and the SOC platform host are not intended targets. Security controls reduce risk but do not eliminate false positives or guarantee containment success. Production identities, exact rules, secrets, tickets and deployment details are not published.


### Infrastructure Redundancy

SOC CORE includes dedicated redundancy infrastructure as part of its resilience strategy. Recovery procedures, backup integrity and restoration exercises are separate validation activities. This statement does not establish automatic failover, high availability, a tested disaster-recovery SLA or any specific RPO/RTO. Production topology and recovery configurations remain private.

### Platform Protection — Automated Antivirus Scan Scheduling

SOC CORE integrates **Microsoft Defender for Endpoint for Linux** as part of its platform self-protection and operational hardening practices.

- Recurring quick scans and periodic full scans, with configurable scheduling to avoid duplicate scheduled scans.
- Resource-aware operation that preserves existing processing and memory safeguards.
- Scheduled antivirus maintenance without disabling real-time protection or endpoint detection and response (EDR).
- Execution logging to support operational review and verification.
- Persistent scheduling across system restarts, subject to service and host availability.

**Validation status:** the recurring schedule has been configured and its scheduling service verified as active in an authorized environment. Successful quick and full scan executions have been observed in an authorized environment; recurring schedule effectiveness and coverage remain subject to operational monitoring.

> Public documentation excludes actual scan windows, infrastructure identifiers, resource limits, antivirus exclusions, commands and deployment-specific configurations.

---

### Risk Intelligence — Vulnerability Prioritization

**SOC CORE includes a Risk Intelligence capability** that consolidates vulnerability findings from supported scanning and endpoint security integrations into a unified view for risk-based triage.

Its operational capabilities include:

- correlating vulnerability identifiers (CVEs) across supported sources while retaining evidence provenance;
- enriching findings with **CVSS**, **FIRST EPSS** exploitation likelihood scores and the **CISA Known Exploited Vulnerabilities (KEV)** catalog;
- applying explainable **P1–P4 triage priorities**, with analyst validation required before remediation decisions;
- associating CVEs with affected assets when the source provides reliable device references, including multiple devices per finding;
- an interactive dashboard with filtering by source, priority, CVE and known-exploitation status;
- scheduled, recoverable enrichment and dashboard refresh workflows, using cached results and validation of incoming reports;
- **SOC CORE AI chat integration** for read-only, evidence-based natural-language questions about priority findings, affected assets and prioritization rationale.

Risk Intelligence operates as an analysis and prioritization layer, not as proof of exploitation or automatic confirmation that a CVE applies to a particular system. EPSS is a statistical estimate, not an asset-specific attack probability. Results remain subject to source freshness, detection quality, data completeness and analyst review.

> **Public disclosure:** Only the capability and conceptual workflow are documented here. Production findings, device identities, hostnames, internal addresses, vulnerability counts, schedules, API credentials, operational routes and environment-specific configurations are intentionally excluded.

---

### Web Chat / SOC CORE AI

**SOC CORE includes a Web Chat interface designed specifically for cybersecurity operations**, allowing analysts to interact with the platform's capabilities using natural language.

The Web Chat provides a direct operational interface to SOC CORE's backend and authorized security integrations. Its purpose is to make technical security data easier and faster to consume during investigation, triage and remediation workflows.

Supported use cases include:

- querying and understanding security incidents and alerts;
- requesting context about vulnerabilities, CVEs and Indicators of Compromise (IOCs);
- identifying affected assets and relevant evidence available to SOC CORE;
- receiving concise summaries, impact context and recommended investigation or remediation actions;
- correlating information from the security integrations available to the platform;
- retrieving details from incidents provided by integrated XDR platforms, including a reference to the original incident when available;
- assisting analysts during triage, investigation and incident response.

**SOC CORE AI is specialized in cybersecurity operations.** The interface is designed to support SOC and Vulnerability Management activities, with a focus on investigation, technical understanding, prioritization and remediation.

The Web Chat **does not replace integrated security platforms or analyst decision-making**. It acts as an interaction and assistance layer over the security data SOC CORE is authorized to process.

> Public documentation describes only the functional behavior of this capability. Production code, internal URLs, credentials, tokens, environment identifiers, real incident data and sensitive backend implementation details are not published.

---

## Design Principles

**Integration First**  
SOC CORE is designed to connect to the security ecosystem already in place.

**Vendor Agnostic**  
The architecture is designed to accommodate heterogeneous vendors. Current response validation is Microsoft-centered; other integrations require independent verification.

**Normalize Before Correlating**  
Telemetry from different sources is transformed into a consistent security context before correlation.

**Context Over Alert Volume**  
Threat intelligence, identity, asset and event context can be used to improve prioritization.

**Automation With Human Oversight**  
Automation should reduce repetitive work without removing accountability from security decisions.

**AI as an Analyst Assistant**  
AI can support summarization, context generation and prioritization while critical security decisions remain subject to human validation.

**Security by Design**  
Least privilege, secret protection, auditability, input validation, segmentation and secure integration patterns are treated as architectural requirements.

---

## Integration Philosophy

SOC CORE does not assume that an organization will replace its existing tools.

Instead, the platform is designed to act as a **security integration and correlation layer** across different technologies.

A source may be integrated when it provides an appropriate telemetry interface, for example:

```text
Security Technology
        |
        |  API / Webhook / Syslog / Agent / Logs / Database
        v
Integration Adapter
        |
        v
Normalization
        |
        v
Correlation + Enrichment
        |
        v
Risk / AI-Assisted Analysis
        |
        +--> Incident Response
        +--> Automation
        +--> Dashboards
```

See [Integration Philosophy](docs/INTEGRATIONS.md) for additional details.

---

## Security & Public Disclosure

This repository follows a strict **sanitization-first publication model**.

Public content may include:

- conceptual architecture;
- generic integration patterns;
- sanitized examples;
- fictitious incidents and telemetry;
- documentation-only schemas;
- engineering principles;
- high-level roadmap information.

Public content will not include:

- production source code;
- credentials, API keys or tokens;
- internal IP addresses or hostnames;
- tenant or subscription identifiers;
- customer or employee data;
- real incident payloads containing identifiable information;
- exact production topology;
- internal security controls that would materially increase attack surface;
- proprietary operational configurations.

Read the full [Public Disclosure & Sanitization Policy](docs/PUBLIC-DISCLOSURE-POLICY.md).

---

## Documentation

| Document | Description |
|---|---|
| [Architecture](docs/ARCHITECTURE.md) | Conceptual SOC CORE architecture and processing flow |
| [Integration Philosophy](docs/INTEGRATIONS.md) | How SOC CORE approaches heterogeneous technologies |
| [Security Model](docs/SECURITY-MODEL.md) | Security principles for the platform itself |
| [AI-Assisted Analysis](docs/AI-ASSISTED-ANALYSIS.md) | Responsible use of AI in security operations |
| [Public Disclosure Policy](docs/PUBLIC-DISCLOSURE-POLICY.md) | What can and cannot be published |
| [Capability matrix](docs/CAPABILITIES.md) | Validation scope and limitations |
| [SOC CORE AI](docs/SOC-CORE-AI.md) | Local RAG and governance |
| [Roadmap](ROADMAP.md) | High-level public roadmap |
| [Changelog](CHANGELOG.md) | Changes to the public documentation project |
| [Security Policy](SECURITY.md) | Responsible security reporting guidance |

---

## Technology ecosystem

The public ecosystem includes Microsoft Defender and Microsoft Sentinel, Wazuh, Suricata, Greenbone Community Edition, Nmap, VirusTotal, DeskManager, FIRST EPSS and CISA KEV. Each technology serves a distinct role; listing it does not imply full connector coverage or production certification. See the [validation matrix](docs/CAPABILITIES.md).

## Sanitized Examples

The `examples/` directory contains **fictional and sanitized material only**.

Reserved documentation IP ranges, invalid example domains and fabricated identities are used to avoid exposing real infrastructure.

- [Example Incident](examples/sanitized-incident.json)
- [Example Detection](examples/sanitized-detection.md)
- [Fictional AI demonstration](examples/soc-core-ai-demo.md)

---

## Areas of Engineering

SOC CORE explores security engineering across:

- Security Operations Center (SOC)
- SIEM / XDR integration
- Detection engineering
- Incident correlation
- Threat intelligence
- IOC enrichment
- Vulnerability management and integrated scanning
- Asset inventory management
- Multi-source asset discovery and correlation
- Cloud Security / CASB
- Cloud Discovery and Shadow IT
- Cloud application governance
- Network exposure and port scanning
- Network Detection & Prevention (IDS/IPS)
- Network traffic analysis and security monitoring
- Identity security
- Security automation
- Incident orchestration
- AI-assisted security analysis
- Security observability
- Platform hardening

---

## Intellectual property

This is a public documentation repository for a proprietary project, not an open-source release of the platform. See [LICENSE](LICENSE) and [public documentation terms](TERMS.md). Third-party components retain their respective licenses.

## Project Status

SOC CORE is under active engineering and documentation development.

The public repository is intentionally **documentation-first**. Implementation details may be represented through sanitized examples and conceptual interfaces without exposing production code or operational data.

---

## Author

**Danilo Sincerre Vida**  
Cybersecurity | Security Engineering | Security Operations | Vulnerability Management

GitHub: [@danilovida](https://github.com/danilovida)

---

## Disclaimer

SOC CORE is an engineering project and technical portfolio. References to third-party technologies describe potential integration patterns and do not imply endorsement, certification or affiliation with their respective vendors.

All public examples are intended for educational and architectural demonstration purposes.

---

## SOAR Investigation Engineering — V1–V9

SOC CORE's SOAR engineering explores advisory investigation, evidence extraction, historical correlation and controlled orchestration. Public materials describe validated engineering concepts without disclosing deployment state, timing, internal trigger conditions or configuration of operational components.

Read the [SOAR V1–V9 engineering report (English)](docs/soar-investigation-v1-v9.md) or [Português (Brasil)](docs/soar-investigation-v1-v9.pt-BR.md). Production source code, customer data and internal configurations are not published.
