# Ask Festus — creator-page demo for TensorPass AI Connect

A non-commerce use case for [AI Connect](https://github.com/tensorpass/aiconnect): a creator
link-in-bio / portfolio page where visitors ask about the creator's work and get help drafting
short-form hooks. Answers run on each visitor's own ChatGPT / Claude / Gemini account through
AI Wallet, so the page holds no provider key and pays nothing per answer.

Why this shape:

- **No MCP server.** The shipped examples are a bookshop with a catalog MCP server. Most creator
  and community pages have no catalog; they need a grounded FAQ + a small creative helper. This
  demo omits the `mcp` attribute entirely and grounds the assistant in the `system` prompt only.
- **One script tag + one element** (`@tensorpass/aiconnect-elements`), so a non-developer creator
  can copy it into any static page, WordPress custom HTML block, or link-in-bio page.
- **Honest grounding.** The system prompt lists real proof-of-work links and instructs the
  assistant to say it does not know rather than invent facts about the creator.

## Run it

1. Create a public site key for your domain at https://plan.tensorpass.app/sites
   (the key also works on `http://localhost` / `http://127.0.0.1` at any port for testing).
2. Replace `tpk_REPLACE_WITH_YOUR_SITE_KEY` in `index.html` with that key.
3. Serve the folder, e.g. `python3 -m http.server 8080`, and open http://localhost:8080.
   Install AI Wallet and connect an AI account to ask the chat a question; with a site key,
   visitors without the wallet also get the free answers / Sign in with TensorPass path.

## What I would contribute upstream

- This page as a second, non-commerce example (`examples/creator-page`) beside the bookshop,
  brand-neutral with `[Creator name]` placeholders.
- A one-line note in the Web Components quickstart that `mcp` can be omitted for a
  system-prompt-only chat (creator FAQ, caption coach, community Q&A).
- The 60-second captioned demo script in `content-pack.md` for the README "Try it in one minute"
  section, produced only after maintainer review of the wording.

Author: Festus Sunday — GitHub [Gunpyr](https://github.com/Gunpyr), X [@web4bro](https://x.com/web4bro).
