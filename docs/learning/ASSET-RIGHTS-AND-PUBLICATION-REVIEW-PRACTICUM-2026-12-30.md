# Asset Rights and Publication Review Practicum

**Programme ID:** GAL-ARP-001  
**Domain authority:** Gallery — Creative Asset Governance  
**Status:** WORKING LEARNING DESIGN · SYNTHETIC CASES FIRST  
**Maintainer:** Gallery curator/steward (appointment not implied)  
**Review cadence:** After policy or workflow change and after each calibration exercise; otherwise annually.  
**Shared design contract:** [FELOH Subject Design & Knowledge Progression Standard](https://github.com/donfelohke/Black-Afrika/blob/main/docs/FELOH-SUBJECT-DESIGN-AND-KNOWLEDGE-PROGRESSION-STANDARD-2026-12-30.md)

## Purpose and boundary

Train a reviewer to assess whether an asset is sufficiently identified, sourced, rights-cleared, consented, contextualised and approved for a specific publication channel. Gallery supports all practices but is not a fifth practice, public CDN or automatic publication mechanism. Possession, generation, upload or repository merge never equals permission to publish.

## Learning outcomes

A learner should be able to:
- create a complete asset identity and provenance record;
- distinguish copyright/licence, permission, consent, attribution and cultural protocol;
- identify missing or conflicting rights evidence and keep status UNKNOWN/PENDING;
- trace originals, derivatives and transformations;
- make a channel-specific recommendation with explicit conditions;
- preserve the reviewer decision and escalation trail.

## Concepts

1. Asset identity, provenance and chain of custody.
2. Copyright, licence, permission, model/data terms and contractual restrictions.
3. Consent for people, voices, performances and personal information.
4. Cultural context, community protocols and restricted knowledge.
5. Integrity, metadata, checksums and derivative lineage.
6. Channel-specific publication scope, expiry, territory and withdrawal.
7. Independent approval and conflict-of-interest handling.

## Materials

Use the [Asset Manifest](../../ASSET-MANIFEST.md), [Asset Approval Workflow](../../ASSET-APPROVAL-WORKFLOW.md), [Asset State Model](../ASSET-STATE-MODEL.md), [Curation Policy](../CURATION-POLICY.md), and the shared [Licensing & Rights Matrix](https://github.com/donfelohke/Black-Afrika/blob/main/docs/LICENSING-AND-RIGHTS-MATRIX.md). Begin with synthetic records. Do not use real personal images, recordings, private messages or community-restricted material in training exercises unless the appropriate permission and training purpose have been explicitly approved.

## Tools

- Asset register with stable IDs and controlled status fields.
- File metadata inspector and cryptographic checksum utility.
- Version control for metadata, decisions and derivative lineage.
- Rights/consent evidence register with access controls.
- Channel checklist for website, social, print, archive and internal use.

Tools support evidence; they do not decide rights. Do not upload assets to external services merely to inspect them. Keep originals immutable and record derivative transformations.

## Guided practice

### Exercise 1 — Intake a synthetic asset

Create a fictional asset record with creator, source, date, format, checksum placeholder, intended project, channel and contact route. Mark unknown facts UNKNOWN rather than filling gaps by assumption.

**Output:** synthetic asset record.

### Exercise 2 — Rights and consent matrix

For the synthetic case, identify creator/owner, applicable licence or permission, attribution, people represented, consent scope, cultural restrictions, third-party material and evidence location. Separate copyright clearance from participant consent.

**Output:** rights/consent matrix and unresolved-issues list.

### Exercise 3 — Derivative lineage

Describe a hypothetical crop, edit, remix, transcription or format conversion. Link each derivative to its source, record who made it, what changed and whether the original metadata is preserved.

**Output:** lineage diagram and transformation log.

### Exercise 4 — Channel-specific decision

Record the canonical `publication_decision` value: `NOT_REVIEWED`, `PROPOSED`, `APPROVED`, `REJECTED` or `WITHDRAWN`. Record the separate `rights_consent` state: `UNKNOWN`, `PENDING`, `CLEARED`, `RESTRICTED`, `DENIED` or `NOT_APPLICABLE`. Keep an unresolved case in review with publication not approved; include evidence, rationale, expiry/review condition and escalation. A permission for one channel must not be generalised to every channel.

**Output:** completed review decision with conditions.

### Exercise 5 — Reviewer calibration

Two reviewers independently assess the same synthetic case, compare decisions and document the source of disagreement. Escalate unresolved legal, cultural or consent questions rather than inventing a rule.

**Output:** calibration record and policy-change proposal if needed.

## Assessment and review

A reviewer checks:
- identity and provenance fields are complete or explicitly unknown;
- rights, permission and consent are treated as separate questions;
- evidence supports the intended channel and scope;
- original and derivative relationships are traceable;
- cultural context and restrictions are considered;
- canonical lifecycle, rights/consent and publication states are recorded independently, with reviewer and decision date;
- unresolved issues are held or escalated;
- publication approval is explicit, human and channel-specific.

**Pass condition:** no critical rights, consent or provenance gap is concealed; any HOLD status remains unpublished. This practicum does not confer legal expertise or delegated approval authority.

## Progression

- **Curiosity:** inspect the asset lifecycle and learn the difference between rights, consent and publication approval.
- **Competence:** complete synthetic intake, clearance, lineage and review exercises.
- **Independent work:** assess real assets only under delegated authority, with documented escalation and audit trail.
- **Institutional continuity:** maintain reviewer calibration, policy updates, access control, retention, withdrawal and succession. This is a target until roles and operational resources are evidenced.

## Real-world application

Use this process before any image, audio, video, dataset, model, performance record or cultural artefact is published through a FELOH project. Website publication remains a separate channel decision; NAKEBUSEN's public site remains image-free unless its owner explicitly changes that rule and Gallery approves the exact asset/channel.

## Review record and open work

Each review records asset ID, source, checksum, creator, rights basis, consent evidence, cultural context, intended channel, reviewer, decision, conditions, expiry, escalation, derivative links and next review date. The first calibration exercise must use synthetic cases and be independently reviewed before the practicum is treated as validated.
