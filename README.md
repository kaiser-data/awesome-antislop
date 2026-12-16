# Awesome Antislop [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> Defending open-source maintainers' review time against low-effort, AI-generated contributions.

Every entry says what it does **and what it doesn't do**. Most slop defenses judge the surface of a contribution (text, metadata, the account). Fewer check whether the change actually works. Knowing which is which is the point of this list.

The list runs from the cheapest control (writing down what you accept) to the most expensive (running the code).

## Contents

- [Write a policy](#write-a-policy)
- [Gate the person](#gate-the-person)
- [Gate the pull request](#gate-the-pull-request)
- [Prove the change works](#prove-the-change-works)
- [Lint the code](#lint-the-code)
- [Prevent at the source](#prevent-at-the-source)
- [Clean up after](#clean-up-after)
- [Research and reporting](#research-and-reporting)

## Write a policy

Say up front what you accept. A written AI policy costs nothing to run and gives every gate below something to point to.

- [ai-policy.dev](https://github.com/43081j/ai-policy) - Ready-to-use AI contribution policies, from "no AI" to "AI welcome with disclosure", to drop into a repo. Compare them side by side on the site. Text only: nothing checks that contributors follow it.
- [Open source AI contribution policies](https://github.com/melissawm/open-source-ai-contribution-policies) - A curated list of the policies real projects have adopted. A good place to borrow wording. Its authors call the yes/no columns a rough guide, so read the linked policy itself.
- [oss-ai-contribution](https://github.com/aenix-io/oss-ai-contribution) - A catalog of what each project requires: disclosure sentences, commit trailers such as `Assisted-By:`, review expectations. No updates since Jul 2026.
- [AI contribution policy dataset](https://github.com/sujeito-operator/ai-contribution-policy) - 703 of GitHub's 800 most-starred repos screened for a published AI rule (Aug 2026). Shows that a rule exists, not how it is applied. CC BY 4.0.
- [ai-policy-kit](https://github.com/thanhtrieunguyen/ai-policy-kit) - A machine-readable policy schema that generates `AI_POLICY.md` and `AGENTS.md`, plus a CLI and an Action to check pull requests against it. Can't catch AI use that nobody discloses. Early.
- [gh-before-you-contribute](https://github.com/SirHegel/gh-before-you-contribute) - For contributors: a read-only GitHub CLI extension that reports a project's AI policy and whether an issue is already taken, before any code is written. Goes by unambiguous phrases only, so read the policy too.

## Gate the person

Limit who may contribute, or how much, regardless of what a pull request contains.

- [GitHub pull request access settings](https://github.com/orgs/community/discussions/187038) - Turn off pull requests, or restrict them to collaborators (Feb 2026). All or nothing.
- [GitHub open pull request limits](https://github.blog/open-source/maintainers/how-pull-request-limits-are-cutting-down-the-noise/) - Cap open pull requests per user without write access. Agent and Copilot pull requests count too (Jun 2026). Limits volume, not quality.
- [GitHub issue restrictions](https://visualstudiomagazine.com/articles/2026/06/30/github-extends-contribution-controls-from-prs-to-issues.aspx) - Restrict issue creation to collaborators (Jun 2026). Same trade-off as pull request access.
- [vouch](https://github.com/mitchellh/vouch) - Explicit trust lists: only people someone has vouched for may take part. Judges the person, not the change, so good newcomers have to find a sponsor first.
- [contributor-trust-action](https://github.com/Open-Source-Bazaar/contributor-trust-action) - Flags likely automated accounts on pull requests, issues and comments from public profile and activity data. Deliberately ignores writing style and doesn't treat AI disclosure as misconduct.
- [firstlook](https://github.com/getagentseal/firstlook) - Posts a trust summary on each pull request: account age, history, signed commits, and whether security-critical files are touched. Informs, doesn't block.
- [identity](https://github.com/unveil-project/identity) - A library that scores account activity as organic, mixed or automation; the engine behind AgentScan. Indicators, not verdicts. Ships a GitHub provider only.

## Gate the pull request

GitHub Actions and Apps that score, label, comment on or close pull requests. **None of these run the contributed code.** A polished pull request with a broken change gets through. Since 2 Dec 2026, GitHub [blocks `pull_request_target` by default in public repositories](https://blog.github.com/changelog/2026-11-02-pull_request_target-blocked-by-default-december-2/). Gates that use it stop running until you allow the event in an Actions policy.

- [anti-slop](https://github.com/peakoss/anti-slop) - 33 configurable checks on branch, title, description, template, commits, files, account signals and history. Closes after a failure threshold. Born at Coolify. Runs on `pull_request_target`, so it has to be explicitly allowed since Dec 2026.
- [fairpr](https://github.com/fairpr/fairpr) - Checks a pull request against the repo's contribution policy (AI disclosure, linked issue, size, tests). A contributor-side CLI writes a fingerprinted "proof" into the description. The proof records that the contributor ran the tests locally; CI does not re-run them.
- [effortgate](https://github.com/Abdalkaderdev/effortgate) - Scores pull requests and issues on evidence (description, linked issue, tests touched, size) and red flags (contradicts the diff, references missing files). Deliberately doesn't try to detect AI. Never runs pull request code.
- [deslop-kitten](https://github.com/dorcha-inc/deslop-kitten) - A free Action that compares a pull request with your written policy and leaves one comment: what to fix, and who sent it. Uses a small language model on the runner, so no API key. Never blocks a merge.
- [slopguard (zaynabtauqeer)](https://github.com/zaynabtauqeer/slopguard) - Evidence-based triage with a 0–100 score, a suggested label and a ready-to-post reply. No LLM calls. A hackathon project.
- [PR Slop Gate](https://github.com/marketplace/actions/pr-slop-gate) - Diff heuristics plus an optional LLM grader. Labels and comments; closing is off by default. An LLM judging LLM output.
- [PR-Sentry](https://github.com/Ebuodinde/PR_SENTRY) - Flags AI-written pull requests with text statistics, then sends the rest to an LLM for a security and crash review. Needs an API key. The slop check detects style, not bad work, so good AI-assisted pull requests can be flagged.
- [SlopGuard App](https://github.com/Blue-B/slopguard) - Scores pull requests and issues and quarantines them with a label rather than closing them. An Action or a self-hosted App, with an optional LLM judge. The Action runs on `pull_request_target`, so it has to be explicitly allowed since Dec 2026. Source-available (Commons Clause).
- [Slop Stopper](https://github.com/apps/slop-stopper) - A GitHub App slop filter for pull requests. Its public page doesn't explain how it decides.
- [CodeRabbit slop detection](https://docs.coderabbit.ai/pr-reviews/slop-detection) - A slop-detection feature inside a commercial AI code-review bot. Adds a warning and, optionally, a label. On GitHub it skips collaborators and earlier contributors by default. Closed source.
- [Superagent for GitHub](https://github.com/superagent-ai/superagent-github) - A GitHub App that reviews pull requests for security risk: suspicious code, risky CI changes, malicious install hooks and contributor signals. Aimed at attacks rather than low effort.
- [PRGuard](https://github.com/prguard/prguard) - Heuristics for spam pull requests (single-file README edits, new accounts) plus a portable blocklist you can share between repos. No commits since Jan 2026.
- [aislop (drpaneas)](https://github.com/drpaneas/aislop) - A Rust CLI that scores one pull request URL for AI-assisted patterns, with an optional LLM second opinion. Detects style, not correctness.

## Prove the change works

Run the tests: the new tests should fail without the change and pass with it (red-green), or a mutated change should make a test fail. This is the strongest signal on the list, and also the easiest to game. A test that only imports a new symbol, or asserts a string is in the source, still goes red then green. Running code from forks needs care: use `pull_request`, not `pull_request_target`, and keep secrets out ([GitHub Security Lab on "pwn requests"](https://securitylab.github.com/resources/github-actions-preventing-pwn-requests/)).

- [failfirst-action](https://github.com/JarvisFriday2-1/failfirst-action) - GitHub Action. The head passes, the new tests fail on base, and they fail again with the non-test files reverted. Also scans for weakened tests and CI edits. Uses `npm test` by default.
- [proofcheck](https://github.com/bhaskargurram-ai/proofcheck) - Runs a pull request's tests before and after the change, replays the linked issue's reproducer, and matches each claim in the description to the evidence. Issue reproducers are Python only, and a malicious pull request can tamper with its own results. Early.
- [delivery-verifier](https://github.com/clean99/delivery-verifier) - CLI and Action adapter. Strict: the red run must fail on an assertion. Import or runtime errors, zero passing tests and all-skipped runs are rejected.
- [testdelta](https://github.com/mertdotdev/testdelta) - A one-command fail-to-pass check (`npx testdelta verify --base main`) that labels the result as PROVEN, BROKEN and so on. Documents running it in Actions. Doesn't judge whether the assertions mean anything.
- [latch](https://github.com/aarav1656/latch) - Generates its own test from the linked issue with an LLM, then checks it on base, head and a revert. A hackathon project.
- [Tests Must Be Able To Fail (Yosemite Crew)](https://github.com/YosemiteCrew/Yosemite-Crew/blob/main/.github/workflows/tests-must-be-able-to-fail.yml) - A real project's in-house required check, with a `no-behaviour-change` label to opt out. Worth reading for its edge cases, such as taking the base from the merge commit's first parent.
- [tautest](https://github.com/canblmz1/tautest) - Mutation testing on a pull request's changed lines with StrykerJS. Shows whether any test notices when the new code is broken. A surviving mutant can be harmless, so not every finding is a gap.
- [Arcmutate for GitHub](https://docs.arcmutate.com/docs/github/overview.html) - Mutation testing on pull requests for Java and Kotlin. Commercial.
- [diff_cover](https://github.com/Bachmann1234/diff_cover) - Coverage of the changed lines only. Cheap and widely used, but shows that lines ran, not that anything was asserted.

## Lint the code

Linters and detectors for patterns AI writes and humans rarely do, in source code or the rendered page. Useful inside a pull request gate or in your own agent loop. **None of these show that the change works.**

- [dmmulroy/anti-slop](https://github.com/dmmulroy/anti-slop) - Opinionated Oxlint rules that reject low-evidence TypeScript and JavaScript patterns. Meant to be copied into your repo; there is no official npm package. Its author now recommends [Cloudflare's Oxlint config](https://github.com/cloudflare/oxlint-config), which has adopted most of the rules.
- [eslint-plugin-slop](https://github.com/antfu/eslint-plugin-slop) - ESLint rules for AI code slop. Inspects recent changes by default. Outside JavaScript and TypeScript, only the em-dash rule applies.
- [aislop](https://github.com/scanaislop/aislop) - Code-quality scanner for AI-assisted code: dead code, unsafe casts, swallowed errors, duplication. On npm, PyPI and Homebrew. Covers 12 language targets and withholds the score for repos mostly written in anything else.
- [deslop-please](https://github.com/deterministic-machines/deslop-please) - An opinionated linter for leaky interfaces and tangled modules, based on *A Philosophy of Software Design*. Covers Rust, TypeScript, JavaScript, Go, Python, Swift, Java and Kotlin. Judges structure, not correctness.
- [Slopo](https://github.com/rafal-qa/slopo) - Finds near-duplicate logic with code embedding models, the kind of copy that text search misses. Needs an embedding model, by API or run locally. Reports candidates, not confirmed duplicates.
- [grain](https://github.com/mmartoccia/grain) - Anti-slop linter whose JSON output doubles as a work queue for an agent to fix. Code rules are Python only; it also checks Markdown and commit messages.
- [slop-scan](https://github.com/modem-dev/slop-scan) - Finds the files where AI-associated patterns cluster and compares scores between repositories. JavaScript and TypeScript only.
- [KarpeSlop](https://github.com/CodeDeficient/KarpeSlop) - TypeScript and JavaScript linter for imports that don't exist, missing packages and similar mistakes AI tools leave. A work in progress: its README warns that some findings will be wrong.
- [dabit3/deslop](https://github.com/dabit3/deslop) - Scans Git diffs for AI-generated code patterns and gives a slop score for CI. Looks for surface leftovers such as `console.log`, obvious comments and triple null checks. No commits since Feb 2026. MIT in `package.json`, but no LICENSE file.
- [agent-sh/deslop](https://github.com/agent-sh/deslop) - Finds what a change left behind: stale mentions, broken doc links, duplicated code, tests that can't fail. A small model confirms each finding, and fixes are applied on request. Doesn't look for logic errors or races. MIT in `package.json`, but no LICENSE file.
- [slopguards](https://github.com/WT-MM/slopguard) - Python CLI that finds duplicated helpers, placeholder bodies and swallowed exceptions. Keeps a baseline of old findings and hooks into Claude Code and Codex. Many rules, including the duplicate-function check, are Python only.
- [AI-SLOP Detector](https://github.com/flamehaven01/AI-SLOP-Detector) - Static analyzer for code that looks finished but isn't. Local only, with a CI gate and a VS Code extension. 39 of its 57 rules are for Python; JS/TS, Go and Rust share the rest.
- [impeccable](https://github.com/pbakaus/impeccable) - Front-end detector with 62 deterministic rules (purple-to-blue gradients, nested cards, cramped padding, skipped headings) and no LLM. Upload its SARIF log to GitHub code scanning to fail only on findings new in a pull request; the CLI alone fails on every finding. A source scan skips rules that need a rendered page. The optional agent skill adds named passes such as `critique`, `audit`, `polish` and `harden`, best run on one narrow target at a time. Judges how the UI looks, not whether the feature works.
- [slopscore](https://github.com/koopatroopa/slopscore) - Scores commits, pull request text and added lines from 0 to 100 for AI leftovers such as stub comments, trailers and chatbot phrasing. Runs as Git hooks or in CI, with no LLM. Judges residue, not authorship, and recommends report-only mode for repos with outside contributors.
- [ai-slopcheck](https://pypi.org/project/ai-slopcheck/) - 72 deterministic rules for stub functions, silent error handling, hardcoded secrets and similar in Python, JS/TS, Go, C/C++ and SQL. Has baselines, a changed-files mode and SARIF output. No release since Apr 2026.

## Prevent at the source

Rules and tools on the writer's side. They only help with contributors who choose to use them. Drive-by contributors won't.

- [miqdadbadjuber/anti-slop](https://github.com/miqdadbadjuber/anti-slop) - Agent rules that filter generic AI output in UI, text and code. A filter, not a style guide.
- [hallmark](https://github.com/Nutlope/hallmark) - Design skill that lints a page at eight widths in a real browser against known AI-slop patterns, then has a fresh-context subagent review it. Gates come in tiers, from a floor that never ships to defaults a build may overrule with a reason. Also audits or redesigns an existing page and keeps its content and wiring. Doesn't show that the feature works.
- [taste-skill](https://github.com/Leonxlnx/taste-skill) - Design skill for company websites: deals palette, type and layout, then a checker renders the page in headless Chrome at five widths and a finish gate runs as a Stop hook. Aimed at company websites, not app screens.
- [unprompted](https://github.com/mocasus/unprompted) - Makes the agent commit to a design direction, then checks the result against 67 checks: 25 automated, plus 42 that need evidence such as screenshots or keyboard proof. Unverified evidence gives `INCOMPLETE`, not `PASS`. The CI `--gate` mode fails the same way and doesn't run the project's tests. Repo created Nov 2026.
- [chameleon](https://github.com/crisnahine/chameleon) - Claude Code plugin that works out a repo's conventions, shows them to the agent before it edits, and reviews the diff. Convention linting covers TypeScript, JavaScript, Ruby and Python only.
- [Desloppify](https://github.com/peteromallet/desloppify) - An agent harness that finds dead code, duplication and weak abstractions, then works through a prioritized fix loop. Scans the whole codebase, not a diff. Its license restricts commercial redistribution.
- [cdrcthv/deslop](https://github.com/cdrcthv/deslop) - An agent skill for small, reviewable pull requests: no giant diffs, no rewritten helpers, no essay comments. Guidance for the agent, not a check.
- [deslop-GPT](https://github.com/MrZoyo/deslop-GPT) - A deletion-first agent skill that removes test bloat, "verification theater" and speculative fallbacks while keeping behaviour. Read-only until you run `apply`.
- [stop-slop](https://github.com/hardikpandya/stop-slop) - A skill file that removes AI tells from prose, such as pull request descriptions. Prose only, and strict: no adverbs, passive voice or em dashes.
- [no-ai-slop](https://github.com/petergyang/no-ai-slop) - Removes 20+ AI writing patterns from any text. Prose only. Quotes what it finds without guessing whether AI wrote it.

## Clean up after

- [slop-issue-unlink-action](https://github.com/JoshuaKGoldberg/slop-issue-unlink-action) - Unlinks issues from closed, unmerged slop pull requests, so the issue doesn't look taken. Never runs pull request code, but triggers on `pull_request_target`, so it has to be explicitly allowed since Dec 2026.

## Research and reporting

- [An Empirical Study of Maintainer-Identified AI Slop Pull Requests in Free and Open Source Software Projects](https://www.researchgate.net/publication/417837179_An_Empirical_Study_of_Maintainer-Identified_AI_Slop_Pull_Requests_in_Free_and_Open_Source_Software_Projects) - What maintainers actually label as slop.
- [To Ban or not to Ban? How Open Source Projects Govern GenAI Contributions](https://arxiv.org/abs/2603.26487) - How projects write and enforce AI policies.
- [AI Policy, Disclosure, and Human in the Loop](https://arxiv.org/abs/2605.16706) - How contribution guidelines are changing in response to generative AI.
- [Ban, Restrict, or Permit? (replication package)](https://github.com/code-world-no-blanket/ai-policy-impact-replication) - Data and code measuring how AI policies change workflows and contributor engagement.
- [Early-Stage Prediction of Review Effort in AI-Generated Pull Requests](https://arxiv.org/abs/2601.00753) - Flags high-maintenance pull requests at creation time, before anyone reviews them (MSR 2026).
- [Predicting Acceptance and Review Effort in Human and Agent Pull Requests](https://arxiv.org/abs/2607.12057) - Compares agent-authored and human pull requests on acceptance and review effort.
- [On Autopilot? Human–AI Teaming and Review Practices in Open Source](https://arxiv.org/abs/2601.13754) - How AI-involved pull requests are actually reviewed (MSR 2026).
- [Generative AI policy landscape in open source](https://redmonk.com/kholterhoff/2026/02/26/generative-ai-policy-landscape-in-open-source/) - RedMonk's survey of project policies, Feb 2026.
- [SWE-bench](https://arxiv.org/abs/2310.06770) - The benchmark that made fail-to-pass test verification standard. Its data pipeline shows how few real pull requests can produce a red-green proof.
- [Red-Green or It Didn't Happen](https://dev.to/aicpp_7811/red-green-or-it-didnt-happen-auditing-the-tests-inside-agent-generated-prs-59ll) - A worked script for auditing tests in agent-written pull requests. Tells assertion failures apart from import errors.
- [Godot maintainers struggle with "draining and demoralizing" AI slop](https://www.theregister.com/2026/02/18/godot_maintainers_struggle_with_draining/) - The Register, Feb 2026.
- [GitHub ponders kill switch for pull requests to stop AI slop](https://www.theregister.com/2026/02/03/github_kill_switch_pull_requests_ai/) - The Register, Feb 2026.
- [Godot bans AI coding agents](https://thenewstack.io/godot-bans-ai-coding-agents/) - The New Stack on Godot's policy change.

## Contributing

Contributions welcome. Read the [contribution guidelines](CONTRIBUTING.md) first.
