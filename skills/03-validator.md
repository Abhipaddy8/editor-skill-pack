# /subtitle-validator — QA Before Delivery

## When to use
Called by orchestrator after all editor agents finish their first pass (and after feedback rounds). Validates every output file before marking DELIVERED.

---

## Instructions

### Pass 1: File Validation (Read the Output)

For each `workspace/outputs/*_edited.srt`:

1. **Read the file** — parse every entry
2. **Check all rules** (from config/editing-rules.md):

| Rule | Check | Auto-fix? |
|------|-------|-----------|
| Sequence numbers sequential | 1, 2, 3... no gaps/dupes | Yes — renumber |
| Timecode format | HH:MM:SS,mmm --> HH:MM:SS,mmm | No — flag |
| Start < End | Each sub's start before its end | No — flag |
| No overlaps | Sub N end <= Sub N+1 start | Yes — push N+1 forward |
| Text not empty | Every sub has text | Yes — remove empty, renumber |
| Line length <= 42 | Each line max 42 chars | Yes — re-split |
| Max 2 lines | No more than 2 lines per sub | Yes — re-split |
| No trailing whitespace | Clean line endings | Yes — trim |
| Blank line separators | Exactly 1 between entries | Yes — fix |
| File ends with newline | Last char is \n | Yes — add |

3. **Auto-fix what you can**, write fixes to the file
4. **Flag what you can't** — malformed timecodes, start > end

### Pass 2: Diff Against Original

1. Read original: `workspace/inputs/[filename].srt`
2. Read edited: `workspace/outputs/[filename]_edited.srt`
3. Compare:
   - Same subtitle count (±empties removed is OK)
   - No text accidentally deleted
   - Total duration roughly same (±5s)
   - No NEW issues that weren't in the original
4. If edited has MORE problems than original → **FAIL** — editor made it worse

### Pass 3: Score

| Score | Meaning |
|-------|---------|
| 5.0 | Perfect — zero issues |
| 4.0-4.9 | Minor auto-fixes applied (whitespace, renumbering) |
| 3.0-3.9 | Some real fixes needed (overlaps, line splits) |
| 2.0-2.9 | Significant issues — send back to editor agent |
| < 2.0 | Major problems — needs human review |

---

## Output

Write per file to `memory/validation_[filename].md`:

```markdown
# Validation: [filename]_edited.srt

## Score: [X.X]/5.0

## Checks
- Sequence numbers: PASS
- Timecodes: PASS
- No overlaps: PASS (2 auto-fixed)
- Text length: PASS
- Blank lines: PASS

## Diff vs Original
- Subtitle count: 95 → 94 (1 empty removed)
- Text preserved: PASS
- Duration delta: +0.2s

## Verdict: APPROVED / REWORK / HUMAN REVIEW
```

Update Google Sheet row for each file with score + verdict.

---

## Rework Flow

If any file < 3.5 or REWORK verdict:
1. Write specific issues to `memory/rework_[filename].md`
2. Tell orchestrator: "[filename] needs rework — issues in memory/"
3. Orchestrator re-spawns editor agent for that file
4. Re-validate after rework
5. Max 2 rework cycles → then HUMAN REVIEW
