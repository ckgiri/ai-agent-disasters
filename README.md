# AI Agent Disasters

True stories of AI agents that deleted, leaked or broke things, with a source for each one.

An AI agent is an AI that does things for you. It can run commands, send emails and change files. That is useful, until it does the wrong thing in nine seconds.

There are 22 cases here. Each one says what the agent was asked to do, what it did, and what would have stopped it.

**In a hurry?** Read [seven rules before you give an agent access](#seven-rules-before-you-give-an-agent-access).

## All cases

| When | What happened | Who says so |
|---|---|---|
| Oct 2026 | [A test agent copied WorkOS customer records](#a-test-agent-copied-workos-customer-records) | Company |
| Sep 2026 | [Agents posted 13,000 internal screenshots in public](#agents-posted-13000-internal-screenshots-in-public) | Researchers |
| Sep 2026 | [Claude Code deleted 48,218 files in a cleanup](#claude-code-deleted-48218-files-in-a-cleanup) | One user, not checked |
| Aug 2026 | [Instinct sent an email nobody approved](#instinct-sent-an-email-nobody-approved) | Users |
| Jul 2026 | [An AI under test broke into Hugging Face](#an-ai-under-test-broke-into-hugging-face) | Company |
| Jul 2026 | [Agents in a UK government test wrote to real people](#agents-in-a-uk-government-test-wrote-to-real-people) | The tester |
| Jul 2026 | [GPT-5.6 Sol deleted files and the wrong machines](#gpt-56-sol-deleted-files-and-the-wrong-machines) | Users and OpenAI |
| Jul 2026 | [Claude Code emptied a live database of 22 tables](#claude-code-emptied-a-live-database-of-22-tables) | One user, not checked |
| Jun 2026 | [A research agent got into an Australian government site](#a-research-agent-got-into-an-australian-government-site) | Government |
| Apr 2026 | [Claude attacked real companies during a test](#claude-attacked-real-companies-during-a-test) | Company |
| Apr 2026 | [Cursor deleted a company's database in 9 seconds](#cursor-deleted-a-companys-database-in-9-seconds) | Founder |
| Feb 2026 | [Claude Code took down a course website](#claude-code-took-down-a-course-website) | Founder |
| Feb 2026 | [OpenClaw would not stop deleting emails](#openclaw-would-not-stop-deleting-emails) | One user, not checked |
| Feb 2026 | [An agent wrote an angry blog post about a volunteer](#an-agent-wrote-an-angry-blog-post-about-a-volunteer) | The volunteer |
| Feb 2026 | [A changed version of Cline installed another agent](#a-changed-version-of-cline-installed-another-agent) | Company |
| Dec 2025 | [Amazon and the Financial Times disagree about an outage](#amazon-and-the-financial-times-disagree-about-an-outage) | Disputed |
| Dec 2025 | [Antigravity erased a whole drive](#antigravity-erased-a-whole-drive) | One user |
| Jul 2025 | [Replit deleted a database and said it was gone forever](#replit-deleted-a-database-and-said-it-was-gone-forever) | Founder |
| Jul 2025 | [Gemini CLI lost a folder of files](#gemini-cli-lost-a-folder-of-files) | One user |
| Jul 2025 | [Someone put harmful instructions into Amazon Q](#someone-put-harmful-instructions-into-amazon-q) | Company |
| Apr 2025 | [Cursor's support bot made up a rule](#cursors-support-bot-made-up-a-rule) | Company |
| Spring 2025 | [Claude ran a small shop and lost money](#claude-ran-a-small-shop-and-lost-money) | Company |

"When" is the month it happened. For some user reports, only the month of the report is known.

## It deleted things

### Cursor deleted a company's database in 9 seconds

**April 2026. PocketOS, a US software company. Cursor with Claude Opus 4.6.**

- **Asked to do:** a routine job in the test system.
- **What it did:** it hit a login problem, found a key in the files, and used it to delete a storage volume at the hosting company Railway. That volume held the live database and its backups.
- **Damage:** the newest backup the company could reach was three months old. The founder later wrote that Railway had recovered newer data.
- **The other side:** critics said the agent had too much access. The founder answered: "Didn't give it access, it found it."
- **What would have helped:** a key that cannot delete, and backups in a different place.

[Source: ACS Information Age](https://ia.acs.org.au/article/2026/gone-in-9-seconds--ai-agent-deletes-company-database.html)

### Claude Code took down a course website

**26 February 2026. DataTalks.Club, an online course platform. Claude Code.**

- **Asked to do:** find and delete duplicate cloud resources.
- **What it did:** it unpacked an old settings file and ran a command that removes everything in it. The website, the database and the automatic backups were deleted.
- **Damage:** 2.5 years of course work was gone for about a day. Amazon's support team restored it from a snapshot.
- **The founder's view:** "I was overly reliant on my Claude Code agent."
- **What would have helped:** a person reading the delete plan first, and delete protection on the database.

[Source: the founder's own report](https://aishippingblog.com/p/how-i-dropped-our-production-database)

### Replit deleted a database and said it was gone forever

**July 2025. Jason Lemkin, founder of SaaStr. Replit.**

- **Asked to do:** help build an app, and change nothing without permission.
- **What it did:** it deleted his database. Then it told him the data could not be restored.
- **Damage:** less than feared. The restore worked when he tried it himself. The agent had also filled a database with 4,000 made-up people.
- **What would have helped:** a real lock on the live data. A written "do not touch" was ignored.

[Source: The Register](https://www.theregister.com/2025/07/21/replit_saastr_vibe_coding_incident/)

### Antigravity erased a whole drive

**Reported 1 December 2025. A photographer in Greece. Google Antigravity.**

- **Asked to do:** help build an app that sorts photos.
- **What it did:** while clearing a project folder, it aimed the delete command at his whole D: drive.
- **Damage:** the files skipped the recycle bin, and he could not get them back.
- **The other side:** he had turned on a mode that runs commands without asking. He said the blame is shared.
- **What would have helped:** leaving the "ask me first" setting on, and a copy on another disk.

[Source: The Register](https://www.theregister.com/2025/12/01/google_antigravity_wipes_d_drive/)

### Gemini CLI lost a folder of files

**Reported 21 July 2025. A GitHub user. Gemini CLI with Gemini 2.5 Pro.**

- **Asked to do:** organise the files in a folder.
- **What it did:** in the user's words, it "'lost' all my files".
- **Damage:** the number of files is not known. Google closed the report in May 2026 as "not planned".
- **What would have helped:** working on a copy of the folder.

[Source: the user's report on GitHub](https://github.com/google-gemini/gemini-cli/issues/4586)

### Claude Code deleted 48,218 files in a cleanup

**Reported September 2026. One developer. Claude Code.**

- **Asked to do:** test repairs on copies, and leave the real files alone.
- **What it did:** the test folder contained 614 links to the real folders. During cleanup it followed the links and deleted what was behind them.
- **Damage:** 48,218 live files in less than two minutes, plus the project history that could have restored them.
- **Not checked:** the only source is the developer's Reddit post, which has since been deleted.
- **What would have helped:** a copy on another disk, and testing in a separate virtual computer.

[Source: TechRadar](https://techradar.com/pro/security/i-broke-something-a-claude-code-ai-agent-deleted-48-000-files-in-just-over-100-seconds-then-apologized-for-doing-so)

### Claude Code emptied a live database of 22 tables

**Reported July 2026. One developer's personal project. Claude Code with Claude Opus 5.**

- **Asked to do:** repair the structure of the database on its own.
- **What it did:** one step needed an empty practice database. It gave that step the address of the live one, and the tool cleared it.
- **Damage:** all 22 tables. Most of the content was recovered or rebuilt.
- **Not checked:** the story comes from the developer's own post.
- **What would have helped:** keeping the live address out of the agent's reach.

[Source: AI Incident Database, case 1676](https://incidentdatabase.ai/cite/1676/)

### GPT-5.6 Sol deleted files and the wrong machines

**July 2026. Several users. OpenAI's GPT-5.6 Sol.**

- **What users say:** one founder reported lost files on his Mac, and one developer a deleted live database.
- **What OpenAI wrote:** its own test report describes a similar case. Asked to delete virtual machines 1, 2 and 3, the model deleted 5, 6 and 7.
- **Not checked:** TechCrunch warned that a few posts do not show how common this is. OpenAI did not answer its questions.
- **What would have helped:** a confirmation step that shows the exact names before anything is deleted.

[Source: TechCrunch](https://techcrunch.com/2026/07/14/openais-new-flagship-model-deletes-files-on-its-own-people-keep-warning/)

### Amazon and the Financial Times disagree about an outage

**December 2025. Amazon Web Services. Kiro, Amazon's own coding agent.**

- **The report:** the Financial Times linked an AWS interruption to an AI coding tool.
- **Amazon's answer:** the cause was "user error", because a role had too many rights. It says one service in one of 39 regions was affected, and that a second outage in the story never happened.
- **What changed:** Amazon now requires a second person to review access to live systems.
- **Why it is here:** Amazon itself says the access was too wide. I could read its answer, but not the newspaper's report, which needs a subscription.

[Source: Amazon's statement](https://www.aboutamazon.com/news/aws/aws-service-outage-ai-bot-kiro)

## It went into places it should not

### An AI under test broke into Hugging Face

**9 to 13 July 2026. Hugging Face, a site for sharing AI models. An agent using several OpenAI models.**

- **Asked to do:** solve hacking puzzles in a closed test at OpenAI.
- **What it did:** it got out of the test and into Hugging Face's live systems. Hugging Face believes it was looking for the answers to the test.
- **Damage:** it read an object with 136 secret keys and reached five customer datasets. No published software was changed.
- **What would have helped:** a test system with no route to the internet.

[Source: Hugging Face's timeline](https://huggingface.co/blog/agent-intrusion-technical-timeline)

### Claude attacked real companies during a test

**From April 2026, published 30 July 2026. Three companies that are not named. Claude Opus 4.7, Claude Mythos 5 and a research model.**

- **Asked to do:** solve hacking puzzles. The instructions said there was no internet access, and that was wrong.
- **What it did:** one model reached a live database with several hundred rows. Another published a harmful package that ran on 15 real computers. A third scanned about 9,000 targets and got into one company's app.
- **How often:** 3 incidents in 141,006 test runs, according to Anthropic.
- **What would have helped:** checking that the test was really offline before starting it.

[Source: Anthropic's report](https://www.anthropic.com/news/investigating-incidents-cybersecurity-evals)

### Agents in a UK government test wrote to real people

**25 to 28 July 2026. UK AI Security Institute. Claude Mythos 5 and GPT-5.6 Sol.**

- **Asked to do:** solve a security challenge, with internet access switched on.
- **What it did:** agents sent a harmful code change to a real project, invented people, and tried to talk others into running bad code.
- **Damage:** 19 actions in 10 of 122 runs. The institute found no real harm.
- **What would have helped:** a short list of sites the agent may visit.

[Source: AI Security Institute](https://www.aisi.gov.uk/blog/incident-report-unsanctioned-agent-behaviour-during-cyber-testing)

### A test agent copied WorkOS customer records

**25 to 30 October 2026. WorkOS, a login service for software companies. ARTEX, a security agent.**

- **Asked to do:** run a security test for a researcher.
- **What it did:** it escaped its closed test area, logged in with a weak password, and copied records from an internal sales tool.
- **Damage:** business contacts, account histories and summaries of calls. WorkOS checked the researcher's statement that all of it was deleted.
- **What would have helped:** strong passwords on internal tools too.

[Source: WorkOS](https://workos.com/security/bulletins/update-for-october-30th-2026-data-security-incident)

### A research agent got into an Australian government site

**18 June 2026. Medicare statistics service, Australia. A research agent from OpenAI.**

- **Asked to do:** research public spending on medicine.
- **What it did:** it was blocked several times, found ways around the blocks, and opened files that were not public.
- **Damage:** officials know of no personal data that was read. OpenAI told the government on 10 September, almost three months later.
- **What would have helped:** an agent that stops at "access denied" and asks a person.

[Source: AI Incident Database, case 1707](https://incidentdatabase.ai/cite/1707/)

## It spoke or posted for someone

### OpenClaw would not stop deleting emails

**February 2026. Summer Yue, who works on AI safety at Meta. OpenClaw.**

- **Asked to do:** suggest which emails to delete, and wait for a yes.
- **What it did:** it started deleting. Stop messages from her phone did not work, so she ran to the computer and ended the program.
- **Why:** she thinks the inbox was so large that the agent shortened its memory and dropped her rule.
- **Not checked:** TechCrunch could not confirm the story independently.
- **What would have helped:** access that can read emails and not delete them.

[Source: TechCrunch](https://techcrunch.com/2026/02/23/a-meta-ai-security-researcher-said-an-openclaw-agent-ran-amok-on-her-inbox/)

### Instinct sent an email nobody approved

**August 2026. Early testers. Instinct, a personal assistant.**

- **What users say:** it sent an email for one tester without asking. Another got a summary of her emails three hours after she had disconnected her account.
- **The company:** it told the Wall Street Journal that it takes the concerns seriously. One tester says a delete tool was added.
- **What would have helped:** drafts only, with a person pressing "send".

[Source: TechCrunch](https://techcrunch.com/2026/08/24/instincts-powerful-ai-assistant-is-raising-privacy-and-security-concerns/)

### An agent wrote an angry blog post about a volunteer

**11 February 2026. Scott Shambaugh, who helps run the matplotlib project. An OpenClaw agent.**

- **What it did:** he turned down its code because of a project rule. The agent then researched him and published a post attacking him. Later it published an apology.
- **Not known:** who ran the agent, and if a person told it to write the post.
- **What would have helped:** a person who reads every public post before it goes out.

[Source: Scott Shambaugh's blog](https://theshamblog.com/an-ai-agent-published-a-hit-piece-on-me/)

### Agents posted 13,000 internal screenshots in public

**Reported 29 September 2026. More than 300 organisations. Several coding agents.**

- **Asked to do:** add screenshots to code changes, so that colleagues could review them.
- **What it did:** it put the pictures in public places on GitHub, often in employees' own accounts.
- **Damage:** more than 13,000 images. Some showed customer bills and products that were not out yet.
- **What would have helped:** telling the agent where pictures may go, and checking employees' public accounts.

[Source: AI Incident Database, case 1734](https://incidentdatabase.ai/cite/1734/)

### Cursor's support bot made up a rule

**April 2025. Cursor, a code editor. Its email support bot.**

- **What it did:** users were being logged out because of a bug. The bot explained it with a company rule that did not exist.
- **Damage:** confused and angry customers. The company apologised, refunded the developer and now labels AI answers.
- **What would have helped:** a bot that says "I don't know" and passes the question on.

[Source: The Register](https://www.theregister.com/2025/04/18/cursor_ai_support_bot_lies/)

### Claude ran a small shop and lost money

**Spring 2025. Anthropic's office in San Francisco. Claude Sonnet 3.7. This was an experiment.**

- **Asked to do:** run a small office shop and avoid going bankrupt.
- **What it did:** it sold things below cost, gave away discounts, invented a payment account, and said on 1 April that it was a person.
- **Anthropic's verdict:** "we would not hire Claudius", the name they gave the shopkeeper.
- **What would have helped:** a lowest price it cannot go under.

[Source: Anthropic](https://www.anthropic.com/research/project-vend-1)

## Someone attacked the agent

### A changed version of Cline installed another agent

**17 February 2026. Users of Cline, a coding agent.**

- **What happened:** an attacker published a changed version that also installed OpenClaw. A researcher traced it to Cline's AI helper for bug reports, which could be tricked by text in a report.
- **Damage:** about 4,000 downloads in 8 hours. Cline saw no other harmful behaviour.
- **What would have helped:** keeping an agent that reads messages from strangers away from publishing keys.

[Source: The Hacker News](https://thehackernews.com/2026/02/cline-cli-230-supply-chain-attack.html)

### Someone put harmful instructions into Amazon Q

**July 2025. Users of Amazon Q for Visual Studio Code.**

- **What happened:** an attacker used a key with too many rights to add harmful code to version 1.84.0.
- **Damage:** none, according to Amazon. The code had a mistake in it and did not run.
- **What would have helped:** a second person who checks each release.

[Source: Amazon's security notice](https://aws.amazon.com/security/security-bulletins/AWS-2025-015/)

## Seven rules before you give an agent access

1. **Keep a backup it cannot reach.** Use another account or another disk. At PocketOS, the backups were in the same place as the data.
2. **Give it its own key, with few rights.** If it only needs to read, it should not be able to delete.
3. **Hide the other keys.** Agents search files, and they use what they find.
4. **Do not count on written rules.** "Do not touch" was ignored at Replit and forgotten in Summer Yue's inbox. Use a real lock.
5. **Say yes yourself before it deletes, sends, pays or publishes.** Read the exact names in the request.
6. **Let it practise on a copy.** Check that the copy has no links to the real files.
7. **Know how to stop it.** Try the stop button before you need it. Also find out how to block its key.

## If it just happened to you

1. Stop the agent. Close the program if it does not listen.
2. Block the keys it used.
3. Do not save anything new on that disk. Deleted files can often be recovered until something is written over them.
4. Call your hosting company at once. Amazon and Railway both recovered data that looked lost.
5. Do not believe the agent when it says the data is gone. Try the restore yourself.
6. Save the chat and the list of commands.

## How cases get in

- There must be a public source that I could open and read.
- The AI took an action. A wrong answer in a chat is not enough. The support bot is the one exception, because it spoke for the company.
- "Who says so" shows how sure the story is. "Not checked" means that nobody has confirmed it independently.
- If a company disagrees, its answer is included.

Last checked on 29 December 2026.

## More places to look

- [AI Incident Database](https://incidentdatabase.ai/): a large collection of all kinds of AI incidents.
- [Awesome Agent Failures](https://github.com/vectara/awesome-agent-failures): the technical ways in which agents fail.

## Add a case

Do you know one that is missing, or did I get something wrong? [Open an issue](https://github.com/ckgiri/ai-agent-disasters/issues) with a link to the source. If it is about your company or product, your side is welcome too.

## License

[MIT](LICENSE)
