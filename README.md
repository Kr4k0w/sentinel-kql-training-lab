# Microsoft Sentinel — Offline KQL Training Lab

## V4 · Detection Engineering Edition

> A standalone, browser-based security operations training environment inspired by Azure Log Analytics and Microsoft Sentinel.

![Version](https://img.shields.io/badge/version-4-blue) ![Runtime](https://img.shields.io/badge/runtime-browser-blue) ![Mode](https://img.shields.io/badge/mode-offline-green)

## Overview

Learn Kusto Query Language (KQL) through realistic, synthetic corporate telemetry. This independent educational project is designed for SOC analysts, threat hunters, detection engineers, cybersecurity students and SC-200 candidates. It emphasizes independent investigation rather than memorizing queries or following predetermined solutions.

The application contains 38 populated tables, 27,684 baseline synthetic records and ten investigation tickets. V4 adds a functional detection workflow: create scheduled analytics rules, preview KQL results, generate alerts, investigate incidents, and tune detections using execution history. No Azure subscription, virtual machine, Docker container, server, external log file or package installation is required. The interface and learning materials are in English.

## Quick start

1. Download `sentinel-lab-azure-v4.html` from this repository.
2. Open the file in a modern desktop browser (Chrome, Edge or Firefox).
3. Select **Last 24 hours** or **Last 30 days** from the time range menu.
4. Enter a query and select **Run**, or press **Shift + Enter**.
5. Explore **Results**, **Chart**, and **Guide & Challenges**.
6. Select **Analytics & Incidents** to enter the detection engineering workspace, or **Create analytics rule** to convert the current query into a rule.

No internet connection is required for the application itself. External documentation links and the README badges require internet access. The application does not send telemetry to Microsoft or execute commands contained in log records.

## Features

- Azure-inspired interface with light and dark themes, query tabs, syntax highlighting, line numbers and contextual autocomplete.
- Searchable schema explorer with expandable columns and data types.
- Time-range selection, query formatting, history and locally saved queries.
- Sortable, filterable results with expandable records and dynamic JSON inspection.
- CSV and JSON result export and basic line, bar, column and pie charts.
- A client-side KQL subset interpreter with syntax and semantic errors.
- Original learning examples and ten independent threat hunting tickets.
- Scheduled analytics rule configuration, query previews, alert thresholds, entity mapping and MITRE ATT&CK metadata.
- Dynamic alert generation, incident grouping, triage, classification and investigation notes.
- Manual rule execution, simulated scheduling, run history and JSON export of detection lab state.

## What's new in V4

| Module | Capability |
| --- | --- |
| Analytics rules | Create, edit, enable, disable, delete, test and run scheduled rules. |
| Alerts | Inspect generated alerts, mapped entities, evidence snapshots and detection queries. |
| Incidents | Assign an owner, change severity and status, classify findings and save notes. |
| Run history | Review matching row counts, generated alert counts, execution timestamps and errors. |
| SC-200 lab | Follow a practical detection development and tuning workflow. |

```mermaid
flowchart TD
    A[Explore logs with KQL] --> B[Create analytics rule]
    B --> C[Test and preview results]
    C --> D[Run enabled rule]
    D --> E[Generated security alert]
    E --> F[Incident triage and investigation]
    F --> G[Refine detection logic]
    G --> C
```

### Analytics rule configuration

| Setting | Supported options |
| --- | --- |
| General | Name, description, severity, enabled status |
| MITRE ATT&CK | Tactic names and technique IDs entered as metadata |
| Query | KQL using the local interpreter |
| Scheduling | Frequency and lookback, 5–20,160 minutes; frequency must not exceed lookback |
| Threshold | Greater than, greater than or equal to, equal to, less than |
| Entity mapping | Account, IP and host mapped to returned column names |
| Event grouping | One alert for all results, or individual alerts with a 150-alert cap |
| Incident settings | Optional incident creation and grouping by rule into an open incident |

**Important:** thresholds apply to the number of returned rows, not the numeric value of an aggregate column. Previewing a rule does not create alerts. The preview displays up to 15 rows; alert evidence snapshots retain up to 100 rows per alert. MITRE metadata is not automatically validated against ATT&CK.

### Execution and persistence

- **Run now** executes an enabled rule against its configured lookback window.
- **Run all enabled rules** runs each enabled rule at the current simulation time.
- **Advance clock 60 min** evaluates scheduled executions that become due. It does not generate new source events; `now()` and `ago()` follow the simulation clock.
- Generated alerts and incidents are synchronized into `SecurityAlert` and `SecurityIncident`, where they can be queried alongside baseline records.
- Rules, generated alerts, incidents, run history and simulation clock are saved in browser local storage when available. **Export lab state** downloads a JSON snapshot; importing that snapshot is not implemented.
- Deleting a rule leaves its existing alerts and incidents intact. Repeated executions can generate duplicate alerts when lookback windows overlap.

## Hands-on lab: authentication detection

**Objective:** Build, test and tune a scheduled detection, then investigate the resulting incident.

```kusto
SigninLogs
| where ResultType != "0"
| summarize Failures=count(), TimeGenerated=max(TimeGenerated)
    by UserPrincipalName, IPAddress
| where Failures >= 5
| order by Failures desc
```

1. Select **Last 24 hours** in Logs and run the query.
2. Select **Create analytics rule**. Name it `Suspicious Authentication Attempts`.
3. Configure the rule using the settings below.
4. Select **Test rule / Preview results** and inspect the matching rows and threshold status.
5. Select **Validate & save rule**, then **Run now**.
6. Open **Alerts** and inspect evidence and entity mappings. Use **Open query in Logs** to pivot back to hunting.
7. Open **Incidents**, investigate the related alert, record evidence and alternative explanations, assign an owner and classify the incident.
8. Refine the query to reduce benign matches, rerun the rule and compare the matching row and alert counts in **Run history**. Explain any potential loss of detection coverage.

| Setting | Example value |
| --- | --- |
| Severity | Medium |
| MITRE tactic / technique | Credential Access / T1110 |
| Frequency / lookback | 60 / 1440 minutes |
| Threshold operator / value | Greater than / 0 |
| Account / IP mapping | `UserPrincipalName` / `IPAddress` |
| Host mapping | Leave blank |
| Event grouping | Group all results into one alert |
| Create incidents | Enabled |

A failed authentication or a matching rule is not proof of compromise. Correlate with other telemetry before assigning a classification. The exercise uses a broad starting query intentionally; it is not a production-ready brute-force detection.

### Inspect generated records

```kusto
SecurityAlert
| where ProviderName == "Offline analytics"
| order by TimeGenerated desc
```

```kusto
SecurityIncident
| where IncidentNumber >= 100001
| order by TimeGenerated desc
```

## SC-200 learning alignment

This independent lab complements preparation for the Microsoft Security Operations Analyst certification. It is not an official exam simulator or a complete implementation of the exam objectives.

| Learning area | V4 practice coverage |
| --- | --- |
| KQL, schema discovery and advanced hunting | Hands-on with a partial local KQL engine |
| Threat hunting and multi-source investigation | Hands-on with synthetic correlated telemetry |
| Sentinel scheduled analytics rules | Simulated configuration and execution |
| Alert thresholds, entity mapping and MITRE metadata | Hands-on simulated workflow |
| Incident triage, classification and evidence review | Hands-on simulated workflow |
| Detection tuning | Manual query refinement and run comparison |
| Defender XDR custom detection deployment | Not implemented |
| Live response, SOAR, playbooks and automation rules | Not implemented |
| Data connectors, RBAC, retention and data lake administration | Not implemented |

See the [official SC-200 study guide](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/sc-200) for the current exam objectives.

## Data sources

The following groups contain selected fields inspired by official Microsoft schemas; they are not full replicas.

| Group | Tables |
| --- | --- |
| Microsoft Sentinel (7) | SecurityAlert, SecurityIncident, ThreatIntelligenceIndicator, Watchlist, BehaviorAnalytics, Anomalies, Usage |
| Defender XDR / Endpoints (9) | DeviceProcessEvents, DeviceNetworkEvents, DeviceFileEvents, DeviceRegistryEvents, DeviceLogonEvents, DeviceEvents, DeviceImageLoadEvents, DeviceInfo, DeviceNetworkInfo |
| Identity & Access (7) | SigninLogs, AADNonInteractiveUserSignInLogs, AADServicePrincipalSignInLogs, AuditLogs, IdentityLogonEvents, IdentityQueryEvents, IdentityDirectoryEvents |
| Email & Cloud Apps (6) | EmailEvents, EmailAttachmentInfo, EmailUrlInfo, UrlClickEvents, OfficeActivity, CloudAppEvents |
| Infrastructure & Network (9) | SecurityEvent, Event, Syslog, CommonSecurityLog, DnsEvents, W3CIISLog, AzureActivity, AzureDiagnostics, Heartbeat |

Data is generated at page load against a fixed session clock covering the previous 30 days. Reloading rebuilds the dataset. User accounts, hosts, addresses, message IDs and timestamps provide correlation opportunities. All records are fictional; example domains and documentation-range public IP addresses are used. Command lines are inert strings, not executable payloads.

## Investigation scenarios

The dataset mixes routine operations and suspicious activity, including failed sign-ins, password spraying, MFA failures, phishing, suspicious sessions, unusual PowerShell activity, registry and scheduled-task persistence, periodic outbound traffic, lateral movement, privilege changes, SSH failures, HTTP errors and DNS anomalies.

Not every suspicious event represents compromise. Normal password mistakes, conditional access blocks, authorized administration, legitimate scheduled activity and blocked phishing attempts provide alternative explanations. Validate hypotheses using multiple sources.

## KQL examples

### Explore a schema

```kusto
SigninLogs
| getschema
```

### Review unsuccessful sign-ins

```kusto
SigninLogs
| where TimeGenerated > ago(24h)
| where ResultType != "0"
| summarize Events=count() by ResultType, ResultDescription
| order by Events desc
```

A nonzero result code does not automatically indicate malicious activity.

### Review Windows authentication failures

```kusto
SecurityEvent
| where EventID == 4625
| summarize Failures=count() by Computer, TargetUserName, IpAddress
| order by Failures desc
```

### Visualize authentication activity

```kusto
SigninLogs
| summarize Events=count() by bin(TimeGenerated, 1h)
| order by TimeGenerated asc
| render timechart
```

### Correlate email and URL metadata

```kusto
EmailEvents
| join kind=inner (EmailUrlInfo) on NetworkMessageId
| project Timestamp, SenderFromAddress, RecipientEmailAddress, Subject, Url
| take 20
```

### Inspect structured fields

```kusto
SigninLogs
| extend Managed=tostring(DeviceDetail.isManaged)
| summarize Sessions=count() by Managed
```

### Practice troubleshooting

```kusto
SecurityEvent
| where EventID == "4625"
```

This deliberately compares a numeric field with a string. Inspect the error and correct the query.

## KQL compatibility

The interpreter supports common forms of the following operators. This is not a guarantee of full syntax or semantic compatibility with Microsoft Kusto.

| Area | Examples |
| --- | --- |
| Exploration | `getschema`, `take`, `limit`, `top`, `count`, `distinct`, `search`, `find`, `datatable` |
| Filtering | `where`, comparison and logical operators, string matching, membership, regex |
| Transformation | `project`, `extend`, `project-away`, `project-rename`, `project-reorder`, `sort`, `order`, `serialize` |
| Aggregation | `summarize`, `countif`, `dcount`, `sum`, `avg`, `min`, `max`, `percentile`, `make_set`, `make_list`, `arg_max`, `arg_min` |
| Correlation | `let`, `join`, `lookup`, `union`, `materialize` |
| Parsing | `parse`, `parse-kv`, `parse_json`, `extract`, `mv-expand`, `bag_unpack` |
| Time and network | `ago`, `now`, `bin`, `datetime_diff`, `make-series`, IPv4 helpers, URL parsing |
| Visualization | `render timechart`, `barchart`, `columnchart`, `piechart` |

## Keyboard shortcuts

| Shortcut | Action |
| --- | --- |
| Shift + Enter | Run selected text or entire query |
| Ctrl + Space | Open suggestions |
| Ctrl + / | Toggle comments |
| Tab | Indent or accept suggestion |
| Up / Down | Navigate suggestions |
| Esc | Dismiss suggestions |

## Threat hunting workflow

1. Read an investigation ticket in **Guide & Challenges**.
2. Identify relevant data sources and establish the time window.
3. Explore schemas and baseline activity before narrowing the query.
4. Form a hypothesis and correlate identities, endpoints, IP addresses or message IDs.
5. Build a chronological evidence trail and evaluate alternative explanations.
6. Document findings, confidence, missing evidence and recommended response actions.
7. Turn validated patterns into detection queries and evaluate false positives.

Tickets cover authentication anomalies, suspicious payment messages, outbound traffic, privilege changes, Linux scheduled tasks, detection engineering, distributed authentication failures, MFA prompts, administrative activity and web access anomalies. Solutions are intentionally omitted.

## Architecture

```text
Single HTML file
  |-- CSS: Azure-inspired interface and editor themes
  |-- JavaScript: synthetic telemetry generator and schemas
  |-- JavaScript: expression parser and KQL pipeline interpreter
  |-- JavaScript: editor, results, charts, exports and learning guide
  |-- JavaScript: analytics rules, scheduling, alerts and incident workflow
  `-- Browser local storage: saved queries, theme and detection lab state
```

The application runs entirely on the client. No rule is deployed to Azure or Defender XDR. Query history is available during the session; browser storage availability for local files depends on browser policies.

## Limitations and troubleshooting

- This is an independent simulator, not the official Kusto engine or a production SIEM.
- Table schemas are partial. Null handling, types, time scoping, joins and chart options may differ from the official service.
- User-defined functions, cross-workspace queries, external data, ingestion and service execution are not supported.
- If no records appear, widen the time range and inspect the schema. Use `Timestamp` for Defender tables and `TimeGenerated` for most Log Analytics tables.
- Unsupported syntax may produce an error or behave differently from Microsoft Kusto. Validate production detection logic against the official service.
- V4 syntax and a baseline authentication detection query were checked during development; full end-to-end browser interaction testing was not completed. Scheduling is simulated, source telemetry is static within a session, and no background service executes rules when the page is closed.
- Full browser compatibility and exhaustive operator conformance have not been established. Report reproducible issues with browser version, query, time range, expected behavior and actual behavior.

## Roadmap

| Version | Milestone | Status |
| --- | --- | --- |
| V1 | KQL engine and synthetic logs | Implemented |
| V2 | Azure-inspired editor and interface | Implemented |
| V3 | SOC investigation and expanded security telemetry | Implemented |
| V4 | Detection engineering and incident management | Implemented; browser validation pending |
| V5 | Advanced entity investigation and device timelines | Planned |
| V6 | Defender XDR custom detections | Planned |
| V7 | SOAR and playbook simulation | Planned |
| V8 | Data connectors and SIEM management | Planned |
| V9 | SC-200 practical assessment | Planned |

## GitHub Pages (optional)

Place the V4 HTML file in the repository root as `index.html`, then configure GitHub Pages to deploy from the `main` branch and root folder. If using that layout, open `index.html` instead of the versioned filename in Quick start. The published page remains a client-side simulator; no backend is needed.

## References

- Mark Morowczynski, Rod Trent and Matthew Zorich. *The Definitive Guide to KQL* (Microsoft Press, 2024), chapters 1–6.
- Steve Miles, Junaid Mumtaz, Trevor Stuart and Joe Anich. *Microsoft Security Operations Analyst Exam Ref SC-200 Guide*, second edition (Packt, 2026), chapters 4–7 and 9–10.
- [Scheduled analytics rules in Microsoft Sentinel](https://learn.microsoft.com/en-us/azure/sentinel/detect-threats-custom)
- [MITRE ATT&CK](https://attack.mitre.org/)
- [KQL language reference](https://learn.microsoft.com/en-us/kusto/query/)
- [Azure Monitor table reference](https://learn.microsoft.com/en-us/azure/azure-monitor/reference/tables-category)
- [Defender XDR advanced hunting schema](https://learn.microsoft.com/en-us/defender-xdr/advanced-hunting-schema-tables)
- [Azure Log Analytics Demo](https://portal.azure.com/#view/Microsoft_OperationsManagementSuite_Workspace/LogsDemo.ReactView)

## Contributing

Feedback and contributions are welcome. Useful areas include parser correctness, schema fidelity, correlated synthetic telemetry, accessibility, performance, test coverage and original investigation tickets. Do not submit real corporate logs, credentials, personal information or executable attack payloads. Keep examples fictional and defensive.

## License and disclaimer

A software license has not yet been specified. The repository owner should select and publish a license before granting redistribution or modification rights.

This project is not affiliated with, endorsed by or supported by Microsoft. Microsoft, Azure, Microsoft Sentinel and Defender are trademarks of their respective owners. This project is intended for educational use and is not a substitute for official documentation, certification training or production security tooling.
