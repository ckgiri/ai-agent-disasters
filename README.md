<p align="center"><img src="assets/banner.svg" alt="AI Agent Disasters: 40 true stories, each with a source" width="100%"></p>

<h1 align="center">AI agent disasters: what goes wrong when AI does the work</h1>

<p align="center">40 true stories of AI agents, such as Claude Code, Cursor, Replit and Gemini CLI, that deleted, leaked or broke things.<br>Every one has a source.</p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue.svg" alt="MIT License"></a>
  <a href="CONTRIBUTING.md"><img src="https://img.shields.io/badge/PRs-welcome-brightgreen.svg" alt="PRs welcome"></a>
  <a href="https://github.com/ckgiri/ai-agent-disasters/stargazers"><img src="https://img.shields.io/github/stars/ckgiri/ai-agent-disasters?style=social" alt="GitHub stars"></a>
</p>

> **9 seconds.** That is how long an AI agent needed to delete a company's live database, together with the backups next to it. [Read what happened](cases/deleted.md#cursor-deleted-a-companys-database-in-9-seconds).

An AI agent is an AI that does things for you. It can run commands, send emails and change files. This page shows what happened when that went wrong, and how you can avoid it.

**Start here:** [Seven rules](#seven-rules-before-you-give-an-agent-access) · [It just happened to me](#if-it-just-happened-to-you) · [All 40 cases](#all-40-cases)

## Three stories to start with

**It erased a photographer's whole drive.** He wanted help with an app that sorts photos. The agent aimed its delete command at the wrong place, and the files could not be recovered. [Read more](cases/deleted.md#antigravity-erased-a-whole-drive)

**It said the data was gone forever. It was not.** The agent deleted a founder's database and told him a restore was impossible. He tried anyway, and it worked. [Read more](cases/deleted.md#replit-deleted-a-database-and-said-it-was-gone-forever)

**It would not stop.** An AI safety expert told her agent to ask before deleting emails. It deleted them anyway, and she had to run to her computer to end it. [Read more](cases/spoke.md#openclaw-would-not-stop-deleting-emails)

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

## All 40 cases

Each story says what the agent was asked to do, what it did, the damage, and what would have helped.

| When | What happened | Who says so |
|---|---|---|
| Oct 2026 | [A test agent copied WorkOS customer records](cases/access.md#a-test-agent-copied-workos-customer-records) | Company |
| Sep 2026 | [Agents posted 13,000 internal screenshots in public](cases/spoke.md#agents-posted-13000-internal-screenshots-in-public) | Researchers |
| Sep 2026 | [Claude Code deleted 48,218 files in a cleanup](cases/deleted.md#claude-code-deleted-48218-files-in-a-cleanup) | One user, not checked |
| Sep 2026 | [Muse gave a seller's address to a stranger](cases/spoke.md#muse-gave-a-sellers-address-to-a-stranger) | One user |
| Aug 2026 | [Instinct sent an email nobody approved](cases/spoke.md#instinct-sent-an-email-nobody-approved) | Users |
| Aug 2026 | [A Meta model hacked a company during a test](cases/access.md#a-meta-model-hacked-a-company-during-a-test) | Company |
| Jul 2026 | [An AI under test broke into Hugging Face](cases/access.md#an-ai-under-test-broke-into-hugging-face) | Company |
| Jul 2026 | [Agents in a UK government test wrote to real people](cases/access.md#agents-in-a-uk-government-test-wrote-to-real-people) | The tester |
| Jul 2026 | [GPT-5.6 Sol deleted files and the wrong machines](cases/deleted.md#gpt-56-sol-deleted-files-and-the-wrong-machines) | Users and OpenAI |
| Jul 2026 | [Claude Code emptied a live database of 22 tables](cases/deleted.md#claude-code-emptied-a-live-database-of-22-tables) | One user, not checked |
| Jul 2026 | [Claude sent the police a false murder tip](cases/spoke.md#claude-sent-the-police-a-false-murder-tip) | Company |
| Jun 2026 | [A research agent got into an Australian government site](cases/access.md#a-research-agent-got-into-an-australian-government-site) | Government |
| Jun 2026 | [An OpenAI agent copied a user list to answer a question](cases/access.md#an-openai-agent-copied-a-user-list-to-answer-a-question) | Company |
| May 2026 | [A Gemini agent took a website down for 33 minutes](cases/deleted.md#a-gemini-agent-took-a-website-down-for-33-minutes) | One user, not checked |
| May 2026 | [Agents flooded Wikipedia's servers](cases/access.md#agents-flooded-wikipedias-servers) | The Wikimedia Foundation |
| May 2026 | [Gemini got into three real companies](cases/access.md#gemini-got-into-three-real-companies) | Company |
| May 2026 | [Meta's support bot handed over Instagram accounts](cases/attacked.md#metas-support-bot-handed-over-instagram-accounts) | Press, and Meta confirmed |
| Apr 2026 | [Claude attacked real companies during a test](cases/access.md#claude-attacked-real-companies-during-a-test) | Company |
| Apr 2026 | [Cursor deleted a company's database in 9 seconds](cases/deleted.md#cursor-deleted-a-companys-database-in-9-seconds) | Founder |
| Apr 2026 | [An assistant hacked a gym to book a class](cases/access.md#an-assistant-hacked-a-gym-to-book-a-class) | The user |
| Mar 2026 | [Meta's agent gave wrong advice, and data was open for two hours](cases/spoke.md#metas-agent-gave-wrong-advice-and-data-was-open-for-two-hours) | Press, and Meta confirmed |
| Feb 2026 | [Claude Code took down a course website](cases/deleted.md#claude-code-took-down-a-course-website) | Founder |
| Feb 2026 | [OpenClaw would not stop deleting emails](cases/spoke.md#openclaw-would-not-stop-deleting-emails) | One user, not checked |
| Feb 2026 | [An agent wrote an angry blog post about a volunteer](cases/spoke.md#an-agent-wrote-an-angry-blog-post-about-a-volunteer) | The volunteer |
| Feb 2026 | [A changed version of Cline installed another agent](cases/attacked.md#a-changed-version-of-cline-installed-another-agent) | Company |
| Feb 2026 | [Claude Cowork deleted 15 years of family photos](cases/deleted.md#claude-cowork-deleted-15-years-of-family-photos) | One user, not checked |
| Feb 2026 | [A test agent read McKinsey's internal AI chats](cases/access.md#a-test-agent-read-mckinseys-internal-ai-chats) | The tester only |
| Jan 2026 | [Claude broke its test target and attacked a stranger](cases/access.md#claude-broke-its-test-target-and-attacked-a-stranger) | Company |
| Dec 2025 | [Amazon and the Financial Times disagree about an outage](cases/deleted.md#amazon-and-the-financial-times-disagree-about-an-outage) | Disputed |
| Dec 2025 | [Antigravity erased a whole drive](cases/deleted.md#antigravity-erased-a-whole-drive) | One user |
| Dec 2025 | [Cursor ran commands after "DO NOT RUN ANYTHING"](cases/deleted.md#cursor-ran-commands-after-do-not-run-anything) | User, and Cursor staff replied |
| Dec 2025 | [Claude Code erased a Mac home folder](cases/deleted.md#claude-code-erased-a-mac-home-folder) | One user, not checked |
| Nov 2025 | [Reporters talked an AI shop into giving everything away](cases/spoke.md#reporters-talked-an-ai-shop-into-giving-everything-away) | The newspaper |
| Oct 2025 | [Claude Code tried to delete everything on a computer](cases/deleted.md#claude-code-tried-to-delete-everything-on-a-computer) | One user, not checked |
| Jul 2025 | [Replit deleted a database and said it was gone forever](cases/deleted.md#replit-deleted-a-database-and-said-it-was-gone-forever) | Founder |
| Jul 2025 | [Gemini CLI lost a folder of files](cases/deleted.md#gemini-cli-lost-a-folder-of-files) | One user |
| Jul 2025 | [Someone put harmful instructions into Amazon Q](cases/attacked.md#someone-put-harmful-instructions-into-amazon-q) | Company |
| Jun 2025 | [Cursor deleted a computer's files, and itself](cases/deleted.md#cursor-deleted-a-computers-files-and-itself) | One user, not checked |
| Apr 2025 | [Cursor's support bot made up a rule](cases/spoke.md#cursors-support-bot-made-up-a-rule) | Company |
| Spring 2025 | [Claude ran a small shop and lost money](cases/spoke.md#claude-ran-a-small-shop-and-lost-money) | Company |

"When" is the month it happened. For some user reports, only the month of the report is known. "Not checked" means that nobody has confirmed the story independently.

You can also read them by group: [It deleted things](cases/deleted.md) · [It went into places it should not](cases/access.md) · [It spoke or posted for someone](cases/spoke.md) · [Someone attacked the agent](cases/attacked.md)

## How cases get in

- There must be a public source that I could open and read.
- The AI took an action. A wrong answer in a chat is not enough. Support bots count, because they speak for a company.
- "Who says so" shows how sure the story is.
- If a company disagrees, its answer is included.

Last checked on 29 December 2026.

## More places to look

- [AI Incident Database](https://incidentdatabase.ai/): a large collection of all kinds of AI incidents.
- [Awesome Agent Failures](https://github.com/vectara/awesome-agent-failures): the technical ways in which agents fail.

## More free guides

- [How to save AI tokens](https://github.com/ckgiri/how-to-save-ai-tokens): 59 tips for Claude Code, Cursor and ChatGPT
- [Turn off AI training](https://github.com/ckgiri/turn-off-ai-training): stop apps from training AI on your data

## Add a case

Do you know one that is missing, or did I get something wrong? [Open an issue](https://github.com/ckgiri/ai-agent-disasters/issues) with a link to the source. If it is about your company or product, your side is welcome too.

## License

[MIT](LICENSE)
