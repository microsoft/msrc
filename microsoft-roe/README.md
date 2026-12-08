# Microsoft Security Testing Rules of Engagement (RoE)
This skill provides a version of the Microsoft Security Testing Rules of Engagement (RoE) that is easier for agentic systems to discover, interpret, and follow.

The official RoE is available at: https://www.microsoft.com/en-us/msrc/pentest-rules-of-engagement

The official RoE remains the normative definition and definitive source of truth. If anything in this repository contradicts the official RoE, the official RoE takes precedence.


## Contents
- [Microsoft-RoE.md](Microsoft-RoE.md): Markdown operational digest of the official RoE.
- [Microsoft-RoE.json](Microsoft-RoE.json): Structured JSON operational digest of the official RoE.
- [Security-Testing-RoE.schema.json](Security-Testing-RoE.schema.json): JSON Schema for the Security Testing RoE operational-digest format.
- [SKILL.md](SKILL.md): Agent skill for applying the RoE.
- [AKV access-testing guide](references/akv-operations.md): Conditional and prohibited Key Vault and Managed HSM actions, with explicit Microsoft-owned target boundaries and separate owner-authorization requirements for other targets.
- [Storage access-testing guide](references/storage-operations.md): Table-defined conditional authorization for Microsoft-owned storage accounts; tester ownership or explicit prior owner permission required for non-Microsoft-owned Blob Storage or Data Lake resources, including customer-authorized testing.
- [Unexpected-data procedure](references/unexpected-data-procedure.md): Stopping, minimizing disclosure, reporting, and deletion duties.


## Security Testing RoE JSON format

The JSON digest uses a domain-specific format validated with [JSON Schema Draft 2020-12](https://json-schema.org/draft/2020-12). It is an agent-readable operational digest, not an executable authorization language or an ODRL implementation.

For LLM consumption, supply the digest, including its short `interpretation` legend; the full schema is for validation and need not be loaded into the prompt. The bundled JSON uses one rule per line and compact arrays/conditions to reduce tokens while remaining editable. Compact serialization at consumption can remove further whitespace without changing content.

### Document structure

- `$schema`: URI reference to the schema.
- `format_version`: `1.0`.
- `title`: Name of the RoE.
- `source`: Official `url`, digest `status`, and `precedence: "official-source"`.
- `scope`: Source-derived descriptions of `assets`, `testers`, and `activities`, with optional `excluded` assets/organizations and `excluded_reporting` guidance. Exclusions are not permission to test.
- `interpretation`: Short semantic legend covering cumulative rules, inheritance, exceptions, unknown checks, and duties.
- `rules`: A non-empty object grouping rules by modality. Each group has a non-empty `rules` array and optional shared `conditions`.
- `links`: Optional mapping from link IDs to destinations or related policies. Rule `links` and action `destination` values reference these IDs.

### Rule structure

Every rule has a stable `id`, unique across all groups. Its group's key supplies the modality:

| Kind | Meaning | Required content |
| --- | --- | --- |
| `prohibition` | The activity described by `text` is prohibited when the rule applies. | `text` |
| `obligation` | The listed applicable actions must be carried out. | `required_actions` |
| `permission` | The source explicitly permits the described activity, subject to all applicable rules. | `text` |
| `encouragement` | The source encourages the described activity; this is not a permission or an exemption. | `text` |
| `context` | Related terms, consequences, or other information; not an authorization decision. | `text` |


`text` contains source-derived activity or contextual wording once. It may describe several activities; the modality applies to each. Optional fields express distinct qualifications without repeating the complete rule:

- `conditions`: Additional member conditions, combined with any group conditions using AND.
- `exceptions`: Source-stated exceptions to this rule only; they do not grant permission or override another rule.
- `trigger`: The event activating the rule, in addition to group and member conditions.
- `required_actions`: All applicable duties, including duties attached to permitted or encouraged activities. Each contains `action` and optionally source-stated `timing`, an additional `when` condition, or a `destination` link ID.
- `examples`: Non-exhaustive illustrations, distinct from the activities governed by the rule.
- `links`: IDs for related guidance or policies.

Obligations use `required_actions`, not `text`. Prohibitions cannot carry required actions; context rules cannot carry required actions or exceptions. Only permission and encouragement rules can attach required actions to activity text.

### Conditions and interpretation

A condition is either a non-empty string or an object containing exactly one operator:

- `"Source-derived condition."`: An agent-readable check, not executable code.
- `{"all": [...]}`: Every child condition must hold.
- `{"any": [...]}`: At least one child condition must hold.
- `{"not": {...}}`: Negation of one child condition.

Groups must be non-empty and can nest. For example, the storage testing permission requires both Microsoft ownership and compliance with the guide and all other applicable rules:

```json
{
  "all": [
    "The storage account is owned by Microsoft.",
    "Every applicable condition in references/storage-operations.md and all other applicable RoE rules are met."
  ]
}
```

An unresolved check is unknown, not false; negating an unknown check does not establish a fact. For example, `account-marker` requires both the group's ownership/authorization condition and its local "MSOBB is possible" condition. A local condition never replaces the group's condition.

A rule with no group/member conditions or trigger has no additional applicability restriction beyond document scope. An omitted exception supplies no exception; omitted timing supplies no new deadline.

All applicable rules must be considered together. Neither group, rule, nor required-action order establishes priority, additional timing, or sequencing. Required actions attached to an encouragement or permission apply when that activity is undertaken; they are not optional advice. Their `when` checks add action-specific conditions. Triggered duties, such as stopping upon successful container breakout, remain applicable after the event and are not erased by ceasing the activity.

The digest is not an exhaustive allowlist and defines no default allow/deny decision. Preserve qualitative source wording such as "excessive traffic", and preserve both source statements about vulnerability leverage limits without inventing a threshold or resolving them into a new allowance. Follow the separate [agent workflow](SKILL.md) for unresolved facts or material ambiguity.

### Validation

From the directory containing this README, with the Python `jsonschema[format]` package available in your development environment, run:

```powershell
python -c "import json; from jsonschema import Draft202012Validator, FormatChecker; schema = json.load(open('Security-Testing-RoE.schema.json', encoding='utf-8')); digest = json.load(open('Microsoft-RoE.json', encoding='utf-8')); Draft202012Validator.check_schema(schema); Draft202012Validator(schema, format_checker=FormatChecker(['uri', 'uri-reference'])).validate(digest); print('Schema and digest are valid')"
```

Schema validation checks structure, supported rule kinds, condition shapes, and URI formats. This command explicitly requires URI-checking support rather than silently skipping unavailable format checks. It cannot establish source fidelity, resolve natural-language checks, verify unique rule IDs across different rule objects, or ensure that referenced link IDs exist; those require separate checks.