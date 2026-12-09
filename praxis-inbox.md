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
outcome: 5 candidates found scoring >=3, top one was ctxlint (@yawlabs/ctxlint, score 4, owner Sentinel)
lesson: New Claude skills this cycle appear mostly as tiny brand-new GitHub repos (topic claude-skill, 1-25 stars) aimed at content/video/marketing, while the durable, maintained tools ship on npm with MCP built in; the npm keyword feed is the higher-signal source and GitHub repos need code vetting before install.
tags: skills,discovery,ecosystem
confidence: 0.6
~~~
