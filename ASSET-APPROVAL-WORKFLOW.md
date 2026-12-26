# Gallery Asset Approval Workflow

**Status:** Proposed operational workflow.  
**Core rule:** Presence in a repository is not rights clearance or publication approval.

## 1. Record the asset

Create a stable asset ID and record repository path, checksum where useful, format, dimensions/duration, creator, source, acquisition date, intended project and asset class. Preserve the original master unchanged.

Asset class is descriptive metadata, not approval status:
- `MASTER` — preserved original or canonical source.
- `DERIVATIVE` — export, crop or transformation linked to a master.
- `REFERENCE` — comparative or contextual material; not presumed owned.
- `DRAFT` — work in progress.

## 2. Track three separate states

- **Lifecycle:** `INGESTED`, `UNDER_REVIEW`, `DECIDED`, `RETIRED`.
- **Rights and consent:** `UNKNOWN`, `PENDING`, `CLEARED`, `RESTRICTED`, `DENIED`, `NOT_APPLICABLE`.
- **Publication decision:** `NOT_REVIEWED`, `PROPOSED`, `APPROVED`, `REJECTED`, `WITHDRAWN`.

Do not collapse these into one status. Rights clearance does not itself approve publication. Approval applies only to a named purpose and channel, with reviewer, date, conditions and review/expiry date recorded. See [Asset State Model](docs/ASSET-STATE-MODEL.md) and [Curation Policy](docs/CURATION-POLICY.md).

## 3. Review sequence

1. **Integrity:** confirm intended original, file identity, format, dimensions, quality and metadata.
2. **Provenance:** identify creator, source, rights holder and acquisition basis; mark unknowns explicitly.
3. **Rights:** inspect licence or written permission for the exact proposed use.
4. **Consent and privacy:** verify permissions for identifiable people, client work, performance, voice or personal data.
5. **Context:** check accuracy, cultural/editorial context, attribution, audience and channel.
6. **Decision:** an authorised human records approve/reject/restrict/withdraw, with scope and conditions.
7. **Release:** publish only the approved derivative to the approved channel; preserve the master and decision trail.
8. **Review:** revisit approvals at expiry, material context change, rights change or withdrawal request.

Unknown or pending evidence blocks publication where rights or consent are required. Never infer permission from possession, public availability, generation or a successful CI run.

## 4. WARENA Flying-Wolf

The Flying-Wolf is intended to represent the WARENA system, not only one product. Treat the design direction as a brief until the original master artwork is located and verified. Preserve the master, record provenance, create labelled derivatives, test small-size legibility and record reviewer, decision, export settings and checksums. Do not label generated references as the canonical original.

## 5. Whole-ecosystem crest and signature

Preserve a full master for documentation and a simplified, geometry-consistent avatar derivative for small contexts. Each derivative needs its own provenance link and channel-specific approval.

## 6. Website restriction

The public website policy prohibits embedding graphics. Do not add inline images, SVG, CSS image backgrounds, video or graphic favicons to the webpage. A curated Gallery does not override this restriction.

## 7. Approval record checklist

- [ ] Stable asset ID, source and provenance recorded.
- [ ] Master/derivative/reference classification recorded.
- [ ] Rights holder and licence/permission verified for intended use.
- [ ] Consent and privacy checked where relevant.
- [ ] Purpose, audience and channel named.
- [ ] Human decision, reviewer and date recorded.
- [ ] Conditions and review/expiry date recorded.
- [ ] Derivative linked to unchanged master.
- [ ] Website text-only restriction preserved.
- [ ] Manifest updated without erasing prior decisions.

**A generated reference is not the canonical original. A merged pull request is not publication approval.**
