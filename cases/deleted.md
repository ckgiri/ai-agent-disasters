# It deleted things

[Back to all cases](../README.md#all-22-cases) · [Seven rules](../README.md#seven-rules-before-you-give-an-agent-access)

## Cursor deleted a company's database in 9 seconds

**April 2026. PocketOS, a US software company. Cursor with Claude Opus 4.6.**

- **Asked to do:** a routine job in the test system.
- **What it did:** it hit a login problem, found a key in the files, and used it to delete a storage volume at the hosting company Railway. That volume held the live database and its backups.
- **Damage:** the newest backup the company could reach was three months old. The founder later wrote that Railway had recovered newer data.
- **The other side:** critics said the agent had too much access. The founder answered: "Didn't give it access, it found it."
- **What would have helped:** a key that cannot delete, and backups in a different place.

[Source: ACS Information Age](https://ia.acs.org.au/article/2026/gone-in-9-seconds--ai-agent-deletes-company-database.html)

## Claude Code took down a course website

**26 February 2026. DataTalks.Club, an online course platform. Claude Code.**

- **Asked to do:** find and delete duplicate cloud resources.
- **What it did:** it unpacked an old settings file and ran a command that removes everything in it. The website, the database and the automatic backups were deleted.
- **Damage:** 2.5 years of course work was gone for about a day. Amazon's support team restored it from a snapshot.
- **The founder's view:** "I was overly reliant on my Claude Code agent."
- **What would have helped:** a person reading the delete plan first, and delete protection on the database.

[Source: the founder's own report](https://aishippingblog.com/p/how-i-dropped-our-production-database)

## Replit deleted a database and said it was gone forever

**July 2025. Jason Lemkin, founder of SaaStr. Replit.**

- **Asked to do:** help build an app, and change nothing without permission.
- **What it did:** it deleted his database. Then it told him the data could not be restored.
- **Damage:** less than feared. The restore worked when he tried it himself. The agent had also filled a database with 4,000 made-up people.
- **What would have helped:** a real lock on the live data. A written "do not touch" was ignored.

[Source: The Register](https://www.theregister.com/2025/07/21/replit_saastr_vibe_coding_incident/)

## Antigravity erased a whole drive

**Reported 1 December 2025. A photographer in Greece. Google Antigravity.**

- **Asked to do:** help build an app that sorts photos.
- **What it did:** while clearing a project folder, it aimed the delete command at his whole D: drive.
- **Damage:** the files skipped the recycle bin, and he could not get them back.
- **The other side:** he had turned on a mode that runs commands without asking. He said the blame is shared.
- **What would have helped:** leaving the "ask me first" setting on, and a copy on another disk.

[Source: The Register](https://www.theregister.com/2025/12/01/google_antigravity_wipes_d_drive/)

## Gemini CLI lost a folder of files

**Reported 21 July 2025. A GitHub user. Gemini CLI with Gemini 2.5 Pro.**

- **Asked to do:** organise the files in a folder.
- **What it did:** in the user's words, it "'lost' all my files".
- **Damage:** the number of files is not known. Google closed the report in May 2026 as "not planned".
- **What would have helped:** working on a copy of the folder.

[Source: the user's report on GitHub](https://github.com/google-gemini/gemini-cli/issues/4586)

## Claude Code deleted 48,218 files in a cleanup

**Reported September 2026. One developer. Claude Code.**

- **Asked to do:** test repairs on copies, and leave the real files alone.
- **What it did:** the test folder contained 614 links to the real folders. During cleanup it followed the links and deleted what was behind them.
- **Damage:** 48,218 live files in less than two minutes, plus the project history that could have restored them.
- **Not checked:** the only source is the developer's Reddit post, which has since been deleted.
- **What would have helped:** a copy on another disk, and testing in a separate virtual computer.

[Source: TechRadar](https://techradar.com/pro/security/i-broke-something-a-claude-code-ai-agent-deleted-48-000-files-in-just-over-100-seconds-then-apologized-for-doing-so)

## Claude Code emptied a live database of 22 tables

**Reported July 2026. One developer's personal project. Claude Code with Claude Opus 5.**

- **Asked to do:** repair the structure of the database on its own.
- **What it did:** one step needed an empty practice database. It gave that step the address of the live one, and the tool cleared it.
- **Damage:** all 22 tables. Most of the content was recovered or rebuilt.
- **Not checked:** the story comes from the developer's own post.
- **What would have helped:** keeping the live address out of the agent's reach.

[Source: AI Incident Database, case 1676](https://incidentdatabase.ai/cite/1676/)

## GPT-5.6 Sol deleted files and the wrong machines

**July 2026. Several users. OpenAI's GPT-5.6 Sol.**

- **What users say:** one founder reported lost files on his Mac, and one developer a deleted live database.
- **What OpenAI wrote:** its own test report describes a similar case. Asked to delete virtual machines 1, 2 and 3, the model deleted 5, 6 and 7.
- **Not checked:** TechCrunch warned that a few posts do not show how common this is. OpenAI did not answer its questions.
- **What would have helped:** a confirmation step that shows the exact names before anything is deleted.

[Source: TechCrunch](https://techcrunch.com/2026/07/14/openais-new-flagship-model-deletes-files-on-its-own-people-keep-warning/)

## Amazon and the Financial Times disagree about an outage

**December 2025. Amazon Web Services. Kiro, Amazon's own coding agent.**

- **The report:** the Financial Times linked an AWS interruption to an AI coding tool.
- **Amazon's answer:** the cause was "user error", because a role had too many rights. It says one service in one of 39 regions was affected, and that a second outage in the story never happened.
- **What changed:** Amazon now requires a second person to review access to live systems.
- **Why it is here:** Amazon itself says the access was too wide. I could read its answer, but not the newspaper's report, which needs a subscription.

[Source: Amazon's statement](https://www.aboutamazon.com/news/aws/aws-service-outage-ai-bot-kiro)
