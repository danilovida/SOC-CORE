# SOC CORE — Capability and validation matrix / Matriz de funcionalidades e validação

**Reference date / Data de referência:** 2026-12-05.

Status describes the documented scope, not external certification. Operational observations and internal tests are not independent verification. No client data or deployment identifiers are disclosed.

| Capability / Capacidade | Status / Situação | Scope and limits / Escopo e limites |
|---|---|---|
| Microsoft Defender XDR / Endpoint | Restricted validation / Homologação restrita | Response integration exercised in authorized scope; no universal EDR coverage. |
| Sentinel / SIEM integration | Documented / Documentado | Integration ecosystem; complete connector and production coverage not asserted. |
| Wazuh / security monitoring | Internal operation / Operação interna | Component operational; end-to-end correlation coverage not independently verified. |
| Suricata / IDS | Internal operation / Operação interna | Network detection; IPS enforcement requires separate validation. |
| Greenbone CE / vulnerability scanning | Internal operation / Operação interna | Scanner component operational; integration coverage and accuracy depend on scope. |
| Nmap / network discovery | Implemented / Implementado | Authorized discovery; inventory coverage and scheduled operation vary by environment. |
| Asset inventory / Inventário | Documented capability / Capacidade documentada | Multi-source normalization and provenance; completeness not independently verified. |
| Cloud Security / CASB | Documented capability / Capacidade documentada | Discovery and governance; not a claim of full standalone CASB parity. |
| Risk Intelligence | Internal operation / Operação interna | Defender findings, CVSS, FIRST EPSS and CISA KEV; analyst validation of applicability required. |
| VirusTotal / threat intelligence | Restricted validation / Homologação restrita | Enrichment tested within documented SHA-256 workflow; reputation alone is not proof of compromise. |
| DeskManager / ticketing | Restricted validation / Homologação restrita | Ticket creation validated for specified workflows; not all event types certified. |
| SOAR / endpoint isolation | Restricted validation / Homologação restrita | Authorized device scope; separate action acknowledgement and completion. |
| SOAR / SHA-256 protection | Partial validation / Validação parcial | Individual steps verified; fresh unattended end-to-end event pending. |
| SOAR / ransomware containment | Monitoring and partial validation / Monitoramento e validação parcial | Monitoring observed; qualifying real event end-to-end not verified. |
| Platform antivirus | Internal operation / Operação interna | Successful scan executions observed; recurring effectiveness monitored. |
| SOC CORE AI / local RAG | Internal functional validation / Validação funcional interna | Read-only assistant, curated knowledge retrieval and policy gates; limited scenario tests, not independent certification. |
| Redundancy / disaster recovery | Documented infrastructure / Infraestrutura documentada | Automatic failover, recovery objectives and restoration validation not established publicly. |
| SOC CORE Endpoint Protection | Planned / Planejado | Evaluation of endpoint investigation and native protection integrations; no deployment claim. |

**PT-BR:** Cada integração depende de permissões, licenças, qualidade dos dados, escopo e validação próprios. A operação de um componente não comprova integração ponta a ponta. Status não implica cobertura de todos os clientes, certificação ou disponibilidade contratual.

**EN:** Each integration requires its own permissions, licensing, data quality, scope and validation. A running component does not prove end-to-end integration. Status does not imply coverage across customers, certification or contractual availability.

See [AI architecture](SOC-CORE-AI.md), [roadmap](../ROADMAP.md) and [disclosure policy](PUBLIC-DISCLOSURE-POLICY.md).
