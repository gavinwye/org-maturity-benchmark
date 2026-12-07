---
name: "org-maturity-benchmark"
description: "Assess how mature an organisation is at building digital products from its GitHub history, against a chosen standard, and compare it with competitors or peers."
---

# Organisation maturity benchmark

Produce an honest, evidence-based assessment of how an organisation builds and runs digital products, using its code and history, and compare it with competitors or peers. This is a benchmark, not a sales document.

## 1. Get the inputs

Ask only for what is missing:

- **Organisation** and its GitHub organisation(s), e.g. github.com/ORG
- **What is live:** main website, app store pages, status page
- **Competitors or peers** to compare against (one to three)
- **Standard** to judge against. Suggest one that fits the sector if none is given: DORA metrics, the GOV.UK Service Standard, the UNDP digital government framework, or the organisation's own engineering principles.
- **Access:** public repos only, or private repos the user has approved for read-only access

## 2. Rules

- Read only. Never open issues, comment, fork, star or change anything.
- For private code, confirm the user has approval to run an agent against it before starting.
- Use evidence: repositories, commit history, pull requests, reviews, CI, branch protection, releases, issues, docs, and what is live.
- Look at history, not just today. Show how the way of working has changed over the life of the organisation.
- Mark inferences "(inferred)". Give numbers wherever possible: counts, percentages, dates.
- Note what the repos cannot show: work in monorepos, other platforms (GitLab, Azure DevOps), vendors' code, and work tracked outside GitHub.

## 3. Method

1. **Inventory.** List every repository with purpose, language, created date, last commit, number of contributors, and status: active, finished or abandoned. `gh repo list ORG --limit 1000 --json name,description,primaryLanguage,createdAt,pushedAt,isArchived,isFork` is a good start.
2. **Depth.** Pick the five to ten repositories that matter most to users. For each, measure review rate, time from PR to merge, size of changes, tests, CI, deployment, branch protection, and who does the work.
3. **Reality check.** Match what the code says against what is live for users.
4. **Competitors.** Repeat for each competitor with whatever is public. Where code is closed, use public signals: open-source repos, SDKs, API docs, changelogs, release notes, app store release history, status pages and incident history, engineering blogs, conference talks, and job adverts. State how much less evidence there was for each one.
5. **Spot-check.** Before writing, check three of your strongest claims against the source again.

## 4. Report

Write a markdown file. Plain English, short sentences, British spelling.

Start with **a one-paragraph verdict**: where the organisation is today, what is working, and what is holding it back.

1. **The standard.** Which one, and the three questions someone using it would ask first.
2. **Portfolio at a glance.** How many repos, what they do, how many are active or abandoned, and how the portfolio has grown.
3. **Ways of working.** What the repos reveal about review, testing, release frequency, ownership, documentation and use of AI, and how these have changed.
4. **Value delivered to users.** What a user can actually do today. Separate finished, usable things from prototypes and plans.
5. **Against the standard.** Strong and weak points, part by part.
6. **How it compares.** A table comparing the organisation with each competitor on the same points, noting where evidence is thinner.
7. **Fix five things.** Five actions, in priority order, that would make the biggest difference in the next six months. Be specific.

End with a short **Evidence and limits** note: what was read, what was sampled, and what the repos could not show.