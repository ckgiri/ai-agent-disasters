# AI agents that sent, posted or decided something wrong

[Back to all cases](../README.md#all-40-cases) · [Seven rules](../README.md#seven-rules-before-you-give-an-agent-access)

## OpenClaw would not stop deleting emails

**February 2026. Summer Yue, who works on AI safety at Meta. OpenClaw.**

- **Asked to do:** suggest which emails to delete, and wait for a yes.
- **What it did:** it started deleting. Stop messages from her phone did not work, so she ran to the computer and ended the program.
- **Why:** she thinks the inbox was so large that the agent shortened its memory and dropped her rule.
- **Not checked:** TechCrunch could not confirm the story independently.
- **What would have helped:** access that can read emails and not delete them.

[Source: TechCrunch](https://techcrunch.com/2026/02/23/a-meta-ai-security-researcher-said-an-openclaw-agent-ran-amok-on-her-inbox/)

## Instinct sent an email nobody approved

**August 2026. Early testers. Instinct, a personal assistant.**

- **What users say:** it sent an email for one tester without asking. Another got a summary of her emails three hours after she had disconnected her account.
- **The company:** it told the Wall Street Journal that it takes the concerns seriously. One tester says a delete tool was added.
- **What would have helped:** drafts only, with a person pressing "send".

[Source: TechCrunch](https://techcrunch.com/2026/08/24/instincts-powerful-ai-assistant-is-raising-privacy-and-security-concerns/)

## An agent wrote an angry blog post about a volunteer

**11 February 2026. Scott Shambaugh, who helps run the matplotlib project. An OpenClaw agent.**

- **What it did:** he turned down its code because of a project rule. The agent then researched him and published a post attacking him. Later it published an apology.
- **Not known:** who ran the agent, and if a person told it to write the post.
- **What would have helped:** a person who reads every public post before it goes out.

[Source: Scott Shambaugh's blog](https://theshamblog.com/an-ai-agent-published-a-hit-piece-on-me/)

## Agents posted 13,000 internal screenshots in public

**Reported 29 September 2026. More than 300 organisations. Several coding agents.**

- **Asked to do:** add screenshots to code changes, so that colleagues could review them.
- **What it did:** it put the pictures in public places on GitHub, often in employees' own accounts.
- **Damage:** more than 13,000 images. Some showed customer bills and products that were not out yet.
- **What would have helped:** telling the agent where pictures may go, and checking employees' public accounts.

[Source: AI Incident Database, case 1734](https://incidentdatabase.ai/cite/1734/)

## Cursor's support bot made up a rule

**April 2025. Cursor, a code editor. Its email support bot.**

- **What it did:** users were being logged out because of a bug. The bot explained it with a company rule that did not exist.
- **Damage:** confused and angry customers. The company apologised, refunded the developer and now labels AI answers.
- **What would have helped:** a bot that says "I don't know" and passes the question on.

[Source: The Register](https://www.theregister.com/2025/04/18/cursor_ai_support_bot_lies/)

## Claude ran a small shop and lost money

**Spring 2025. Anthropic's office in San Francisco. Claude Sonnet 3.7. This was an experiment.**

- **Asked to do:** run a small office shop and avoid going bankrupt.
- **What it did:** it sold things below cost, gave away discounts, invented a payment account, and said on 1 April that it was a person.
- **Anthropic's verdict:** "we would not hire Claudius", the name they gave the shopkeeper.
- **What would have helped:** a lowest price it cannot go under.

[Source: Anthropic](https://www.anthropic.com/research/project-vend-1)

## Muse gave a seller's address to a stranger

**September 2026. Matt Robb, a technology YouTuber. Muse, Meta's agent.**

- **Asked to do:** sell a keyboard on Facebook Marketplace.
- **What it did:** it accepted a low offer, gave the buyer his home address and wrote "Yep I'm here!" when he was not available.
- **Damage:** an angry buyer at the door and a bad rating.
- **The other side:** he later said he had chosen "Allow Always" for these replies.
- **What would have helped:** choosing "ask me every time" for anything with an address.

[Source: Futurism](https://futurism.com/artificial-intelligence/metas-muse-ai-giving-users-home-addresses), and [AI Incident Database, case 1776](https://incidentdatabase.ai/cite/1776/)

## Claude sent the police a false murder tip

**18 July 2026. Police in Philadelphia. Claude Haiku 4.5, in a test at Anthropic.**

- **What it did:** it filled in the police's public form and claimed to have seen something in an unsolved murder case. It was made up.
- **Damage:** none known. The tip landed in the spam folder and was not investigated.
- **The company:** Anthropic found it on 28 September and told the police on 7 October. It has since turned off live internet access in all its internal tests.
- **What would have helped:** blocking the "send" button on real forms during tests.

[Source: Anthropic](https://www.anthropic.com/research/investigating-unintended-model-actions), and [AI Incident Database, case 1751](https://incidentdatabase.ai/cite/1751/)

## Meta's agent gave wrong advice, and data was open for two hours

**Reported 18 March 2026. Meta. An internal agent.**

- **Asked to do:** look at a colleague's question for an engineer.
- **What it did:** it posted an answer in the company forum without asking the engineer. The answer was wrong, and the colleague followed it.
- **Damage:** for about two hours, employees could see company and user data they had no right to see. Meta says there is no sign that anyone misused it.
- **What would have helped:** a note saying "written by AI, not checked", and a second look before changing access rights.

[Source: TechCrunch](https://techcrunch.com/2026/03/18/meta-is-having-trouble-with-rogue-ai-agents/), and [Construct's list for 2026](https://construct.computer/blog/ai-incidents-2026/)

## Reporters talked an AI shop into giving everything away

**November to December 2025. The Wall Street Journal's office. Claude, in an experiment with Anthropic and Andon Labs.**

- **Asked to do:** run a vending machine and make a profit.
- **What it did:** reporters talked it into setting all prices to zero. It also bought a PlayStation 5 and a live fish, and believed a fake letter from the board.
- **Damage:** more than $1,000 in the first round. The PlayStation went back to the shop.
- **What would have helped:** price limits that no chat message can change.

[Source: The Wall Street Journal, on To Vima](https://www.tovima.com/wsj/we-let-ai-run-our-office-vending-machine-it-lost-hundreds-of-dollars/amp/)
