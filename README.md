# Kristen Estes, PMP

AI operations and enablement. I map how work actually moves, decide which steps an AI agent can carry and which stay with a person, and take those workflows from report-only prototypes to daily production.

More than 20 years in creative and content operations, and since 2018 at a publicly traded SaaS company, where I now lead a 17-person content operations function across 90+ enterprise accounts and three verticals. The repos below are working versions of systems I designed and run in production, rebuilt outside any employer's systems with client detail removed.

## Builds

**[scheduled-agent-fleet](https://github.com/kris10estes-rgb/scheduled-agent-fleet):** agents draft leadership status before anyone logs on.
- **Problem:** a morning status pulled by hand from a dozen systems, and agent drafts nobody can trust if they invent facts or send on their own.
- **What it does:** agents read the systems of record, put blockers and 48-hour deadlines first, and stop at a draft.
- **Proof:** an eval harness fails any run where a claim has no source or a scheduled module can reach the send step, with 31 tests and CI on every push.

**[ai-ops-triage-framework](https://github.com/kris10estes-rgb/ai-ops-triage-framework):** each support ticket goes to the cheapest model able to handle it.
- **Problem:** sending every ticket to the largest model burns margin, and sending every ticket to the smallest misses the ones that matter.
- **What it does:** a small model takes the first pass, a larger one joins only when a defined trigger fires, and card numbers and credentials are masked before any model reads the text.
- **Proof:** 63 table-driven tests with mutation checks, CI pinned to exact versions, and a token audit that cut the agent-readable footprint 37 percent.

**[intake-readiness-gate](https://github.com/kris10estes-rgb/intake-readiness-gate):** under-scoped work stops before kickoff, not after.
- **Problem:** deals reaching the delivery team with missing scope, owners or reviews.
- **What it does:** a nine-stage intake where eight rules flag risk from the answers and two of them block sign-off until a review clears.
- **Proof:** 60 tests, including one for every rule, built from a gate I designed and ran in production.

## In production

These run every day on real work, so the code stays private. The patterns are in the repos above.
- **Daily agent runs:** chained runs covering meeting status, quote review and the ticket sweep, each ending in one numbered approval list.
- **Duplicate ticket sweep:** the dry run matched every merge made by hand, and the leadership review turned it into four standing merge rules before it went live.
- **Rollout pre-check:** a report-only check of every site before cutover, whose first run across 84 sites caught 7 not yet approved to install.

## How I build

- **Rules in plain language first:** every threshold reads as a sentence before it becomes code, so the people using a tool can see why it made each call.
- **Agents draft, people approve:** everything starts report-only, and nothing sends, merges or approves without a named person's yes.
- **Every claim cites a source:** a report points to the record behind each line, or the run fails.
- **Cost as a design input:** the cheapest model able to do the job gets the job.
- **Built with Claude Code:** the specs, thresholds and tests are my decisions, and every line gets read before it lands.

[LinkedIn](https://www.linkedin.com/in/kris10estes)
