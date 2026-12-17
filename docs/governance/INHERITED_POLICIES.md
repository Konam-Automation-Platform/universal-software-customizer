# Inherited KONAM and KAP Policies

**Project:** Universal Software Customizer  
**Repository:** https://github.com/Konam-Automation-Platform/universal-software-customizer  
**Parent structure:** Konam Automation Platform (KAP)  
**Project status:** Foundation and guarded capabilities; verify current implementation and tests before each task.

This file records the policy inheritance chain. Parent repositories remain authoritative; this file does not duplicate their policy text or grant execution authority.

## Governance hierarchy

Applicable law, binding contracts and legal instruments take precedence where required, followed by KONAM parent governance, KAP structure governance and project-level implementation. Lower levels may add stricter controls but must not weaken higher-level requirements. Pause and escalate conflicts or uncertain authority.

## KONAM parent policies

| Policy ID | Authoritative source |
|---|---|
| KONAM-CHARTER-001 | [Group Charter](https://github.com/Konam-Solutions/konam/blob/main/governance/GROUP_CHARTER.md) |
| KONAM-POL-001 | [Global Principles](https://github.com/Konam-Solutions/konam/blob/main/governance/GLOBAL_PRINCIPLES.md) |
| KONAM-GOV-002 | [Policy Inheritance Model](https://github.com/Konam-Solutions/konam/blob/main/governance/POLICY_INHERITANCE_MODEL.md) |
| KONAM-POL-002 | [Group Governance Policy](https://github.com/Konam-Solutions/konam/blob/main/governance/GROUP_GOVERNANCE_POLICY.md) |
| KONAM-GOV-003 | [Delegation and Authority](https://github.com/Konam-Solutions/konam/blob/main/governance/DELEGATION_AND_AUTHORITY.md) |
| Register | [KONAM Policy Register](https://github.com/Konam-Solutions/konam/blob/main/governance/POLICY_REGISTER.md) |

## KAP structure policies

- [KAP Structure Governance](https://github.com/Konam-Automation-Platform/automation-business-control-centre/blob/main/docs/governance/STRUCTURE_GOVERNANCE.md)
- [KAP Inherited Policies](https://github.com/Konam-Automation-Platform/automation-business-control-centre/blob/main/docs/governance/INHERITED_POLICIES.md)

## Project-specific implementation

- **Purpose:** Framework for inspecting, rebranding, adapting, testing and building eligible open-source software into independently branded products.
- **Scope:** Inspection, licence evidence, customization planning, guarded adapters, isolated candidate integration, verification evidence, provenance and recovery. It is not a universal source-code converter or a means of removing third-party rights.
- **Data:** Source repositories, build outputs, licence notices, provenance, verification evidence and potentially sensitive code. Use synthetic fixtures for testing; protect private source and credentials.
- **Controls:** Preserve upstream copyright, licence, attribution and notices. Never remove authorship or rights evidence. Treat imported repositories and build scripts as untrusted. Keep execution isolated, use digest-pinned build images and explicit approval receipts, prohibit generic command execution, and require exact-tree evidence before accepting upstream synchronization. Do not claim USC executes project tests where it only validates supplied evidence.
- **Dependencies:** Depends on upstream Git repositories, supported technology adapters, isolated build runner, registry schemas and verifiable provenance. Report unsupported frameworks as unsupported.

## Maintenance and exceptions

Review these references when parent policies change. Record the versions reviewed and local evidence in `PROJECT_GOVERNANCE.md`. A project cannot waive law or higher-level policy. Exceptions require documented scope, rationale, risk treatment, compensating controls, authorized approval, expiry and review.

## Unassigned matters

Project owner, formal approval roles, standing agent permission level, financial thresholds and review cadence remain unassigned unless separately approved and recorded. Do not infer them from repository access or this document.


## KAP structure policies

This project also inherits the following KAP structure-level governance documents:

| Policy ID | Version | Authoritative source |
|---|---:|---|
| KAP-GOV-001 | 1.0 | [KAP Inherited Policies](https://github.com/Konam-Automation-Platform/automation-business-control-centre/blob/main/docs/governance/INHERITED_POLICIES.md) |
| KAP-GOV-002 | 1.0 | [KAP Structure Governance](https://github.com/Konam-Automation-Platform/automation-business-control-centre/blob/main/docs/governance/STRUCTURE_GOVERNANCE.md) |
