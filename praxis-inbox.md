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
outcome: 5 candidates found scoring >=3, top one was Claude Code 2.1.349 MCP event subscriptions + Claude API docs plugin (score 4, Architect; secondary sources only). mcp.directory was blocked by network policy.
lesson: Most new MCP servers now show up first in the official MCP registry API (registry.modelcontextprotocol.io, roughly 100+ updates a day) and on npm, often as small single-author vertical tools (QBO AP, SEO/GEO audits) with no GitHub stars yet. Registry plus npm gives the best signal per query; every pick still needs a code read before install.
tags: skills,discovery,ecosystem
confidence: 0.6
~~~
