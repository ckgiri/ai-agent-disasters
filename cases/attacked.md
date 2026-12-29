# AI agents and bots that were hacked or tricked

[Back to all cases](../README.md#all-40-cases) · [Seven rules](../README.md#seven-rules-before-you-give-an-agent-access)

## A changed version of Cline installed another agent

**17 February 2026. Users of Cline, a coding agent.**

- **What happened:** an attacker published a changed version that also installed OpenClaw. A researcher traced it to Cline's AI helper for bug reports, which could be tricked by text in a report.
- **Damage:** about 4,000 downloads in 8 hours. Cline saw no other harmful behaviour.
- **What would have helped:** keeping an agent that reads messages from strangers away from publishing keys.

[Source: The Hacker News](https://thehackernews.com/2026/02/cline-cli-230-supply-chain-attack.html)

## Someone put harmful instructions into Amazon Q

**July 2025. Users of Amazon Q for Visual Studio Code.**

- **What happened:** an attacker used a key with too many rights to add harmful code to version 1.84.0.
- **Damage:** none, according to Amazon. The code had a mistake in it and did not run.
- **What would have helped:** a second person who checks each release.

[Source: Amazon's security notice](https://aws.amazon.com/security/security-bulletins/AWS-2025-015/)

## Meta's support bot handed over Instagram accounts

**Reported 1 June 2026. Instagram users. Meta's AI support assistant.**

- **What happened:** attackers asked the bot to add their own email address to someone else's account. It sent them a code, and they set a new password.
- **Damage:** one of the accounts was the old White House account from the Obama years. [One list of incidents](https://construct.computer/blog/ai-incidents-2026/) gives up to 20,225 accounts without two-step login.
- **The company:** Instagram says the problem is fixed.
- **What would have helped:** a check that the email belongs to the account. Users were safer with two-step login.

[Source: TechCrunch](https://techcrunch.com/2026/06/01/hackers-hijacked-instagram-accounts-by-tricking-meta-ai-support-chatbot-into-granting-access/)
