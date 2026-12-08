---
name: user-story-splitting
argument-hint: "[story or epic to split]"
description: Break a large story or epic into smaller deliverable stories using proven split patterns. Use when backlog items are too big for estimation, sequencing, or independent release.
intent: >-
  Break down large user stories, epics, or features into smaller, independently deliverable stories using systematic splitting patterns. Use this to make work more manageable, reduce risk, enable faster feedback cycles, and maintain flow in agile development. This skill applies to user stories, epics, and any work that's too large to complete in a single sprint.
type: component
theme: pm-artifacts
best_for:
  - "Breaking a story that's too big to estimate or finish in a sprint"
  - "Applying proven split patterns instead of splitting by component"
  - "Keeping each slice independently valuable and releasable"
scenarios:
  - "This story is too big for a sprint and splitting by frontend/backend isn't working"
  - "Our backlog items keep carrying over — I need real split patterns"
estimated_time: "15-25 min"
---


## Purpose
Break down large user stories, epics, or features into smaller, independently deliverable stories using systematic splitting patterns. Use this to make work more manageable, reduce risk, enable faster feedback cycles, and maintain flow in agile development. This skill applies to user stories, epics, and any work that's too large to complete in a single sprint.

This is not arbitrary slicing—it's strategic decomposition that preserves user value while reducing complexity.

## Input

**Works best with:** The story or epic that's too big — paste it as written.
**Also useful:** Why it's too big (can't estimate, can't finish in a sprint, can't release independently) and your team's sizing ceiling.

Anything supplied with the invocation itself — text after the skill name, a pasted context dump, or an appended `ARGUMENTS:` line — counts as answers already given. Use it and skip whatever it covers; don't re-ask.

**Arriving empty-handed? That works too.** The skill asks for the story text, then walks the split patterns against it.

**Example invocation:** `Split this: 'As an admin, I can bulk-import users from CSV, Excel, or our HR system with field mapping and error handling.'`

## Key Concepts

### The Story Splitting Framework
Based on Richard Lawrence and Peter Green's "Humanizing Work Guide to Splitting User Stories," the framework provides 9 systematic patterns for splitting work:

1. **Workflow steps:** Only when each step delivers independent value; not task-by-task slicing
2. **Business rule variations:** Split by rules that produce different outcomes for different users
3. **Data variations:** Split by data type or format that needs different work
4. **Data entry methods:** Split by how the same data arrives (typing, import, scan)
5. **Major effort:** Split the effort into a thin slice that still works
6. **Simple / complex:** Ship the simple case, then the complex case
7. **Defer performance:** Ship correct behavior before optimization; never defer security or integrity
8. **Operations (CRUD):** Split create/read, update, and delete when each has value
9. **Spike:** Research when uncertainty is too high to write a story; the spike is not shippable

### Why Split Stories?
- **Faster feedback:** Smaller stories ship sooner, allowing earlier validation
- **Reduced risk:** Less to build = less that can go wrong
- **Better estimation:** Small stories are easier to estimate accurately
- **Maintain flow:** Keeps work moving through the sprint without bottlenecks
- **Testability:** Smaller scope = easier to write and run tests

### Anti-Patterns (What This Is NOT)
- **Not horizontal slicing:** Don't split into "front-end story" and "back-end story" (each story should deliver user value)
- **Not task decomposition:** Stories aren't tasks ("Set up database," "Write API")
- **Not arbitrary chopping:** Don't split "Add user management" into "Add user" and "Management" (meaningless)

### When to Use This
- Story is too large for a single sprint
- Multiple "When" or "Then" statements in acceptance criteria
- Epic needs to be broken down into deliverable increments
- Team can't reach consensus on story size or scope
- Story has multiple personas or workflows bundled together

### When NOT to Use This
- Story is already small and well-scoped (don't over-split)
- Splitting would create dependencies that slow delivery
- The story is a technical task (use engineering task breakdown instead)

---

## Application

### Step 1: Identify the Original Story
Start with the story/epic/feature that needs splitting. Ensure it's written using the user story format (reference `skills/user-story/SKILL.md` or `skills/epic-hypothesis/SKILL.md`).

```markdown
### Original Story:
[Story formatted with use case and acceptance criteria]
```

---

### Step 2: Apply the Splitting Logic

Use `template.md` for the full fill-in structure and output format.

Work through the 9 splitting patterns in order. Stop when you find one that applies.

#### Pattern 1: Workflow Steps — only when each step has independent value
**Ask:** Does each step deliver value on its own, or is it just a sequential task?

**Warning:** Splitting "sign up, verify email, onboard" into three stories often produces three
non-valuable tasks. Prefer **Simple/Complex** or **Major Effort** when the end-to-end outcome is the
value.
- Good use: "submit expense" → "submit with receipt photo" → "submit with manual amount" only if
  each is usable alone.
- Bad use: "sign up" / "verify email" / "onboard" — nobody gets value from sign-up alone.

#### Pattern 2: Business Rule Variations
**Ask:** Does each rule produce a different outcome for a different user?

- Original: "apply discounts (member 10%, VIP 20%)"
- Split: member discount; VIP discount.

#### Pattern 3: Data Variations
**Ask:** Do different data types or formats need different work?

- Original: "upload images, PDFs, videos"
- Split: images; PDFs; video.

#### Pattern 4: Data Entry Methods
**Ask:** Are there different ways to enter the same data?

- Original: "add a contact by typing, importing CSV, or scanning a card"
- Split: manual entry; CSV import; card scan.

#### Pattern 5: Major Effort
**Ask:** Can the effort be delivered in a thin slice that still works?

- Original: "real-time collaboration"
- Split: presence (who is viewing) → live cursors → live edits.

#### Pattern 6: Simple / Complex
**Ask:** Is there a simple case that covers most users, with a complex case behind it?

- Original: "schedule a recurring job"
- Split: one-time job → fixed weekly recurrence → custom recurrence rules.

#### Pattern 7: Defer Performance
**Ask:** Can the correct behavior ship before the performance optimization?

- Original: "search 10M records in under 200 ms"
- Split: correct search over a bounded set → indexed search at full scale.
- Never defer security, privacy, accessibility, or data integrity this way.

#### Pattern 8: Operations (CRUD)
**Ask:** Can create, read, update, and delete ship separately with value at each step?

- Original: "manage saved filters"
- Split: create + read → update → delete.

#### Pattern 9: Spike
**Ask:** Is the uncertainty too high to write a story at all?

- Original: "AI-powered recommendations" (unknown feasibility)
- Spike: prototype two approaches, define the metric, test with 10 users. A spike produces
  knowledge, not shippable value; write the story after it.

---
### Step 3: Write the Split Stories

For each split, write a complete user story using the format from `skills/user-story/SKILL.md`:

```markdown
### Split 1 using [Pattern Name]:

#### User Story [ID]:
- **Summary:** [Brief title]

**Use Case:**
- **As a** [persona]
- **I want to** [action]
- **so that** [outcome]

**Acceptance Criteria:**
- **Scenario:** [Description]
- **Given:** [Preconditions]
- **When:** [Action]
- **Then:** [Outcome]
```

---

### Step 4: Validate the Splits

Ask these questions:
1. **Does each split deliver user value?** (Not just "front-end done")
2. **Can each split be developed without an unresolved blocking dependency?** (If the dependency is essential, split by it deliberately)
3. **Can each split be tested independently?** (Clear acceptance criteria)
4. **Is each split small enough for a sprint?** (1-5 days of work)
5. **Do the splits, when combined, equal the original?** (Nothing lost in translation)

If any answer is "no," revise.

---

## Examples

See `examples/sample.md` for full splitting examples.

Mini example excerpt:

```markdown
### Original Story:
As a team admin, I want to manage team members so that I can control access.

### Suggested Splits (Acceptance Criteria Complexity):
1. Invite new team members
2. Remove team members
3. Update team member roles
```

---

## Common Pitfalls

### Pitfall 1: Horizontal Slicing (Technical Layers)
**Symptom:** "Story 1: Build the API. Story 2: Build the UI."

**Consequence:** Neither story delivers user value independently.

**Fix:** Split vertically—each story should include front-end + back-end work to deliver a complete user-facing capability.

---

### Pitfall 2: Over-Splitting
**Symptom:** "Story 1: Add button. Story 2: Wire button to API. Story 3: Display result."

**Consequence:** Creates unnecessary overhead and dependencies.

**Fix:** Only split when the story is too large. A 2-day story doesn't need splitting.

---

### Pitfall 3: Meaningless Splits
**Symptom:** "Story 1: First half of feature. Story 2: Second half of feature."

**Consequence:** Arbitrary splits that don't map to user value or workflow.

**Fix:** Use one of the 9 splitting patterns—each split should have a clear rationale.

---

### Pitfall 4: Creating Hard Dependencies
**Symptom:** "Story 2 can't start until Story 1 is 100% done, tested, and deployed."

**Consequence:** No parallelization, slows delivery.

**Fix:** Split in a way that allows independent development. If dependencies are unavoidable, prioritize Story 1.

---

### Pitfall 5: Ignoring the "So That"
**Symptom:** Split stories have the same "so that" statement.

**Consequence:** You've split the action but not the outcome—likely a task decomposition, not a story split.

**Fix:** Ensure each split has a distinct user outcome. If not, reconsider the split pattern.

---

## References

### Related Skills
- `skills/user-story/SKILL.md` — Format for writing the split stories
- `skills/epic-hypothesis/SKILL.md` — Epics often need splitting before becoming stories
- `skills/jobs-to-be-done/SKILL.md` — Helps identify meaningful splits along user jobs

### External Frameworks
- Richard Lawrence & Peter Green, *The Humanizing Work Guide to Splitting User Stories* — Origin of the 9 splitting patterns
- Bill Wake, *INVEST in Good Stories* (2003) — Criteria for well-formed stories (Independent, Negotiable, Valuable, Estimable, Small, Testable)
- Mike Cohn, *User Stories Applied* (2004) — Story decomposition techniques

### Dean's Work
- User Story Splitting Prompt Template (based on Humanizing Work framework)

### Provenance
- Adapted from `prompts/user-story-splitting-prompt-template.md` in the `https://github.com/deanpeters/product-manager-prompts` repo.

---

**Skill type:** Component
**Suggested filename:** `user-story-splitting.md`
**Suggested placement:** `/skills/components/`
**Dependencies:** References `skills/user-story/SKILL.md`, `skills/epic-hypothesis/SKILL.md`
**Applies to:** User stories, epics, and any work that's too large to complete in a single sprint
