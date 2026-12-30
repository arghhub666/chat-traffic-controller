# Chat Traffic Controller

![License: MIT](https://img.shields.io/badge/license-MIT-blue)
![Python 3 stdlib only](https://img.shields.io/badge/python-3%20stdlib%20only-teal)
![Price: $1](https://img.shields.io/badge/price-%241-orange)
![Tests: 27 passing](https://img.shields.io/badge/tests-27%20passing-green)

**Route every brief to its dedicated topic chat, catch repeated
briefs before work starts twice, and keep the main chat clean.**

One main chat, many topic chats, and briefs landing in the wrong
place. This paid agent skill ($1) is the junction between them. It
is a showcase page: the skill package itself is sold through its
marketplace listing, and this repository holds only this README,
the informational graphics, and a sample session.

![Routing](graphics/01-routing.png)

## What it does

- **Route** — you keep a small topic map (each topic chat with
  keywords, identifying phrases, and veto words). Every incoming
  brief is scored against the map and gets a decision with a
  confidence value and a reason naming the matched signals and the
  margin over the runner-up. Clear briefs route, close calls return
  "ask" with both candidates instead of a guess, and briefs that
  match nothing stay in main.
- **Check repeat** — before work starts, the brief is checked
  against a brief log by fingerprint (SHA-256 of its content
  tokens) and token similarity, so a repeated brief points back to
  the earlier brief and its chat.
- **Log** — accepted briefs are appended to the log with their
  topic, chat, and fingerprint.
- **Hygiene** — a report over the map and log flags briefs logged
  in main that belong in a topic chat, duplicate pairs, untagged
  briefs, keywords claimed by two topics, and unused topics.

![Repeat detection](graphics/02-repeat-detection.png)

## Sample session

Real local run against the shipped examples, 2026-12-30. Full
captured output: [examples/sample-session.md](examples/sample-session.md).

```text
$ route --message "The invoice payment failed again, please draft
  a refund reply with the receipt attached."
Decision: route
Destination: Billing (topic: Billing)
Confidence: 1.00
Reason: Matched invoice, refund, payment, receipt,
phrase:"payment failed" for 'Billing' (score 7 vs next 0).

$ route --message "Update the listing and the thumbnail."
Decision: ask
Reason: 'Store' (1) and 'Video' (1) are too close to call; ask the
user which chat this belongs in.

$ check-repeat --message "Make a 30 second video script about
  saving water, narration plus bold thumbnail."
Possible repeat of 1 logged brief(s):
- similarity 0.97 [Video / Video] Make a 30 second video script
  about saving water with narration and a bold thumbnail
```

![Hygiene](graphics/03-hygiene.png)

## Honest limits

This skill **recommends** routing and drafts the handoff; it cannot
move, create, rename, or archive chats unless your host agent
provides that ability. Scoring is transparent keyword matching,
not semantic understanding: paraphrases can miss, and repeat
detection is lexical token similarity, so a brief rewritten in
entirely different words will not match. Every decision shows its
reason so you can see and correct the call.

## Compatibility and technical notes

SKILL.md-format skill for Claude, ChatGPT, Cursor, Codex, Gemini,
Copilot, Windsurf, and other SKILL.md agents; adaptable to any
agent that can read the instructions and run Python 3.8+. One
Python script, standard library only, no network, JSON output,
exit codes 0 clear/routed, 1 attention, 2 bad input. Tested
locally with 27 golden tests, all passing on 2026-12-30; not
tested inside each named host.

## License

MIT. Paid skill, $1, version 1.0.0. This showcase repository does
not contain the paid package files.

## Agensi

Listed on Agensi: https://agensi.io/skills/chat-traffic-controller (pending review at the time of publishing; the page goes live once approved).
