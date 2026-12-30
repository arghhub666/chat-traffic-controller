# Sample Session — Chat Traffic Controller

Captured locally on 2026-12-30 from the shipped script and its
example topic map (Billing, Game Dev, Video, Store) and brief log.
This is a showcase example, not part of the paid package.
Exit codes: 0 clear/routed, 1 attention, 2 bad input.

## Route a clear brief

```text
$ python3 scripts/traffic_controller.py route --map topic-map.json \
  --message "The invoice payment failed again, please draft a refund reply with the receipt attached."
Decision: route
Destination: Billing (topic: Billing)
Confidence: 1.00
Reason: Matched invoice, refund, payment, receipt, phrase:"payment failed" for 'Billing' (score 7 vs next 0).
Ranked: Billing=7, Store=0, Video=0, Game Dev=-3
Recommendation only. This tool cannot move, create, or rename chats unless the host agent supports it.
Exit code: 0
```

## Ask on a close call

```text
$ python3 scripts/traffic_controller.py route --map topic-map.json \
  --message "Update the listing and the thumbnail."
Decision: ask
Destination: Store (topic: Store)
Confidence: 0.50
Reason: 'Store' (1) and 'Video' (1) are too close to call; ask the user which chat this belongs in.
Ranked: Store=1, Video=1, Billing=0, Game Dev=0
Exit code: 1
```

## Catch a repeated brief

```text
$ python3 scripts/traffic_controller.py check-repeat --log brief-log.jsonl \
  --message "Make a 30 second video script about saving water, narration plus bold thumbnail."
Possible repeat of 1 logged brief(s):
- similarity 0.97 [Video / Video] Make a 30 second video script about saving water with narration and a bold thumbnail
Point to the earlier brief instead of re-briefing from scratch.
Exit code: 1
```

## Hygiene report

```text
$ python3 scripts/traffic_controller.py hygiene \
  --map topic-map.json --log brief-log.jsonl
Topics: 4  Briefs logged: 3  Main chat: Main
Briefs per topic: Video=1, Game Dev=1, Billing=1
Unused topics: Store
Hygiene issues (1):
- main-chat-misroute: The invoice payment failed and the customer wants a refund receipt -> Billing
Exit code: 1
```
