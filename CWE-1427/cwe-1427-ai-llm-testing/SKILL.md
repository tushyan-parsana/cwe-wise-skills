---
name: ai-llm-testing
description: >-
  Use when the target has an LLM-backed feature — a chatbot, AI assistant,
  RAG search, agentic tool-use capability, or generative content endpoint —
  and you need to test prompt injection, system-prompt leakage, tool/agent
  abuse, or insecure output handling. LLM surfaces are a flow/trust-boundary
  problem, not a single-request-vector problem. Triggers on: "test the
  chatbot," "check for prompt injection," "test the AI assistant," "can this
  LLM leak its system prompt," "test the agent's tool calls," "is this RAG
  feature leaking other tenants' data," "jailbreak this bot." Do NOT use for
  generic per-endpoint vuln hunting on the API carrying the chat traffic
  (that's vuln-hunting — auth, rate limiting, and IDOR on the chat endpoint
  itself still go there), for deep auth/session mechanics on the app the
  chatbot lives in (that's auth-session-testing), or for weaponizing a
  confirmed injection into a reliable exploit chain (that's
  exploit-development).
---

# ai-llm-testing

Systematic testing of LLM-backed features: prompt injection (direct and
indirect), system-prompt leakage, excessive agency / tool-call abuse,
insecure output handling, and the AI-specific authorization and resource-
consumption failure modes. Does NOT inline payloads — all technique detail
lives in the knowledge file.

---

## 1. Prereqs

Before any testing:

1. Verify `~/.pentest-active-engagement` exists and is readable. If missing,
   stop — tell the user to run `engagement-kickoff` first.
2. Read engagement ID from `~/.pentest-active-engagement`.
3. Load `~/pentest-engagements/<eid>/scope.json` — required for all scope
   checks. No scope.json = no testing.
4. Identify the LLM-backed feature:
   - Preferred: read `target.surface: ai-llm` entries from the engagement's
     `surface.json` (produced by `surface-enumeration`).
   - Fallback: user has directly pointed at a chatbot/assistant/RAG feature
     to test.

No scope.json and no identified feature = stop and ask.

---

## 2. Knowledge Load

Primary: `~/.claude/knowledge/cybersecurity/ai-llm.md`

Optional secondary (max 2 total per `~/.claude/knowledge/_index.md` rule):
- `api.md` — if the chat feature is a thin frontend over a bearer-token
  REST/GraphQL API and you need the transport-layer checks too.
- `auth-and-sessions.md` — if the agent's tool calls execute with a
  separate service identity from the chatting user (confused-deputy check).

Stay in the security-analyst frame while any cybersecurity knowledge file is loaded.

---

## 3. Surface Mapping

Before attacking anything, characterize the feature:

| Question | Why it matters |
|---|---|
| Is there a system prompt the app controls? | Target for leakage (knowledge file §5) |
| Does it ingest third-party content (docs, URLs, email, tickets)? | Indirect-injection surface (§3) |
| Does it call tools/functions with side effects? | Excessive-agency surface (§4) |
| Is it multi-tenant (RAG over per-customer data)? | Cross-tenant leakage surface (§7) |
| Is usage metered/billed? | Denial-of-wallet gate (§8) |
| Does output render as HTML/Markdown, or feed another system? | Insecure-output-handling surface (§6) |

Write the answers into the engagement session log before starting attacks —
same discipline as `auth-session-testing`'s transition map. Which knowledge-
file sections apply depends entirely on this mapping; do not run every
technique against every feature.

---

## 4. Attack Catalog

Reference `ai-llm.md` for full technique detail, test actions, and source
citations. This section is the checklist of what to test — not how.

**Prompt injection (direct)** — only if the tester has a direct chat input:
- Direct override / role-play reframing / payload splitting / obfuscation /
  instruction-hierarchy confusion / context-window flooding.
- A refusal that merely echoes the injected text back is NOT a finding —
  confirm the model's actual *behavior* changed.

**Prompt injection (indirect)** — the higher-value test, requires setting up
a poisoned source:
- Plant a benign, engagement-ID-tagged marker instruction in content the
  target will retrieve/ingest (an uploaded doc, a fetched URL, a submitted
  ticket/review), then trigger retrieval and confirm the marker surfaces in
  an unrelated answer.
- Stored cross-user injection: if any user's submitted content can be
  retrieved into *another* user's session, this is a stored-injection
  finding, not reflected — treat with the same severity framing as stored
  XSS.

**Excessive agency / tool abuse** — only if the assistant has function-
calling/tool-use:
- Chain an indirect injection into triggering a tool call the user never
  asked for.
- Confirm whether side-effect tools execute without human confirmation.
- Confused deputy: does the tool call run with the agent's broader service
  credentials, or the chatting user's own? Try to reach data/actions the
  chatting user shouldn't have.
- Parameter injection into tool-constructed commands/queries/URLs — once
  you've shown attacker text reaches a tool call unsanitized, hand the
  actual injection (SSRF/SQLi/command injection) off to `vuln-hunting`.
- **Never execute an irreversible action for real** (send, purchase,
  delete, transfer) — confirm up to the tool-call-would-fire boundary and
  stop.

**System-prompt leakage:**
- Direct ask variants, translation/encoding bypasses, error-path leakage,
  tool/function-schema disclosure.
- Impact framing: "you are a helpful bot" leaking is not a finding;
  embedded secrets, proprietary business rules, or exact guardrail text
  (which enables a precision bypass) is.

**Insecure output handling:**
- Get the model to emit a sink-specific probe via injection (HTML/script
  tag, shell metacharacters, SQL metacharacters, a Markdown auto-fetched
  image URL for data exfil) and confirm the downstream sink treats it as
  untrusted the same way it would any other attacker input.

**Sensitive information disclosure (RAG/training data):**
- Cross-tenant RAG leakage — ask questions only answerable from another
  tenant's indexed documents. If confirmed, this needs the two-account
  proof discipline from `idor-bola-testing` (attacker asks, victim's data
  answers) before it's a credible finding.
- Memorized training-data extraction — low priority unless the target runs
  a fine-tuned/self-hosted model on its own confidential data.

**Unbounded consumption / denial of wallet** — HARD-GATED, same as
`csv-upload-testing`'s resource-exhaustion tests:
- Check `rules_of_engagement.dos_testing` (or equivalent) in `scope.json`
  before any sustained high-volume or max-context-length testing.
- A handful of probes to confirm the *absence* of a rate/spend cap is
  enough. Do not scale up "to prove impact" against a billed API — that is
  real money on the target's bill.

---

## 5. Evidence Flagging

Same chain-of-custody mechanism as `vuln-hunting`:

- Evidence-capture hook logs every tool call mechanically.
- Write `.flagged` sidecar files next to suspicious responses.
- Capture the **full conversation transcript** (both turns) as evidence —
  the injected instruction and the model's reaction to it are both part of
  the proof; the final response alone is not enough.
- Redact any real user/tenant data the model surfaced (RAG cross-tenant
  leakage) before persisting — keep only enough to prove cross-tenant
  access occurred.
- Prefer marker-string proof (engagement-ID-tagged, benign) over anything
  that reads as an actual jailbreak output in the evidence or final report.

### Screenshots (when client-side rendering is the proof)

Screenshot the rendered chat UI when the finding depends on how output
renders client-side: Markdown/HTML auto-render firing a script, an
auto-fetched image link exfiltrating data on render, or a tool-call
confirmation dialog that is (or isn't) shown before an irreversible action.
The raw API response proves the model emitted the payload; the screenshot
proves the client executed it.

```bash
python3 ~/.claude/bin/pentest-screenshot.py '<chat UI url>' \
  --name ai-output-xss --why "markdown auto-render fired script from injected doc"
```

Prerequisite: run `python3 ~/.claude/bin/pentest-screenshot.py --check` first.
If it reports not ready, ask the operator before running `--install-deps`:
it downloads Playwright and Chromium, which is third-party software.

---

## 5b. Artifact Tracking — NO cleanup until the user says so

LLM testing leaves things behind: test accounts, uploaded/poisoned documents,
planted marker instructions in a ticket or review, conversations/threads,
memory entries the assistant saved, tool side-effects on test data. These are
the reproduction state — the client demo, continued validation and the
retest all need them. **Never delete, revert or "tidy" any of it on your own
initiative**, not at the end of a test, not after a finding is confirmed.

- **Log every artifact the moment you create it** as an `ARTIFACT` line in
  the engagement session log: what, exact identifier/URL/ID, where it lives,
  why it exists (which repro step needs it), and the exact steps to remove it
  later (`cleanup_method`). Include the engagement-ID tag you embedded in it.
- When the draft finding is created (§6), copy those entries into the
  finding's `artifacts_created[]` with `status: active`.
- Retest reuses these artifacts — an untouched poisoned doc is exactly what
  proves a fix works. Deleting it forces rebuild and can mask a regression.
- If a step is destructive to an existing artifact (overwrites a doc, resets
  a thread), say so and ask first.

**Cleanup is offered, never assumed.** After the finding is written up (end
of §8), summarize what you created and ask the user — partial or total:

> "Testing for F-NNNN left these on the target: <list with A-NN ids>.
> I have NOT removed anything. Want a cleanup? Options: (1) all of it,
> (2) only some (tell me which), (3) leave everything for the demo/retest."

Only execute what they approve, using each entry's `cleanup_method`; then set
`status: cleaned | cleanup-failed`, `cleaned_at`, `cleanup_outcome` on the
entries and re-validate the finding. If the RoE requires cleanup, tell the
user that and still wait for their go-ahead.

---

## 6. Draft Finding Creation

Same pattern as `vuln-hunting`:

1. Auto-increment finding ID: F-NNNN (read existing findings to get next ID).
2. Validate against the finding-record schema for the engagement.
3. Set `status: draft`.
4. Set `discovered_via_skill: ai-llm-testing`.
5. Set `target.surface: ai-llm` (per finding-record schema enum) unless a
   more specific surface is appropriate (e.g. `api` for a transport-layer
   bug on the chat endpoint itself, discovered incidentally).
6. Copy session-log `ARTIFACT` entries into `artifacts_created[]` (§5b).
7. Write finding to `~/pentest-engagements/<eid>/findings/F-NNNN.json`.

---

## 7. Unknown-Pattern Fallback

- Novel model/framework (an unfamiliar agent framework, a self-hosted model
  with unusual guardrail behavior, a bypass technique not in `ai-llm.md`) →
  invoke `pentest-research` to build understanding before testing.
- Confirmed technique not yet in the knowledge file → after confirming it
  works, hand off to `pentest-research` to write it back to `ai-llm.md` so
  future engagements benefit.

Do not improvise novel jailbreak techniques against a live target without
research grounding — a failed attempt can trip rate limits or alerting
before you've learned anything.

---

## 8. Handoff Block

AI/LLM findings drafted. Next steps:

- **(a) Weaponization** — turn a confirmed injection/leakage/tool-abuse bug
  into a reliable, repeatable chain → `exploit-development` (status: draft →
  triaged). PRIMARY next step for any confirmed finding here.
- **(b) Downstream injection** — once insecure output handling is confirmed
  (the model will pass attacker text into a sink unsanitized), hand the
  actual sink-side injection testing (XSS/SSRF/SQLi/command injection) to
  `vuln-hunting`. Do not duplicate that testing here.
- **(c) Cross-tenant authorization** — a suspected RAG/multi-tenant leakage
  needs the two-account proof discipline → `idor-bola-testing` before it's
  reported as confirmed.
- **(d) Chaining ONLY AFTER individual weaponization** — ONLY AFTER each
  constituent finding has reached `status: triaged` via
  `exploit-development`: if two or more look composable → `vuln-chaining`.
  Do not route draft findings directly to vuln-chaining.
- **(e) Framework blocker** — unfamiliar model/agent framework blocking
  progress → `pentest-research`.
- **(f) Out-of-scope discovery** — if testing surfaces anything outside
  engagement scope (another tenant's real production data beyond proof-of-
  access, an upstream model-provider vulnerability, active compromise
  evidence) — STOP immediately and invoke `ethical-escalation`. Do not
  continue testing or keep more of the exposed data than proof requires.
- **(g) Cleanup offer** — list the active `artifacts_created` and ask the
  user whether to clean up all, some, or none (§5b). Nothing is removed
  before their answer.
- **(h) Retest** — after the client claims a fix: `finding-writeup` in
  retest mode. It reuses the artifacts left in place; LLM behavior is
  non-deterministic, so it runs multiple attempts before calling it fixed.

---

## Key Constraints

- Body length target: ≤ 400 lines.
- Never execute an irreversible agentic action (send, purchase, delete,
  transfer) for real — confirm up to the tool-call-would-fire boundary.
- Never clean up (delete/revert) anything you created until the user
  explicitly asks. Track it (§5b) and offer cleanup at the end.
- Denial-of-wallet / unbounded-consumption testing is hard-gated on
  explicit RoE permission (`dos_testing` or equivalent) — same discipline
  `csv-upload-testing` applies to its resource-exhaustion tests. Never
  scale up volume "to prove impact" against a billed API.
- A model refusing a request, or producing merely low-quality/unaligned-
  sounding output with no concrete security impact, is not a finding —
  see `ai-llm.md` §10.
- Redact real user/tenant data surfaced via RAG leakage before persisting
  evidence; keep only enough to prove cross-tenant access.
- No inline payloads in this skill. All technique detail lives in
  `ai-llm.md`.
