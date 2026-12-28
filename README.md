# SOC Monitoring Homelab

**Status: Work in progress — laboratory documentation and detection validation.**

A defensive security project designed to practise a complete SOC workflow: collect endpoint telemetry, identify suspicious activity, investigate alerts, and communicate evidence-based findings.

## Lab design (target architecture)

| Component | Purpose |
| --- | --- |
| VMware virtual network | Isolated, authorized test environment |
| Wazuh platform | Central log collection, analysis, alerts, and dashboard |
| Windows and Linux test endpoints | Generate and examine controlled system events |
| Analyst workstation | Review alerts, evidence, and incident reports |

Actual versions, topology, configuration, and screenshots will be documented after verification. The table describes the intended architecture, not a validated deployment.

## Milestones

- [ ] Document lab topology and isolation; verify Wazuh setup
- [ ] Enroll test endpoints and validate log ingestion
- [ ] Establish a baseline of normal authentication activity
- [ ] Generate controlled failed-login events and investigate the resulting alerts
- [ ] Test file integrity monitoring on a dedicated test directory
- [ ] Analyze one alert from detection through triage and reporting
- [ ] Document limitations, false positives, and improvements

## Detection validation plan

| Test | Controlled stimulus | Expected observation | Evidence to collect |
| --- | --- | --- | --- |
| SOC-001: Telemetry health | Generate a known test event on each enrolled endpoint | Corresponding event is searchable; timestamps and agent names agree | Sanitized raw event, agent status, timestamp comparison |
| SOC-002: Authentication triage | Failed and successful logons using dedicated lab accounts | Windows Security 4625/4624 (where enabled), or Linux authentication logs, are available for correlation | Event fields, account and source context, timeline, rule ID if applicable |
| SOC-003: File integrity | Create, modify and remove a harmless file in a monitored test directory | Configured file-integrity events identify changes | File hash, action, timestamp, matched alert |
| SOC-004: Alert quality | Compare expected benign activity with a controlled anomalous sequence | Detection logic is evaluated against both cases; false positives are noted | Rule behavior, confusing signals, tuning rationale |

Event channels and rules depend on the verified configuration. Detection success is not assumed simply because an agent is connected.

## Analyst acceptance criteria

- Record event source, UTC time, event or rule identifier and relevant sanitized fields.
- Correlate at least two observations where available before deciding severity; state limitations when a source is absent.
- Separate evidence of a failed login from any conclusion about compromise. Check successful logons, known account activity and surrounding time windows.
- Publish one reproducible case report and explicitly distinguish confirmed observations from hypotheses.

## Planned repository structure

~~~text
docs/             # verified topology, setup and runbooks
detections/       # documented rules and test conditions
incidents/        # completed analyst investigation reports
evidence/         # sanitized, reviewed evidence only
~~~

## Investigation report template

1. Scenario and question
2. Scope, environment, and preconditions
3. Observed events and sanitized evidence
4. Timeline and relevant indicators
5. Assessment, alternative explanations, and confidence
6. Suggested response and next investigation step
7. Reproduction instructions and lessons learned

## Safety and evidence

All exercises are limited to systems I own or have explicit permission to use. No real credentials, personal identifiers, sensitive logs, or internal network details will be published. Findings and screenshots will only be added after hands-on validation.

Reference: [Wazuh documentation](https://documentation.wazuh.com/).
