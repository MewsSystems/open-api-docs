---
name: api-changelog-entry
description: "Add or review changelog entries for Mews Connector API (connector-api/changelog/README.md) or Mews Channel Manager API (channel-manager-api/changelog/README.md). Use when API reference changes need a changelog update, including breaking, deprecated, removed, or documentation-only updates."
argument-hint: "Describe the API changes to document in the changelog"
---

# API Changelog Entry

Create consistent changelog entries for **Mews Connector API** and **Mews Channel Manager API**. Both changelogs share the procedure below. The differences for each API are in a reference file.

## Select the API

Select the API from the changed paths. Read its reference file before you continue.

| Changed paths | API | Reference file |
| :-- | :-- | :-- |
| `connector-api/` | Mews Connector API | [`references/connector-api.md`](./references/connector-api.md) |
| `channel-manager-api/` | Mews Channel Manager API | [`references/channel-manager-api.md`](./references/channel-manager-api.md) |

If both folders changed, write one entry in each changelog. Follow the procedure once for each API.

In the procedure, `<api>` is the API folder: `connector-api` or `channel-manager-api`.

## When to use

- API reference documentation changed and you need to decide whether changelog updates are required.
- You need to add a new changelog entry that follows repository formatting rules.
- You are reviewing a PR and need to validate changelog completeness and wording.

## Gotchas

- **Date must not be in the past.** Use today's date or a future date. Never backdate an entry.
- **Label wording is exact.** `**Breaking:**` has a colon. `**Deprecated** operation` has no colon (for operations). `**Removed** operations` is plural. Check `CONTRIBUTING.md` if unsure.
- **Use triple-dot diff.** `origin/main...HEAD` – not double-dot. Double-dot includes commits from main that aren't on your branch.

## Sources of truth

- `CONTRIBUTING.md` (changelog structure, labels, wording)
- The reference file of the API (paths, link conventions, templates)
- Existing entries in `<api>/changelog/README.md` (style and tone)

## Procedure

Draft the entry and apply edits to `<api>/changelog/README.md` unless the user asks only for a review.

1. Build the change input from git.

- Run the detect script from the repository root, exactly as written, with the API folder:

  ```bash
  node .claude/skills/api-changelog-entry/scripts/detect-changed-api-files.mjs --api connector-api
  node .claude/skills/api-changelog-entry/scripts/detect-changed-api-files.mjs --api channel-manager-api
  ```

  It outputs a unified diff of all changed files in the API folder (excluding `_generator/`).
- The script checks staged/unstaged changes first; if none, diffs the branch against `main`.
- The script relies on `git diff`, which does not see untracked files. Run `git add -A -- <api>/` first when the working tree may contain new files.
- Use the diff as the primary input – no need to read individual operation files unless the diff is absent or unclear.
- If the script fails or you need to run git commands manually, read [`references/git-input-strategy.md`](./references/git-input-strategy.md).

2. Identify the change type.

- Functional changes: new or removed operations, new or removed properties, requiredness changes, type changes, enum changes, or limits changes.
- Non-functional changes: wording, clarifications, examples, formatting, or description-only fixes.

3. Decide whether a changelog entry is required.

- Functional change: changelog update is required.
- Non-functional change: changelog update is optional.
- If adding a non-functional entry, include: `Documentation-only, no change to API.`

4. Collect impacted operations and anchors.

- Use operation display names in links, not URL names.
- Link each affected operation to the correct section, as the reference file of the API describes.
- If one change affects multiple operations, list all operations first, then one shared detail bullet. This also covers the same logical change applied to parallel objects (for example a request parameter added to both the `add` and `set` variants of an operation) – list both operations, then name both objects in one bullet using "respectively".

5. Select the correct label wording.

- Use `**Breaking:**` for contract changes.
- Use `**Deprecated** operation` for deprecated operations.
- Use `**Deprecated**` with clarification for deprecated properties, parameters, or extents.
- Use `**Removed** operations` for removed operations or removed support.
- Mark restricted operations as `(restricted)` or `(restricted operation)`.

6. Write the update block in GitBook format.

- Keep one `{% updates format="full" %}` wrapper in the file.
- Add one `{% update date="YYYY-MM-DD" %}` block per topic. Several blocks may share the same date.
- Add a short level-2 heading inside each update block. The heading names the change, for example `## Cancellation policy management operations`. Do not title a block by its date.
- Use `## <Month YYYY> updates` only for a large end-of-month batch that has no single topic.
- Group changes by topic rather than one block per operation. Fold a small unrelated change into a neighboring block instead of giving it its own.
- Use operation bullets followed by detail bullets.

7. Keep wording factual and concise.

- Use clear, neutral language.
- Avoid marketing language and vague statements.
- Keep each detail bullet to one sentence that says what changed. Name the new operation, object, property, or enum value and link to it.
- Do not restate what the reference page already documents – field semantics, defaults, `null` and empty-collection handling, limits, expiry, or validation rules belong on the operation page, not in the changelog. Exception: a **Breaking** change states the behavior difference, because that is the change itself.

8. Update deprecations list when applicable.

- When the changelog entry includes a deprecated operation, property, parameter, extent, or enum value, also update `<api>/deprecations/README.md`.
- Add the item to the correct table of that page. The reference file of the API lists the tables.
- Use the same link text and anchor as in the changelog entry.
- Set the **Deprecated** date to match the changelog entry date.
- Leave the **Discontinued** column as `-` unless a specific discontinuation date is already known.
- Do not add entries for changes that are **Breaking** or **Removed** – only for items explicitly marked **Deprecated**.

9. Validate before finalizing.

- Date is today or future date, not past date.
- Block tags balance. Run the check below from the repository root – the two counts must be equal and the wrapper count must be `1`. An unbalanced tag is easy to introduce when splitting or merging blocks and it breaks rendering for every entry below it.

  ```bash
  grep -c '{% update date' <api>/changelog/README.md
  grep -c '{% endupdate %}' <api>/changelog/README.md
  grep -c '{% updates format' <api>/changelog/README.md
  ```
- All operation links resolve and use operation names.
- Label wording exactly matches repository conventions.
- Documentation-only sentence is present when needed.
- Entry is consistent with nearby changelog style.
- `<api>/deprecations/README.md` updated when deprecations are present.

If the detect script finds no reference changes, report that no changelog entry is needed. If the user still wants an entry, ask for the scope.

## Output checklist

- Correctly classified as functional or non-functional.
- Correct requirement decision for changelog update.
- Correct GitBook updates block structure, with balanced `{% update %}` and `{% endupdate %}` tags.
- Topical heading per block, changes grouped by topic.
- Detail bullets are one sentence each and do not repeat reference-page semantics.
- Correct labels (`Breaking`, `Deprecated`, `Removed`) where applicable.
- Correct operation links for the API, and concise details.
- Includes `Documentation-only, no change to API.` when applicable.
- `<api>/deprecations/README.md` updated for any deprecated items.
