# bug-echo

![Version](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fraw.githubusercontent.com%2FTerryc21%2Fbug-echo%2Fmain%2F.claude-plugin%2Fplugin.json&query=%24.version&label=version&color=blue) ![Last commit](https://img.shields.io/github/last-commit/Terryc21/bug-echo) ![Stars](https://img.shields.io/github/stars/Terryc21/bug-echo?style=flat) ![Issues](https://img.shields.io/github/issues/Terryc21/bug-echo) ![License](https://img.shields.io/github/license/Terryc21/bug-echo) ![Codex + Claude Code](https://img.shields.io/badge/Codex%20%2B%20Claude%20Code-Skill-blueviolet)

**You just fixed a bug. Is the same mistake somewhere else in your project?**

bug-echo is a free skill for [Claude Code](https://claude.com/claude-code) and Codex. After you fix a bug, it reads
what you changed, works out what the mistake was, and searches the rest of your code for the same thing. You get a
list of the places it found, each one judged as a real bug, a false alarm, or something to look at yourself.

A linter checks your code against problems somebody wrote down in advance. bug-echo looks for one thing: the bug
that just proved it was real, in your own code.

It reads code in any language Claude Code or Codex can read. So far it has been tested on Swift and TypeScript.

**[Install](#install)** · **[Your first run](#your-first-run)** · **[See an example](#what-you-get)** · **[Limits](#limits)** · **[More from me](#more-from-me)**

Already comfortable with Claude Code? See the [technical guide](TECHNICAL.md).

---

## Install

You need [Claude Code](https://code.claude.com/docs/en/setup) first. Then pick **one** of these ways. If you use
Codex, skip to [Codex](#codex).

### From inside Claude Code

Paste this into the Claude Code prompt:

```text
/plugin install bug-echo --marketplace Terryc21/bug-echo
```

If your version of Claude Code doesn't accept that line, send these two instead, one at a time:

```text
/plugin marketplace add Terryc21/bug-echo
```

```text
/plugin install bug-echo@bug-echo
```

### From your terminal

Paste this into your normal terminal window, not into Claude Code:

```bash
claude plugin install bug-echo --marketplace Terryc21/bug-echo
```

### From GitHub, by cloning

Paste this into your terminal:

```bash
git clone https://github.com/Terryc21/bug-echo.git ~/.claude/skills/bug-echo
```

### Check that it worked

Start a new Claude Code session and type:

```text
/bug-echo --version
```

You should see the version number and the folder it was loaded from. If it asks to read its own files first, say yes.
If Claude Code doesn't know the command, type `/bug-echo:bug-echo --version` instead.

### Codex

Ask Codex:

```text
$skill-installer Install the bug-echo skill from https://github.com/Terryc21/bug-echo/tree/main/skills/bug-echo
```

Then start it with `$bug-echo` wherever this page says `/bug-echo`. If it doesn't appear, start a new Codex session.

<details>
<summary><strong>Update or remove it</strong></summary>

Run these in your terminal.

**Installed as a plugin** (the first two ways). To update, run both lines:

```bash
claude plugin marketplace update bug-echo
claude plugin update bug-echo@bug-echo
```

To remove it:

```bash
claude plugin uninstall bug-echo@bug-echo
```

**Installed by cloning.** To update:

```bash
git -C ~/.claude/skills/bug-echo pull --ff-only
```

To remove it, delete the folder `~/.claude/skills/bug-echo`.

**Installed in Codex.** Codex keeps its own copy, which doesn't update by itself. Delete
`~/.codex/skills/bug-echo`, then install it again.

</details>

---

## Your first run

A *skill* is a set of written instructions that Claude Code follows for one kind of job. You start this one by typing
its name after a `/`.

1. Open Claude Code in your project.
2. Fix a bug, or pick one you have just fixed. It can be your latest commit, or a change you haven't committed yet.
3. Type:

   ```text
   /bug-echo
   ```

4. Read the list. At the end it asks whether to fix everything it found, fix only some, or leave it as a report.

It doesn't change your code unless you choose a fix, and it doesn't commit unless you agree to that too.

| You have | What to type |
|---|---|
| A fix you just made or committed | `/bug-echo` |
| Several changes in progress | `/bug-echo use the change in SettingsStore.swift` |
| A bug you can describe but haven't fixed | `/bug-echo "await inside a forEach, so nothing actually waits"` |
| A project without git, or with only one commit | Describe the bug, as in the row above |

That last row matters for a new project. bug-echo learns from the before and after of a fix, and git is where it finds
the "before". Without one, it tells you so and asks you to describe the bug instead.

---

## Why I built it

When you fix a bug, you fix it in one place. But the same mistake is often sitting in three other places you've
forgotten about: copy-pasted, typed again from habit, or left behind when a refactor didn't reach every corner.
Finding them by hand means remembering every place the same shape could have appeared, which is exactly what people
are worst at.

Here is one from [Stuffolio](https://stuffolio.app), the app I built it for. Saving an item on the Mac closed the whole
window. I fixed that and ran bug-echo. It searched 596 files and found three matches. One was my own fix, one only
looked similar, and **one was real**: a Done button on the same screen with the same mistake, written slightly
differently. I had already noted that button by hand. The search confirmed it and found no others.

---

## What you get

This is a real result, shortened. The project is a six-file Swift example that I use for testing bug-echo, and the run
took 40 seconds. The fix was to a settings screen that hid a failed load by showing an empty list.

> **Silenced `context.fetch` failure: 2 more places with the same bug**
>
> | # | Finding | Urgency | Risk if you fix it | Risk if you don't | Effort |
> |---|---|---|---|---|---|
> | 1 | `ItemStore.loadAll()` turns a failed fetch into `[]` | High | Low | High | Trivial |
> | 2 | `CardViewModel.refresh()` turns a failed fetch into `[]` | Medium | Low | Medium | Trivial |
>
> **2. On-screen cards cleared on a failed refresh** at `Sources/Cards/CardView.swift:19`. A failed fetch sets
> `visibleCards = []`, which throws away cards that loaded fine earlier and leaves no trace of the error.
>
> **Before:** if a refresh fails, the cards already on screen would probably vanish with no error.
> **After (keeping the cards):** the user keeps seeing the last good cards.
>
> **Other matches:** `Sources/Items/PrefetchCache.swift:25` is **OK**. This is a best-effort cache, and its comment says
> callers always do the real load separately.

Every place it finds gets one of four labels:

| Label | Meaning |
|---|---|
| **BUG** | The same mistake, and it matters here |
| **WATCH** | Fine today, but one small change away from breaking |
| **OK** | A false alarm, with the reason |
| **REVIEW** | It can't tell, so you decide |

With five matches or fewer, you read the result in the chat. With six or more, it also saves a report file in your
project, in `.agents/research/`.

Longer examples:

- [A full report from Stuffolio](skills/bug-echo/examples/2026-05-03-bug-echo-deep-viewbuilder-crash.md), about a crash that only happened on real iPhones
- [A run where the right fix already existed elsewhere](skills/bug-echo/examples/canon-reference-implementation.md), also from Stuffolio and shortened
- [A TypeScript example](skills/bug-echo/examples/describe-mode-await-in-forEach.md), written to show the format. It isn't from a real project

---

## When to run it

**If the bug surprised you, run it.** Surprise means it wasn't on your mental list of things to watch for, so it may
well be sitting somewhere else unnoticed.

Skip it for:

- Typos, one-character changes, and anything isolated
- One-off code that nothing else calls
- Code you are about to replace anyway

---

## Limits

**A clean result means no matches for that one mistake. It does not mean no bugs.**

- **It can misread your fix.** Before it searches, it checks that its search would have found the original bug, and
  stops if not. That catches a search that is plainly wrong, but not every misunderstanding. Read the pattern it shows you.
  When you describe a bug in words, there is no fix to check against.
- **Mixed changes confuse it.** If your fix is buried in unrelated tidying, describe the bug in words.
- **Very common patterns make noise.** If 25 or more places match, it should offer to narrow the search first.
- **Some fixes have nothing to search for,** such as a reworded message or a changed number.
- **It reads code. It doesn't run your app.** Build and test after you accept a fix.
- **Judgments can vary** from one run to the next, because an AI makes them.
- **It misses bugs that live between two files.** If each file is correct on its own and the problem is how they fit
  together, there is no mistake to search for. A quick test: could you spot the bug by reading one file from top to
  bottom? If not, search by hand for one half of the problem, then open everything that uses it. The guide has
  [a worked example](TECHNICAL.md#when-the-bug-lives-between-two-files).

For bugs you haven't met yet, use [bug-prospector](https://github.com/Terryc21/bug-prospector). bug-echo asks "where
else is this mistake?", and bug-prospector asks "what could go wrong that I haven't found?"

---

## Questions and problems

[Open an issue](https://github.com/Terryc21/bug-echo/issues) for a problem, or
[start a discussion](https://github.com/Terryc21/bug-echo/discussions) for a question. I'd especially like to hear how
it went on a project that isn't Swift.

---

## More from me

**Find bugs that linters miss**

- [**workflow-audit**](https://github.com/Terryc21/workflow-audit): traces what a user experiences while trying to finish a task in a SwiftUI app, and finds dead ends
- [**bug-prospector**](https://github.com/Terryc21/bug-prospector): looks for hidden bugs, such as broken assumptions and unhandled states
- [**time-bomb**](https://github.com/Terryc21/time-bomb): finds Swift code that passes every test and crashes weeks later, once the data gets old
- [**ui-enhancer**](https://github.com/Terryc21/ui-enhancer): reviews one SwiftUI screen at a time from a screenshot and its code
- [**one-star-risk**](https://github.com/Terryc21/one-star-risk): sorts your known issues by how likely each is to cost you an App Store rating

**Work better with Claude Code**

- [**prompter**](https://github.com/Terryc21/prompter): rewrites a prompt for clarity, only when that would help, and shows you first
- [**unforget**](https://github.com/Terryc21/unforget): keeps everything you put off in one file per project
- [**crew-chief**](https://github.com/Terryc21/crew-chief): turns one session into a coordinator for your other sessions
- [**carry-on**](https://github.com/Terryc21/carry-on): hands a session off without losing work
- [**shelf-life**](https://github.com/Terryc21/shelf-life): before a big plan, finds which of your rules, notes and hooks will get in its way

**Learn, and check what others wrote**

- [**tutorial-creator**](https://github.com/Terryc21/tutorial-creator): turns files from your own project into annotated lessons with a short quiz
- [**lexicon**](https://github.com/Terryc21/lexicon): saves unfamiliar terms from a session, file or web page into subject glossaries
- [**skill-reviewer**](https://github.com/Terryc21/skill-reviewer): reviews a Claude Code skill for safety, structure and how easily people will find it
- [**inspect-before-install**](https://github.com/Terryc21/inspect-before-install): reads a stranger's repo before you run its install command

---

## Privacy

bug-echo collects nothing. It has no server, no accounts and no analytics, and it sends nothing to me. It makes no
network requests of its own.

It reads the source files and git history of the project you run it in. The only files it writes are its reports, and
any fixes you ask for. What it reads is processed by the app you run it in: by Anthropic in Claude Code, or by OpenAI
in Codex, under your own account and settings. Anthropic's plugin directory may show me total install counts. Those
come from the directory, not from bug-echo.

---

## License and credits

Apache 2.0, see [LICENSE](LICENSE). What changed in each version is in the [changelog](CHANGELOG.md).

<p>
<a href="https://darkroastcoding.com/"><picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/assets/dark-roast-coding-logo-dark.png">
  <img src=".github/assets/dark-roast-coding-logo-light.png" width="96" alt="Dark Roast Coding logo">
</picture></a>
</p>

**Terry Nyberg**, [Dark Roast Coding LLC](https://darkroastcoding.com/). Built while getting
[Stuffolio](https://stuffolio.app) ready for the App Store. If bug-echo has caught something for you,
[a coffee](https://buymeacoffee.com/stuffolio) is appreciated, though a note about how it went on a non-Swift project
is worth more.

[![Buy Me A Coffee](https://img.shields.io/badge/Buy%20Me%20A%20Coffee-FFDD00?style=flat&logo=buy-me-a-coffee&logoColor=black)](https://www.buymeacoffee.com/stuffolio)
