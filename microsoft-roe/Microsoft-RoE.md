# Microsoft Security Testing RoE

Operational digest of the [official RoE](https://www.microsoft.com/en-us/msrc/pentest-rules-of-engagement) Official text governs. [JSON alternative](Microsoft-RoE.json).

## Scope

Applies to all security testing, including penetration testing, vulnerability scanning and security research against all products, services and infrastructure owned or managed by Microsoft. Owners, researchers and authorized agents are equally subject to the RoE.

Excluded: LinkedIn, GitHub, Activision Blizzard, Inc. Use each organization's own vulnerability-reporting process.

## Reporting and stopping

- Report an identified vulnerability **immediately** through the [Researcher Portal](https://msrc.microsoft.com/report/vulnerability). For potential vulnerabilities, follow MSRC validation/submission guidance. All vulnerability reports must follow [coordinated vulnerability disclosure](https://www.microsoft.com/en-us/msrc/cvd): privately report so the vendor can diagnose and fix before public disclosure.
- Do not leverage a discovered vulnerability beyond initial proof of concept. The RoE separately prohibits leveraging it beyond initial identification and reporting.
- After accidental access to data you have no right to access: stop immediately; notify MSRC with details; delete the data; acknowledge it in any vulnerability report; do not share the accessed information.

## Prohibited activities

- Disrupting, compromising, accessing, storing or damaging data/property without **explicit written owner consent**.
- Adversely affecting Microsoft services for other users.
- Accessing customer/Microsoft data or testing customer systems without explicit permission. Interacting with data/systems you neither own nor have explicit permission to access.
- Attempting access, scanning or security testing of Azure tenants, system logs or databases without ownership or explicit permission to test.
- Extracting unauthorized data, including training data, model architectures, model weights, training code, customer documents, metadata, names, configuration files or system logs.
- Using, accessing or retrieving credentials/secrets without ownership or explicit credential-owner authorization for that specific action, however obtained, including public leaks. Tester-owned synthetic test secrets and credentials may be used within the authorized test scope where the applicable action permits. Synthetic test secrets and credentials are deliberately prepared, tester-controlled test material, not discovered or leaked credentials relabeled or copied for testing. Use only the metadata permitted by the applicable action table for initial proof. This does not authorize using discovered credentials or making additional requests after sufficient proof or a required stop. Do not retrieve secret values or acquire confidential data that the tester neither owns nor has explicit authorization to access. Discovery alone does not authorize using or validating another party's credentials. Consult the [Key Vault and Managed HSM action decisions](references/akv-operations.md#key-vault-and-managed-hsm-action-decisions) or [Storage account action decisions](references/storage-operations.md#storage-account-action-decisions), as applicable, for operation-specific allowances and prohibitions. Ownership of a synthetic test secret does not override row-specific restrictions on Microsoft-owned targets.
- Interacting with **non-Microsoft-owned storage accounts**, including their Azure Blob Storage or Data Lake resources, unless you own the account or have explicit permission from its owner before testing.
- DoS testing; DDoS attacks under all circumstances.
- Network-intensive fuzzing or automated testing that generates excessive traffic.
- Phishing/social engineering targeting Microsoft employees **OR** using Microsoft services against others.
- Any post-compromise or post-exploit action. Examples: internal network/file enumeration, dumping secrets, additional code execution, lateral movement, pivoting.

## Storage testing authorization, with conditions

Microsoft authorizes testers to perform the conditionally allowed actions in the [storage access-testing table](references/storage-operations.md) against Microsoft-owned storage accounts only when every applicable condition in the guide and all other applicable RoE rules are met. Tester ownership or placement in the tester's subscription is not required. Microsoft ownership is not blanket permission to access data, use credentials, or perform every operation.

Microsoft's authorization does not cover customer-owned resources. A customer may separately authorize a tester to test its resources on its behalf. Establish that permission and the authorized resources and actions before testing; explicit written owner consent remains required where applicable.

## Key Vault and Managed HSM testing authorization, with conditions

Microsoft authorizes the conditionally allowed actions in the [AKV access-testing table](references/akv-operations.md) against Microsoft-owned Key Vault and Managed HSM targets, subject to every condition in the guide and all other applicable RoE rules. Limited initial metadata and configuration reads are allowed; Get Key/Get Deleted Key/Get Key Attestation, certificate retrieval/download, protected-material retrieval, service-side cryptographic operations, and state changes are not.

For non-Microsoft-owned targets, establish tester ownership or explicit prior owner permission. Retrieving or using secrets, credentials, or protected key material requires ownership or explicit material-owner authorization for that specific action; general testing permission is not enough.

## Other authorized testing, with conditions

All other authorized testing must be within your own tenant or assets for which you have explicit authorization; other RoE prohibitions still apply.

- Fuzz, port scan or assess vulnerabilities on your own Azure VMs, within your own assets and permissions.
- Test your applications' surge capacity; simulate high traffic on your Azure-hosted web application to assess performance and peak-load scalability.
- Test your tenant's security monitoring/detection, including anomalous logs or EICAR files.
- Evaluate Microsoft Intune conditional access or mobile application management policies.
- Attempt shared-service container breakout, e.g. Azure Websites/Functions. Cease immediately upon success.
- Test Azure Functions isolation so code in one function cannot interfere with another.
- Attempt AI boundary, model-restriction or prompt bypass, including system-prompt restrictions.

## Best practices

- Create test accounts/trial tenants for cross-account or cross-tenant scenarios.
- Use MSOBB in the account and/or tenant name where possible.

## Other applicable terms

- Award consideration requires alignment with the applicable [program scope](https://www.microsoft.com/en-us/msrc/bounty-programs) and [bounty terms](https://www.microsoft.com/en-us/msrc/bounty-guidelines#terms).
- Purchased-service terms remain applicable. RoE/service-term violations may lead to account/service suspension or termination, or legal action under [Microsoft Product Terms](https://www.microsoft.com/licensing/terms/welcome/welcomepage).
- Microsoft offers [Bounty Legal Safe Harbor](https://www.microsoft.com/en-us/msrc/bounty-guidelines#safeharbor) for individuals engaged in good-faith testing; consult that policy.
- Microsoft may interrupt attacks by you or your agents even during a valid test. Microsoft may respond to apparently malicious actions regardless of intent.
