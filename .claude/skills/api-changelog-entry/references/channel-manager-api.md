# Mews Channel Manager API

## Paths

- Changelog: `channel-manager-api/changelog/README.md`
- Deprecations: `channel-manager-api/deprecations/README.md`
- Operations that the channel manager implements: `channel-manager-api/channel-manager-operations/*.md`
- Operations that Mews implements: `channel-manager-api/mews-operations/*.md`

## Change input

People write the reference pages by hand, so the diffs are small. Request the full diff:

```bash
node .claude/skills/api-changelog-entry/scripts/detect-changed-api-files.mjs --api channel-manager-api
```

Read the changed operation page when the diff does not show the operation heading or the object name.

## Operation links

Prefix each operation name with the side that implements it:

- `CHM:` for an operation in `channel-manager-operations/`, for example `[CHM: Process group](../channel-manager-operations/reservations.md#process-group)`.
- `Mews:` for an operation in `mews-operations/`, for example `[Mews: Process group](../mews-operations/reservations.md#process-group)`.

Both sides can have an operation with the same name. If one change affects both, list both operations, then one shared detail bullet. Object links do not get a prefix.

## Deprecations tables

**Deprecated operations**, **Deprecated properties**, or **Deprecated functionality**.

## Ready-to-use templates

Use these as starting points, then replace operation names, links, and properties. Entries in the yearly archive files use older labels such as `**Breaking!**`. Do not copy them.

Breaking change:

```markdown
- [Mews: Process availability block](../mews-operations/availabilityBlock.md#process-availability-block):
  - **Breaking:** The operation URL changed to a PCI proxy URL, so you must update the URL that you call.
```

Deprecated property:

```markdown
- [Mews: Process availability block](../mews-operations/availabilityBlock.md#process-availability-block):
  - **Deprecated** operation extent: `grossAmount` property in the [Rate](../mews-operations/availabilityBlock.md#rate) object. Use `prices` instead.
```

New property:

```markdown
- [CHM: Process group](../channel-manager-operations/reservations.md#process-group):
  - Extended request object with new `booker` property.
```

Same change on both sides:

```markdown
- [Mews: Process group](../mews-operations/reservations.md#process-group):
- [CHM: Process group](../channel-manager-operations/reservations.md#process-group):
  - Corrected `spaceTypeCode`, `ratePlanCode`, `from` and `to` in the [Reservation](../mews-operations/reservations.md#reservation) object to be required for canceled reservations too. Documentation-only, no change to API.
```

Documentation-only:

```markdown
- [CHM: Update restrictions](../channel-manager-operations/inventory.md#update-restrictions):
  - Documented the optional `states` property of the [Restriction](../channel-manager-operations/inventory.md#restriction) object. Documentation-only, no change to API.
```
