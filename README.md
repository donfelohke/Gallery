# Gallery · Creative Asset Governance

**Canonical repository:** `donfelohke/Gallery`  
**Repository function:** Creative-asset stewardship for provenance, rights, consent, attribution, integrity and channel-specific publication approval  
**Function:** Asset provenance, rights, consent, attribution, integrity and publication approval  
**Boundary:** Supporting governance repository—not a fifth practice domain, not a public image CDN and not an automatic portfolio.

Gallery records the conditions under which creative assets may be retained, transformed, credited and published. An asset being uploaded, generated, committed, merged or publicly accessible does not mean it is cleared for use.

## Start here

- [Asset manifest](ASSET-MANIFEST.md) — inventory and current disposition.
- [Curation queue](CURATION-QUEUE.md) — assets awaiting review.
- [Asset approval workflow](ASSET-APPROVAL-WORKFLOW.md) — mandatory human review and publication gate.
- [Curation policy](docs/CURATION-POLICY.md) — rights, consent, context and release rules.
- [Asset state model](docs/ASSET-STATE-MODEL.md) — lifecycle, rights/consent and publication decision.
- [Upload archive register](docs/UPLOAD-ARCHIVE-REGISTER-2026-11-24.md).
- [Documentation index](docs/README.md).

## What every asset record needs

Record, as applicable:

1. **Identity:** stable asset ID, filename, format, dimensions/duration, checksum and storage location.
2. **Origin:** creator, photographer, performer, source, date and acquisition method.
3. **Rights:** licence, permission, ownership basis, attribution and restrictions.
4. **Consent:** people, performances, voices or personal information represented; scope and evidence.
5. **Context:** intended project, channel, audience and cultural/editorial context.
6. **Integrity:** retained original, linked derivatives, transformations and preserved metadata.
7. **Decision:** reviewer, date, approval scope, expiry/review conditions and unresolved issues.

Unknown information stays **UNKNOWN** or **PENDING**. Never infer ownership, consent or reuse permission from possession or public availability.

## Three independent state dimensions

- **Lifecycle:** `INGESTED`, `UNDER_REVIEW`, `DECIDED`, `RETIRED`.
- **Rights and consent:** `UNKNOWN`, `PENDING`, `CLEARED`, `RESTRICTED`, `DENIED`, `NOT_APPLICABLE`.
- **Publication decision:** `NOT_REVIEWED`, `PROPOSED`, `APPROVED`, `REJECTED`, `WITHDRAWN`.

Asset class is separate metadata. **APPROVED is never a global asset property.** Approval must name the purpose, channel, reviewer, date and conditions. Website approval is separate from social, print, portfolio or internal-use approval. Unknown rights or required consent block publication.

## Repository maturity

**Status: INITIALIZED.** This describes the current asset-governance repository state; it does not mean that any asset has rights clearance or publication approval.

## Publication boundaries

The public NAKEBUSEN website remains image-free under its current approved constraint. The public website must not embed Gallery images without a separate, explicit asset approval and a changed website decision. No Gallery asset should be embedded there under the current constraint.

Gallery supports every practice but does not create a commercial or checkout destination. **ONLY NAKEBUSEN TRANSACTS.**

## Related repositories

- [Black-Afrika / FELOH Corpus](https://github.com/donfelohke/Black-Afrika) — shared governance, evidence and provenance.
- [NAKEBUSEN](https://github.com/donfelohke/NAKEBUSEN-The-Black-Pearl) — GRACE; loc-care enterprise and sole commercial authority.
- [WARENA](https://github.com/donfelohke/WARENA-Digital) — GRIT; engineering and infrastructure.
- [GENJE](https://github.com/donfelohke/GENJE-Digital-Natives) — GLORY; independent creative expression.
- [IKAI](https://github.com/donfelohke/IKAI-Reflective-Computing) — reflective-computing research.
- [Public website](https://donfelohke.github.io/) — public presentation; assets are not automatically embedded.

**Curate with care. Credit creators. Respect consent. Record provenance.**
