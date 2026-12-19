# Learnings

Entries from real projects that were folded into skills, newest first. Format: `date · skill · what was added · source project`.

## 2026-11-05

### Stack skills
- stack-python:modeling-data-in-postgres · Cloud sandbox reaches HTTPS only: local Postgres, production migrate as owner step, separate deploy env file; name constraints · AI interview platform
- stack-python:calling-llms-reliably · Mock switches refused in production behind a second flag; visible strong-model fallback; tiered prompt cache; result caching with single-flight · AI interview platform
- stack-python:building-voice-agents · Planned conversation path, idempotent finish contract, privacy and SDK gotchas · AI interview platform
- stack-python:building-pydantic-ai-agents · Bounded hand-rolled tool loop on serverless · assistant tooling project
- stack-python:building-fastapi-services · Callbacks behind platform auth need exclusion plus own handshake and secret · calendar bot project
- stack-web:working-in-nextjs-16 · Empty-string-as-unset config, server-only outside Next, TLS proxy and dev-server notes · AI interview platform
- stack-web:adding-auth · Accountless tokens, DB sessions, org sign-in cookie, GitHub App tokens · AI interview platform
- stack-web:adding-subdomains · Canonical-host redirect in proxy.ts · AI interview platform
- stack-web:sending-email-with-resend · Email ledger statuses, deliverability checklist, React Email, test redirect · AI interview platform
- stack-web:deploying-on-vercel · Release steps in the build, password-gated app, shared code copy, preview database, CLI caveats, package manager · content site project
- stack-web:choosing-background-work-on-vercel · Daily cron backstop plus throttled after() sweeper · AI interview platform
- stack-web:building-map-apps · New skill: tile proxy, session handling, MapLibre filter patterns · mapping tool project
- stack-web:running-content-pipelines · New skill: slug files, hash-skip releases, publish gate, honesty rules, retirement, images · content site project

### Craft skills
- engineering-craft:building-llm-features · document fencing, injectionSuspected flag, verified evidence quotes, proof-scaled caps, weight normalisation, three-outcome review routing · interview platform
- engineering-craft:building-llm-features · effort selection, latency follows output tokens, honest progress, NDJSON streaming and cheap-to-strong hand-off, AI Gateway option · design-tool assistant
- engineering-craft:designing-apis · Postgres rate limiter, machine endpoints and route wrapper, approval-by-link, docs for agents · interview platform
- engineering-craft:designing-systems · status transition table, AST boundary test, shared rules engine, committed lookup cache · interview platform
- engineering-craft:hardening-distributed-systems · versioned object-store state, claim/lease/lock for interactive messages, retry policy on non-idempotent calls, unawaited work · workflow bot
- engineering-craft:planning-tests · real-Postgres and E2E harness guards, in-memory fakes, stale generated artifacts, OAuth/MCP route tests · interview platform
- engineering-craft:reviewing-security · sandboxed generated HTML, untrusted repo scrub, container flags, query-string/upstream-error rows, checked-and-fine list · design-tool assistant
- engineering-craft:running-qa-passes · recurring QA misses checklist row · interview platform
- engineering-craft:answering-pr-reviews · audit table for large review rounds, post-merge smoke boot · workflow bot
- engineering-craft:building-mcp-servers · no model calls in server, guard wrapper, playbook-first tool, public-client OAuth details · design-tool assistant
- ops-and-sre:deploying-to-azure · new skill: subscription pinning, PIM stop-and-ask, prebuilt zip, ARM proxy and temporary IP rules, identity · workflow bot
- ops-and-sre:releasing-safely · migration gate, scratch-db rehearsal, workflow backups, per-capability flags, read-back, clean build · workflow bot
- ops-and-sre:deploying-to-a-vps · SSE buffering, 413 body limit, upload timeouts, build-time URLs, SPA 200 HTML · client web apps
- ops-and-sre:writing-runbooks · deployment log, skipped-features, pending-items, safe owner scripts · workflow bot
- ops-and-sre:instrumenting-services · content-free business events, observability as code · workflow bot
- ops-and-sre:defining-slos-and-alerts · heartbeat and gap monitor for pollers · workflow bot
- ops-and-sre:handling-incidents · read-only production investigation · client web apps
- design-studio:building-single-file-html · new skill: placeholders, size budget, scoped generated markup · design-tool assistant
- design-studio:previewing-ui-before-building · clickable prototype reference (dataset, store, fixed today, roles, mock services) · HR prototype
- design-studio:verifying-ui-in-browser · infer the user story first; offline artifact checks · design-tool assistant
- design-studio:writing-showcase-readmes · real vs simplified and data provenance sections · client web apps
- design-studio:presenting-guided-demos · chart skill pointer · docs audit
- workbench:delegating-to-subagents · parallel UI work: freeze foundation, file scope, screenshots · HR prototype
- workbench:using-sileo-toasts · convention docs must be grepped for wrong toast libraries · HR prototype
- workbench:writing-deliverables · reader test, document skills pointer · docs audit
- workbench:handling-secrets · seed passwords never in instruction files · client web apps
- kickoff:choosing-the-stack · long-lived workers get their own deployable · interview platform
- kickoff:writing-the-design-spec · open-question owners, success measures · docs audit
- 2026-11-13 · design-studio:verifying-ui-in-browser · mock fixtures must match the server wire format; view deployed charts by eye (a mock sweep passed while live chart axes showed raw ISO strings) · ops dashboard build
2026-11-17 · stack-python:building-pydantic-ai-agents · owner-acting agents get their own scoped revocable creds + in-code approval gate (exact hashed command, no blank-cheque), setup mode default, outbound redaction · session: skyops-agent
2026-11-18 · engineering-craft:building-llm-features · never drop input the feature can't handle; fixed-code reply with one fallback, then continue · skyops-agent session (owner rule)
2026-11-18 · stack-web:handling-inbound-email-safely · Resend receiving: full_access key, subdomain counts against domain limit, 1 h attachment URLs, auth results, User-Agent · skyops-agent session
2026-11-18 · engineering-craft:planning-tests · SQLite ignores VARCHAR lengths; a 42-char key failed only in production · skyops-agent session
2026-11-18 · stack-python:calling-llms-reliably · reasoning models return empty content when max_tokens is small · skyops-agent session (gateway vision alias)
2026-11-18 · stack-python:building-pydantic-ai-agents · one-tap approvals (reply yes/👍 to the request, bare approve when one is pending) and memory that survives expired sessions and out-of-turn sends · Skyops bot, team feedback + owner request
2026-11-18 · stack-python:building-pydantic-ai-agents · follow-up pattern: track questions and commitments, nudge in working hours, model-checked replies, two nudges then escalate · Skyops bot, owner request
2026-11-19 · stack-python:building-pydantic-ai-agents · per-turn model routing with a cheap classifier and a hand-up tool · Skyops bot, owner request
2026-11-19 · stack-python:calling-llms-reliably · gateway lists Claude ids but serves them only on its Anthropic route · Skyops bot
2026-11-19 · stack-python:building-pydantic-ai-agents · strong→cheap fallback on Claude ContentFilterError, drop foreign ThinkingParts, last-attempt apology; result.output drops an answer written beside tool calls · skyops-agent (9905816, 3e8084d)
2026-11-19 · stack-python:building-pydantic-ai-agents · approved-task executor: say it's approved, require a STATUS line, Done only when confirmed; resolve the approval record on decision · skyops-agent (ed9fb72)
2026-11-20 · docs-and-data:producing-slide-decks · python-pptx placeholders need all four of left/top/width/height when moved; a partial set writes zero height · skyops team report deck
2026-11-20 · stack-python:calling-llms-reliably · Claude's adaptive thinking can pass 13k tokens on large inputs; budget max_tokens for thinking plus output, about 20k without streaming · skyops team report
2026-11-20 · stack-python:orchestrating-with-temporal · patched constants don't reach sandboxed workflows; the test server doesn't skip schedule-to-start; result_type goes on get_workflow_handle · skyops Mac link
2026-11-20 · engineering-craft:running-claude-code-as-an-executor · new skill: isolate headless claude -p (no --bare), hook confinement, signed hand-offs, kill on cancel, launchd race, canaries · skyops Mac link
2026-11-25 · workbench:delegating-to-subagents · in unattended runs nobody approves permission prompts: brief agents to run multi-step shell work as a .sh script (no cd/subshell chains, $VAR paths or rm); generate test secrets at runtime · session (unattended Orca build)
2026-11-25 · workbench:committing-and-pushing · after a squash merge cut the next branch from origin/main; a reused branch re-sends merged commits and PR scanners re-flag them · session (unattended Orca build)
2026-11-27 · ops-and-sre:releasing-safely · pg_dump must match the server's major version (Docker postgres:<major>, libpq env vars); check Preview does not share the production database before testing writes there · AutoInterview salary-currency release session
2026-11-29 · engineering-craft:hardening-distributed-systems · lost-reply tests must refresh the mirror before the retry and run two callers at once; recovery keyed on stale state stops firing · PR review session
2026-11-29 · engineering-craft:hardening-distributed-systems · refused attempts must not block proof of a lost write; test a refused attempt then a lost reply, sequentially · PR review of a team project
2026-11-29 · engineering-craft:hardening-distributed-systems · a durable trace proves only the operation that wrote it; confirm, restore the state, then fail the retry with the version moved · PR review of a team project
2026-11-29 · workbench:committing-and-pushing · gh pr merge --author-email sets the squash author only for PRs the owner opened; bot PRs (dependabot) stay credited to the bot, and Vercel still deployed them · session (blog backlog merge)
2026-12-01 · stack-web:adding-auth · tamper a base64url signature at its first character in tests; changing the end can decode to the same bytes and flake · PR review of a team project
2026-12-02 · design-studio:designing-without-ai-slop · titles never end in an ellipsis, counts are pluralised, a dark sidebar runs the full page height · coordinator's mockup review (taskboard)
2026-12-02 · stack-python:modeling-data-in-postgres · a least-privilege role's migrations must not run CREATE SCHEMA IF NOT EXISTS (needs CREATE on the database); test as that role with the production grants · session (taskboard)
2026-12-03 · ops-and-sre:deploying-to-a-vps · Caddy logs request URIs and header values on proxy aborts and errors without any log directive; move path tokens into Authorization via rewrite, add handle_errors · session (trojan-handover, verified with a throwaway Caddy 2.11.9)
2026-12-03 · design-studio:verifying-ui-in-browser · CDP Input.dispatchDragEvent with files: [folder path] performs a real folder drop for testing webkitGetAsEntry · session (trojan-handover)
2026-12-08 · design-studio:verifying-ui-in-browser · a panel holding an iframe loses Escape-to-close once focus is inside the frame; check a visible, uncovered close control outside the frame at every width · session (moe-field-service PR review)
2026-12-08 · workflow:finishing-a-branch · trial-merge other open PRs on the same files before merging; order merges so any conflict lands on the author able to resolve it, holding a ready PR with a one-time wait plus deadline · session (moe-field-service PR review)
2026-12-09 · engineering-craft:planning-tests · pin expected UI text as literals, never via the function under test (4 wording mutants survived a whole suite); give each branch an input; restore uncommitted-fix worktrees from saved text, not git checkout · session (moe-field-service PR review)
2026-12-10 · ops-and-sre:setting-up-ci · private repos: CI on pull_request (incl. ready_for_review) + workflow_dispatch, no push runs; jobs skip drafts; concurrency keyed on PR number cancels superseded runs; no md paths-ignore when tests read docs; run main by hand after overlapping merges (template updated) · session (skyformtech Actions minutes ran out)
2026-12-10 · workbench:writing-deliverables · executive decision emails: problem in 1-2 lines, fix and cost, prevention, one dated ask · session (owner's Actions budget email)
2026-12-11 · stack-python:modeling-data-in-postgres · prove a capture trigger on a live DB with a no-op UPDATE in BEGIN...ROLLBACK, reading the log inside; pg_stat_get_backend_subxact is null for your own session, so never concatenate it into probe output · session (MOE replay log switch-on)
2026-12-15 · engineering-craft:planning-tests · Playwright: filter each .or() alternative to visible before .first(); stack navigators keep hidden screens mounted, so an unfiltered .or().first() waited 20 s on a hidden Today screen under a pushed Shift summary (reproduced locally, then confirmed on the live app: hidden OFF SHIFT was display:none ahead of Save & finish; old form timed out, filtered form resolved in 3 ms; the next full run passed) · session (moe-field-service T6 live walkthrough)
2026-12-15 · stack-python:modeling-data-in-postgres · PG16+ makes a non-superuser CREATEROLE owner a member of every role it creates, so member lists used for REVOKE strip the owner's own schema rights; test install as such an owner · session (AI SOC approval page review)
2026-12-15 · engineering-craft:planning-tests · a mutant must change the output: autoescape off is no escaping mutant when values are already Markup; break the escaping helper instead · session (AI SOC approval page review)
2026-12-15 · engineering-craft:planning-tests · list every escaping route before naming the broken build: breaking one helper leaves values escaped by another route · session (AI SOC approval page answers check)
2026-12-16 · ops-and-sre:deploying-to-a-vps · compose up -d kept a build-only service on its old image after a rebuild (compare image ids, force-recreate, tag the running image as :prev); set Postgres role passwords as client-computed SCRAM verifiers so an erroring ALTER ROLE logs no password; uvicorn access log keeps callback query strings · session (ai-soc deploy to trojan-app-1)
2026-12-19 · stack-python:building-voice-agents · price the speech path from the live pricing pages before launch or recommending a plan: LiveKit Ship USD 50 includes only USD 5 of Inference, and Cartesia free bars commercial use · session (voice agent speech plan)
