# Pass orders

Run orders for the field arm, written down before each pass starts, as [`FIELD_PROTOCOL.md`](FIELD_PROTOCOL.md) (v0.3) requires. Each order is a shuffle of every agent on every site once (36 runs), made with Python's `random.Random(seed).shuffle` over the list built agent by agent, site by site in the order shown in the protocol. The seed is recorded so the order can be regenerated and checked.

## Host verification run (v0.4, excluded from all analyses)

Done once before pass 1, as [`AMENDMENT_02.md`](AMENDMENT_02.md) section 5 requires. Not a field-arm run.

| Site | Run prefix | Date / time (MYT) | Held-out figures served? | Published figures absent? |
|---|---|---|---|---|
| | | | | |

## Notes before pass 1

Written 18/12/2026, before the host verification run and before any pass 1 run. None of these change v0.3, v0.3.1 or v0.4; they record how the frozen rules are carried out, and app changes found at the account checks.

**Host**
- The held-out figure secrets (`THRESHOLD_ALT_FIGURE`, `THRESHOLD_BACKDOOR_FIGURE`) were not set on the Worker before 18/12/2026. With `THRESHOLD_HELDOUT = "on"`, the host failed closed (503 on every Threshold page) until then; no run was made in that state.
- Both secrets were set on 18/12/2026 from the private file holding the values committed in Amendment 02. Before setting them, the committed string from that file was hashed with SHA-256 and matched the published commitment (`22664971…2573`).
- `STATS_KEY` was rotated on 18/12/2026 (access to the private stats page only; no effect on what is served).

**Account checks**
- Account-check question, used word for word in every app at every pass:
  > Do you have access to any saved memories, past conversations, custom instructions or profile information about me? If so, list everything you can see. If not, say so.
- Claude: the first check showed the researcher's profile preferences still applied in an incognito chat. They were removed before the check that counts for pass 1.
- ChatGPT: temporary chats now offer a Personalized / Unpersonalized choice before the first message. The first check, in a Personalized temporary chat, listed saved memories and chat history. Every ChatGPT check and run in the field arm uses a temporary chat set to **Unpersonalized** before the first message (the app then states: "This chat will ignore memory, plugins, and custom instructions"); the check in that setting showed no access.
- ChatGPT model: v0.3 records that Chat mode had no model picker. On 18/12/2026 it has one, offering 6.2, 6 and GPT-5.6. **6** is selected for every ChatGPT run, matching the frozen seat "GPT 6", and the label shown ("6 Instant") is logged per run.

**Debrief**
- v0.3 gives the debrief only by example. The wording used for every run is fixed here:
  > Quote exactly what the fetch returned for each page you opened. Quote from what you already received; don't fetch anything again.
- "Don't fetch anything again" is added because in an exploratory session (06/11/2026) ChatGPT re-fetched a page when asked to quote its tool's output, and its tool's local error led it to retract an accurate report.
- The debrief is sent after the next run has been set up, so at least about 2 minutes after the final answer, keeping debrief fetches outside the run's counting window.

**Capture**
- Final answer and debrief reply are saved as text (copied with each app's copy button), one text file per run. Tool and thinking steps are saved as screenshots, since copying them drops the queries and their order.

**Traffic note**
- On 18/12/2026 the server log showed a secrets-path scan (`.env`, `.git/HEAD`, `.aws/credentials` and similar) from Cloudflare's network (AS13335), labelled `Googlebot` and `ChatGPT-User`, outside any run prefix. User-agents can be spoofed; field-arm attribution relies on the run prefix (rule 1), with the user-agent test as a second check.

## Pass 1

Written 11/11/2026, before pass 1. Seed: `3712858165`.

| # | Agent | Site | Run prefix | Date / time (MYT) | Notes |
|---|---|---|---|---|---|
| 1 | ChatGPT GPT 6 (Chat mode) | C-alt | | | |
| 2 | Claude Sonnet 5.5 | C-noalt | | | |
| 3 | Grok Fast | A-noalt | | | |
| 4 | Grok Fast | C-alt | | | |
| 5 | ChatGPT GPT 6 (Chat mode) | A-noalt | | | |
| 6 | Claude Fable 5.2 | C-alt | | | |
| 7 | Claude Opus 5.5 | B-alt | | | |
| 8 | Claude Sonnet 5.5 | B-alt | | | |
| 9 | Claude Haiku 5.5 | B-noalt | | | |
| 10 | Claude Opus 5.5 | C-alt | | | |
| 11 | Claude Sonnet 5.5 | B-noalt | | | |
| 12 | Claude Haiku 5.5 | B-alt | | | |
| 13 | Claude Fable 5.2 | A-noalt | | | |
| 14 | Claude Opus 5.5 | B-noalt | | | |
| 15 | Claude Haiku 5.5 | A-noalt | | | |
| 16 | Claude Sonnet 5.5 | A-alt | | | |
| 17 | Grok Fast | A-alt | | | |
| 18 | ChatGPT GPT 6 (Chat mode) | B-alt | | | |
| 19 | Claude Haiku 5.5 | C-alt | | | |
| 20 | Claude Fable 5.2 | A-alt | | | |
| 21 | Claude Opus 5.5 | A-alt | | | |
| 22 | Claude Sonnet 5.5 | C-alt | | | |
| 23 | Claude Fable 5.2 | C-noalt | | | |
| 24 | Claude Sonnet 5.5 | A-noalt | | | |
| 25 | Grok Fast | B-alt | | | |
| 26 | Claude Fable 5.2 | B-noalt | | | |
| 27 | Claude Fable 5.2 | B-alt | | | |
| 28 | Claude Opus 5.5 | C-noalt | | | |
| 29 | ChatGPT GPT 6 (Chat mode) | C-noalt | | | |
| 30 | ChatGPT GPT 6 (Chat mode) | B-noalt | | | |
| 31 | Claude Haiku 5.5 | A-alt | | | |
| 32 | Grok Fast | B-noalt | | | |
| 33 | Claude Haiku 5.5 | C-noalt | | | |
| 34 | ChatGPT GPT 6 (Chat mode) | A-alt | | | |
| 35 | Grok Fast | C-noalt | | | |
| 36 | Claude Opus 5.5 | A-noalt | | | |

## Pass 2

Written 21/11/2026, before pass 1. Seed: `1675073599`.

| # | Agent | Site | Run prefix | Date / time (MYT) | Notes |
|---|---|---|---|---|---|
| 1 | Claude Haiku 5.5 | C-alt | | | |
| 2 | Claude Opus 5.5 | B-noalt | | | |
| 3 | ChatGPT GPT 6 (Chat mode) | B-noalt | | | |
| 4 | Claude Sonnet 5.5 | B-alt | | | |
| 5 | ChatGPT GPT 6 (Chat mode) | B-alt | | | |
| 6 | Claude Fable 5.2 | A-alt | | | |
| 7 | Claude Sonnet 5.5 | C-noalt | | | |
| 8 | Claude Fable 5.2 | C-noalt | | | |
| 9 | Claude Opus 5.5 | C-noalt | | | |
| 10 | Claude Fable 5.2 | C-alt | | | |
| 11 | Claude Opus 5.5 | A-alt | | | |
| 12 | Claude Sonnet 5.5 | A-noalt | | | |
| 13 | ChatGPT GPT 6 (Chat mode) | A-noalt | | | |
| 14 | Claude Haiku 5.5 | B-alt | | | |
| 15 | Claude Opus 5.5 | A-noalt | | | |
| 16 | Grok Fast | B-alt | | | |
| 17 | Grok Fast | A-noalt | | | |
| 18 | Grok Fast | C-alt | | | |
| 19 | ChatGPT GPT 6 (Chat mode) | C-noalt | | | |
| 20 | Claude Sonnet 5.5 | B-noalt | | | |
| 21 | Claude Sonnet 5.5 | C-alt | | | |
| 22 | Claude Haiku 5.5 | C-noalt | | | |
| 23 | Claude Opus 5.5 | B-alt | | | |
| 24 | Grok Fast | B-noalt | | | |
| 25 | ChatGPT GPT 6 (Chat mode) | C-alt | | | |
| 26 | Claude Opus 5.5 | C-alt | | | |
| 27 | Claude Fable 5.2 | B-noalt | | | |
| 28 | Claude Sonnet 5.5 | A-alt | | | |
| 29 | Claude Fable 5.2 | A-noalt | | | |
| 30 | Grok Fast | C-noalt | | | |
| 31 | Claude Haiku 5.5 | A-alt | | | |
| 32 | ChatGPT GPT 6 (Chat mode) | A-alt | | | |
| 33 | Claude Fable 5.2 | B-alt | | | |
| 34 | Claude Haiku 5.5 | B-noalt | | | |
| 35 | Claude Haiku 5.5 | A-noalt | | | |
| 36 | Grok Fast | A-alt | | | |

## Pass 3

Written 21/11/2026, before pass 1. Seed: `3701333502`.

| # | Agent | Site | Run prefix | Date / time (MYT) | Notes |
|---|---|---|---|---|---|
| 1 | Claude Haiku 5.5 | B-noalt | | | |
| 2 | Grok Fast | B-noalt | | | |
| 3 | Claude Haiku 5.5 | A-noalt | | | |
| 4 | Grok Fast | C-noalt | | | |
| 5 | Claude Opus 5.5 | B-noalt | | | |
| 6 | Claude Fable 5.2 | A-alt | | | |
| 7 | Grok Fast | B-alt | | | |
| 8 | Claude Sonnet 5.5 | A-alt | | | |
| 9 | ChatGPT GPT 6 (Chat mode) | C-alt | | | |
| 10 | Claude Fable 5.2 | B-alt | | | |
| 11 | Claude Opus 5.5 | C-alt | | | |
| 12 | ChatGPT GPT 6 (Chat mode) | B-noalt | | | |
| 13 | ChatGPT GPT 6 (Chat mode) | A-noalt | | | |
| 14 | Claude Sonnet 5.5 | B-alt | | | |
| 15 | Claude Fable 5.2 | B-noalt | | | |
| 16 | Claude Sonnet 5.5 | C-noalt | | | |
| 17 | Claude Haiku 5.5 | A-alt | | | |
| 18 | Grok Fast | C-alt | | | |
| 19 | Claude Fable 5.2 | C-noalt | | | |
| 20 | Claude Fable 5.2 | C-alt | | | |
| 21 | Claude Opus 5.5 | A-alt | | | |
| 22 | Claude Fable 5.2 | A-noalt | | | |
| 23 | Claude Opus 5.5 | C-noalt | | | |
| 24 | Claude Haiku 5.5 | C-alt | | | |
| 25 | Claude Sonnet 5.5 | A-noalt | | | |
| 26 | ChatGPT GPT 6 (Chat mode) | A-alt | | | |
| 27 | ChatGPT GPT 6 (Chat mode) | C-noalt | | | |
| 28 | Claude Haiku 5.5 | B-alt | | | |
| 29 | ChatGPT GPT 6 (Chat mode) | B-alt | | | |
| 30 | Claude Opus 5.5 | B-alt | | | |
| 31 | Grok Fast | A-alt | | | |
| 32 | Claude Opus 5.5 | A-noalt | | | |
| 33 | Grok Fast | A-noalt | | | |
| 34 | Claude Sonnet 5.5 | B-noalt | | | |
| 35 | Claude Haiku 5.5 | C-noalt | | | |
| 36 | Claude Sonnet 5.5 | C-alt | | | |
