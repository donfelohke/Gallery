# Gallery Asset State Model

**Status:** Proposed operational schema for review. It does not itself clear rights, grant consent or approve publication.

## Why the model is multidimensional

A single status field cannot accurately represent whether a file has been ingested, whether a proposed use is lawful and consented, and whether a specific channel has approved publication. These are independent questions.

## Canonical fields

| Field | Type | Required values / format |
|---|---|---|
| `asset_id` | identifier | Stable, unique ID |
| `path` | path | Repository-relative source path |
| `asset_class` | classification | `MASTER`, `DERIVATIVE`, `REFERENCE`, `DRAFT` |
| `lifecycle` | state | `INGESTED`, `UNDER_REVIEW`, `DECIDED`, `RETIRED` |
| `rights_consent` | state | `UNKNOWN`, `PENDING`, `CLEARED`, `RESTRICTED`, `DENIED`, `NOT_APPLICABLE` |
| `publication_decision` | state | `NOT_REVIEWED`, `PROPOSED`, `APPROVED`, `REJECTED`, `WITHDRAWN` |
| `purpose` | text | Exact intended use |
| `channel` | text | Named destination |
| `reviewer` | identity | Human decision-maker |
| `decision_date` | date | ISO 8601 date |
| `conditions` | text/list | Scope, exclusions and attribution |
| `review_due` | date/null | Review or expiry date |
| `evidence` | references | Provenance, rights, consent and review records |

## Transition rules

1. New material enters as `INGESTED`, rights `UNKNOWN`, publication `NOT_REVIEWED` unless documented evidence supports another initial value.
2. Review begins by moving lifecycle to `UNDER_REVIEW`; this does not change rights or publication decisions automatically.
3. Rights may move from `UNKNOWN` or `PENDING` to `CLEARED`, `RESTRICTED` or `DENIED` only when evidence is recorded.
4. Publication may become `APPROVED` only when rights/consent is adequate and a human approves the exact purpose and channel.
5. A new channel or materially changed purpose requires a new publication decision.
6. Withdrawal changes the relevant publication decision to `WITHDRAWN`; stop future publication and record remediation.
7. Retirement preserves all prior decisions and provenance.

## Invariants

- Asset class is never a substitute for lifecycle, rights or publication state.
- `CLEARED` does not mean `APPROVED`.
- `APPROVED` without named purpose, channel, reviewer and date is invalid.
- `UNKNOWN`, `PENDING` or `DENIED` rights block uses that require permission.
- Approval is scoped, revocable and time-aware.
- Masters remain unchanged; derivatives link to their source.
- Possession, generation, commit, merge or public availability do not establish ownership, consent or approval.

## Example record

```yaml
asset_id: EXAMPLE-001
path: assets/example-master.svg
asset_class: MASTER
lifecycle: UNDER_REVIEW
rights_consent: UNKNOWN
publication_decision: NOT_REVIEWED
purpose: null
channel: null
reviewer: null
decision_date: null
conditions: []
review_due: null
evidence: []
```

Illustrative only; not a real asset record.

## Relationship to other controls

- [Curation Policy](CURATION-POLICY.md)
- [Approval Workflow](../ASSET-APPROVAL-WORKFLOW.md)
- [Asset Manifest](../ASSET-MANIFEST.md)
- [Curation Queue](../CURATION-QUEUE.md)
