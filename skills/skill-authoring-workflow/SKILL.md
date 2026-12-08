---
name: skill-authoring-workflow
argument-hint: "[source content or skill to update]"
description: Turn raw PM content into a compliant, publish-ready skill. Use when creating or updating a repo skill without breaking standards.
intent: >-
  Create or update PM skills without chaos. This workflow turns rough notes, workshop content, or half-baked prompt dumps into compliant `skills/<skill-name>/SKILL.md` assets that actually pass validation and belong in this repo.
type: workflow
best_for:
  - "Creating a new repo skill from notes or source material"
  - "Updating an existing skill while keeping standards intact"
  - "Running the full authoring and validation workflow before commit"
scenarios:
  - "Help me turn these workshop notes into a new PM skill"
  - "I need to update an existing skill without breaking the repo standards"
  - "What workflow should I use to author a new skill in this repo?"
theme: meta-authoring
estimated_time: "45-90 min"
---

## Purpose

Create or update PM skills without chaos. This workflow turns rough notes, workshop content, or half-baked prompt dumps into compliant `skills/<skill-name>/SKILL.md` assets that actually pass validation and belong in this repo.

Use it when you want to ship a new skill without "looks good to me" roulette.

## Input

Bring the raw material and the intent — rough is fine; the workflow exists to get it the rest of the way:
- **Works best with:** the source content (notes, transcript, framework, prompt sequence) or the existing skill you want to update
- **Also useful:** the intended skill type (component/interactive/workflow), target audience, and any naming preference

If you supply this inline with your request (e.g., "turn `research/pricing-workshop-notes.md` into an interactive advisor"), the workflow starts at Phase 1 with that context — it won't re-ask for what you already gave. If you provide nothing, it opens by asking what content you want to turn into a skill and offers the entry modes from the facilitation protocol.

Example: `Use skill-authoring-workflow: convert research/pricing-workshop-notes.md into an interactive pricing advisor.`

## Key Concepts

### Dogfood First

Use the library's own standards before inventing a custom process:
- Search existing skills for overlap before creating a new one.
- Reuse the section anatomy and the Input contract.
- Verify links and trigger fit before calling the skill done.

### Pick the Right Creation Path

- **Guided wizard (`build-a-skill.sh`)**: Best when you have an idea but not final prose.
- **Content-first generator (`add-a-skill.sh`)**: Best when you already have source content.
- **Manual edit + validate**: Best for tightening an existing skill.

### Definition of Done (No Exceptions)

A skill is done only when:
1. Frontmatter is valid (`name`, `description`, `intent`, `type`)
2. Section order is compliant (Purpose, Input, Key Concepts, Application, Examples, Common Pitfalls, References)
3. Metadata limits are respected (`name` <= 64 chars, `description` <= 200 chars)
4. Description says both what the skill does and when to use it
5. The Input section matches the contract below: subject, optional context, inline-input rule, empty-handed path, and one example invocation. Plain language only; never runtime template syntax like `$ARGUMENTS` (it breaks portability across agent runtimes)
6. Intent carries the fuller repo-facing summary without replacing the trigger-oriented description
7. Cross-references resolve (`../<skill>/SKILL.md`)
8. The skill is discoverable: its name, description, and intent do not overlap an existing skill
9. Three realistic requests select it, and two off-topic requests do not

Copy this Input skeleton and fit the brackets; keep all five elements:

```markdown
## Input

**Works best with:** [the subject the skill operates on]
**Also useful:** [context that sharpens the output]

Anything supplied with the invocation itself — text after the skill name, a pasted context dump, or
an appended `ARGUMENTS:` line — counts as answers already given. Use it and skip whatever it covers;
don't re-ask.

**Arriving empty-handed? That works too.** [what the skill does instead]

**Example invocation:** `[one realistic request]`
```

### Facilitation Source of Truth

When running this workflow as a guided conversation, use [`workshop-facilitation`](../workshop-facilitation/SKILL.md) as the interaction protocol.

**Default entry mode:** Guided (library default; the user's own choice in the session always wins). On the first turn, offer all three modes, then open in the default without waiting for a pick: Guided asks the first question, Context dump invites the paste, Best guess asks for a one-sentence minimum and drafts with every assumption labeled.

It defines:
- session heads-up + entry mode (Guided, Context dump, Best guess)
- one-question turns with plain-language prompts
- progress labels (for example, Context Qx/8 and Scoring Qx/5)
- interruption handling and pause/resume behavior
- numbered recommendations at decision points
- quick-select numbered response options for regular questions (include `Other (specify)` when useful)

This file defines the workflow sequence and domain-specific outputs. If there is a conflict, follow this file's workflow logic.

## Application

### Phase 1: Preflight (Avoid Duplicate Work)

1. Search the `skills/` folder for names, descriptions, and triggers that overlap the new skill.

2. Decide type:
- **Component**: one artifact/template
- **Interactive**: 3-5 adaptive questions + numbered options
- **Workflow**: multi-phase orchestration

### Phase 2: Generate Draft

If you have source material, shape it through conversation with
[`pm-skill-creator`](../pm-skill-creator/SKILL.md). If you already know the structure, fill in the
worksheet section by section.

### Phase 3: Tighten the Skill

Manually review for:
- Clear "when to use" guidance
- One concrete example — optimally two, from different business domains (one SaaS, one industrial/non-SaaS), so the framework visibly generalizes; reuse the repo's fictional universes (Fieldlight/Wrenchline for SaaS, Helix/Northfield/Corvid for industrial) and suffix the second file by domain (`sample-industrial.md`)
- A `template.md` when the skill produces an artifact — the output schema as a copy/paste fill-in with quality checks
- One explicit anti-pattern
- No filler or vague consultant-speak
- For interactive skills (or workflows run as guided conversations): the `workshop-facilitation` protocol paragraph plus a `**Default entry mode:**` line naming Guided, Context dump, or Best guess

### Phase 4: Validate Hard

Run these checks before thinking about commit:
1. Frontmatter parses; `name` is <= 64 chars and `description` <= 200 chars
2. Sections are in order and none is empty
3. Every `../<skill>/SKILL.md` reference resolves
4. Three realistic requests select the skill; two off-topic requests do not
5. If your environment provides a metadata or trigger checker, run it as well

### Phase 5: Integrate with the Library

If the library ships an index or catalog, add the skill and update its counts. If it does not,
skip this phase. Either way, verify every link path resolves.

### Phase 6: Optional Packaging

To target a Claude custom-skill upload, zip the skill folder so the archive contains
`<skill-name>/SKILL.md` plus `template.md` and `examples/` when present.

## Examples

### Example: Turn Workshop Notes into a Skill

Input: workshop notes on pricing  
Goal: new interactive advisor

Draft the skill, then check:
1. Frontmatter is valid and within limits
2. Sections are in order and none is empty
3. Cross-references resolve
4. Three pricing requests select it; two off-topic requests do not

Expected result:
- New skill folder exists
- Skill passes the structural checklist
- If the library has an index, its entry is added or updated

### Anti-Pattern Example

"We wrote a cool skill, skipped validation, forgot README counts, and shipped anyway."

Result:
- Broken references
- Inconsistent catalog numbers
- Confusion for contributors and users

## Common Pitfalls

- Shipping vibes, not standards.
- Choosing `workflow` when the task is really a component template.
- Bloated descriptions that exceed upload limits.
- Descriptions that say what the skill is but not when Claude should trigger it.
- Descriptions that silently hit the 200-char limit and get cut off mid-thought.
- Letting `intent` become a substitute for a weak trigger description.
- Shipping without checking whether an existing skill already covers the trigger.
- Treating generated output as final without review.

## References

- Anthropic's [Complete Guide to Building Skills for Claude](https://resources.anthropic.com/hubfs/The-Complete-Guide-to-Building-Skill-for-Claude.pdf)
- [`pm-skill-creator`](../pm-skill-creator/SKILL.md): guided shaping when you start from raw content
- [`workshop-facilitation`](../workshop-facilitation/SKILL.md): the interaction protocol for guided skills
- [`pm-skills-navigator`](../pm-skills-navigator/SKILL.md): check whether the library already covers the job
