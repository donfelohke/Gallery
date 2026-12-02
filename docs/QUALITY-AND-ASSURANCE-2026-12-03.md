# Gallery — asset rights, provenance and publication assurance

**Review date:** 2026-12-03  
**Role:** governed creative and research asset archive. A repository presence is not permission to publish.

## Asset lifecycle

Every asset should move through explicit states:

1. Received — original file preserved; source recorded.
2. Quarantined — not publicly exposed while rights or safety are unresolved.
3. Reviewed — creator, rights, consent, context and technical integrity assessed.
4. Approved — named reviewer and permitted use recorded.
5. Published — only the approved derivative and metadata are exposed.
6. Restricted or withdrawn — access and distribution adjusted with an audit record.
7. Archived — preservation copy retained under the applicable rights and retention rules.

## Required metadata

Record asset ID, original filename, creator/author, source URL or transfer context, capture date if known, rights holder, licence or permission evidence, consent scope, permitted channels, attribution text, restrictions, derivative relationships, checksum, reviewer, decision date and current status.

Unknown rights must remain unknown; do not infer permission from public availability. Keep participant consent separate from copyright ownership.

## Design and presentation

Use curated collections with clear titles, descriptive captions, accessible text alternatives, consistent aspect ratios and contextual attribution. Avoid decorative metadata that obscures the creator or source. Do not publish sensitive location, personal details or identifying material beyond the approved scope.

## Automation and quality checks

Automate required metadata, valid status values, checksum presence, manifest consistency, duplicate detection and broken local references. Human review remains mandatory for rights, consent, cultural context and publication suitability. CI passing does not grant permission.

## Release gate

No asset is publishable unless rights and consent are documented, permitted use matches the destination, attribution is present, derivatives are traceable, and the named approval record exists. Preserve source originals and record any crop, retouch, colour change, compression or AI-assisted transformation.
