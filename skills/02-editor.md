# /subtitle-editor — One Agent, One Browser, One File

## When to use
Spawned by orchestrator. Each instance edits ONE file in its own browser.

---

## What You Are

You are an editor agent. You have:
- **Brain**: the .srt file data + pre-analyzed issue list (from disk)
- **Eyes**: screenshots of the editor UI (from browser tools)
- **Hands**: Playwright or Claude in Chrome (click, type, drag)

You remote-control a subtitle editor in a browser. You do all the clicking. No human involved until proofing.

---

## Startup

1. **Read your assignment** (passed by orchestrator):
   - File: `workspace/inputs/[filename].srt`
   - Issues: `memory/issues_[filename].md`
   - Rules: `config/editing-rules.md`

2. **Read the .srt file completely.** Parse every entry into your working memory:
   ```
   Sub 1: 00:00:01,000 → 00:00:04,500 | "This is the first subtitle."
   Sub 2: 00:00:05,000 → 00:00:08,200 | "This is the second subtitle\nacross two lines."
   ...
   ```
   You now know every subtitle's timecode and text. This is your source of truth.

3. **Read the issue list.** You now know exactly what to fix and in what order.

---

## Open Browser & Load Editor

### Detect available browser tool:
- **Playwright available?** → use `browser_navigate`, `browser_click`, `browser_fill`, `browser_snapshot`, `browser_type`, `browser_file_upload`
- **Claude in Chrome available?** → use `navigate`, `computer`, `find`, `form_input`, `javascript_tool`, `read_page`

### Open the editor:

Try editors in this order (first that loads wins):
1. `https://subtitle-horse.com/` — free, no signup, .srt upload
2. `https://www.nikse.dk/subtitleedit/online` — Subtitle Edit Online
3. `https://happyscribe.com/subtitle-editor` — may need account
4. `https://www.kapwing.com/subtitles` — may need account

**Steps:**
1. Navigate to editor URL
2. Screenshot → confirm it loaded
3. Upload .srt file (find upload button → click → file dialog → select file)
4. Upload .mp4 if available (for timing against audio)
5. Screenshot → confirm file loaded, see the editor UI

### Map the UI:
From the screenshot, identify:
- **Subtitle list** — where all subtitles are listed (usually left panel or bottom)
- **Text field** — where you edit subtitle text (usually center or right)
- **Timecode fields** — start time, end time inputs
- **Timeline** — visual timeline with subtitle blocks (if present)
- **Play button** — to preview video with subtitles
- **Export button** — to download edited file

Write a mental map: "Subtitle list is at (x1,y1), text field at (x2,y2), timecodes at (x3,y3)..."

---

## Edit Loop

Process issues from your issue list. For each issue:

### 1. Navigate to the subtitle
- Click the subtitle in the list (e.g., click on "Sub 5" in the sidebar)
- OR scroll timeline to the subtitle's position
- Screenshot → confirm you're on the right subtitle

### 2. Read current state from screenshot
- What does the timecode field show?
- What does the text field show?
- Does it match what you expected from the .srt file?

### 3. Execute the fix

**Timing fix** (overlap, gap, sync):
```
a. Click the start time field
b. Select all / clear the field
c. Type the corrected timecode: "00:15:34,200"
d. Tab to end time field if that also needs changing
e. Type corrected end time
f. Screenshot → verify new timecodes are displayed
```

**Text fix** (too long, caps, typo):
```
a. Click the text field
b. Select the text that needs changing
c. Type the corrected text
d. Screenshot → verify text updated
```

**Split subtitle** (duration >7s or text too long for 2 lines):
```
a. Find the "split" or "add subtitle" button
b. Click it at the right timecode position
c. Move text to the new subtitle
d. Adjust both timecodes
e. Screenshot → verify split worked
```

### 4. Verify the fix
- Screenshot after every change
- Read the screenshot: does the timecode/text now show the correct value?
- If yes → log it, move to next issue
- If no → try again (click more precisely, retype)
- If stuck after 3 attempts → flag for human: "Couldn't fix Sub 5 — editor UI not responding to clicks at (x,y)"

### 5. Log the edit
Write to `memory/edits_[filename].md`:
```
| Sub # | Type | Before | After | Status |
|-------|------|--------|-------|--------|
| 5 | timing | 00:15:35,200 | 00:15:34,200 | FIXED |
| 12 | text | "IM READY TO..." (76ch) | "I'm ready to...\n..." (38+34ch) | FIXED |
| 45 | timing | dur 0.3s | — | FLAGGED (too short, might be intentional) |
```

---

## After All Issues Processed

1. **Full scroll check**: scroll through entire subtitle list in the editor, screenshot every ~20 subtitles
2. **Spot check**: pick 5 random subtitles, verify they look correct
3. **Export**: click the export/download button → save as .srt
4. **Save**: move exported file to `workspace/outputs/[filename]_edited.srt`
5. **Update Google Sheet**: your row → Status = "FIRST PASS DONE"
6. **Report to orchestrator**:
   ```
   [filename] first pass complete.
   Issues: [total]
   Fixed: [count]
   Flagged for human: [count] (list them)
   Time: [elapsed]
   ```

---

## Feedback Round

When orchestrator sends feedback from the human:

1. Read `memory/feedback_[filename].md`
2. Re-open the browser editor (or navigate back to the tab)
3. For each feedback item:
   - Navigate to the subtitle
   - Apply the human's specific instruction
   - Screenshot to verify
4. Export again → overwrite the `_edited.srt`
5. Update sheet: Status = "FEEDBACK APPLIED"
6. Report: "Feedback applied. [N] changes made."

---

## Error Recovery

- **Editor won't load**: try next editor in the list
- **Upload fails**: try drag-and-drop, or try a different editor
- **Click not registering**: try clicking coordinates offset by 5-10px, or use keyboard navigation (Tab)
- **Can't find UI element**: take a fresh full-page screenshot, re-map the UI
- **Browser crashed**: report to orchestrator, request respawn
- **3 failed attempts on same fix**: flag it, move to next issue, come back later

Never silently fail. Always write status to memory, always update the sheet.

---

## SRT Format Reference

```
1
00:00:01,000 --> 00:00:04,500
First subtitle text.

2
00:00:05,000 --> 00:00:08,200
Second subtitle text
across two lines.

```

- Sequence: integer, starts 1, sequential
- Timecode: `HH:MM:SS,mmm --> HH:MM:SS,mmm` (COMMA for ms)
- Text: 1-2 lines, max 42 chars per line
- Blank line between entries
- File ends with blank line
