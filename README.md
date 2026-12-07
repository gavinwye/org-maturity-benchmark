# Organisation maturity benchmark

A Claude skill that tells you how mature your organisation is at building digital products, using the evidence in its GitHub history, and how it compares with your competitors.

It produces a short markdown report:

1. **The standard** you are judged against, such as DORA metrics or the GOV.UK Service Standard
2. **Portfolio at a glance**: what you have built, and what is active, finished or abandoned
3. **Ways of working**: review, tests, releases and ownership, read from the history
4. **Value delivered to users**: what people can actually do today
5. **How you compare** with competitors or peers
6. **Fix five things**: a short list, in order, for the next six months

It only reads. It never opens issues, comments or changes anything.

## Install

**Claude (web, desktop or mobile)**
Download this repository as a zip, then upload the `org-maturity-benchmark` folder as a skill in Claude's settings.

**Claude Code**
Copy the folder into your skills folder:

```
git clone https://github.com/gavinwye/org-maturity-benchmark
cp -r org-maturity-benchmark/org-maturity-benchmark ~/.claude/skills/
```

**Codex or another agent**
Paste the contents of [`org-maturity-benchmark/SKILL.md`](org-maturity-benchmark/SKILL.md) in as your prompt.

## Use

Ask something like:

> Benchmark github.com/your-org against competitor-a and competitor-b, using DORA as the standard.

The agent needs the GitHub CLI (`gh`) or another way to read the repositories.

## Before you run it on private code

Get approval from whoever owns your security and legal policies before pointing an agent at private repositories. Use a read-only token.

## Competitors or peers

Public bodies don't have competitors, so compare with peers instead. The comparison is fairest when both organisations work in the open.

## Competitors with closed code

Most competitors will not publish their code. The skill uses public signals instead: open-source repos, API docs, changelogs, release notes, app store history, status pages, engineering blogs and job adverts. The report says where the evidence is thinner.

## How accurate is it?

The skill rechecks its three strongest claims before it writes the report. Do the same yourself: pick a few findings and look at the repos they came from. Treat the report as a first draft for a conversation, not a verdict.

## What it can't see

It reads what is in GitHub. It will miss work in other places, such as GitLab or Azure DevOps, private monorepos it can't open, vendors' code, and work tracked in Jira rather than in issues. A repo that looks abandoned may have been a deliberate spike. The report ends with a note on what it could not see.

## How long it takes

A first pass on one organisation that works in the open takes an afternoon. Private estates take longer, mostly because of getting access approved. Large organisations with hundreds of repos will cost more in model usage, so start with the repos that matter most.

## Licence

MIT. Use it, change it, share it.

Made by [Gavin Wye](https://gavinwye.com).
