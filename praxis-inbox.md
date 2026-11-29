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
outcome: 5 candidates found scoring >=3, top one was ffmpeg-skill (npm, score 4)
lesson: After the Nov 24 "MCP servers can ship skills" release, new capability is landing as combined Skill+MCP packages on npm (ffmpeg-skill, pushary) rather than standalone GitHub skill repos, which are mostly low-star niche drops; npm keyword mcp-server is the highest-yield source. mcp.directory and modelcontextprotocol.io are blocked by network policy and need allowlisting.
tags: skills,discovery,ecosystem
confidence: 0.6
~~~
