# Gallery Curation and Rights Policy

**Status:** Proposed operational policy for review. It does not itself approve any asset or ratify a wider FELOH policy.

## 1. Three independent decision dimensions

| Dimension | Allowed values | What it answers |
|---|---|---|
| Lifecycle | `INGESTED`, `UNDER_REVIEW`, `DECIDED`, `RETIRED` | Where is the asset in the repository workflow? |
| Rights and consent | `UNKNOWN`, `PENDING`, `CLEARED`, `RESTRICTED`, `DENIED`, `NOT_APPLICABLE` | Is there a documented basis for the proposed use? |
| Publication decision | `NOT_REVIEWED`, `PROPOSED`, `APPROVED`, `REJECTED`, `WITHDRAWN` | Has a named use on a named channel been explicitly decided? |

Asset class is separate descriptive metadata, e.g. `MASTER`, `DERIVATIVE`, `REFERENCE` or `DRAFT`. It is not a lifecycle or approval status.

## 2. Decision semantics

- **INGESTED:** bytes and a stable record have been admitted; no approval is implied.
- **UNDER_REVIEW:** provenance, integrity, rights, consent, context or intended use is being examined.
- **DECIDED:** a recorded decision exists for at least one specified use.
- **RETIRED:** no longer current; preserve provenance and prior decisions.
- **UNKNOWN / PENDING:** evidence is absent or incomplete. Do not infer clearance.
- **CLEARED:** evidence supports the specific proposed use, subject to licence, permission and consent scope.
- **RESTRICTED:** only stated uses are permitted; record exclusions and conditions.
- **DENIED:** the proposed use has no acceptable rights or consent basis.
- **APPROVED:** explicit human approval for the named asset, purpose, channel and conditions only.
- **WITHDRAWN:** a prior publication approval has been withdrawn; stop new publication and record remediation.

Rights clearance does not itself approve publication. Publication approval cannot cure missing rights or consent. Approval for one channel does not transfer to another.

## 3. Minimum decision record

Record stable asset ID/path, checksum where useful, asset class, master/derivative relationship, creator/source/date, rights holder/licence/permission, attribution, restrictions, consent evidence, intended purpose/channel/audience, both rights and publication states, reviewer, decision date, conditions, review/expiry date and prior decision history. Unknown facts must be labelled `UNKNOWN`.

## 4. Publication gate

Publication requires provenance, rights and required consent for the exact proposed use, accuracy/privacy/context review, and an explicit human decision for the named purpose and channel. Unknown, pending or denied evidence blocks publication where permission is required.

## 5. Channel-specific rules

- The public NAKEBUSEN website remains text-first and does not embed Gallery assets.
- Website, social, print, portfolio, internal and campaign uses require distinct decisions where rights or context differ.
- Generated imagery must not be represented as documentary evidence or genuine client work.
- Identifiable client, performer and founder imagery requires documented permission and consent.
- Historical or culturally sensitive material requires provenance and context review.

## 6. Preservation and withdrawal

Preserve original masters unchanged. Link derivatives to their source. On withdrawal, stop future publication, identify known copies/channels, record remediation and retain the historical decision trail.

## 7. Related controls

- [Asset State Model](ASSET-STATE-MODEL.md) defines vocabulary and transitions.
- [Asset Approval Workflow](../ASSET-APPROVAL-WORKFLOW.md) defines the review sequence.
- [Asset Manifest](../ASSET-MANIFEST.md) records asset-level facts and decisions.
- [Curation Queue](../CURATION-QUEUE.md) records proposals, not approvals.

This is proposed operational guidance. It does not grant rights, create consent or approve an asset.

## Subject design for curator training · 30 December 2026

The [FELOH Subject Design & Knowledge Progression Standard](https://github.com/donfelohke/Black-Afrika/blob/main/docs/FELOH-SUBJECT-DESIGN-AND-KNOWLEDGE-PROGRESSION-STANDARD-2026-12-30.md) applies to Gallery training materials, reviewer onboarding and curatorial procedures where knowledge or capability is being taught. Such a subject should connect concepts, source materials, review tools, supervised practice, reviewer assessment/calibration, real-world publication decisions and further references.

Do not force every asset record into a curriculum. Keep lifecycle, rights/consent and publication decision separate. A worked training example must demonstrate that ingestion does not imply clearance, that unknown/pending rights are not cleared, and that approval is specific to a proposed use and channel. Final decisions remain human, recorded and asset-specific. See the [portfolio application audit](https://github.com/donfelohke/Black-Afrika/blob/main/docs/FELOH-SUBJECT-DESIGN-PORTFOLIO-APPLICATION-AND-COMPLETENESS-AUDIT-2026-12-30.md) for sampled gaps.
