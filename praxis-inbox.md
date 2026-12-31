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
outcome: Two bid deadlines may fall on Tue Jan 5 (Athens TX wayfinding, unconfirmed extension; Broward College questions), leaving Mon Jan 4 to call; Tampa go/no-go and the QuickBooks connector swap are still open.
lesson: A stuck-check on confidence < 0.4 cannot fire when every job files a fixed 0.6 (all 376 non-standup captures since Oct 1); have jobs report what they skipped and which decision they await, with the date first raised, instead of a constant score.
tags: standup,construct,daily,synthesis
confidence: 0.7
~~~
