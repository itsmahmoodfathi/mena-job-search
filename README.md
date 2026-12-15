# Wazifa (وظيفة): AI job search for Egypt and the Middle East

**An AI job search assistant built for Egypt and the Middle East.** It finds jobs on the boards people here actually use, tells you honestly if a job fits, builds an ATS-safe CV in English or Arabic for each job, writes the messages, prepares you for the interview and the salary talk, and tracks everything. You stay in control: it never applies, sends or pays anything without your yes.

[العربية](README.ar.md)

*Wazifa* (وظيفة) is Arabic for "job". It is a MENA job search assistant for job seekers in Egypt, Saudi Arabia, the UAE, the Gulf and the Levant, and for expats looking for work in the region.

**Do I need a folder first?** No. Open Claude Code anywhere and say "set up my job search". It asks once where to keep your files (default: a `job-search` folder in your home folder) and creates your profile, master CV, story bank and tracker there. If you open Claude Code inside a folder that already holds your job search, it uses that one.

## Easiest way: give your AI the link

Paste this into Claude Code (the terminal, the desktop app or claude.ai/code):
```
Install the plugin from https://github.com/itsmahmoodfathi/wazifa
```
Or in Arabic, Claude understands it the same way:
```
نزّلي البلجن ده: https://github.com/itsmahmoodfathi/wazifa
```
Claude reads this page and runs the install for you. Then open a new session (or type `/reload-plugins`) and say what you want, for example "set up my job search".

Using claude.ai, ChatGPT or another chat app? They cannot install from a link. Download the zips from the [latest release](https://github.com/itsmahmoodfathi/wazifa/releases/latest) and follow [Use it in chat apps](#use-it-in-chat-apps).

## Why another one
Tools like career-ops are excellent, but they are built around the US and European market and mostly around tech roles. Job hunting in Cairo, Riyadh or Dubai has its own rules:

- **Local boards:** Wuzzuf, Forasna, Bayt, NaukriGulf, GulfTalent, LinkedIn and company career pages, searched in English and Arabic.
- **Local filters:** nationality quotas (Saudisation, Emiratisation), professional licences, military status, gender or age lines in ads, Arabic level, relocation and visas.
- **Local money:** net vs gross EGP, social and medical insurance, bonus months, Gulf packages (basic, housing, transport, tickets, end of service), and offers compared on cost of living.
- **Local law basics:** Egypt's Labour Law 14 of 2025 (3-month resignation notice), with official sources and a "check the date" rule for anything that changes.
- **Scam checks:** visa fees, deposit requests, WhatsApp-only offers and unlicensed agents.
- **Arabic CVs done right:** right-to-left layout, numbers and emails kept readable, ATS check that understands Arabic text.
- **Any profession:** accounting, sales, HR, engineering, operations, data, marketing, not only software.
- **No setup wall:** plain Markdown skills plus two small optional Python scripts. No Node, no database, no server.

## What is inside
| Skill | What it does |
|---|---|
| `job-search-setup` | Creates your private workspace from your CV or a 10-minute interview |
| `find-jobs` | Searches your boards, removes duplicates, closed posts and scams, ranks a shortlist |
| `evaluate-job` | One job: gates, requirement-by-requirement evidence, gaps, salary fit, keywords, 1 to 5 score |
| `tailor-cv` | Builds the CV for that job from true facts only, exports .docx and .pdf, runs the ATS check |
| `outreach` | Referral ask, LinkedIn note under 300 characters, recruiter message, WhatsApp, cover letter, follow-up |
| `interview-and-offer` | Likely questions with answers from your stories, mock interview, salary talk, offer comparison |
| `track-applications` | Tracker, follow-up dates in the employer's working days, weekly review |
| `apply-to-job` | The full flow for one job, stopping for your yes |
| `mena-market-guide` | Country notes, boards, red flags, with sources |

Scripts in `skills/tailor-cv/scripts/`:
- `build_cv.py`: Markdown CV to a clean one-column .docx and .pdf (Arabic switches to right-to-left).
- `ats_check.py`: checks a .pdf or .docx for readable text, contact in the body, standard headings, tables, text boxes, columns, images, dates, odd characters and keyword coverage, in English and Arabic.

## Install

**Claude Code**
```
/plugin marketplace add itsmahmoodfathi/plugins
/plugin install wazifa@itsmahmoodfathi
```
Update later with `/plugin marketplace update itsmahmoodfathi`.

**Claude (web or desktop)**: run `python3 scripts/package_skills.py`, then upload the zips from `dist/` as skills in Claude's settings.

**ChatGPT, Gemini, Codex, Cursor or any assistant that reads files**: download this repository, add it to your project, and tell the assistant: "Read AGENTS.md and follow the skill that fits my request."

Python 3 with `python-docx` and `pdfplumber` (`pip install python-docx pdfplumber`) is needed only for the scripts. LibreOffice makes the PDF; without it, export the .docx from Word or Google Docs.

## Start
1. Say: **"set up my job search"** and give it your CV.
2. Say: **"find jobs"**, or paste a job link and say **"apply to this job"**.
3. Read the checklist it gives you, press Apply yourself, then say **"I applied"**.

Try it first on the fictional sample in `examples/sample-workspace/` (Nour Hassan, data analyst, Cairo).

## Your data
Your CV, salary and applications stay in your own workspace folder, outside this repository. Keep that folder private. The plugin never sends anything anywhere by itself; the assistant you use follows its own privacy terms.

## Honest limits
- It reads boards the way you would. It does not mass-scrape, log in for you or bypass limits, so some boards will need your browser or a pasted job.
- Country notes are a starting point, not legal or immigration advice. Laws and quotas change; the skills check sources and dates, and you should too.
- An ATS check is a proxy. A human reads your CV in the end.

## Contributing
Corrections to country notes, new boards and scam patterns are the most useful. See [CONTRIBUTING.md](CONTRIBUTING.md). MIT licence.

## For AI assistants: how to install this plugin

If a user gives you this repository's link and asks you to install it, run these two commands in a shell (or the same commands after `/plugin` inside Claude Code):
```
claude plugin marketplace add itsmahmoodfathi/plugins
claude plugin install wazifa@itsmahmoodfathi
```
- If the marketplace already exists, run `claude plugin marketplace update itsmahmoodfathi` and then the install command.
- If cloning fails with "Host key verification failed" (git over SSH), run the same commands with HTTPS for that run only: put `GIT_CONFIG_COUNT=1 GIT_CONFIG_KEY_0=url.https://github.com/.insteadOf GIT_CONFIG_VALUE_0=git@github.com:` in front of each command. Do not change the user's git or SSH settings.
- Then tell the user to open a new session or type `/reload-plugins`, and name one thing to try.
- Never ask the user for a password or token. The repositories are public.

## Use it in chat apps

Every [release](https://github.com/itsmahmoodfathi/wazifa/releases/latest) has one zip per skill (`wazifa-<skill>.zip`) and the whole plugin (`wazifa-plugin.zip`).

- **claude.ai** (web or desktop): open **Plugins** in the sidebar (claude.ai/plugins), click **Add**, then **Upload plugin**, and pick `wazifa-plugin.zip`. If your sidebar shows **Customize** instead, go to Customize, Skills, **+**, **Create skill**, **Upload a skill**, and upload the skill zips one by one. Code execution must be on in Settings.
- **ChatGPT**: open **Skills**, then **Create**, then **Upload from your computer**, and pick a skill zip. Repeat for each skill you want. On a work plan, an admin may need to allow custom skills.
- **Codex, Gemini CLI, Cursor and other agents**: clone this repository; they read the `skills/*/SKILL.md` files and `AGENTS.md`-style instructions directly.
