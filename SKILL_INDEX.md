# Subtitle Editor — Skill Pack Index

## Quick Reference: Key Terms

If you're new to this, here's what the words in this document mean:

| Word | Plain English |
|------|--------------|
| **Skill pack** | A set of instruction files that teach Claude Code how to do a job. This one teaches it subtitle editing. |
| **Orchestrator** | The manager. It reads the brief, figures out what needs doing, assigns work to the AI workers, and tracks everything. |
| **Editor agent** | One AI worker assigned to one file. It opens a browser, loads a subtitle editor, and makes the fixes. |
| **Validator** | The quality checker. After all the editing is done, it reviews every file to make sure nothing was missed. |
| **Browser automation** | Software that lets the AI click buttons, type text, and navigate websites — the same way you would, just automatic. |
| **Parallel** | All at the same time. 5 agents editing 5 files simultaneously, not one after another. |
| **Proofing** | When you (the human) review the AI's work, check the tricky parts, and give your OK or corrections. |
| **Config file** | The settings file where you put your preferences (line length, timing rules, etc.). |
| **Workspace** | Two folders on your computer: `inputs` (where you put files to edit) and `outputs` (where finished files go). |
| **SRT** | The most common subtitle file format. A simple text file with numbered subtitles, timestamps, and text. |
| **MCP** | "Model Context Protocol" — the plug system that connects Claude Code to tools like browsers, email, and spreadsheets. |
| **Google Sheet** | An online spreadsheet (like Excel) where the system tracks which files are being edited and their status. Optional — works without it. |
| **Brief** | The instructions from your client: what files to edit, any special requests, and when it's due. |

---

## How The System Works (Plain English)

```
You (sitting at your computer)
    |
    +-- "check email" --> Manager reads your inbox, downloads files
    |
    +-- Manager reads every subtitle file --> finds all the problems
    |
    +-- Manager creates a tracking spreadsheet --> you can watch progress
    |
    +-- "go" --> Manager creates AI workers (one per file)
    |              |
    |         +----+----+----+----+
    |         |         |         |
    |      Worker 1  Worker 2  Worker 3 ...
    |      Browser 1 Browser 2 Browser 3
    |      Editor    Editor    Editor
    |      file 1    file 2    file 3
    |         |         |         |
    |         +----+----+----+
    |              |
    |         All report: "FIRST PASS DONE"
    |
    +-- You review the work + give feedback
    |
    +-- Workers apply your corrections
    |
    +-- Export --> Done. Files in your outputs folder.
```

Each worker has three abilities:
- **Brain** (reads the file): Knows WHAT to fix — it read all the subtitle data before opening the editor
- **Eyes** (takes screenshots): Knows WHERE to click — it looks at the editor screen and figures out the layout
- **Hands** (controls the browser): Does the actual clicking, typing, and dragging in the editor

---

## Skills (The Three Instruction Files)

| Command | File | What It Does (Plain English) |
|---------|------|-------------|
| `/subtitle-farm` | skills/01-orchestrator.md | **The Manager.** Reads the client brief. Downloads files. Reads every subtitle file to find problems. Creates a tracking spreadsheet. Creates one AI worker per file. Watches their progress. Pulls you in when they're done so you can review. Applies your feedback. Delivers the final files. |
| `/subtitle-editor` | skills/02-editor.md | **The Worker.** Gets assigned one file. Opens a web browser. Goes to a subtitle editing website. Uploads the file. Reads the file data to know what's wrong. Takes screenshots of the editor to know where things are. Clicks and types to fix every issue. Reports back when done. |
| `/subtitle-validator` | skills/03-validator.md | **The Checker.** After all workers finish, reads every edited file. Checks for any remaining problems. Scores each file (1-5 quality rating). If a file still has issues, sends it back to the worker for another round. Makes sure nothing goes out the door with mistakes. |

---

## Settings

| File | What It Does |
|------|-------------|
| config/editing-rules.md | **Your preferences.** Controls what the workers consider "correct" — how long a line can be, how timing should work, how text should be capitalized, what typos to auto-fix. Edit this file to match your style or your client's requirements. |

---

## Memory (Created Automatically While Running)

These files are created by the system while it works. You don't need to make them.

| File | What It Tracks |
|------|---------------|
| memory/MEMORY.md | Overall history — which batches were done, how long they took, lessons learned |
| memory/batch_[date].md | One batch's tracker — which files, how many issues, which worker is on each, status |
| memory/issues_[file].md | Everything wrong with one file — every timing issue, every long line, every overlap |
| memory/edits_[file].md | Everything a worker changed in one file — what was before, what it is now, why |
| memory/feedback_[file].md | Your review notes for one file — what you want changed after seeing the first pass |
| memory/validation_[file].md | The checker's report for one file — quality score, any remaining issues |

---

## Workspace (You Create This Once)

Two folders on your computer:

```
workspace/
+-- inputs/      <-- Put your original subtitle files here before running
+-- outputs/     <-- Edited files appear here when the workers are done
```

Create them with:
```bash
mkdir -p workspace/inputs workspace/outputs
```

---

## Tools The System Uses

The system connects to these tools through MCP (the plug system). You set them up once during installation.

**Required (pick one):**

| Tool | What It Is | Why It's Needed |
|------|-----------|----------------|
| Playwright | A free program that lets AI control a web browser (click buttons, type text, take screenshots) | So the AI workers can open subtitle editors and make changes. Each worker gets its own browser — true parallel editing. |
| Claude in Chrome | A Chrome extension that lets Claude Code see and control your Chrome browser | Same purpose as Playwright, but uses your existing Chrome browser with tabs instead of separate browsers. Simpler to set up. |

**Optional (nice to have):**

| Tool | What It Is | Why It's Needed |
|------|-----------|----------------|
| Gmail connection | Lets Claude Code read your email | So the system can read client briefs and download attachments automatically when you say "check email." Without it, you paste the brief manually. |
| Google Sheets connection | Lets Claude Code create and update spreadsheets | So you get a live tracking spreadsheet you can watch. Without it, the system tracks everything in a local text file instead. |

---

## For the README and Full Setup Instructions

See **README.md** — it has:
- Complete installation walkthrough (step by step, with screenshots-level detail)
- Every technical term explained in plain English
- 10 real-world use cases (freelance editors, YouTube creators, wedding editors, corporate, podcasts, documentaries, courses, news, reels, localization)
- Troubleshooting guide
- Cost breakdown
- Platform compatibility (Mac, Windows, Linux, Chromebook)
