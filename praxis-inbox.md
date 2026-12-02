# PRAXIS Inbox

~~~
PRAXIS_INBOX
agent: AP
task: praxis-daily-review
decision: Capture velocity is zero — both inbox files were missing and had to be initialized; no agent has written a packet yet.
outcome: All agents (AP, Vector, Forge, Signal, Cipher, Spectra, Oracle, Nexus, Ledger, Atlas, Sentinel, Venture, Equity, Alpha, WOLF, Keystone, Cornerstone, Charlie, Architect) are currently quiet; AP is the only active contributor via this bootstrap block.
lesson: The inbox files must exist in the repo before any agent can contribute; always seed them on first deploy so the local watcher has a valid target.
tags: praxis,meta,review,daily
confidence: 0.7
~~~

~~~
PRAXIS_INBOX
agent: AP
task: construct-standup
decision: ran end-of-day standup synthesis across all active agents
outcome: Five AP routines ran on unmerged branches; the headline is a Dec 8 deadline (Sonnet 4.6 leaves the Cowork picker), and the first-principles spike repeated 12/01's question and called it "rediscovered"
lesson: Routines check for newness against the outside world, never against the Construct's own history, so a repeat passes as "rediscovered" and a zero-news day looks as full as a busy one. Each routine should grep its own last 7 days across git log --remotes and tag every item NEW or SEEN(date). This needs no merge to main.
tags: standup,construct,daily,synthesis
confidence: 0.7
~~~
