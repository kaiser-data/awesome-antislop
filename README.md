# Awesome Slop Protection [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> Tools, controls and research that help open-source maintainers keep low-effort, AI-generated contributions from eating their review time.

Every entry says what it does **and what it doesn't do**. Most slop defenses judge the surface of a contribution (text, metadata, the account). Fewer check whether the change actually works. Knowing which is which is the point of this list.

The list is ordered from the cheapest control (who may open a pull request) to the most expensive (running the code).

## Contents

- [Gate the person](#gate-the-person)
- [Gate the pull request](#gate-the-pull-request)
- [Prove the change works](#prove-the-change-works)
- [Lint the code](#lint-the-code)
- [Prevent at the source](#prevent-at-the-source)
- [Clean up after](#clean-up-after)
- [Research and reporting](#research-and-reporting)

## Gate the person

Limit who may contribute, or how much, regardless of what a pull request contains.

- [GitHub pull request access settings](https://github.com/orgs/community/discussions/187038) - Turn off pull requests, or restrict them to collaborators (Feb 2026). All or nothing.
- [GitHub open pull request limits](https://github.blog/open-source/maintainers/how-pull-request-limits-are-cutting-down-the-noise/) - Cap open pull requests per user without write access. Agent and Copilot pull requests count too (Jun 2026). Limits volume, not quality.
- [GitHub issue restrictions](https://visualstudiomagazine.com/articles/2026/06/30/github-extends-contribution-controls-from-prs-to-issues.aspx) - Restrict issue creation to collaborators (Jun 2026). Same trade-off as pull request access.
- [vouch](https://github.com/mitchellh/vouch) - Explicit trust lists: only people someone has vouched for may take part. Judges the person, not the change, so good newcomers have to find a sponsor first.

## Gate the pull request

GitHub Actions and Apps that score, label, comment on or close pull requests. **None of these run the contributed code.** A polished pull request with a broken change gets through.

- [anti-slop](https://github.com/peakoss/anti-slop) - 34 configurable checks on branch, title, description, template, commits, files, account signals and history. Closes after a failure threshold. Born at Coolify. Runs on `pull_request_target`. No commits since Apr 2026.
- [fairpr](https://github.com/fairpr/fairpr) - Checks a pull request against the repo's contribution policy (AI disclosure, linked issue, size, tests). A contributor-side CLI writes a fingerprinted "proof" into the description. The proof records that the contributor ran the tests locally; CI does not re-run them.
- [effortgate](https://github.com/Abdalkaderdev/effortgate) - Scores pull requests and issues on evidence (description, linked issue, tests touched, size) and red flags (contradicts the diff, references missing files). Deliberately doesn't try to detect AI. Never runs pull request code.
- [deslop-kitten](https://github.com/dorcha-inc/deslop-kitten) - A free Action that flags likely slop pull requests from diff and metadata signals. No LLM, no API key.
- [slopguard (zaynabtauqeer)](https://github.com/zaynabtauqeer/slopguard) - Evidence-based triage with a 0–100 score, a suggested label and a ready-to-post reply. No LLM calls. A hackathon project.
- [PR Slop Gate](https://github.com/marketplace/actions/pr-slop-gate) - Diff heuristics plus an optional LLM grader. Labels and comments; closing is off by default. An LLM judging LLM output.
- [PR-Sentry](https://dev.to/ebuodinde/i-built-a-github-action-to-stop-ai-generated-prs-before-they-reach-my-queue-40bj) - Flags AI-written pull request text without calling an LLM. Detects style, not bad work, so good AI-assisted pull requests can be flagged.
- [pr_guard](https://github.com/YM2132/PR_guard) - An LLM-based Action against low-quality contributions. No commits since Dec 2025.
- [SlopGuard App](https://braindetox.kr/en/posts/slopguard_ai_slop_pr_github_2026.html) - A GitHub App that scores pull requests and issues and quarantines them rather than closing them.
- [Slop Stopper](https://github.com/apps/slop-stopper) - A GitHub App slop filter for pull requests.
- [CodeRabbit slop detection](https://docs.coderabbit.ai/pr-reviews/slop-detection) - A slop-detection feature inside a commercial AI code-review bot. Closed source.

## Prove the change works

Run the tests: the new tests should fail without the change and pass with it (red-green), or a mutated change should make a test fail. This is the strongest signal on the list, and also the easiest to game. A test that only imports a new symbol, or asserts a string is in the source, still goes red then green. Running code from forks needs care: use `pull_request`, not `pull_request_target`, and keep secrets out ([GitHub Security Lab on "pwn requests"](https://securitylab.github.com/resources/github-actions-preventing-pwn-requests/)).

- [failfirst-action](https://github.com/JarvisFriday2-1/failfirst-action) - GitHub Action. The head passes, the new tests fail on base, and they fail again with the non-test files reverted. Also scans for weakened tests and CI edits. Uses `npm test` by default.
- [delivery-verifier](https://github.com/clean99/delivery-verifier) - CLI and Action adapter. Strict: the red run must fail on an assertion. Import or runtime errors, zero passing tests and all-skipped runs are rejected.
- [testdelta](https://github.com/mertdotdev/testdelta) - A one-command fail-to-pass check (`npx testdelta verify --base main`) that labels the result as PROVEN, BROKEN and so on. Documents running it in Actions.
- [latch](https://github.com/aarav1656/latch) - Generates its own test from the linked issue with an LLM, then checks it on base, head and a revert. A hackathon project.
- [Tests Must Be Able To Fail (Yosemite Crew)](https://github.com/YosemiteCrew/Yosemite-Crew/blob/main/.github/workflows/tests-must-be-able-to-fail.yml) - A real project's in-house required check, with a `no-behaviour-change` label to opt out. Worth reading for its edge cases, such as taking the base from the merge commit's first parent.
- [tautest](https://github.com/canblmz1/tautest) - Mutation testing on a pull request's changed lines with StrykerJS. Shows whether any test notices when the new code is broken.
- [Arcmutate for GitHub](https://docs.arcmutate.com/docs/github/overview.html) - Mutation testing on pull requests for Java and Kotlin. Commercial.
- [diff_cover](https://github.com/Bachmann1234/diff_cover) - Coverage of the changed lines only. Cheap and widely used, but shows that lines ran, not that anything was asserted.

## Lint the code

Static analyzers for patterns AI writes and humans rarely do. Useful inside a pull request gate or in your own agent loop.

- [dmmulroy/anti-slop](https://github.com/dmmulroy/anti-slop) - Opinionated Oxlint rules that reject low-evidence TypeScript and JavaScript patterns.
- [slop-scan](https://github.com/modem-dev/slop-scan) - Scans a repository for AI code-slop patterns.
- [KarpeSlop](https://github.com/CodeDeficient/KarpeSlop) - TypeScript and JavaScript linter for imports that don't exist, missing packages and similar mistakes AI tools leave.
- [dabit3/deslop](https://github.com/dabit3/deslop) - Scans Git diffs for AI-generated code patterns and gives a slop score for CI. No license file.
- [agent-sh/deslop](https://github.com/agent-sh/deslop) - Rates findings by certainty and auto-fixes the high-certainty ones with minimal diffs. No license file.
- [slopguards](https://pypi.org/project/slopguards/) - Python CLI that finds duplicated helpers and placeholder bodies. Keeps a baseline of old findings and includes a Claude Code hook.
- [ai-slop-detector](https://pypi.org/project/ai-slop-detector/) - Finds code that looks plausible but is empty, disconnected or misleading. Has a CI gate.
- [slopscore](https://pypi.org/project/slopscore/) - A small scoring package.
- [ai-slopcheck](https://pypi.org/project/ai-slopcheck/) - A small scoring package.

## Prevent at the source

Rules and tools on the writer's side. They only help with contributors who choose to use them. Drive-by contributors won't.

- [miqdadbadjuber/anti-slop](https://github.com/miqdadbadjuber/anti-slop) - Agent rules that filter generic AI output in UI, text and code.
- [chameleon](https://github.com/crisnahine/chameleon) - Works out a repo's conventions and feeds them into AI-generated code.
- [stop-slop](https://github.com/hardikpandya/stop-slop) - A skill file that removes AI tells from prose, such as pull request descriptions.
- [no-ai-slop](https://github.com/petergyang/no-ai-slop) - Removes 20+ AI writing patterns from any text.
- [heretic](https://github.com/p-e-w/heretic) - Modifies a language model without training to suppress slop and sycophancy.

## Clean up after

- [slop-issue-unlink-action](https://github.com/JoshuaKGoldberg/slop-issue-unlink-action) - Unlinks issues from closed, unmerged slop pull requests, so the issue doesn't look taken.

## Research and reporting

- [An Empirical Study of Maintainer-Identified AI Slop Pull Requests in Free and Open Source Software Projects](https://www.researchgate.net/publication/417837179_An_Empirical_Study_of_Maintainer-Identified_AI_Slop_Pull_Requests_in_Free_and_Open_Source_Software_Projects) - What maintainers actually label as slop.
- [SWE-bench](https://arxiv.org/abs/2310.06770) - The benchmark that made fail-to-pass test verification standard. Its data pipeline shows how few real pull requests can produce a red-green proof.
- [Red-Green or It Didn't Happen](https://dev.to/aicpp_7811/red-green-or-it-didnt-happen-auditing-the-tests-inside-agent-generated-prs-59ll) - A worked script for auditing tests in agent-written pull requests. Tells assertion failures apart from import errors.
- [Godot maintainers struggle with "draining and demoralizing" AI slop](https://www.theregister.com/2026/02/18/godot_maintainers_struggle_with_draining/) - The Register, Feb 2026.
- [GitHub ponders kill switch for pull requests to stop AI slop](https://www.theregister.com/2026/02/03/github_kill_switch_pull_requests_ai/) - The Register, Feb 2026.

## Contributing

Contributions welcome. Read the [contribution guidelines](CONTRIBUTING.md) first.
