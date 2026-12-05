# Roman M. (BadTechBandit)

I build products with AI agents, then let agents run them. I'm the human orchestrator.

## Building: [ultimate.you](https://ultimate.you)

A telehealth platform that puts a person's health data in one place: wearables, medical records, blood work and DNA. It's in development, launching in Q1 2027. There's a waitlist.

- Ulti is an AI health advisor on frontier models. It reasons over your full health picture.
- Telehealth is built in. Online prescribing clinicians and compounding pharmacies will handle urgent care, weight-loss medication, hormone therapy, peptide therapies and other prescriptions.
- An always-on health assistant works on the platform or through your own personal agents connected to your data.

## Shipped

[PepBank](https://pepbank.io) is open source: a free peptide research database covering 160+ peptides, with study findings, clinical trials and cited sources. Agents run it and I orchestrate. It has [open data](https://github.com/pepbank/pepbank-data) (CC BY 4.0), a public REST API and an [MCP server](https://github.com/pepbank/peptide-research-mcp) (MIT) at pepbank.io/mcp that works with Grok, Claude, ChatGPT and Cursor.

[Curo](https://curo.you) is a research-peptide e-commerce store. AI agents built 100% of it, front end to back end, and agents run the business: customer support, vendor management, SEO and AEO, Google and Meta ads, operations, inventory and finance. [Lot-by-lot lab results](https://github.com/BadTechBandit/curo-peptides-lab-results) are public, and it has its own [MCP server](https://github.com/curo-you-peptides/peptide-research-mcp).

[GotMoat.ai](https://gotmoat.ai) was one of my first releases, vibe coded in 2025. It's a free tool that breaks your job or business into tasks, shows which ones AI puts at risk and tells you what to do next.

## Open source

- [skills](https://github.com/BadTechBandit/skills): agent skills for Claude Code, OpenClaw and other agents.
- [t-hermes](https://github.com/BadTechBandit/t-hermes): a T3 Code fork that gives Hermes Agent a desktop coding workspace.

## How I work

[T3 Code](https://github.com/pingdotgg/t3code), built by [Theo (@t3dotgg)](https://github.com/t3dotgg), is the surface I use to run coding agents. Each agent brings its own harness: [Claude Code](https://github.com/anthropics/claude-code), [Codex](https://github.com/openai/codex), [Gemini CLI](https://github.com/google-gemini/gemini-cli) and the rest.

I'm moving to chief-of-staff (COS) agents as my main interface to everything else: one COS agent per project, and one overall COS above them.

The agents run on an always-on MacBook Pro at home that I never touch, or in the cloud on [Boat.dev](https://boat.dev), which gives agents full Linux VMs. When I travel, I reach that machine through T3 Code from my laptop or phone. Nothing heavy runs on the device in my hand.

Grok is my voice interface. A custom T3 Code integration lets it relay what the agents are doing, so I can check in and give direction by voice.

Below the COS layer is a team of specialist agents: Grok Bot, Claude Code, Codex, Gemini CLI and [Hermes Agent](https://github.com/NousResearch/hermes-agent). Builds are spec-first, with adversarial review and a human in the loop.

For serious security and red-team work, I use abliterated open-weight models, with the refusals removed. I was approved for Anthropic's Cyber Verification Program, which lowers the model's refusals on defensive cybersecurity work.

Most of my code lives in private repos. There's also a graveyard of interesting builds that never saw daylight: not ready for prime time, or ones I was too embarrassed to release.

## Also

I founded [FlyWorx](https://www.flyworx.co) and [CRE Worx Media](https://www.creworx.media), a national commercial real estate media company (video, photo, drone).

[RobotBoss AI](https://www.robotboss.ai) is my AI implementation and consulting practice. We look at legacy workflows, find where automation saves human hours, and show what that outcome is worth against the cost of doing the work by hand.

## Writing

[Survive the (AI) Machine](https://www.linkedin.com/newsletters/survive-the-ai-machine-7430261100828323841) is my LinkedIn newsletter on how AI is changing the way people work and how to stay ahead of it. Recent pieces include "25 Things Your AI Vibe Coding Agent Forgot Before You Shipped" and "I Gave Glitch (my AI Agent) Access to My Business for 4+ Weeks."

## Follow along

I post about AI tools, agents and what I'm building on X: [@BadTechBandit](https://x.com/BadTechBandit).

Based in Atlanta.
