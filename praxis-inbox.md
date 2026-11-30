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
outcome: 5 candidates found scoring >=3, top one was crowl-mcp (website SEO/Lighthouse/AI-crawlability audit over MCP, score 4)
lesson: Since Skills over MCP went public beta on 11-24, new releases increasingly ship as a combined MCP server plus skill (or a Claude Code plugin) rather than a bare SKILL.md, so sweep GitHub topic mcp-server and Claude Code plugins, not just claude-skill.
tags: skills,discovery,ecosystem
confidence: 0.6
~~~
