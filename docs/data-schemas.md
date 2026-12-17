# Data Schema Specifications & Guidelines

To ensure automated builds, parsing pipelines, and UI mindmap rendering run successfully, all additions must strictly conform to the schemas documented below.

---

## A. Taxonomy Glossary Schema (`taxonomy/taxonomy.json`)

Each entry in the main taxonomy JSON array represents a concept in our SKOS-Lite taxonomy. The file must contain strict JSON: use double-quoted keys and strings, and do not add comments or trailing commas. Governance notes belong in this document rather than in the data file.

> **⚠️ Current state of the taxonomy (as of 2026-07-27):** the workstream is admitting *terms* first and agreeing *definitions* second. Until that second pass runs, three fields are **deliberately deferred** on every entry — `definition`, `category` and `broaderTerm`. See [Deferred fields](#deferred-fields-initial-check-in) below. Entries that leave these blank are conformant, not incomplete; please do not open PRs backfilling them ad hoc.

The example below shows a *fully populated* entry — the target state, not the current one.

```json
{
  "term": "Agent derailment",
  "category": "Agentic Threats",
  "aliases": ["Goal drift", "Misalignment"],
  "broaderTerm": "Agentic Misbehavior",
  "definition": "An unintended deviation in an AI agent's behavior that causes it to pursue goals...",
  "scopeNote": "Raised during discussion of non-malicious agent misbehavior (2026-03-03)...",
  "relatedTerms": ["Agent sabotage"],
  "contrastsWith": ["Deterministic operation"],
  "workgroups": ["Security & Privacy", "Accuracy & Reliability"]
}
```

### Field Specifications & Validation Rules
*   **`term`** *(String, Required):* The preferred display term.
    *   *Formatting:* Sentence case (only capitalize the first word, proper nouns, or acronyms).
    *   *Constraint:* Must be unique across the entire taxonomy file.
*   **`category`** *(String, Required — currently [deferred](#deferred-fields-initial-check-in), use `""`):* The primary organization bucket.
    *   *Status:* **Deferred.** The workstream agreed on 2026-07-27 to leave this empty for the initial check-in and revisit once enough of the taxonomy exists to categorise it meaningfully. Categorising up front would either duplicate the working-group split or force a cross-group debate we are not yet equipped to have.
    *   *Constraint (when reinstated):* Must be one of the following approved categories:
        *   `Agentic Threats`
        *   `Identity & Authorization`
        *   `Infrastructure & Architecture`
        *   `Capabilities & Interfaces`
        *   `Governance & Compliance`
    *   *Note:* This enum is itself provisional and will be revisited alongside the field.
*   **`aliases`** *(Array of Strings, Required):* Synonyms, alternate spellings, or historical terms. If a term is a synonym of an existing term, add it here instead of creating a new object. Use `[]` if none.
*   **`broaderTerm`** *(String or null, Required — currently [deferred](#deferred-fields-initial-check-in), use `null`):* The direct parent concept in the mindmap hierarchy (SKOS `broader`).
    *   *Status:* **Deferred.** The initial check-in is deliberately flat. Hierarchy depends on scope-boundary mapping between working groups, which is still in progress.
    *   *Rule (when reinstated):* For example, the broader term of `Agent derailment` is `Agentic Misbehavior`.
    *   *Root nodes:* If the term is a top-level conceptual category, set this to `null`.
*   **`definition`** *(String, Required — currently [deferred](#deferred-fields-initial-check-in), use the pending placeholder):* A clear, technical, pre-competitive definition.
    *   *Status:* **Deferred.** Terms are being admitted to the taxonomy ahead of their definitions. Until a definition is agreed at the workstream sync, use exactly: `Definition pending — term accepted; definition under working group discussion.`
    *   *Content Rule:* Vendor-neutral and objective. If the term represents an adjacent contrasting concept (e.g., *Tool* vs. *Skill*), the definition MUST explicitly state how it differs from its counterpart.
*   **`scopeNote`** *(String, Optional):* Captures historical context, meeting review dates, or explanations of conceptual boundaries between working groups.
*   **`relatedTerms`** *(Array of Strings, Optional):* Maps associative `skos:related` conceptual linkages (e.g., `["Skill", "Primitive"]`). Defaults to `[]`.
*   **`contrastsWith`** *(Array of Strings, Optional):* Lists terms whose differences from this term are important to highlight. They may be opposites (such as *allow* and *deny*) or so similar that readers could miss a subtle distinction (such as *Tool* and *Skill*). Use the counterpart's preferred `term`. Use `relatedTerms` for general associations and `aliases` for synonyms. Defaults to `[]`.
*   **`workgroups`** *(Array of Strings, Required):* The working groups that share interest or joint ownership of this term (e.g., `["Security & Privacy", "Identity & Trust"]`).
    *   *Constraint:* `"Universal"` is **not** a valid value. The workstream agreed on 2026-07-27 that Universal is a bucket in the working sheet, not a working group. A term that belongs to no single group carries an empty array (`[]`).
    *   *⚠️ Open decision:* whether this field denotes the **owning/shepherding** group or **all interested** groups is not yet settled — see [Open decisions](#open-decisions). Until it is, entries record cross-group interest in `scopeNote` rather than inflating this array.

---

## Deferred fields (initial check-in)

`definition`, `category` and `broaderTerm` are currently left blank on every taxonomy entry by deliberate decision of the Taxonomy & Landscape workstream (2026-07-27). They are **not** missing data.

| Field | Value to use | Why deferred |
|---|---|---|
| `definition` | `Definition pending — term accepted; definition under working group discussion.` | Terms are admitted first, defined second. Definitions are debated term by term at the weekly sync. |
| `category` | `""` | Categorising before the taxonomy is built out would either mirror the working-group split or force a premature cross-group debate. |
| `broaderTerm` | `null` | Hierarchy depends on scope-boundary mapping between working groups, still in progress. |

**If you are a contributor:** please do not open pull requests populating these fields on existing entries. Bring proposals to the workstream sync (Mondays, 08:30 PST) or open an issue. New terms should follow the same convention until the deferral is lifted.

---

## Open decisions

Tracked here so they are visible to contributors rather than buried in meeting notes.

| Decision | Status | Raised |
|---|---|---|
| Does `workgroups` mean the **owning/shepherding** group, or **all interested** groups? Related: should a term ever have no shepherd at all? | Open — needs a named owner to drive it | 2026-07-27 |
| Ownership of `Delegation` — Identity & Trust vs. Workflows & Process Integration | Open | 2026-07-27 |
| When `category` and `broaderTerm` are reinstated, and with what category enum | Open | 2026-07-27 |

### Proposal to explain each contrast

Should `contrastsWith` let contributors explain what distinguishes each pair directly alongside the link? The proposed type would preserve existing lists of names and allow a second form for lists with explanations.

```ts
type ContrastsWith = string[] | Array<{ term: string; contrastDescription: string; }>;
```

For example, an illustrative entry for *Allow* could use either form.

```json
{
  "contrastsWith": ["Deny"]
}
```

```json
{
  "contrastsWith": [
    {
      "term": "Deny",
      "contrastDescription": "Allow grants permission for an action, while Deny explicitly refuses it."
    }
  ]
}
```

Each list would use one form throughout. In the object form, `term` would identify the counterpart and `contrastDescription` would explain the specific difference from the current term. This would let the viewer show the distinction beside each link.

Only `string[]` is accepted today. Supporting objects would require updates to the schema, reference checks, viewer, and contribution wizard.

---

## B. Ecosystem Landscape Schema (`landscape/landscape.yml`)

> [!IMPORTANT]
> **Future roadmap:** This schema is retained for planning and reference only. The workstream is currently accepting Taxonomy contributions exclusively. The Landscape contribution and review process has not yet been accepted, so pull requests that propose Landscape changes will be closed until that process is approved and the contributor guidance is updated.

The landscape configuration will follow a hierarchical CNCF-style structure. Each root category node will contain subcategories, which will contain individual items:

```yaml
- category: Security Guardrails & Firewalls
  subcategories:
    - subcategory: Prompt & Runtime Guardrails
      items:
        - name: Google Cloud Model Armor
          homepage_url: https://cloud.google.com/security/products/model-armor
          repo_url: https://github.com/... (optional)
          description: Enterprise security service providing prompt injection defense...
          project: member
```

### Landscape Item Field Specifications
*   **`name`** *(String, Required):* The official name of the tool, framework, protocol, or standard.
*   **`homepage_url`** *(String, Required):* The landing page URL of the project.
    *   *Constraint:* Must start with `https://`.
*   **`repo_url`** *(String, Optional):* The open-source code repository URL (GitHub, GitLab, etc.).
*   **`description`** *(String, Required):* A brief technical description.
    *   *Constraint:* Must be strictly objective and pre-competitive. **Do not use marketing superlatives** (e.g., *"first," "best," "industry-leading," or "revolutionary"*).
*   **`project`** *(String, Required):* The project's alignment within the AAIF/Linux Foundation ecosystem.
    *   *Constraint:* Must be one of:
        *   `graduated` - Fully approved AAIF standards/projects
        *   `incubating` - Active AAIF work-in-progress standards/projects
        *   `member` - Member-contributed tools/projects
        *   `external` - Non-member open-source tools/frameworks

---
