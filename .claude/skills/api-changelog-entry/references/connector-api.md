# Mews Connector API

## Paths

- Changelog: `connector-api/changelog/README.md`
- Deprecations: `connector-api/deprecations/README.md`
- Operation pages: `connector-api/operations/*.md`
- When a changelog entry is required: `.github/instructions/connector-api-reference.instructions.md`

## Change input

The generator in `connector-api/_generator/` writes the operation pages from the OpenAPI specification. The detect script excludes `_generator/`.

- A full regeneration diff can exceed the output limit, and a truncated diff looks exactly like a complete one. When many files changed, list them with `--no-diff`, then request each one with `--path`. Do not ask for the whole diff at once.
- The generator writes one page per OpenAPI tag. A new tag in the specification produces a new, untracked operations page. When the working tree can contain new, untracked files, run `git add -A -- connector-api/` before you run the detect script. In the regeneration workflow, the changes are already staged.
- Two to four update blocks per regeneration is typical.

## Operation links

Link operations to `../operations/*.md`, for example `[Get all customers](../operations/customers.md#get-all-customers)`.

## Deprecations tables

**Deprecated operations**, **Deprecated properties**, **Deprecated enum values**, or **Deprecated functionality**.

## Ready-to-use templates

Use these as starting points, then replace operation names, links, and properties.

Breaking change:

```markdown
- [Get all source assignments (ver 2024-09-20)](../operations/sourceassignments.md#get-all-source-assignments-ver-2024-09-20) (restricted operation):
  - **Breaking:** `EnterpriseIds` property changed from optional to required.
```

Deprecated operation:

```markdown
- [Get all routing rules](../operations/routingrules.md#get-all-routing-rules):
  - **Deprecated** operation. Use [Get all billing automations](../operations/billingautomations.md#get-all-billing-automations) instead.
```

Deprecated property or parameter:

```markdown
- [Get all bills](../operations/bills.md#get-all-bills):
  - **Deprecated** operation extent: `ClosedUtc` parameter in request object. Use `IssuedUtc` instead.
```

Removed support:

```markdown
- Add restrictions:
  - **Removed** operations. See [Migration guide](../deprecations/migration-guide-restrictions-set-clear.md) for details.
```

Same logical change across parallel operations:

```markdown
- [Add rates](../operations/rates.md#add-rates):
- [Set rates](../operations/rates.md#set-rates):
  - Extended [Dependent rate pricing parameters](../operations/rates.md#dependent-rate-pricing-parameters) and [Dependent rate set pricing parameters](../operations/rates.md#dependent-rate-set-pricing-parameters) respectively with optional `TaxCodes` request parameter.
```

New operations:

```markdown
- [Add cancellation policies](../operations/cancellationpolicies.md#add-cancellation-policies) (restricted operation):
- [Update cancellation policies](../operations/cancellationpolicies.md#update-cancellation-policies) (restricted operation):
- [Delete cancellation policies](../operations/cancellationpolicies.md#delete-cancellation-policies) (restricted operation):
  - New operations to create, update and delete cancellation policies (beta).
```

Documentation-only:

```markdown
- [Get all rules](../operations/rules.md#get-all-rules):
  - Fixed description per OpenAPI Specification. Documentation-only, no change to API.
```
