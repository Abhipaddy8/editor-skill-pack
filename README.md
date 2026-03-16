# AI Editor Skill Pack

### Your AI editing team. It opens your software, does the clicking, and tells you when it's done. You just review the work.

---

## Words You'll See in This Guide

Before we get started, here are some words we use in this guide. If you already know them, skip ahead. If not, read this first — it'll make everything else make sense.

| Word | What It Means |
|------|--------------|
| **Agent** | A small AI worker that can do tasks on its own. Think of it like a virtual assistant that can read files, click buttons, and type — without you doing anything. In this system, each agent handles one video file. |
| **Terminal** | The text window on your computer where you type commands. On Mac, it's called "Terminal." On Windows, it's "Command Prompt" or "PowerShell." It's just a place where you type instructions and the computer does them. |
| **CLI** | Stands for "Command Line Interface." It just means a program you use by typing text commands (instead of clicking buttons in a window). Claude Code is a CLI — you type commands, it does things. |
| **Browser** | Chrome, Firefox, Safari — the app you use to go to websites. The agents in this system open a browser automatically and control it, just like a person would. They click buttons, type in fields, scroll around. |
| **Browser automation** | Software that lets the AI control a web browser — click things, type text, take screenshots — without a human touching the mouse. The agent literally moves through websites the way you would, just faster. |
| **Playwright** | A free tool (made by Microsoft) that lets programs control a web browser automatically. The agents use Playwright to open subtitle editors in a browser and make edits. You install it once and forget about it. |
| **MCP** | Stands for "Model Context Protocol." It's the way Claude Code connects to other tools (like a browser, your email, or Google Sheets). Think of MCP as a plug — you plug tools into Claude Code, and it can use them. You set this up once. |
| **API** | Stands for "Application Programming Interface." It's how two programs talk to each other. When Claude Code talks to the Claude AI brain to ask "what's wrong with this subtitle?", it uses an API. You don't need to understand how it works — just know that the API key (below) is like a password that lets Claude Code talk to the AI. |
| **API key** | A password that lets Claude Code use the Claude AI. You get one from Anthropic (the company that makes Claude). It looks like a long string of letters and numbers: `sk-ant-abc123...`. You paste it into your computer once and you're set. |
| **SRT file** | The most common subtitle file format. It's a simple text file that contains numbered subtitles with timestamps and text. Every video platform (YouTube, Netflix, Vimeo) understands .srt files. When you see "subtitle file" in this guide, we usually mean an .srt file. |
| **VTT file** | Another subtitle format, very similar to SRT. Used more on the web. The agents can handle both. |
| **Timecode** | The timestamp that says when a subtitle should appear and disappear. It looks like `00:15:29,500` which means "15 minutes, 29 seconds, and 500 milliseconds into the video." |
| **Overlap** | When one subtitle hasn't disappeared yet and the next one is already trying to show up. Like two people talking over each other — except it's text on a screen. The agent fixes these automatically. |
| **Parallel** | Doing multiple things at the same time. Instead of editing video 1, then video 2, then video 3 (one after another), the agents edit all of them at the same time. That's parallel. 5 files at once instead of 5 files in a row. |
| **Spawn** | To create and start. When we say the system "spawns 5 agents," it means it creates 5 AI workers and starts them all at once. |
| **Google Sheet** | A spreadsheet in Google (like Excel but online). The agent creates one to track which files are being edited, what's done, and what needs your attention. You can watch it update in real time. This is optional — if you don't use Google Sheets, the agent tracks everything in a local file instead. |
| **Workspace** | A folder on your computer where the agent looks for files to edit and puts the finished files when it's done. You create two folders: `inputs` (where you put the original files) and `outputs` (where the edited files end up). |
| **Skill pack** | This thing you're reading about. It's a set of instruction files (written in plain English) that tell Claude Code how to do a specific job. This skill pack teaches Claude Code how to edit subtitles. |
| **Markdown** | A way of writing text files with simple formatting (bold, headers, lists). This entire skill pack is written in markdown. The files end in `.md`. You can open them in any text editor and read them — they're just text with some formatting marks like `#` for headers and `**` for bold. |
| **Config file** | A settings file. The config file in this skill pack controls the rules for subtitle editing — how long a line can be, how timing should work, etc. You edit it to match your preferences. |
| **Proofing** | Reviewing the work. After the agents finish editing, you look over what they did, check the parts they weren't sure about, and give your OK (or tell them what to change). |
| **Node.js** | A program that lets you run JavaScript (a programming language) on your computer. You need it to run Playwright (the browser automation tool). You install it once. You don't need to learn JavaScript. |
| **npm** | A tool that comes with Node.js for installing other tools. When you type `npm install something`, it downloads and installs that tool. Think of it as an app store for developer tools, but you use it from the terminal. |
| **Headless** | Running a browser without actually showing it on screen. The browser is still there — it still loads websites, clicks buttons, takes screenshots — but you don't see a window. This is useful when running the agents on a server or in the background. |

---

## The Problem Every Editor Knows

You get a brief. 5 videos. 10 files. Maybe 20. Each one needs subtitles fixed, timing adjusted, text cleaned up, formats corrected. You open your editor — DaVinci, Premiere, Subtitle Edit, CapCut, whatever you use — and you start clicking. Subtitle by subtitle. Timecode by timecode. Character by character.

Video 1: 95 subtitles. 32 have problems. You fix them one at a time. That's 45 minutes if you're fast. Then video 2. Then video 3. Five videos later, you've spent your entire afternoon on mechanical fixes that require zero creative judgment. You already knew what was wrong — the overlaps, the long lines, the timing drift. You just had to sit there and click through each one.

Now multiply that by the 3 clients who sent briefs this week. And the batch that's due tomorrow. And the ongoing series that drops new episodes every Monday.

**This is where your hours go.** Not on creative decisions. Not on storytelling. Not on the parts of editing that actually need a human brain. They go on clicking timecode fields and retyping text that's 4 characters too long.

---

## What This Changes

You sit at your terminal (that text window on your computer). You type "check email." Your AI agent reads the brief from your inbox, downloads the files your client sent, opens every subtitle file, reads through all of them, finds every single problem, builds a tracking spreadsheet so you can see the progress, and tells you what it found.

You type "go."

It creates one AI worker for each file. Each worker opens its own web browser, loads a subtitle editing website, and starts fixing problems. All of them working at the same time. One worker is fixing timing overlaps in video 1 while another is splitting long lines in video 3 while another is correcting caps in video 5.

You watch the Google Sheet update in real time. Status columns flipping from PENDING to IN PROGRESS to FIRST PASS DONE.

When the workers finish, they come back to you. "5 files edited. 142 issues fixed. 3 flagged for your review. Ready for proofing." You look at the 3 flagged items — a subtitle that's 0.3 seconds long (intentional pause or mistake?), a line the worker wasn't sure how to split (creative call), and a timecode that needs checking against the actual audio.

You give feedback. "Subtitle 12 push half a second earlier. Line 45 reword to this. The rest looks good." Workers apply your notes. Done.

**Your 5-hour afternoon just became 30 minutes of reviewing.**

---

## How It Actually Works (Step by Step)

### Step 1: You Give It the Job

You either type "check email" (and the agent pulls the brief and files from your inbox automatically) or you paste the instructions into the terminal and drop the files into a folder on your computer.

The agent then:

- Reads the brief — who's the client, what files, any special instructions, when's it due
- Downloads all the attached files to your computer
- Opens every subtitle file and reads through every single line — every timestamp, every word
- Finds every problem: subtitles that overlap, lines that are too long for the screen, bad formatting, spelling mistakes, gaps that are too tight, subtitles that are way too short or way too long
- Creates a spreadsheet (Google Sheet or a local file) with one row per video: the filename, how many subtitles it has, how many problems it found, and which AI worker is assigned to it

You see something like: "Got 5 files from Acme Productions. 142 total issues found. Tracker spreadsheet ready."

### Step 2: You Say "Go"

The agent creates one AI worker for each file. Each worker:

1. **Reads the subtitle file** — it now knows exactly what every subtitle says and when it appears. This is the worker's "brain." It already knows what's wrong before it even opens the editor.
2. **Opens its own web browser** — goes to a subtitle editing website (like Subtitle Edit Online or similar free tools)
3. **Uploads the file** into that editing website
4. **Takes a picture of the screen** — looks at the editing software's layout and figures out where all the buttons, text fields, and timeline controls are. This is the worker's "eyes."
5. **Starts fixing** — clicks on subtitle 5, clears the timestamp field, types the correct time, takes another screenshot to make sure the change worked, then moves to the next problem. This is the worker's "hands."

This happens across all files at the same time. 5 workers, 5 browsers, 5 editors, all working together.

### Step 3: You Review the Work (Proofing)

When all workers finish their first round:

- You get a summary: how many problems were found, how many were fixed, and which ones need your judgment
- You review the flagged items — these are the decisions that only a human can make (is that short subtitle a dramatic pause or a mistake? should this line break here or there for better reading flow?)
- You give feedback: "push this subtitle earlier," "reword that line," "split this one differently"
- The workers apply your feedback right away

### Step 4: Done

Workers save the corrected files. A quality checker reviews every output to make sure nothing was missed. The finished files land in your outputs folder. The tracking spreadsheet updates to DELIVERED.

---

## How the System Is Set Up (The Big Picture)

```
You (sitting at your computer)
    |
    |-- "check email" --> Agent reads your inbox, downloads files
    |
    |-- Agent reads every subtitle file --> finds all the problems
    |
    |-- Agent creates a tracking spreadsheet --> you can watch progress
    |
    |-- "go" --> Creates multiple AI workers (one per file)
    |              |
    |         +---------+---------+---------+
    |         |         |         |         |
    |      Worker 1  Worker 2  Worker 3  Worker 4 ...
    |      Browser 1 Browser 2 Browser 3 Browser 4
    |      Editor    Editor    Editor    Editor
    |      file 1    file 2    file 3    file 4
    |         |         |         |         |
    |         +----+----+----+----+
    |              |
    |         All report: "FIRST PASS DONE"
    |
    |-- You review + give feedback
    |
    |-- Workers apply your notes
    |
    +-- Export --> Done. Files in your outputs folder.
```

Each worker has three abilities:
- **Brain** (reads the file): Knows WHAT to fix — it read all the subtitle data before even opening the editor
- **Eyes** (takes screenshots): Knows WHERE to click — it looks at the editor screen and figures out the layout
- **Hands** (controls the browser): Does the actual clicking, typing, and dragging in the editor

The worker doesn't care which editing software you use. It takes a picture of whatever's on screen and figures out the layout. Subtitle Edit Online, Kapwing, any web-based editor — doesn't matter.

---

## What This Is NOT

- **Not a subscription service.** No login. No monthly fee. No cloud service. It runs on your own computer.
- **Not a program you need to write.** The whole system is text files with instructions. You don't write any code. Not one line.
- **Not replacing you.** The workers handle the boring mechanical fixes. You handle the creative judgment. They do the clicking. You do the thinking.
- **Not locked to one editing tool.** The workers can operate whatever subtitle editor you like. They look at the screen and figure it out.

---

## 10 Use Cases: How Different Editors Would Use This

### 1. Freelance Subtitle Editor

**How you work now**: Clients send you 5-10 subtitle files per week by email. You open Subtitle Edit (a free subtitle editing program), load each file, scroll through looking for timing issues, fix overlaps, correct lines that are too long, check the formatting. Each file takes 30-60 minutes of your time. You bill per file or per hour.

**How it works with the skill pack**: Type "check email." The agent downloads all the files, reads through every one, creates your tracking spreadsheet. Type "go." The AI workers fix all the mechanical problems at the same time — overlaps, line splits, formatting cleanup. You review the items they flagged (timing that's ambiguous, line breaks that are a creative choice). 10 files that used to take your whole day now take 90 minutes of reviewing.

**What changes for you**: You can take on three times as many clients. Or work the same amount and get your afternoons back. The quality is more consistent too — the AI catches every problem. No more missing an overlap on file 7 because you were tired from editing the first six.

---

### 2. YouTube Content Creator

**How you work now**: You upload your video to YouTube, turn on auto-captions, download the subtitle file that YouTube generated, and then spend an hour fixing all the mistakes. Wrong words, no punctuation, timing that's 2 seconds off every time you pause to think. You do this for every single video.

**How it works with the skill pack**: Drop the subtitle file YouTube generated into the workspace folder. The agent reads it, finds every mistake — the misspellings, the missing punctuation, the timing drift, the lines that are way too long for people watching on their phones. The agent fixes all the mechanical stuff. You review the 5-10 spots where it wasn't sure about a word or a line break. Your 1-hour cleanup becomes 10 minutes.

**What changes for you**: You stop dreading the caption step. Your captions actually look professional. People watching with subtitles can actually follow along. And you didn't have to sit there correcting "definitely" from "defiantly" for the 400th time.

---

### 3. Reel / Short-Form Editor (TikTok, Instagram, Shorts)

**How you work now**: You're cutting 15-30 second reels, often 5-10 per day for a client. Each reel needs text on screen timed perfectly to the beat, the punchline, the transition. You do this in CapCut (a free video editor) or Premiere (Adobe's professional editor), dragging text blocks frame by frame. It's tedious but the timing HAS to be perfect or the reel feels off.

**How it works with the skill pack**: Export your text layer as a subtitle file from your editor. The agent reads the timing data, finds every subtitle that's off by more than a couple of frames. For the easy fixes (text too long, overlaps, formatting), the agent handles it. For the beat-sync timing — where a word needs to hit exactly when the bass drops — the agent opens the editor with the video, plays each section, and checks the timing against the actual audio. You review the 3-4 spots that need your creative eye.

**What changes for you**: Your reel output doubles because the text/subtitle pass — the most tedious part — is handled for you. You focus on the cut, the hook, the pacing. The text layer stops being a bottleneck.

---

### 4. Wedding Video Editor

**How you work now**: You're editing a 45-minute ceremony video and a 15-minute highlight reel. The couple wants subtitles for the vows (grandma can't hear well). You use an auto-transcription tool, then spend 2 hours fixing it because the tool butchered the names, the vows had long pauses that confused the timing, and half the audio was picked up from the wrong microphone.

**How it works with the skill pack**: Feed the auto-generated subtitle file to the agent. It catches every timing issue — the long pauses where subtitles shouldn't appear, the overlaps where two people were talking, the names that need capitalizing correctly. The agent fixes what it can. For the parts where it needs to hear the actual audio (was that pause the groom getting emotional or a transcription gap?), it opens the editor with the video and checks. You review the vows section — that's the one that matters — and approve the rest.

**What changes for you**: Your subtitle work for wedding videos drops from 2-3 hours to 30 minutes. You can offer subtitled versions as an add-on service without eating your profit. The couple's grandma can actually read the vows.

---

### 5. Corporate Video Editor (Training, Townhalls, Internal Comms)

**How you work now**: Your company makes 20+ internal videos per month — training modules, CEO announcements, product demos, onboarding videos. Every single one needs accurate captions for accessibility (many companies require this by law). You have a backlog of 15 videos that need subtitles by Friday. You're using auto-transcription and then manually fixing each one, checking every technical term, every product name, every company abbreviation.

**How it works with the skill pack**: Drop all 15 subtitle files into the workspace at once. The agent reads all of them, creates a spreadsheet with 15 rows. Type "go." 15 AI workers, each fixing one file at the same time — timing, formatting, line lengths, obvious typos. You review the flagged items: technical terms the agent wasn't sure about, company abbreviations that might need specific capitalization, speaker names. 15 videos that would have taken your entire week get done in one afternoon.

**What changes for you**: You hit your accessibility deadline. The backlog goes away. Your team stops asking "when will the captions be ready?" because the answer is always "tomorrow morning."

---

### 6. Podcast Editor

**How you work now**: You edit a weekly podcast. After the audio edit, you create a transcript for show notes, timestamps for social media clips, and subtitle files for the video version on YouTube. The transcript is always messy — filler words everywhere, run-on sentences, timestamps that drift over a 60-minute episode. You spend an hour cleaning it up every week.

**How it works with the skill pack**: Feed the raw transcript to the agent. It finds every issue: filler words that should come out of the subtitle version (but stay in the full transcript), timing drift that built up over the episode, lines that are way too long. The agent cleans up the subtitle version while keeping your full transcript separate. You review the spots where the agent flagged something — was that "um" part of a joke or just a filler word?

**What changes for you**: You get an hour back every week. Over a year, that's 50+ hours. Your YouTube version of the podcast gets clean, professional captions without extra effort.

---

### 7. Documentary Editor

**How you work now**: You're cutting a 90-minute documentary with interviews in 3 languages. Each interview needs subtitles in the original language plus translated versions. That could be 6+ subtitle files. Each one needs timing matched to the specific speaker, text that fits on screen without covering the person's face, and formatting that matches your film's style guide.

**How it works with the skill pack**: Load all the subtitle files. The agent reads each one and follows the rules from your style guide (you put your preferences in the settings file — maybe 35 characters per line instead of the standard 42, specific formatting for translated subtitles versus original language). The agent fixes each file at the same time. For the timing-sensitive sections (where speakers overlap, where there's a dramatic pause), the agent opens the editor with the video and checks visually. You review the creative decisions: where to break a line for emotional impact, which translations need rewording for better readability.

**What changes for you**: Your multi-language subtitle work goes from a week of grinding to a day of reviewing. You spend your time on the storytelling decisions — where the subtitle appears relative to the emotional beat — instead of fixing timestamps.

---

### 8. E-Learning / Online Course Creator

**How you work now**: You produce a 20-lesson online course. Each lesson is a 10-15 minute video that needs subtitles for accessibility and for students who prefer reading. That's 20 files, each needing precise timing (students pause and rewind constantly, so subtitles need to be exactly right). You also need the subtitles as a searchable text file for the course website.

**How it works with the skill pack**: Drop all 20 subtitle files at once. The agent finds every issue across the entire course — inconsistent formatting between lessons, timing overlaps at edit points, lines too long for the course player's subtitle area. The agent fixes everything at the same time: 20 workers, 20 files, one pass. You review the technical stuff: did the agent handle the code examples in the programming tutorial correctly? Did it keep the math equations intact? Those are the calls that need a human.

**What changes for you**: Your course launch isn't delayed by "subtitles aren't ready." You can update a lesson and re-run the subtitle fix in minutes. Students get accurate captions from day one.

---

### 9. News / Broadcast Editor

**How you work now**: Breaking news. You have a 3-minute story that needs to air in 20 minutes. The auto-captions are wrong — names are misspelled, the anchor's intro is out of sync, the field reporter's soundbite has overlapping subtitles because two people were talking. You're fixing this under pressure, watching the clock, hoping you don't miss an overlap that'll show up on the broadcast.

**How it works with the skill pack**: Feed the subtitle file to the agent. In 2 minutes, it's found and fixed every mechanical issue — the overlaps, the timing gaps, the formatting. It flags the names for you to check (it read them from the file but isn't sure about the spelling of the foreign official's name). You check 3 flagged items, approve, export. Done in 5 minutes instead of 15. You make the broadcast window with time to spare.

**What changes for you**: Fewer mistakes on air because the agent catches every mechanical problem — even the ones you'd miss under time pressure. Your turnaround for caption-ready stories cuts in half.

---

### 10. Localization / Translation Editor (Multi-Language)

**How you work now**: A client sends you an English subtitle file and needs it adapted for 8 languages. The translation team handles the actual translation, but you handle the timing adjustments — because translated text is often longer or shorter than English, so timestamps need adjusting, lines need re-splitting, and some subtitles need to be restructured completely. 8 languages times 1 hour per file equals your entire day.

**How it works with the skill pack**: The translation team sends you 8 subtitle files with translated text but the original English timing. You drop all 8 into the workspace. The agent reads each one, finds where the translated text is too long for the screen, where the timing doesn't fit the new text length, where subtitles need to be split differently for the new language's sentence structure. The agent fixes all 8 at the same time — adjusting line breaks, re-timing where needed, making sure nothing overlaps. You review the language-specific decisions: does the Arabic subtitle look right? Is the Japanese line break at a natural spot? Those are the calls that need a human who knows the language.

**What changes for you**: 8 languages go from 8 hours to 1 hour of review. You can offer faster turnaround to clients. The translation team doesn't have to worry about subtitle formatting — they just translate, you handle the technical side with your AI team.

---

## Installation Guide

### What You Need (Just 3 Things)

You need three things on your computer. That's it. No complicated setup. No special hardware.

---

#### Thing 1: Claude Code

**What it is**: Claude Code is the AI brain that reads these instruction files and does the work. It's a program that runs in your terminal (that text window on your computer). You type commands, it does things.

**How to install it:**

**On a Mac:**
Open Terminal (you can find it by pressing `Cmd + Space` and typing "Terminal"), then type:
```bash
brew install claude-code
```

If you don't have `brew` (a tool for installing programs on Mac), install it first by going to [brew.sh](https://brew.sh) and following the one-line instruction there.

**On Linux (or Windows with WSL):**
Open your terminal and type:
```bash
curl -fsSL https://claude.ai/install.sh | sh
```

**On Windows:**
Windows works best through WSL (Windows Subsystem for Linux) — it's a way to run Linux inside Windows. Here's how to set it up:
1. Open PowerShell as Administrator
2. Type: `wsl --install`
3. Restart your computer
4. Open "Ubuntu" from your Start menu (it was installed automatically)
5. Now follow the Linux instructions above

**Check that it worked:**
Type this in your terminal:
```bash
claude --version
```
If you see a version number, you're good.

**Get your API key** (the password that lets Claude Code talk to the AI):
1. Go to [console.anthropic.com](https://console.anthropic.com) in your web browser
2. Create an account (or sign in)
3. Go to "API Keys" and click "Create Key"
4. Copy the key — it looks like `sk-ant-` followed by a bunch of letters and numbers
5. In your terminal, type:
```bash
export ANTHROPIC_API_KEY=sk-ant-paste-your-key-here
```

To make this permanent (so you don't have to type it every time you open the terminal):

On Mac/Linux, open the file `~/.zshrc` (or `~/.bashrc`) in any text editor and add the line above to the bottom of the file. Save and close.

**How much does the API cost?**
Each time the agents work on your files, it uses a small amount of API credits. A typical batch of 5 files costs about $2-5 in credits. That's the cost of a coffee — and it saves you 3-5 hours of work.

---

#### Thing 2: Browser Automation (So the AI Can Control a Web Browser)

**What it is**: The AI workers need to open a web browser and click around in subtitle editing websites — just like you would, but automatically. You need to install one tool that gives them this ability.

**You have two choices. Pick whichever sounds easier to you:**

**Choice A: Playwright (Recommended)**

Playwright is a free tool (made by Microsoft) that lets programs control web browsers. This is the best choice if you want all your AI workers to edit files at the same time (each one gets its own separate browser).

To install it, you first need Node.js (a program that runs developer tools).

**Install Node.js:**
- On Mac: `brew install node`
- On Linux: `sudo apt-get install nodejs npm`
- On Windows (WSL): `sudo apt-get install nodejs npm`

Check it worked: `node --version` (should show a number like 18 or 20)

**Install Playwright:**
```bash
npm install -g @anthropic-ai/claude-code-playwright
npx playwright install chromium
```

The first line installs Playwright. The second line downloads a web browser (Chromium, which is basically Chrome) that Playwright will control.

**Connect it to Claude Code:**
Create (or edit) the file `~/.claude/mcp.json` and put this in it:
```json
{
  "playwright": {
    "command": "npx",
    "args": ["@anthropic-ai/claude-code-playwright"]
  }
}
```

This tells Claude Code: "Hey, you can use Playwright to control a browser."

If you're not sure how to create this file:
1. Open your terminal
2. Type: `mkdir -p ~/.claude` (this creates the folder if it doesn't exist)
3. Type: `nano ~/.claude/mcp.json` (this opens a simple text editor)
4. Paste the text above
5. Press `Ctrl+O` then `Enter` to save, then `Ctrl+X` to exit

**Choice B: Claude in Chrome (Easier but Less Parallel)**

If you already use Google Chrome and don't want to install extra tools, you can use the Claude in Chrome extension instead. The AI workers will use tabs in your existing Chrome browser.

1. Open Chrome
2. Go to the Chrome Web Store and search for "Claude in Chrome"
3. Click "Add to Chrome"
4. Click the extension icon in Chrome and sign in
5. That's it — Claude Code will automatically detect it

**Which one should you pick?**
- Pick **Playwright** if you want all files edited at the exact same time (true parallel — each worker gets its own browser, no interference)
- Pick **Claude in Chrome** if you want the simplest setup (no Node.js needed) and you're OK with workers sharing one browser
- You can install both. The system will use Playwright when it's available.

---

#### Thing 3: The Skill Pack Itself

This is the set of instruction files that tell Claude Code how to edit subtitles. Here's how to get it:

```bash
# Download it
git clone https://github.com/your-org/editor-skill-pack.git

# Go into the folder
cd editor-skill-pack

# Create the workspace (where your files go)
mkdir -p workspace/inputs workspace/outputs
```

If you don't have `git` (a tool for downloading code projects):
- On Mac: `brew install git`
- On Linux: `sudo apt-get install git`
- Or just download the ZIP file from the GitHub page and unzip it

**That's the entire install.** No build step. No complicated setup. The skill pack is just text files — Claude Code reads them directly.

---

### Optional: Email and Spreadsheet Integration

These are extras. You don't need them. But they make the workflow smoother.

**Gmail (so the agent can read your email):**

If you want to type "check email" and have the agent automatically find the client's brief and download the attachments:

1. Go to [composio.dev](https://composio.dev) and create a free account
2. Follow their guide to connect your Gmail account
3. Add the connection details to your `~/.claude/mcp.json` file (Composio gives you the exact text to paste)

Without Gmail integration, you just paste the brief into the terminal and manually put files in the `workspace/inputs/` folder. It works fine — just one extra step.

**Google Sheets (so you can watch progress in a spreadsheet):**

If you want a live spreadsheet that updates as the workers edit:

1. Same Composio account — follow their Google Sheets integration guide
2. Add to your `~/.claude/mcp.json`

Without Sheets, the agent creates a simple text-based tracker in a local file. Same information, just not in a fancy spreadsheet.

---

### Check That Everything Works

Before you run your first real batch, do this quick test:

**Step 1: Make sure Claude Code is working**
Open your terminal and type:
```bash
claude --version
```
You should see a version number. If you see "command not found," go back and reinstall Claude Code.

**Step 2: Start Claude Code**
Type:
```bash
claude
```
You should see a prompt where you can type messages to Claude.

**Step 3: Test the browser connection**
Type:
```
Take a screenshot of google.com
```
The agent should open a browser, go to Google, and show you a screenshot. If this works, your browser automation is connected.

If it doesn't work:
- **"No browser tool found"** — Playwright or Chrome extension isn't connected. Check your `~/.claude/mcp.json` file.
- **"Chromium not found"** — Run `npx playwright install chromium` to download the browser.

**Step 4: Test with one file**
Put a single .srt file in `workspace/inputs/` and type:
```
/subtitle-farm
```
The agent should read the file, tell you what problems it found, and ask if you want to proceed.

---

### Works in Any Code Editor

You don't need a specific program. Anything with a terminal works:

**VS Code** (free code editor by Microsoft):
Press `` Ctrl+` `` to open the built-in terminal. Type `claude`, then `/subtitle-farm`.

**Cursor** (AI-powered code editor):
Open the terminal inside Cursor. Type `claude`, then `/subtitle-farm`.

**Windsurf, Zed, Sublime Text, or any editor with a terminal:**
Same thing. Open the terminal. Type `claude`. Type `/subtitle-farm`.

**Just the terminal (no editor at all):**
Open Terminal (Mac), Command Prompt/WSL (Windows), or any terminal app. Navigate to your project folder. Type `claude`. Type `/subtitle-farm`.

If your computer has a terminal, this works.

---

### Works on These Computers

| Computer | Works? | Notes |
|----------|--------|-------|
| Mac (M1, M2, M3, M4 chips) | Yes | Best experience. Everything runs smoothly. |
| Mac (older Intel) | Yes | |
| Windows 10/11 (with WSL) | Yes | Use WSL — it takes 5 minutes to set up. |
| Windows (without WSL) | Mostly | Claude Code works, Playwright works. Some features may have issues. WSL is recommended. |
| Linux (Ubuntu, Debian, etc.) | Yes | Great for running on a server too. |
| Chromebook (with Linux mode) | Yes | Turn on Linux mode in settings first. |
| Remote server (via SSH) | Yes | Use Playwright in headless mode (no screen needed). |

---

## File Structure

Here's what's in the skill pack folder:

```
skill-packs/editor/
|
+-- SKILL_INDEX.md              <-- How the system is organized (for reference)
+-- README.md                   <-- This file you're reading now
|
+-- skills/
|   +-- 01-orchestrator.md      <-- The manager: reads briefs, assigns work, tracks progress
|   +-- 02-editor.md            <-- The worker: opens the editor, makes the fixes
|   +-- 03-validator.md         <-- The checker: reviews all the work before delivery
|
+-- config/
|   +-- editing-rules.md        <-- Your rules: line length, timing, formatting preferences
|
+-- memory/
    +-- MEMORY.md               <-- History: what batches were done, lessons learned

workspace/                      <-- You create this folder during setup
+-- inputs/                     <-- Put your original files here
+-- outputs/                    <-- Edited files appear here when done
```

All of these files are plain text. You can open any of them in any text editor and read them. They're instructions written in English that tell Claude Code what to do.

---

## Customization (Make It Match Your Style)

The file `config/editing-rules.md` controls what the AI workers consider "correct." Open it in any text editor and change the rules to match how you work.

**How long can a line of subtitle text be?**
- Netflix standard: 42 characters (this is the default)
- YouTube: 47 characters (a bit more flexible)
- Broadcast TV: 32 characters (stricter because of older equipment)
- TikTok/Reels (phone screens): 30 characters (shorter for small screens)
- Just change the number in the settings file and every worker follows it

**How should timing work?**
- How early should a subtitle show up before the person starts talking? Default is 0.2-0.5 seconds
- What's the minimum gap between two subtitles? Default is 80 milliseconds (about 1/12th of a second)
- What's the longest a subtitle should stay on screen? Default is 7 seconds (after that, it probably needs to be split into two)
- All adjustable

**Text style:**
- Should subtitles be in Sentence case, UPPER CASE, or Title Case?
- How to show music: `[Music]` or something else?
- Keep filler words (um, uh, like) or remove them?
- What to do with profanity (bleep it, remove it, or leave it)?

**Custom words the AI should never "correct":**
If you work with brand names, technical terms, or unusual spellings, add them to the settings file:
```
Custom Dictionary:
- iPhone (not "iphone" or "IPhone")
- DaVinci (not "Davinci" or "da Vinci")
- Dr. Müller (not "Dr. Mueller")
```

---

## How Much Does It Cost?

| What | Cost | Explanation |
|------|------|-------------|
| Claude Code | Free | The program itself is free to download and use |
| Claude API credits | ~$2-5 per batch of 5 files | This is the cost of the AI "thinking." Like paying for electricity — you pay for what you use. A 5-file batch is about the price of a coffee. |
| Playwright | Free | The browser automation tool is free and open source |
| Claude in Chrome | Free | The Chrome extension is free |
| Gmail / Sheets connection | Free | Through Composio's free tier |
| Web subtitle editors | Free | The agents use free web-based editors like Subtitle Edit Online |

**Bottom line: $2-5 per batch.** If that batch would have taken you 3 hours to do manually, and your time is worth $30/hour, you just saved $85-90 for $5.

---

## Estimated Time Savings

| What You're Editing | By Hand | With the Skill Pack | Your Reviewing Time |
|---------------------|---------|---------------------|---------------------|
| 1 file, easy fixes | 30-45 min | 5-10 min | 5 min |
| 5 files, normal batch | 3-5 hours | 30-60 min | 15 min |
| 10 files, mixed problems | 6-10 hours | 45-90 min | 30 min |
| 20 files, course or series | 2-3 days | 2-3 hours | 1 hour |
| 8 languages, localization | 8 hours | 1-2 hours | 30 min |

The AI workers handle 80-90% of the work. Your reviewing time is roughly 2-3 minutes per file — just checking the flagged items and giving feedback.

---

## Common Problems and How to Fix Them

**"The agent isn't finding my files"**
Make sure your files are in the `workspace/inputs/` folder (not inside a subfolder). The files need to end in `.srt`, `.vtt`, or `.ass` — those are the subtitle file types the agent looks for.

**"The browser part isn't working"**
- If you're using Playwright: run `npx playwright install chromium` to make sure the browser is downloaded
- Check your settings file at `~/.claude/mcp.json` — is the Playwright entry there?
- Quick test: open Claude Code and type "take a screenshot of google.com." If a screenshot appears, it's working.

**"It's taking a really long time on one file"**
- Check the tracking spreadsheet (or memory file) — it shows what the worker is doing
- Large files with 500+ subtitles take longer. Budget 15-20 minutes for those.
- If it seems stuck, the worker might be having trouble clicking the right spot in the editor. It tries 3 times, then flags it and moves on.

**"The edits are wrong"**
- Check `config/editing-rules.md` — maybe your rules need adjusting
- This is what the proofing step is for. Give specific feedback ("subtitle 12 should be half a second earlier") and the worker fixes it
- If the same type of mistake keeps happening, add a rule to the settings file

**"I want to use a different subtitle editor"**
- The workers are flexible. They take a picture of whatever editor is on screen and figure out the layout.
- If you prefer a specific website, you can add it to the editor list in `skills/02-editor.md`
- Desktop programs (DaVinci, Premiere) work too if you use Claude in Chrome — the agent can see and control any window on your screen

**"Can I run this without watching it?"**
Yes. Use Playwright in headless mode (the browser runs invisibly in the background). You can start the batch, close your laptop, and check the results later. The agent saves everything to files so nothing is lost.

---

## No Code Required

This entire system is plain text files. No programming. No special tools to learn. No build step. No servers to manage.

The instruction files are written in plain English with some formatting. You install them by copying a folder. You run them by typing one command. You customize them by editing a text file.

If you can edit a document in Notepad, you can customize this system.

The AI workers handle the mechanical work. You handle the creative decisions. That's the deal.