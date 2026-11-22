# Backend docs v1.2: amendment backlog

Purpose: corrections and additions the backend implementation found while the v1.1 docs were still the source of truth.
**Nothing here changes v1.1.** Whoever prepares v1.2 applies each item below to the named document, then marks it done.
Items are written so an agent can apply them without more context: file, section, exact current text, exact new text, reason.

Status values: `OPEN` (not applied), `APPLIED in v1.2`, `DECLINED` (with reason).
Raised by: Backend B, 22 Nov 2026. Decision owner for each item is named; until they confirm, the implementation follows the "Implemented as" line.

---

## A-01 Idempotency error codes missing from the error catalogue

- **Status:** OPEN. **Decision owner:** backend lead (codes are API contract, Blueprint §9.7).
- **Document:** `backend/GigsHive_Backend_Engineering_Blueprint_v1_1.md`, §9.7 Error Handling and §9.8 Idempotency.
- **Gap:** §9.8 says a repeat with the same key and a different body "returns 409" but names no code, and does not say what happens when the header is missing, malformed, or the original request is still running. §9.7 lists only example codes, none for idempotency. The frontend treats codes as the contract (START_HERE), so these need names.
- **Implemented as (GH-006, merged):**

| HTTP | Code | When |
|---|---|---|
| 400 | `IDEMPOTENCY_KEY_INVALID` | Header missing on a route that requires it, empty, or not matching the allowed key pattern. |
| 409 | `IDEMPOTENCY_KEY_REUSED` | Same key (same user and same method + path) with a different request body. |
| 409 | `IDEMPOTENCY_REQUEST_IN_PROGRESS` | Same key while the first request is still being processed (lock older than 60 s can be taken over). |

- **Change to make in §9.7:** in the 400 row add `IDEMPOTENCY_KEY_INVALID` to the example codes; in the 409 row add `IDEMPOTENCY_KEY_REUSED, IDEMPOTENCY_REQUEST_IN_PROGRESS`.
- **Change to make in §9.8:** append: "Key scope is the user plus method and path. The body is compared by a SHA-256 of its canonical JSON. Only 2xx responses are stored, for 24 hours. Missing or malformed key: 400 `IDEMPOTENCY_KEY_INVALID`. Same key, different body: 409 `IDEMPOTENCY_KEY_REUSED`. Same key still in flight: 409 `IDEMPOTENCY_REQUEST_IN_PROGRESS`. A replayed response is returned with the original status and body."
- **Also update:** `ARCHITECTURE_DECISIONS.md` D10 (add the three codes by reference to §9.8); frontend Blueprint line 703 (client behaviour: on `IDEMPOTENCY_REQUEST_IN_PROGRESS` retry with the same key after a short delay; on `IDEMPOTENCY_KEY_REUSED` generate a new key only if the user changed the request).
- **Rule if the lead renames a code:** the exception classes live in `app/Shared/Exceptions/Idempotency*.php` (one string each) and tests assert the codes. Codes must not change within a version, so decide before v1.1 clients ship.

## A-02 `APPLICATION_ATTACHMENT` missing from the media.collection enum row

- **Status:** OPEN. **Decision owner:** schema owner. No migration needed (the column is `string(30)`, not a database enum).
- **Document:** `backend/GigsHive_DB_Design_Documentation_v1_1.md`, §3.9 Media table (around line 424 to 436).
- **Gap:** the document is inconsistent with itself.
  - The `owner_id` row's Notes column contains the list of collections (a copy and paste slip). It should describe the owner id.
  - The `collection` row lists eight collections and omits `APPLICATION_ATTACHMENT`, although the changelog, §2.24, the proposal section (line 543), Appendix enums, the Blueprint and both frontend docs all include it. Nine values is correct.
- **Change:**
  - `owner_id` Notes: replace with "ULID of the owning record. Resolved through `owner_type`; no foreign key because the owner table varies."
  - `collection` Notes: replace with "AVATAR, COVER, PORTFOLIO, KYC_DOCUMENT, JOB_ATTACHMENT, APPLICATION_ATTACHMENT, DELIVERABLE, DISPUTE_EVIDENCE, MESSAGE_ATTACHMENT."
- **Implemented as:** `MediaCollection` enum has all nine values and the GH-019 migration has no enum constraint, so code and schema already match the intended nine.

## A-03 Attachment limits still worded "proposed" after being decided

- **Status:** OPEN. **Decision owner:** product owner (decision already recorded as OI-16).
- **Documents:** DB Design §3.12 proposals notes (line ~543, "Proposed limit: 5 files per proposal"); Blueprint BR-18 ("proposed limits, configurable").
- **Gap:** OI-16 in both documents says "Decided: ... 5 files of 10 MB, 5 portfolio samples", but the rule text still says "proposed". Readers cannot tell whether the numbers are final.
- **Change:** replace "Proposed limit: 5 files per proposal" with "Limit: 5 files per proposal, 10 MB each (configuration keys `MAX_APPLICATION_FILES`, `MAX_APPLICATION_FILE_MB`)". In BR-18 replace "(proposed limits, configurable)" with "(decided in OI-16; configurable)". Add `MAX_APPLICATION_FILE_MB` (default 10) to the Blueprint configuration table next to `MAX_APPLICATION_FILES` (line ~921); the seeder already has both keys.
- **Also resolve:** the frontend docs give planning defaults of images up to 5 MB and documents up to 10 MB (frontend Blueprint line 535), which differ from the single 10 MB limit above. Decide one rule, for example "10 MB for any allowed type", and update the frontend note.

## A-04 Media module behaviours not written down (add as new Blueprint §6.6 subsections)

- **Status:** OPEN. **Decision owner:** backend lead. These are defaults chosen in GH-021; v1.2 should either adopt or replace them.
- **Document:** `backend/GigsHive_Backend_Engineering_Blueprint_v1_1.md`, §6.6 Media and §7.8.
- **Gap:** the Blueprint fixes the principles (MIME by content, generated keys, short-lived signed URLs, soft delete with background cleanup) but not the numbers or the owner mechanism.
- **Proposed text (defaults used by the implementation):**
  - Signed URL lifetime 5 minutes, not stored by clients.
  - Hard deletion of the stored file 7 days after soft delete, by a scheduled job.
  - Allowed types per collection: AVATAR and COVER JPEG, PNG, WebP; PORTFOLIO, JOB_ATTACHMENT, APPLICATION_ATTACHMENT those plus PDF; KYC_DOCUMENT JPEG, PNG, PDF. Other collections to be set when their tickets land.
  - Owner types are registered by their modules at boot through a Media interface (alias, authorisation check). Media never imports another module's model.
  - Virus scanning: not in the MVP; a seam is left for it.
- **Also add:** the missing endpoint `GET /media/{id}/signed-url` to the §9.9 catalogue if it is not there yet (GH-078).

## A-05 Housekeeping for v1.2

- Revision history rows in all three backend documents, and the Appendix A cross-reference tables, need a "1.2" line listing A-01 to A-04.
- `.docx` copies sit beside the `.md` files. Regenerate them from the `.md` after the edits so they do not drift.

---

## How to apply (for an agent)

1. Read this file top to bottom. Do not apply an item whose decision owner has not confirmed; leave it `OPEN`.
2. For each confirmed item, edit the named section with the exact change, then change its status line to `APPLIED in v1.2 (<commit>)`.
3. Keep error codes, enum values and config keys byte-identical to the "Implemented as" lines, because tests and the frontend assert them.
4. Do not edit v1.1 files in place if the team versions by copy; create the v1.2 copies first, apply there, and leave this file as the change record.
