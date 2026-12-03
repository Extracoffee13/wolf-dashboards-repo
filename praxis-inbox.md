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
task: skill-discovery
decision: scanned mcp.directory + github + npm + pypi + anthropic news
outcome: 5 candidates found scoring >=3, top one was luketaplin/how-to-get-ai-to-recommend-your-brand (AI-recommendation/AEO Claude skill)
lesson: New skills this cycle came mostly from npm and from new single-author GitHub repos (SKILL.md packaged as npm CLIs), not from official directories; pypi was nearly silent and mcp.directory is blocked by network policy, so GitHub topic search plus npm is the high-yield pair.
tags: skills,discovery,ecosystem
confidence: 0.6
~~~
