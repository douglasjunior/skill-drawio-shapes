# Draw.io Shapes Skill

This repository contains an Agent Skill focused on helping AI agents understand and recommend draw.io / diagrams.net libraries, categories, and shapes for diagram creation.

The goal of this skill is not only to answer questions such as "which shape should I use?" but also to provide a maintainable knowledge base that can be updated as draw.io evolves.

---

## Purpose

This skill helps agents:

- Identify the most appropriate native draw.io library for a user request.
- Map user intent to diagram families such as C4, UML, BPMN, cloud architecture, network diagrams, wireframes, flowcharts, and ER diagrams.
- Recommend native libraries first, then fallback options when an exact match is not verified.
- Avoid hallucinating library names, shape names, or editor locations.

This repository should be maintained as a source-backed skill rather than a static prompt.

---

## Repository structure

Recommended structure:

```text
.
├── SKILL.md
├── README.md
└── references/
    └── drawio-shapes-catalog.md
```

- `SKILL.md` is the main skill entry point used by agents.
- `references/` stores supporting documentation and extracted catalogs.
- `README.md` explains maintenance rules, source priorities, and update workflow.

Keep `SKILL.md` concise. Move large catalogs and implementation notes into `references/` so the skill stays easy to trigger and maintain.

---

## Source of truth

### 1. Primary source: `jgraph/drawio`
Use the main draw.io repository as the primary source of truth for native libraries and built-in editor content.

Why this is the primary source:

- Native libraries such as C4 are available inside draw.io even when they do not appear in public custom-library repositories.
- Public references from the project point to native sidebar files such as `Sidebar-C4.js` as part of how built-in libraries are defined.
- The "More Shapes" experience is assembled from internal editor resources, not from a single public catalog endpoint.

Use this repository to discover:

- Native libraries
- Built-in categories
- Sidebar definitions
- Stencil references
- Internal naming conventions

### 2. Secondary source: `resources/dia.txt`
Use `src/main/webapp/resources/dia.txt` as a taxonomy and label source.

Use it for:

- Category names shown in the editor
- Library labels
- Diagram family names
- Generic shape names exposed through interface text

Do **not** treat `dia.txt` as a complete inventory of all individual shapes. It is useful for labels and navigation, but not sufficient as a full stencil catalog.

### 3. Supplemental source: `jgraph/drawio-libs`
Use `jgraph/drawio-libs` only as a supplemental source for public or importable custom libraries.

Use it for:

- Public XML libraries
- External or custom library examples
- Shareable library URLs
- Importable `.xml` shape libraries

Do **not** assume this repository represents all native shapes available inside draw.io.

---

## Update policy

Whenever this skill is updated, follow these source priorities:

1. **Primary:** native sources from `jgraph/drawio`
2. **Secondary:** labels and taxonomy from `resources/dia.txt`
3. **Tertiary:** public custom libraries from `jgraph/drawio-libs`

If two sources disagree:

- Prefer the native repository.
- Use `dia.txt` only for labels and grouping.
- Use `drawio-libs` only for external/public library coverage.

---

## What should be updated

Update this skill when any of the following changes:

- New native libraries appear in draw.io
- Existing library names change
- "More Shapes" categories are renamed or reorganized
- New diagram families become available
- New public custom libraries become important enough to mention
- The Agent Skills format or recommended repository structure changes

---

## How to update the skill

### Step 1: Review native draw.io sources
Inspect the main `jgraph/drawio` repository first.

Focus on:

- Sidebar definitions such as `Sidebar-*.js`
- Resources used by the editor
- Any files related to built-in stencil loading
- Category and label definitions used by the "More Shapes" dialog

Goal:
- Identify newly added or renamed native libraries
- Confirm whether a library is truly native or only externally importable

### Step 2: Refresh taxonomy from `dia.txt`
Review `src/main/webapp/resources/dia.txt`.

Extract or confirm:

- Top-level categories
- Library names
- Diagram family names
- Generic shape labels

Then update:
- `references/drawio-shapes-catalog.md`
- Any taxonomy summaries inside `SKILL.md`

### Step 3: Review public custom libraries
Inspect `jgraph/drawio-libs`.

Use it to identify:
- Public XML libraries that may be useful to agents
- Common importable libraries users may ask about
- Supplemental examples that are not part of the native editor

Do not merge public custom libraries into the native catalog unless they are clearly labeled as external or supplemental.

### Step 4: Update skill behavior
After updating sources, revise `SKILL.md` so the skill still:

- Prefers native libraries first
- Uses accurate library names
- Avoids unsupported claims
- States uncertainty clearly when a shape or library cannot be verified

### Step 5: Validate triggering quality
Check whether the skill description still makes it clear when the skill should activate.

The description should continue to cover requests related to:

- draw.io
- diagrams.net
- C4
- UML
- BPMN
- cloud architecture
- network diagrams
- flowcharts
- wireframes
- shape discovery
- library selection

---

## Data model recommendations

When evolving this repository, it is useful to store extracted knowledge in a structured format even if the skill itself remains markdown-based.

Recommended internal model:

- `category`
- `library`
- `diagramFamily`
- `shapeName`
- `aliases`
- `sourceType`
- `sourcePath`
- `native` (boolean)
- `confidence`
- `notes`

Example:

```json
{
  "category": "Software Design",
  "library": "C4",
  "diagramFamily": "Software architecture",
  "shapeName": "Container",
  "aliases": ["C4 Container"],
  "sourceType": "native-sidebar",
  "sourcePath": "src/main/webapp/js/diagramly/sidebar/Sidebar-C4.js",
  "native": true,
  "confidence": "high",
  "notes": "Native draw.io C4 library"
}
```

This is especially useful if the repository later adds scripts to generate reference files automatically.

---

## Content rules for maintainers

When editing this skill:

- Do not invent shapes, libraries, or categories.
- Do not claim that a public website contains a complete inventory unless this is explicitly verified.
- Prefer exact repository-backed names over paraphrased names.
- Clearly distinguish native libraries from custom/public libraries.
- Mark uncertain items as unverified instead of guessing.
- Keep `SKILL.md` short and activation-focused.
- Move catalogs, mappings, and large extracted lists into `references/`.

---

## Guidance for future agents

When using this skill, an agent should:

1. Identify the user intent first.
2. Map the request to the most likely native draw.io category or library.
3. Prefer native libraries over custom libraries.
4. Use generic fallback shapes only when exact native shapes cannot be verified.
5. Be transparent when the available sources do not expose a complete public inventory.

If the user asks for a full list of all shapes, the agent should explain that draw.io does not expose a single complete public catalog and that the closest reliable reconstruction comes from native repository sources plus taxonomy resources.

---

## Recommended maintenance cadence

Suggested update triggers:

- After important draw.io releases
- When users report missing libraries
- When a native library appears in the editor but not in current references
- When the Agent Skills specification changes
- On a scheduled review cycle, such as monthly or quarterly

---

## Related references

Recommended sources to keep linked in this repository:

- Main draw.io repository: `jgraph/drawio`
- Public custom libraries: `jgraph/drawio-libs`
- Taxonomy resource: `src/main/webapp/resources/dia.txt`
- Agent Skills specification
- Agent Skills guidance on writing descriptions and organizing supporting references

---

## Maintenance summary

In short:

- Use `jgraph/drawio` as the canonical source for native libraries.
- Use `dia.txt` as a label and taxonomy source.
- Use `drawio-libs` as a supplemental public-library source.
- Keep `SKILL.md` concise.
- Keep detailed catalogs in `references/`.
- Never trade completeness for hallucination.

## Notes

The most important rule to preserve in this README is that `jgraph/drawio` should be treated as the canonical source for native libraries, because built-in libraries like C4 are represented in the product even when they are not present in the public custom-library index. 
It is also worth preserving the distinction that `dia.txt` helps with labels and category names, while a fuller inventory of shapes must be reconstructed from native repository sources such as the sidebar definitions and related stencil references.
The repository guidance about keeping `SKILL.md` focused and moving larger reference material into supporting files is aligned with the Agent Skills specification and documentation.
