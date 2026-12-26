# TensorPass creator content pack (draft for maintainer review — nothing posted)

## 60-second captioned demo video script

Format: 1080x1920 + 1920x1080 cut, burned-in captions (watchable muted), transcript under the post.

- 0:00–0:05 Hook (creator page on screen): "Your website can have an AI chat that you don't pay for per answer."
- 0:05–0:15 Problem: "Normally the site holds an API key and pays for every visitor's tokens. AI Connect flips it: the answer runs on the visitor's own ChatGPT, Claude or Gemini plan."
- 0:15–0:30 Demo: open the creator page, connect AI Wallet, ask "Draft a hook for a wallet launch", answer streams in.
- 0:30–0:45 How: show the one script tag + `<aiconnect-chat>` element; highlight: no provider key on the site, credentials stay in the visitor's wallet, `mcp` optional for FAQ-style pages.
- 0:45–0:55 Proof it is real: tensorpass.app live chat + bookshop example with MCP catalog tools.
- 0:55–1:00 CTA: "Star tensorpass/aiconnect, try the live demo, add it to your page this afternoon."

Claims check: every line above matches the README/docs wording (visitor's own account, site pays
nothing per answer, no provider key, credentials stay in the wallet). No pricing, latency or
earnings claims.

## Launch posts (drafts)

X (short):
"I added an AI assistant to my creator page with one script tag. It answers on each visitor's own ChatGPT/Claude/Gemini account, so my site holds no API key and pays nothing per answer. Built on @TensorPass AI Connect (open source): github.com/tensorpass/aiconnect"

LinkedIn (creator angle):
"Most creator pages can't justify an AI chat: the API bill scales with your audience. TensorPass AI Connect runs each answer on the visitor's own AI plan instead. I built a small creator-page demo (FAQ + hook coach, no MCP server needed) to test the non-commerce case. One script tag, one element, grounded in a system prompt with real proof-of-work links."

## Contribution proposal (issue text, if maintainers want it)

Title: Example: creator-page (non-commerce, no MCP) for Web Components

Body sketch: the shipped examples are commerce + MCP catalog. Creators/community sites want a
system-prompt-only chat (FAQ over a portfolio, caption/hook coach). I built one and can PR it as
`examples/creator-page`, brand-neutral, plus a one-line quickstart note that `mcp` can be omitted.
No new API. Related prior proposals: #871 (creator/social variant), #877 (example gallery),
#872 (captioned demo video) — this demo + script are concrete artifacts for those threads, happy
to fold into whichever the maintainers prefer instead of opening a duplicate.
