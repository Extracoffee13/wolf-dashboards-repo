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
outcome: AP ran 4 of 5 scheduled jobs (hartley-watch missing). Signature move: the first-principles spike split sign cost into physical drivers (sheets as a step function, cut length by perimeter), but it rebuilt its backlog from scratch and lost yesterday's 6 open questions.
lesson: A fix written inside the system that has the memory problem cannot fix that problem. Yesterday's "read the backlog from the latest branch" note sat on an unmerged branch, so today's run never saw it. Cross-run state (backlog, inbox, standups) must live on main or a shared state branch that every scheduled job fetches first, and only a human change to the routines can put it there.
tags: standup,construct,daily,synthesis
confidence: 0.7
~~~
