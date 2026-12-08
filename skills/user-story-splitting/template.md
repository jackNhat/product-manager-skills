# User Story Splitting Template

Use this template to split a large story into smaller, independently deliverable user stories.

## Provenance
Adapted from `prompts/user-story-splitting-prompt-template.md` in the `https://github.com/deanpeters/product-manager-prompts` repo.

## Splitting Logic (Use in Order)
1. Workflow steps — only when each step has independent value
2. Business rule variations
3. Data variations
4. Data entry methods
5. Major effort
6. Simple / complex
7. Defer performance — never security, privacy, accessibility, or data integrity
8. Operations (CRUD)
9. Spike — research, not shippable value

## Output Template
```markdown
### Original Story
[Story written using `skills/user-story/template.md`]

### Suggested Splits
1. Split 1 using **[rule name]**:
   - [Left split story, using `skills/user-story/template.md`]
   - [Right split story, using `skills/user-story/template.md`]
2. Split 2 using **[rule name]**:
   - [Left split story]
   - [Right split story]
3. Split 3 using **[rule name]**:
   - [Left split story]
   - [Right split story]
```

## Notes
- Each split should deliver user value on its own.
- If no rule applies, propose a spike to de-risk and clarify before writing stories.
