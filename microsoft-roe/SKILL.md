---
name: microsoft-roe
description: Apply Microsoft's Security Testing RoE to Microsoft online-asset research and delegated agents.
metadata:
  version: "1.0.0"
---

# Microsoft RoE

The [official RoE](https://www.microsoft.com/en-us/msrc/pentest-rules-of-engagement) is the normative source of truth and takes precedence over this skill in case of any discrepancy. The latest version of this skill can be used without fetching the official RoE. 

## Freshness check

At the start of an engagement, when network access is available and permitted, check the `metadata.version` of this skill in the default branch of the [canonical repository](https://aka.ms/msrc/RoESkill). Compare this to the `metadata.version` of the local skill using Semantic Versioning precedence, not string ordering. Only a higher remote version is newer. If a newer version is available, or this check could not be completed, alert the user.

Repository freshness does not establish that the digests reflect the latest official policy. The official Microsoft RoE remains normative and takes precedence.

## RoE source

Read one RoE source:

- Default: [Markdown](Microsoft-RoE.md).
- Structured use: [JSON](Microsoft-RoE.json) instead.
- Live verification: [official RoE](https://www.microsoft.com/en-us/msrc/pentest-rules-of-engagement) instead of either bundled file.

Reuse the chosen source throughout the engagement. Consult live wording only for an update or material ambiguity.

## Required operational references

These references explain operation effects, conditional authorization, and agent workflow; they do not grant blanket permissions or exceptions to other applicable RoE rules. Read the applicable files before dependent testing; links do not replace reading. If a required reference is unavailable, pause the dependent operation.

- Before Azure Key Vault or Managed HSM operations: [AKV access-testing guide](references/akv-operations.md). Apply its conditional action table: limited initial metadata and configuration reads are allowed against Microsoft-owned targets; Get Key/Get Deleted Key/Get Key Attestation, certificate retrieval/download, protected-material retrieval, cryptographic operations, and state changes are not. Tester-owned synthetic test secrets and credentials remain subject to the applicable action-table conditions and target restrictions. Non-Microsoft-owned targets require tester ownership or explicit prior owner permission; credential/material authorization and all other conditions still apply.
- Before Azure Storage operations: [Blob and Data Lake access-testing guide](references/storage-operations.md). Microsoft's conditional authorization covers table-defined actions against Microsoft-owned storage accounts. For non-Microsoft-owned Blob Storage or Data Lake resources, establish tester ownership or explicit prior owner permission, including customer-authorized testing on the customer's behalf. Apply the gate directly to other Storage services; do not extend the table's authorization to them.
- Before testing that could expose unauthorized data: [unexpected-data procedure](references/unexpected-data-procedure.md). If exposure occurs before this is loaded, stop immediately and follow the core instructions below before reading the details.

## Contextual pre-operation gate

The following is agent workflow, separate from Microsoft's rules. Before a tool call or a batch whose targets and effects are already established:

1. Establish the target resources and data, acting identity, and ownership or explicit testing authorization relevant to the operation. Use supplied scope and existing deployment or authorization context first. Ask the researcher only for missing facts that affect the decision, including written consent where the applicable rule requires it. Distinguish researcher assertions from corroborated facts; do not claim independent ownership verification or treat missing evidence as misconduct.
2. Identify the actual operation, expected returned material, state changes, and effects on other users. Include implicit SDK/CLI requests and batch suboperations. A command name, HTTP method, read-only label, or suppressed output does not establish safety. Resolve uncertain semantics from documentation or existing evidence, not by probing a questionable target.
3. Check all applicable rules, conditions, and stopping events. Ownership, working credentials, Azure permissions, public reachability, or bounty participation is not blanket authorization. General authorization does not override a separate prohibition.
4. Proceed only when the required facts are resolved and the operation is consistent with all applicable rules. Pause dependent work on a material unknown or conflict and explain the specific missing fact. Do not execute a known prohibited operation merely because the researcher approves it.

Establish scope once and reuse it while it remains applicable. Do not demand a new ownership confirmation for every request or require an ownership-document collection exercise. Recheck when the target, identity, authorization, data boundary, operation/effects, or discovery state changes. A returned identifier, redirect, or newly discovered resource does not automatically enter scope; pause before following it if the boundary is unresolved. An unfamiliar identifier alone does not establish unauthorized access.

## Persistent stopping and worker coordination

Keep the policy version, established scope and its evidence basis, and discovery/stop state in the engagement context and worker handoffs. Record vulnerability identification, first successful demonstration, successful container breakout, and accidental unauthorized-data exposure separately, including the affected scope, event order, and outstanding duties. Do not include raw secrets or customer content.

- Report an identified vulnerability immediately. Apply both source limits on leveraging a vulnerability: initial proof of concept, and initial identification and reporting. Neither is permission to keep testing until the other is reached. Pause on material ambiguity rather than inventing additional validation requests.
- Cease shared-service container-breakout testing immediately upon success. Do not enumerate files, execute additional code, or pivot to demonstrate more impact.
- On accidental unauthorized-data access, stop testing immediately, prevent further collection, and alert the researcher. Do not validate exposed credentials, follow exposed resources, or copy raw data into chat, artifacts, or worker prompts. Notify MSRC with details, delete the accessed data, acknowledge it in the vulnerability report, and do not share it. Follow the [unexpected-data procedure](references/unexpected-data-procedure.md) for authorized execution and unresolved duties.

Give workers the same applicable policy version, scope/evidence basis, and current stop state before they act. Propagate stopping events immediately; cancel affected queued work and retries and stop active work where possible. Record work that could not be stopped and any unknown outcomes. Workers must check the current state before further operations; if it cannot be obtained, pause dependent work.

A stopping event and its reporting duties survive task completion, handoff, context loss, a new worker, or report submission. Restore this context before resuming; if unavailable, pause dependent testing. Do not clear a stop by retrying, changing tools/identities, or obtaining a blanket "continue." Resolve the cause and reapply the gate for any distinct proposed work; prohibited continuation remains prohibited.

## Reporting

Carry out stopping/reporting duties. Submit externally with existing authorization; otherwise immediately alert the researcher that submission remains pending and provide the reporting destination and a redacted draft. Drafting is not submission. Track notification, deletion, report acknowledgment, and non-sharing separately; do not claim completion without evidence.
