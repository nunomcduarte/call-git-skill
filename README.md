# /call-git — Your Personal Git Assistant

A [Claude Code](https://docs.anthropic.com/en/docs/claude-code) skill that makes Git accessible to **complete beginners**. No jargon, no memorizing commands — just plain English guidance.

Type `/call-git` and it handles the rest.

---

## What It Does

`/call-git` is like having a patient friend who knows Git sitting next to you. It:

- **Detects your situation automatically** — you never need to know what command to run
- **Explains everything in plain English** — "save your work" instead of "commit your changes"
- **Handles Git operations for you** — branching, committing, pushing, PRs
- **Teaches you as you go** — you'll naturally learn Git over time without studying

## Who It's For

- Developers who are new to Git and GitHub
- Teams where not everyone has a technical background
- Anyone who uses Claude Code and doesn't want to think about version control

## What It Handles

| Situation | What `/call-git` Does |
|---|---|
| Starting your day | Checks if you're up to date, grabs any new changes from teammates |
| You've been working | Detects unsaved changes, asks what you worked on, saves it for you |
| Work needs backing up | Uploads your saves to GitHub so they're safe in the cloud |
| Working on the main project directly | Stops you and sets up a safe workspace (branch) first |
| Feature is done | Creates a Pull Request so the work can be reviewed and merged |
| PR was merged | Cleans up, switches you back, and gets you ready for the next thing |
| Something went wrong | Explains what happened calmly and walks you through the fix |
| You have a question | Explains any Git concept using your actual project as an example |

## How It Teaches

The skill doesn't just do things — it helps you learn:

- **Plain English first** — starts with everyday language ("save", "back up", "workspace")
- **Gradual terminology** — slowly introduces real Git terms over time ("save (commit)")
- **"Did You Know?" tips** — drops occasional one-liners about how Git works
- **Best practices modeled** — creates branches, writes clear messages, pushes often — and briefly explains why each time
- **"Teach Me" mode** — say "teach me about git" for a full walkthrough using your own project

---

## Installation

### Option 1: Copy into your project (recommended)

```bash
# From your project root
mkdir -p .claude/skills/call-git
curl -o .claude/skills/call-git/SKILL.md \
  https://raw.githubusercontent.com/nunomcduarte/call-git-skill/main/.claude/skills/call-git/SKILL.md
```

### Option 2: Clone and copy

```bash
git clone https://github.com/nunomcduarte/call-git-skill.git
cp -r call-git-skill/.claude/skills/call-git your-project/.claude/skills/
```

### Option 3: Install globally (available in all projects)

```bash
mkdir -p ~/.claude/skills/call-git
curl -o ~/.claude/skills/call-git/SKILL.md \
  https://raw.githubusercontent.com/nunomcduarte/call-git-skill/main/.claude/skills/call-git/SKILL.md
```

After installing, start Claude Code in your project and type `/call-git`.

---

## Usage

### Start of your day

```
You: /call-git
```
> Everything looks good! Your project is up to date.
> You're currently working on: **the search feature**
> Last thing you saved: "Add search bar to header" (2 hours ago)
>
> Just tell me what you want to work on and I'll take care of the rest.

### After making changes

```
You: /call-git
```
> You have some work that isn't saved yet:
> - Changed: `index.html`
> - New file: `search.js`
>
> What did you work on? Give me a short description and I'll save it for you.

```
You: I added the search feature
```
> Saved! Your work is checkpointed. Want me to back it up to GitHub too?

### When you're done with a feature

```
You: I'm done with this feature
```
> Nice work! Everything is saved and backed up. I'll create a request to add
> your work to the main project...
>
> Done! Here's your review link: https://github.com/you/project/pull/5

### When you're confused

```
You: what's a branch?
```
> Think of a branch as a parallel universe for your project. You can experiment
> freely without affecting the original. When you're happy with the result,
> you merge the two universes back together.
>
> Right now you have 3 branches: [shows actual branches with plain descriptions]

---

## Plain English Glossary

The skill translates all Git terminology automatically. Here's the cheat sheet:

| Git term | What we say instead |
|---|---|
| Commit | Save your work / create a checkpoint |
| Push | Back up to GitHub / upload to the cloud |
| Pull | Grab the latest updates from GitHub |
| Branch | A separate workspace / your own copy |
| Merge | Add your work to the main project |
| Pull Request (PR) | A request to add your work to the main project |
| Stage / git add | Select files to include in your save |
| Conflict | Two people changed the same thing — needs a decision |
| Stash | Put your work aside temporarily |
| Checkout | Switch to |
| Repository | Your project folder |

---

## Requirements

- [Claude Code](https://docs.anthropic.com/en/docs/claude-code) installed and configured
- A Git repository (the skill works in any project that uses Git)
- GitHub CLI (`gh`) installed — for Pull Request features

---

## How It Works Under the Hood

When you run `/call-git`, the skill:

1. Runs diagnostic Git commands silently (status, branch, log, fetch)
2. Analyzes the output to determine your situation
3. Maps to one of 9 scenarios (start of day, unsaved work, needs backup, etc.)
4. Responds in plain English with the right guidance
5. Executes Git commands for you after explaining what they do

The user never sees raw Git output — everything is translated.

---

## Contributing

Found a scenario that isn't handled well? Have a better way to explain something? PRs welcome.

The entire skill lives in one file: `.claude/skills/call-git/SKILL.md`

---

## License

MIT
