SocialFaktory for OpenClaw: write posts in a brand's voice, generate short video, and schedule or
publish on TikTok, Instagram, YouTube, X, LinkedIn, Facebook, Pinterest and Threads, then read the
results back.

MCP service operated by SocialFaktory. Wrapper published by SocialFaktory.

## Connect

```bash
openclaw plugins install @socialfaktory/socialfaktory
```

Then open OpenClaw Control UI: Settings, Plugins, socialfaktory, **Sign in**. You sign in to your own
SocialFaktory account in the browser. On the consent screen you choose what the agent may do (read,
generate, publish), pin it to one brand if you like, cap what it may spend each month and choose
when the access expires. The page shows **Connected** when it is done. You can revoke the access at
any time in the SocialFaktory app, under Settings, API tokens.

The package carries no token and no secret, and runs no code on your machine: no hooks, no scripts,
no local server. OpenClaw registers itself with SocialFaktory when you sign in, for your Gateway's
own callback: an address on this machine (localhost) or an https address. Check that the host the
consent screen sends you back to is your Gateway.

## What you can ask

- "Write three LinkedIn posts about our autumn launch, in our voice."
- "Make a short video with an actor about our new product, and tell me the price first."
- "Schedule this post on TikTok and Instagram for tomorrow evening."
- "What did we publish last week, and how did it do?"

## What the agent does

The bundled `socialfaktory` skill teaches the agent the order of calls: start from the brand, show
the price of a video and get your agreement before it spends credits, show each draft before
anything is queued, and follow a generation or an upload until it is ready. Package scanning does
not certify the remote service or complete OAuth consent.

## Before you start

You need a SocialFaktory account with at least one brand: https://www.socialfaktory.com

Reading spends no credits. Scheduling, publishing and generating need a paid SocialFaktory plan,
and generating spends credits from your wallet.

- Docs: https://www.socialfaktory.com/docs/mcp
- Plans: https://www.socialfaktory.com/plans
- Privacy: https://www.socialfaktory.com/privacy
- Terms: https://www.socialfaktory.com/terms
- Support: hello@socialfaktory.com
- Source: https://github.com/socialfaktory/openclaw-plugin

The files in this package are MIT licensed. The hosted service is governed by its own terms.
