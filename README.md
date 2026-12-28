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
