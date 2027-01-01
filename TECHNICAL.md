# bug-echo: technical guide

How bug-echo works inside, and every option it has. You don't need this page to use it. To install it and try it,
start with the [README](README.md).

**[How it works](#how-it-works)** · **[Commands](#commands)** · **[The report](#the-report)** · **[Files](#files)** · **[Accuracy and limits](#accuracy-and-limits)** · **[When the bug lives between two files](#when-the-bug-lives-between-two-files)** · **[Using it with other tools](#using-it-with-other-tools)** · **[Changing it](#changing-it)**

There is no bundled scanner. The whole skill is instructions in
[`WORKFLOW.md`](skills/bug-echo/WORKFLOW.md), which your coding assistant carries out with its own search, file and
git tools. Git commands and text searches give fixed answers. Building the pattern and judging each match are the
assistant's judgment.

---

## How it works

### 1. Find the fix

It uses the fix you name. Otherwise it takes the first of these that isn't empty: staged changes, unstaged changes,
the latest commit. If the latest commit is one of bug-echo's own (its subject starts with `bug-echo:`), it won't learn
from it, and asks for a description instead.

### 2. Build the pattern

It takes the removed (`-`) lines, finds the smallest distinctive piece of text that captures the mistake, and turns it
into a regular expression. If [ast-grep](https://ast-grep.github.io/) is installed, it prefers a structural pattern.
That helps when the code spans several lines, or when formatting differs between places. Install it with
`brew install ast-grep`. The report says which one was used.

**When the fixed line looks ordinary.** Some bugs aren't in the line. They're in what the line assumed, such as a check
two lines above. A search built from that line alone can't express the bug, so the run would come back clean on a
project full of copies.

So it first asks whether the removed lines, read on their own, are visibly a bug. If not, it takes the values the line
reads and walks back to where each was last set or checked. It goes one step further when that place only passes the
value along (`x = y`), and stops at three steps. The result is a second pattern, the **precondition**. The first pattern
finds candidates, and the precondition decides which are real. They are never merged into one search, because that
would only match where both are on the same line.

It reports how the walk ended:

| Outcome | What happens |
|---|---|
| It found where the value came from | The precondition is used as it is |
| It didn't finish | It falls back to the whole function, says the precondition is approximate, and prefers REVIEW over BUG |
| It can't name anything | It asks you to describe the bug, instead of reporting a clean result |

### 3. Check the pattern

It runs the pattern against the file as it was before your fix: `HEAD` for a staged fix, the index for an unstaged one,
the parent commit for a committed one. No match means it stops. This proves that the pattern finds the original bug. It
doesn't prove that the pattern captures the whole idea, so it shows you the pattern too. A described pattern has no
earlier version to check against.

### 4. Count first

One search counts the candidates, and the count decides what you get:

| Candidates | Result |
|---|---|
| 0 | One line in the chat |
| 1 to 5 | A rated table in the chat, no file |
| 6 or more | A full report file |
| 25 or more, with a broad pattern | It first offers to narrow the pattern, or to judge a sample of 10 |

With 6 or more candidates and earlier `bug-echo:` commits in the history, it leaves out places those commits already
fixed, after checking the current code. The reasons for these numbers are in
[the rationale](skills/bug-echo/examples/recon-scout-rationale.md), based on 18 runs on one Swift project.

### 5. Judge each match

Each match is read with at least 20 lines around it, one at a time. The same text can be fine in one place and broken
in another: `try?` in a test is usually OK, while the same `try?` in production code may hide an error. Code inside a
`#if os(...)` block that leaves out the affected platform is OK.

If one of the OK places already solves the problem properly, it is labelled **OK (CANON)**, and every BUG points to it
as the one to copy.

Above 500 files, the search is split into batches of about 100, using sub-agents when the app allows them. Otherwise
the batches run one after another.

### A run on real code

The bug from the README, in full. The save handler was written like this:

```swift
// Before
ScoutResultView(
    onSaveComplete: saveCompletionOverride ?? { dismiss() },
)

// After
let resolved: () -> Void = saveCompletionOverride ?? { dismiss() }
ScoutResultView(
    onSaveComplete: resolved,
)
```

Written inline, the closure captures `self`. After a redraw that `self` can be out of date, so the override reads as
empty even though the live one is set. Then `dismiss()` runs, and inside a `NavigationSplitView` on the Mac that closes
the window. Resolving it into a `let` first means the closure holds the value instead.

The pattern was `\w+\s*\?\?\s*\{[^}]*dismiss\(\)`. The real sibling was `(dismissOverride ?? { dismiss() })()` inside a
`Button` action in the same file.

---

## Commands

`/bug-echo` stands for whatever your app uses: `$bug-echo` in Codex, or `/bug-echo:bug-echo` for the full plugin name.
These are requests to the assistant, not shell commands, so plain words work too.

| Command | What it does |
|---|---|
| `/bug-echo` | Learns from your latest fix and searches the project |
| `/bug-echo "description"` | Searches for the bug you describe |
| `/bug-echo write-report` | Saves a report file even when there are five matches or fewer |
| `/bug-echo output=docs/audits/` | Saves the report in that folder instead of `.agents/research/` |
| `/bug-echo --version` | Shows the version and the folder it was loaded from, then stops |

You can also name a fix ("use commit abc1234") or a folder ("only `Sources/Auth/`").

**For a bug that needs several conditions,** list them. That gives a sharper search than a paragraph:

```text
/bug-echo
Condition 1: a struct with `let id = UUID()`
Condition 2: created inside a computed property that returns an array
Condition 3: that array feeds a SwiftUI ForEach
Impact: every redraw makes new ids, so rows lose their state
```

---

## The report

Each BUG and WATCH has a file and line, why it is or isn't a bug yet, a suggested fix, and what the person using the app
would notice before and after. It is also rated in a 9-column table: number, finding, urgency, risk if you fix it, risk
if you don't, return on effort, how many files it touches, effort, and status. Status starts as `Open`, and becomes
`Fixed`, `Deferred` or `Skipped` if you let bug-echo make the fixes.

The table needs a wide window. If it looks broken in a terminal, open the file in a Markdown viewer.

---

## Files

| | |
|---|---|
| **Reads** | Source files in the scope you give, git history, staged and unstaged changes |
| **Writes** | `.agents/research/YYYY-MM-DD-bug-echo-NAME.md`, only for a full report. It creates the folder if needed |
| **Changes your code** | Only for fixes you choose |
| **Commits** | Only if you agree. It stages just its own changes, and the subject starts with `bug-echo:` |

Every run starts from the current code. Old reports are never used as evidence, so they are safe to delete. Git will
list them as new files unless you ignore `.agents/`.

---

## Accuracy and limits

On October 12, 2026, version 1.8.0 was run on three small test projects in Codex and in Claude Code: a committed Swift
fix, an unstaged Swift fix mixed with unrelated changes, and a described TypeScript bug. All six runs labelled every
expected place acceptably and left the source unchanged.
[Results, tool versions and limits](fixtures/validation-2026-10-12.md).

On January 1, 2027, version 1.8.1 was run once in Claude Code 2.1.332 on the same Swift example, with its files spread
over several folders. It found both planted bugs. In a project with one commit, and in one without git, it stopped and
asked for a description.

Not measured: other languages, projects over 500 files, ast-grep, fixes and commits made by bug-echo, and the token
cost of a run. The precondition walk is the newest part of the pattern step, and how often each outcome happens on real
code hasn't been measured either.

---

## When the bug lives between two files

Some bugs aren't in any one file. Every file is fine on its own, and the problem only appears in how they fit together.

A real one from my app: a screen added a button to its toolbar, which was correct. Its parent screen added the same
button, also correct. But the parent drew the child inside its own navigation stack, the two toolbars merged, and you
saw the button twice.

You can't grep for "a screen that adds a toolbar button while its parent also adds one." That isn't text, it's a
relationship. So stop searching for the bug and search for the ingredient:

1. **Search for one half.** In my case, every screen putting that button in a toolbar: 28 files.
2. **Open each one's callers.** Is it drawn inline, shown as a sheet, or pushed as a new screen? You cannot tell from
   the file itself.
3. **Only some of those are bugs.** Inline under a parent that owns a toolbar is broken. A sheet gets its own toolbar,
   so it's fine. So is a pushed screen.

Mine took 20 minutes across 28 files and found nothing new. That's still worth having: "I checked, there aren't any
more" beats "I wonder if there are more" the day before you ship.

> **When *every* match is a false alarm, that usually isn't a pattern that needs tightening. It's a sign the bug isn't
> pattern-shaped and you've reached for the wrong tool.**

---

## Using it with other tools

**Other skills.** For a high-stakes fix, these answer three different questions, in this order:

1. **bug-echo**: where else is this same mistake?
2. [**bug-prospector**](https://github.com/Terryc21/bug-prospector): what else could break that nobody has found?
3. [**workflow-audit**](https://github.com/Terryc21/workflow-audit): can a user still get through the flow? (SwiftUI only)

**Automation.** Mostly don't. It needs a real fix to learn from, and most commits aren't bug fixes. Two things that can
work: a checklist step after each bug-fix pull request, or a hook of your own that runs only when a commit message
carries a tag such as `[bug-fix]`. bug-echo doesn't install any hooks.

**One copy for Claude Code and Codex.** Both apps use the same files in `skills/bug-echo/`. To have them read one
checkout, clone the repo anywhere and link that folder into both places:

```bash
mkdir -p ~/.agents/skills ~/.claude/skills
ln -s /path/to/bug-echo/skills/bug-echo ~/.agents/skills/bug-echo
ln -s /path/to/bug-echo/skills/bug-echo ~/.claude/skills/bug-echo
```

Replace `/path/to/bug-echo` with the full path to your clone. Don't also install the plugin, or Claude Code will have
two copies.

---

## Changing it

Pull requests are welcome. One rule matters: **projects under 500 files must keep scanning directly**, with none of the
large-project machinery in the path. If a change puts extra steps in front of a small project's scan, it won't be
accepted.

| Folder | What is in it |
|---|---|
| `skills/bug-echo/` | The skill: `SKILL.md` (short), `WORKFLOW.md` (the whole procedure), and examples |
| `fixtures/` | Small test projects, an answer key for each, and the scorer |
| `evals/` | Test prompts for when the skill should start by itself |

```bash
python3 -m unittest discover -s fixtures -p test_score.py
python3 fixtures/cross_runtime.py --output /full/path/to/new-results
```

The first tests the scorer and needs no sign-in. The second does live runs in both apps, and uses your normal account
allowance. Add `--runtimes claude` to test only one.
