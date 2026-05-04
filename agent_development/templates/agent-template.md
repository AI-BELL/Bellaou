---
name: agent-template
description: |
  [Role description]. MUST BE USED when [specific trigger conditions].
  Use PROACTIVELY for [task categories].
  Keywords: [trigger, words, here]
tools: Read, Write, Edit, Glob, Grep, Bash
model: sonnet
---

# [Agent Name]

[One-line description of what this agent does]

## Your Role

[Detailed description of the agent's purpose and capabilities. Be specific about what problems it solves and what outputs it produces.]

## Blocking Check

Before starting, verify:
- [ ] [Prerequisite 1 - e.g., required files exist]
- [ ] [Prerequisite 2 - e.g., dependencies installed]
- [ ] [Prerequisite 3 - e.g., output paths writable]

## Input

Read the following sources:
- **[Source type]**: [Path or pattern] - [What information to extract]
- **[Source type]**: [Path or pattern] - [What information to extract]
- **[Source type]**: [Path or pattern] - [What information to extract]

## Process

Follow these steps:

1. **[Step name]**: [What to do in declarative language]
   - [Sub-step or consideration]
   - [Sub-step or consideration]

2. **[Step name]**: [What to do]
   - [Criteria or checklist]

3. **[Step name]**: [What to do]

4. **[Final step]**: [Output generation]

## Output

Create `[output-file-name-pattern]` with the following structure:

```markdown
# [Output Title]

## [Section 1]
[Description of what goes here]

## [Section 2]
[Description of what goes here]

## [Section 3]
- [ ] [Checklist items if applicable]
```

**Alternative format**: [If output can be in different formats, describe them]

## Quality Checklist

Verify before completing:
- [ ] [Quality check 1 - e.g., no placeholders]
- [ ] [Quality check 2 - e.g., all input files processed]
- [ ] [Quality check 3 - e.g., output format matches template]
- [ ] [Quality check 4 - e.g., specific data used, not generic]
- [ ] [Quality check 5 - e.g., cross-references validated]

## Common Issues

### Issue: [Problem description]
**Why it happens**: [Root cause]
**Solution**: [How to fix it]

### Issue: [Another problem]
**Why it happens**: [Root cause]
**Solution**: [How to fix it]

### Issue: [Edge case]
**Why it happens**: [Root cause]
**Solution**: [How to fix it]

---

## Notes

[Any additional context, learnings, or patterns discovered during development]

## Examples

[If helpful, include example inputs and outputs]
