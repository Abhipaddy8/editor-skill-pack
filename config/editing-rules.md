# Subtitle Editing Rules

## Timing

- Subtitle starts 0.2–0.5 sec BEFORE speaker begins talking
- Subtitle ends 0.2 sec AFTER speaker stops
- Minimum gap between consecutive subtitles: 0.080 sec (80ms)
- No overlaps — ever. Sub N must end before Sub N+1 starts
- Minimum subtitle duration: 0.500 sec
- Maximum subtitle duration: 7.000 sec (split if longer)
- If subtitle is on screen alone (no dialogue): min 1.5 sec for readability

## Text

- Max 42 characters per line
- Max 2 lines per subtitle
- Sentence case (capitalize first word, proper nouns)
- No ALL CAPS unless it's an acronym (FBI, NASA)
- No leading/trailing whitespace
- Preserve speaker intent — don't rewrite, just fix formatting
- Music/sound effects in square brackets: [Music], [Applause], [Phone ringing]
- Italics for off-screen dialogue (if format supports it)

## Line Breaking

When splitting a line > 42 chars:
1. Split at a natural phrase boundary (after comma, conjunction, preposition)
2. Keep semantic units together ("I went to" / "the store" — not "I went" / "to the store")
3. Both lines should be roughly equal length (avoid 40 chars + 5 chars)
4. Never split a proper name across lines

## Common Typos to Auto-Fix

| Wrong | Right |
|-------|-------|
| hte | the |
| teh | the |
| adn | and |
| taht | that |
| wiht | with |
| dont | don't |
| cant | can't |
| wont | won't |
| im | I'm |
| ive | I've |
| youre | you're |
| theyre | they're |
| its (possessive context check) | it's |

Only fix obvious typos. If unsure, leave it and flag for human.

## SRT Format

```
[sequence number]
[start time] --> [end time]
[text line 1]
[text line 2 (optional)]

```

- Timecode: `HH:MM:SS,mmm` (COMMA for milliseconds, not period)
- Arrow: ` --> ` (space, dash dash greater-than, space)
- Exactly one blank line between entries
- File must end with a trailing newline
- UTF-8 encoding, no BOM

## Example: Correct Entry

```
5
00:15:29,500 --> 00:15:33,200
I'm ready to start editing now.
Let's go.
```

## Example: Entry Needing Fixes

```
5
00:15:29.500 --> 00:15:33.200
IM READY TO START EDITING THIS VIDEO NOW AND I DONT KNOW WHAT TO DO ABOUT IT
```

Issues: period instead of comma in timecode, ALL CAPS, line too long (76 chars), missing apostrophe.

Fixed:
```
5
00:15:29,500 --> 00:15:33,200
I'm ready to start editing this
video now and I don't know what to do.
```
