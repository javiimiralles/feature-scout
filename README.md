# feature-scout

An agent skill that reads your project, maps what it already does, and writes a prioritized report of **product** improvements and new features worth building next.

It answers "what should I build next?" — not "what is wrong with my code?".

## Quick path

1. Install the skill with the [skills CLI](https://github.com/vercel-labs/skills):

   ```bash
   # Current project
   npx skills add <your-github-username>/feature-scout@feature-scout

   # Global (all projects)
   npx skills add <your-github-username>/feature-scout@feature-scout -g
   ```

   Or copy the skill folder manually into your agent's skills directory:

   ```bash
   # Claude Code, available in every project
   cp -r skills/feature-scout ~/.claude/skills/

   # Claude Code, only for one project
   cp -r skills/feature-scout <your-project>/.claude/skills/
   ```

   Other agents that support the `SKILL.md` format work the same way: copy `skills/feature-scout` into their skills directory.

2. Open your project with the agent and ask something like:

   - "Run feature scout on this project"
   - "What features should I build next?"
   - "Find product gaps compared to similar tools"

3. Read `FEATURE_SCOUT.md` at the root of your project. The agent also replies with a short summary and the top quick wins.

## What you get

`FEATURE_SCOUT.md` contains:

| Section | Content |
|---------|---------|
| Context | Purpose, audience, stage, and the assumptions the agent made |
| Current features | What the project does today, with file paths, plus half-built flows |
| Comparable projects | Similar tools found on the web and the features they have that yours lacks |
| Proposals | Up to 15 ideas grouped as **Quick wins**, **Big bets**, and **Nice to have** |
| Implemented | Past proposals now detected in the code |
| Dismissed | Proposals you rejected, with your reason |

Every proposal carries an Impact and Effort rating (High / Medium / Low) and evidence: a file in your repo or a link to a project that already has the feature. See [the report template](skills/feature-scout/assets/report-template.md) for the exact format.

## How it works

| Step | Behavior |
|------|----------|
| Understand the project | Reads README, docs, manifests, routes, CLI commands, and UI. Asks you up to 2 questions only if purpose or audience is unclear. |
| Map features | Lists user-facing capabilities and unfinished flows (TODOs, stubs, partial CRUD). |
| Research | Searches the web for 3-5 comparable projects. Without web access it runs in code-only mode and says so in the report. |
| Propose | Turns gaps into proposals, rates them, and drops anything without evidence. |
| Write | Creates or updates `FEATURE_SCOUT.md`. It never touches any other file. |

The report is written in the language you use with the agent, with English as the fallback.

## Running it again

Run the skill again whenever you want. It updates the existing report instead of replacing it:

- Proposals you already built move to **Implemented**.
- New ideas are added with new IDs (`FS-001`, `FS-002`, ...). Existing IDs never change.
- Dismissed proposals are kept and never proposed again.

To dismiss a proposal, edit the report:

```markdown
#### FS-004 · Dark mode

- **Status**: dismissed
- **Reason**: Not a priority for an internal tool.
```

Keep the status words (`proposed`, `implemented`, `dismissed`) in English, even if the report is in another language. The skill uses them to track each entry.

## Out of scope

feature-scout looks only at product. It does not report technical debt, refactors, security, performance, or testing. Use a code review or audit tool for those.

## License

Apache-2.0
