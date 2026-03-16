# /subtitle-farm — Parallel Subtitle Editing (Autonomous)

## When to use
Editor says "check email" or gives a brief. Agent handles everything: fetch brief, download files, build tracker, spawn parallel browser agents, execute edits, pull human in for proofing, incorporate feedback, deliver.

---

## The Flow

```
Editor at terminal
    │
    ▼
"Check email" ──→ Agent reads Gmail → finds brief + attachments
    │
    ▼
Agent downloads files to workspace/inputs/
    │
    ▼
Agent reads every .srt file → builds issue list per file (the BRAIN)
    │
    ▼
Agent creates Google Sheet → assignment tracker (file, issues, agent, status)
    │
    ▼
Editor says "go"
    │
    ▼
Agent spawns N parallel agents (one per file)
Each agent gets its own browser instance (Playwright or Claude in Chrome tab)
Each agent opens a subtitle editor in its browser
Each agent: reads file (knows WHAT) → screenshots editor (knows WHERE) → clicks/types (EXECUTES)
    │
    ▼
All agents working simultaneously
Orchestrator tracks progress in Google Sheet (updating cells as agents report)
    │
    ▼
First pass done → Orchestrator pulls human in for proofing
"5 files edited. Review ready. Starting with video_1."
    │
    ▼
Human reviews, gives feedback ("subtitle 12 still late", "reword line 45")
    │
    ▼
Agents incorporate feedback → final pass
    │
    ▼
Export → Notify: "Done. Files in outputs/. Sheet updated."
```

---

## Phase 1: Intake

### Mission I1: Check Email / Parse Brief
- [ ] Check Gmail (or read user's direct prompt)
- [ ] Find the brief: subject, body, attachments
- [ ] Extract from brief:
  - Video filenames + subtitle filenames
  - Editing instructions (if any specific requests)
  - Deadline
  - Client name (for sheet naming)
- [ ] Download all attachments to `workspace/inputs/`
- [ ] Confirm: "Got [N] video/subtitle pairs from [client]. Ready to analyze."

### Mission I2: Read All Files (The Brain)
- [ ] For EACH .srt file in `workspace/inputs/`, read it completely
- [ ] Parse every subtitle entry: sequence, timecodes, text
- [ ] Detect ALL issues per file:

**Timing**: overlaps, too-tight gaps (<80ms), suspiciously short (<0.5s) or long (>7s) durations
**Text**: lines >42 chars, >2 lines per sub, ALL CAPS, typos, empty text, whitespace
**Format**: bad timecodes, missing sequence numbers, missing blank lines, encoding

- [ ] Write issue list per file to `memory/issues_[filename].md`
- [ ] Count total: "video_1.srt: 32 issues (18 timing, 8 text, 4 overlap, 2 format)"

### Mission I3: Build Assignment Tracker (Google Sheet)
- [ ] Create Google Sheet: "[Client] Subtitle Batch — [date]"
- [ ] Sheet 1 — "Assignments":

| # | File | Subtitles | Duration | Issues | Agent | Status | Notes |
|---|------|-----------|----------|--------|-------|--------|-------|
| 1 | video_1.srt | 95 | 12:30 | 32 | Agent 1 | PENDING | |
| 2 | video_2.srt | 87 | 14:10 | 25 | Agent 2 | PENDING | |

- [ ] Sheet 2 — "Issue Breakdown" (per file: issue type, line, description, status)
- [ ] Share sheet link with editor: "Tracker ready: [link]"

---

## Phase 2: Execution

### Mission E1: Editor Says "Go"
- [ ] Wait for editor to confirm "go" (or proceed if brief says "auto-execute")
- [ ] Spawn N parallel agents — one per file

### Mission E2: Parallel Agent Launch

Each agent gets this context:

```
You are Editor Agent [N].
Your assignment: [filename].srt

TOOLS AVAILABLE:
- Playwright (browser_navigate, browser_click, browser_fill, browser_snapshot, browser_type, browser_upload)
  OR
- Claude in Chrome (navigate, computer, find, form_input, javascript_tool, read_page)

YOUR BRAIN (what to fix):
- Read: workspace/inputs/[filename].srt — full subtitle data
- Read: memory/issues_[filename].md — every issue pre-detected
- Read: config/editing-rules.md — quality standards

YOUR WORKFLOW:
1. Open browser → navigate to subtitle editor (subtitle-horse.com or similar)
2. Upload the .srt file (and .mp4 if timing verification needed)
3. Screenshot the editor → understand the UI layout:
   - Where is the subtitle list?
   - Where are the timecode fields?
   - Where is the text editor?
   - Where is the timeline?
4. For each issue in your issue list:
   a. You KNOW the problem (from file read): "Subtitle 5, start time 00:15:35,200, should be 00:15:34,200"
   b. Screenshot the editor → FIND the element (subtitle 5 in the list, or timecode field)
   c. Click/type to fix it (click timecode field → clear → type new value)
   d. Screenshot to verify the change took
   e. Log: "Fixed subtitle 5 timing: 00:15:35,200 → 00:15:34,200"
5. After all issues fixed: export the edited .srt from the browser
6. Save to workspace/outputs/[filename]_edited.srt
7. Update Google Sheet: your row → Status = "FIRST PASS DONE", Issues fixed = [N]
8. Report to orchestrator: "[filename] first pass complete. [N] fixed, [M] flagged."
```

**Spawn all agents in parallel:**
```
Agent 1 (background): "Editor Agent 1 — edit video_1.srt via browser"
Agent 2 (background): "Editor Agent 2 — edit video_2.srt via browser"
Agent 3 (background): "Editor Agent 3 — edit video_3.srt via browser"
Agent 4 (background): "Editor Agent 4 — edit video_4.srt via browser"
Agent 5 (background): "Editor Agent 5 — edit video_5.srt via browser"
```

### Mission E3: Monitor Progress
- [ ] As agents report back, update Google Sheet
- [ ] If an agent hits a blocker (editor won't load, upload fails): reassign to different editor tool
- [ ] Track: how many done, how many in progress, any failures

---

## Phase 3: Proofing

### Mission P1: Pull Human In
When all agents report "FIRST PASS DONE":
- [ ] Tell editor: "All [N] files edited. Ready for your review."
- [ ] For each file, present a summary:
  ```
  video_1.srt: 30/32 issues fixed. 2 flagged:
    - Subtitle 45: duration 0.3s — intentional or cut?
    - Subtitle 89: 8.2s long — split or leave?
  ```
- [ ] Update Google Sheet: all rows → Status = "PROOFING"

### Mission P2: Collect Feedback
- [ ] Editor reviews and gives feedback per file:
  - "video_1: subtitle 12 still feels late, push it 0.5s earlier"
  - "video_3: line 45 reword to 'We need to move faster'"
  - "video_5: looks good, approved"
- [ ] Log all feedback to `memory/feedback_[filename].md`

### Mission P3: Incorporate Feedback
- [ ] For each file with feedback: re-open the browser editor (or spawn a new agent)
- [ ] Apply each piece of feedback:
  - Navigate to the subtitle in the editor
  - Make the specific change the human requested
  - Screenshot to verify
- [ ] Update Google Sheet: Status = "FEEDBACK APPLIED"
- [ ] Report: "Feedback applied to [N] files. Ready for final approval."

### Mission P4: Final Approval
- [ ] Editor gives final OK (or another round of feedback — max 3 rounds)
- [ ] On approval: move to export

---

## Phase 4: Export & Deliver

### Mission X1: Export All Files
- [ ] Each agent exports its edited .srt from the browser editor
- [ ] Save all to `workspace/outputs/[filename]_edited.srt`
- [ ] Run `/subtitle-validator` on each output file
- [ ] If validation fails: fix and re-export

### Mission X2: Update Tracker & Notify
- [ ] Update Google Sheet: all rows → Status = "DELIVERED"
- [ ] Write batch summary to `memory/batch_[date].md`:

```markdown
## Batch Complete: [date]
Client: [name]
Files: [N]
Total issues fixed: [sum]
Feedback rounds: [count]
Time elapsed: [duration]

| File | Issues | Fixed | Feedback Items | Final Score | Status |
|------|--------|-------|----------------|-------------|--------|
| video_1.srt | 32 | 32 | 2 | 4.8/5 | DELIVERED |
| video_2.srt | 25 | 25 | 0 | 5.0/5 | DELIVERED |
```

- [ ] Notify editor: "Batch done. [N] files in outputs/. Sheet updated. Summary in memory/."

---

## Architecture: How Parallel Agents Work

```
                    ┌─────────────────┐
                    │   ORCHESTRATOR   │
                    │  (this skill)    │
                    │                  │
                    │ • Reads brief    │
                    │ • Analyzes files │
                    │ • Creates sheet  │
                    │ • Spawns agents  │
                    │ • Tracks progress│
                    │ • Runs proofing  │
                    └────────┬────────┘
                             │ spawns N agents in parallel
                ┌────────────┼────────────┐
                ▼            ▼            ▼
        ┌──────────┐  ┌──────────┐  ┌──────────┐
        │ Agent 1  │  │ Agent 2  │  │ Agent 3  │  ... Agent N
        │          │  │          │  │          │
        │ Browser 1│  │ Browser 2│  │ Browser 3│
        │ (tab/    │  │ (tab/    │  │ (tab/    │
        │  instance)│  │  instance)│  │  instance)│
        │          │  │          │  │          │
        │ Editor   │  │ Editor   │  │ Editor   │
        │ loaded   │  │ loaded   │  │ loaded   │
        │ with     │  │ with     │  │ with     │
        │ file 1   │  │ file 2   │  │ file 3   │
        └──────────┘  └──────────┘  └──────────┘

Each agent has:
  BRAIN: .srt file data + issue list (read from disk)
  EYES:  screenshots of editor UI (taken via browser tools)
  HANDS: Playwright clicks/types OR Claude in Chrome computer actions
```

**Browser tool selection** (auto-detect what's available):
1. If Playwright MCP connected → use `browser_navigate`, `browser_click`, `browser_fill`, `browser_snapshot`
2. If Claude in Chrome connected → use `navigate`, `computer`, `find`, `form_input`
3. Each agent can use a separate browser tab (Chrome) or separate page (Playwright)

**Shared state**: Google Sheet is the shared tracker. Agents update their row. Orchestrator reads the sheet to know overall progress.

---

## Rules

- **File read = brain.** Always read the .srt first. Know every issue before opening a browser.
- **Screenshot = eyes.** Agent figures out any editor's UI from the image. Tool agnostic.
- **Browser = hands.** Agent clicks, types, drags in the editor. This is where work happens.
- **Parallel is real.** N agents, N browser instances, working simultaneously.
- **Human is proofer, not executor.** Agent does all the work. Human reviews and gives feedback.
- **Google Sheet is command center.** Live tracker the human can watch.
- **Never lose data.** Write to `_edited.srt` — never overwrite originals.
- **Log everything.** Every edit, every feedback item, every export — logged to memory.
- **Max 3 feedback rounds.** If still not approved after 3: flag for manual review.
