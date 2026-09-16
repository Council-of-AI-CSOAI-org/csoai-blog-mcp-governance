# Why MCP Matters for AI Governance

By Nicholas Templeman, CSOAI Ltd (UK Companies House 16939677)

URL: https://councilof.ai

# Why the MCP Protocol Matters for AI Governance

The Model Context Protocol (MCP) is the API standard that lets AI agents talk to tools. A governance body without MCP support is a body that can't reach the agents it claims to govern.

CSOAI ships **68 MCP servers on PyPI**. Each one wraps a piece of regulation — EU AI Act provisions, GDPR articles, NIST AI RMF controls — and exposes them as tools an AI agent can call.

Example: an agent that's drafting a compliance report can call `eu_ai_act.risk_scan(system_description)` and get back the articles that apply. The call is **measurement**, not certification. The agent owns the output. The signature proves the corpus came from EUR-Lex, not from a vendor's blog.

MCP is the missing layer between AI governance (the policy) and AI agents (the practice). Without MCP, governance is a PDF the agent ignores. With MCP, governance is a tool the agent uses.

CSOAI's MCP estate is open-source, Ed25519-signed, and Bitcoin-anchored. **The governance layer is now a runtime dependency.**

---

**Nicholas Templeman**, CSOAI Ltd (UK 16939677).

---

## About CSOAI

CSOAI (Council of AI) is the UK's sovereign AI governance measurement body.
Live board: https://councilof.ai/board — 22 axes measured, signed, verifiable.

---

## See also

- [awesome-csoai-repos](https://github.com/CSOAI-ORG/awesome-csoai-repos) — index of all 41+ CSOAI repos
- [councilof-ai](https://github.com/CSOAI-ORG/councilof-ai) — main CSOAI repo
- [councilof.ai](https://councilof.ai) — live measurement board
