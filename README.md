English | [Français](README.fr.md)

<p align="center">
  <a href="https://bereach.ai/claude-skills-for-linkedin?utm_source=github&utm_medium=readme&utm_campaign=linkedin-prospecting-skills">
    <img src="assets/hero.jpg" alt="The LinkedIn pack for prospecting with Claude: six Claude skills by BeReach" width="900" />
  </a>
</p>

# LinkedIn Prospecting Skills for Claude

**Six Claude skills that turn LinkedIn outreach into conversations: the right people invited, a first message about what they are working on now, follow-ups that keep the conversation going, and your offer only when it is welcome.**

BeReach users get **65% of their connection requests accepted, against a 21% industry average**, and a 22% reply rate across active campaigns ([source](https://bereach.ai/claude-skills-for-linkedin?utm_source=github&utm_medium=readme&utm_campaign=linkedin-prospecting-skills)). These six skills are the method we built on that work.

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-22C55E.svg" alt="License: MIT"></a>
  <img src="https://img.shields.io/badge/Claude_Code-ready-D97757?logo=claude&logoColor=white" alt="Claude Code">
  <img src="https://img.shields.io/badge/claude.ai-ready-D97757" alt="claude.ai and Claude Desktop">
  <img src="https://img.shields.io/badge/Agent_Skills-SKILL.md-8A63D2" alt="Agent Skills (SKILL.md)">
  <a href="https://github.com/bereach-ai/linkedin-prospecting-skills/stargazers"><img src="https://img.shields.io/github/stars/bereach-ai/linkedin-prospecting-skills?style=social" alt="GitHub stars"></a>
</p>

<p align="center"><a href="README.fr.md">Lire en français</a></p>

Most LinkedIn outreach fails the same way: the wrong people, a pitch in the first message, and nobody writing
to the people who accepted. These skills give Claude the method good sellers use instead. Claude checks that
each person is worth inviting now, with a dated reason when there is one. Everyone who accepts gets a first
message about what they are working on, with one question they can answer in a line. Two follow-ups keep the
conversation going, replies get a real answer, and your offer comes in only once they want it. When you sell to
several kinds of buyer, Claude writes short, specific persona cards and the ICP behind them.

**Nothing goes out without your yes.** One yes per batch: you read the invitations or the messages, name any to
drop, and approve the rest at once. Claude talks to you in your language, and writes to each person in theirs.

## Install

Pick the line for where you use Claude. Use one path only, or every skill loads twice.

**Claude Code, Codex, Cursor and other agents.** Paste this in your terminal, or ask your assistant to run it:

```bash
npx skills add bereach-ai/linkedin-prospecting-skills -g -y
```

It installs the six skills for every project, with no questions. The same line updates them.

**The Claude app (web, desktop, phone).** Go to **Customize > Plugins > Add > Add marketplace** and paste:

```text
bereach-ai/linkedin-prospecting-skills
```

Then add the plugin. It updates from this repo, and reaches Claude Code too. On Team or Enterprise, an admin may
first need to allow plugin marketplaces.

**What runs without BeReach:** the persona cards and the voice card work on what you paste, and every method is
in the skill files to read and reuse. Finding the people, reading what each one is working on, sending what you
approve and reading the replies need [BeReach](#works-best-with-bereach).

## The six skills

| Skill | What it does |
|---|---|
| [**linkedin-outreach-method**](skills/linkedin-outreach-method/SKILL.md) | **Start here.** Opens every session on who waits: people who accepted and have no message, replies to answer, follow-ups due. Then picks who is worth inviting now, and asks one yes for the batch. |
| [linkedin-messages](skills/linkedin-messages/SKILL.md) | Writes first messages, follow-ups and replies as a conversation: what the person is working on now, one question, two follow-ups with a new angle each, and the offer only once they want it. |
| [linkedin-personas](skills/linkedin-personas/SKILL.md) | When you sell to several kinds of buyer: one short, specific card each (who, why now, offer, proof), and the ICP behind them. |
| [linkedin-voice](skills/linkedin-voice/SKILL.md) | Learns how you write from messages you sent or drafts you corrected, so every draft sounds like you. |
| [cold-email](skills/cold-email/SKILL.md) | Finds work emails and writes short emails and follow-ups, which you send from your own mailbox. |
| [bereach-setup](skills/bereach-setup/SKILL.md) | Connects BeReach, installs the skills, and clears old memory and instructions that fight them. |

The skills call each other by name. You only need to start the first one.

## What to ask Claude

Copy any of these into Claude once the skills are installed.

```text
Start my LinkedIn prospecting. My website is [your site].
```

```text
I'm back. What now?
```

```text
Write to the people who accepted this week.
```

```text
Answer my LinkedIn replies.
```

```text
Who should I invite next?
```

```text
Here are 4 LinkedIn messages I sent. Learn how I write.
```

```text
Write a cold email sequence for the people on my list.
```

Have two things ready and the first round goes faster: your website (or two sentences on what you sell) and
what your best customers asked for just before they said yes.

## How it works

Every session starts on what waits, in one answer, with no question between the steps.

```mermaid
flowchart LR
    A[Who waits?] --> B[First message to everyone who accepted]
    B --> C[Answer the replies]
    C --> D[Two follow-ups when they are silent]
    D --> E[Invite people worth writing to now]
    E -->|one yes per batch| A
```

1. **Who waits.** People who accepted and got no message come first: replies come from writing to them.
2. **A conversation, not a pitch.** Each first message names what the person is working on now, dated, and asks
   one question they can answer in a line.
3. **Replies.** Their question answered first, then one follow-up question on what is hard for them. The offer
   comes once they name a need and say yes to hearing it.
4. **Follow-ups.** Two, 4 then 6 days apart, each with a new angle. The last one leaves an easy way out.
5. **Invite.** People who fit what you sell, each with a reason to write now when there is one, your customers
   and team left out.
6. **One yes per batch.** You see the whole table and approve it with one answer.
7. **Results.** Once 30 first messages are out, Claude reads the numbers and the replies' own words, and changes
   one thing.

## Built on research, not opinions

Every rule in a skill traces to a source in [`research/`](research/README.md): who the experts are, what each
framework says, what is proven and what is folklore. Each claim carries its evidence level, from **Official**
and **Measured** down to **Practice** (a named expert's method nobody measured) and **Folklore** (repeated
everywhere, no source found).

| Expert or study | What the skills take from it | Evidence |
|---|---|---|
| Becc Holland | The premise: every message opens on something true about the person | Practice |
| Wind and Cardozo (1974) | The ICP picks the companies, the persona picks the people | Practice |
| Adele Revella | Why each persona would buy, written on its card | Practice |
| Bob Moesta | The forces that make someone ready to change | Practice |
| Eugene Schwartz | Write about their problem, not your product | Practice |
| Neil Rackham | Tie every benefit to what they said, in a reply | Measured (vendor: his own firm, 35,000 observed calls, never replicated) |
| Robert Cialdini | One real peer as proof in a follow-up, never a crowd | Measured, mixed replications |
| Josh Braun, Chris Voss | The last follow-up leaves a plain way out | Practice |
| Wang et al. (2025) | 3 to 5 real messages are enough to learn a voice | Measured (400+ authors, six models) |
| O'Keefe and Hoeken (2021) | Evidence persuades, gain or loss framing does not | Measured (1,149 studies) |
| Chapman (2008) | A persona with 9+ attributes matches almost nobody | Measured |
| Kohavi, Evan Miller | One change per test, sample size fixed before looking | Measured |

What every folder agrees on ([research/README.md](research/README.md)):

- **Relevance does the work, tricks adjust.** A real reason tied to the reader's role or recent activity is the
  strongest lever in every source.
- **Problem before product, interest before meeting, an easy no.**
- **Short, specific, plain.** 2 to 4 sentences for a first LinkedIn message, one checkable fact.
- **Measure your own.** Same persona, same week, random split, read at 7 days.

The research is honest about its gaps too: nobody has run a controlled test of one copy framework against
another, or of persona cards against no cards. The skills treat those as tests to run on your own numbers.

Start with [method](research/method/README.md), [personas](research/personas/README.md),
[voice](research/voice/README.md), [LinkedIn messages](research/linkedin-messages/README.md) and
[behavioural science](research/behavioural-science/README.md).

## Works best with BeReach

The skills are free to read, change and share. With [BeReach](https://bereach.ai/claude-skills-for-linkedin?utm_source=github&utm_medium=readme&utm_campaign=linkedin-prospecting-skills)
connected to Claude, they run the whole loop:

- **Find the people worth inviting**, each with a dated reason to write now when one exists, leaving out your
  customers and competitors.
- **Read what each person is working on** before a message is written.
- **Send what you approve**: invitations, first messages, follow-ups and replies.
- **Keep your persona cards and your voice** across chats.

Set it up by giving Claude one line:

```text
set up bereach - https://bereach.ai/llms.txt
```

Claude connects BeReach, then offers to install the six skills. The first 14 days are free.
[See how it works](https://bereach.ai/claude-skills-for-linkedin?utm_source=github&utm_medium=readme&utm_campaign=linkedin-prospecting-skills).

## FAQ

<details>
<summary><b>Do I need BeReach?</b></summary>

To run the whole loop, yes. Without it, the persona cards and the voice card work on what you paste, and the
method and the message shapes are in the skill files to read and reuse. Finding the people, reading what each
one is working on, sending what you approve and reading replies need BeReach.
</details>

<details>
<summary><b>Which Claude do I need?</b></summary>

Claude Code, or the Claude app (web, desktop, phone) through its plugins. For BeReach: a Pro, Max, Team or
Enterprise plan. Codex, Cursor and other agents that read SKILL.md files load them with the same `npx skills add`
line; they are written and tested for Claude.
</details>

<details>
<summary><b>Does it send messages by itself?</b></summary>

No. Every invitation and every message is shown to you first and goes out only after your yes, one yes per
batch. "Looks good" is not a yes to send: Claude waits until you say send.
</details>

<details>
<summary><b>Which languages?</b></summary>

Claude answers you in the language you write in, whatever language your leads use. Each message goes out in the
language of the person it is for, with the formal forms where they matter (vous in French, Sie in German).
</details>

<details>
<summary><b>Is it free?</b></summary>

Yes. The skills and the research are MIT licensed: use them, change them, share them. BeReach is a paid
service with 14 days free.
</details>

<details>
<summary><b>How do I update?</b></summary>

Installed with `npx`: run `npx skills add bereach-ai/linkedin-prospecting-skills -g -y` again. Installed as a
plugin in the Claude app: updates come by themselves. As a Claude Code plugin: `/plugin marketplace update
bereach-skills`, then `/plugin update linkedin-prospecting-skills@bereach-skills`. Copied by hand: delete the six
folders first, then copy again, or old reference files stay behind.
</details>

## Star history

If these skills help you book a call, a star helps the next person find them.

<a href="https://star-history.com/#bereach-ai/linkedin-prospecting-skills&Date">
  <img src="https://api.star-history.com/svg?repos=bereach-ai/linkedin-prospecting-skills&type=Date" alt="Star history chart" width="600" />
</a>

## Built by BeReach

BeReach finds the right people for you to contact on LinkedIn, each with a real reason to write to them now,
and your Claude opens the conversation in your voice. More than 1,000 teams joined this year.

Offered by Benjamin Benoudis, co-founder of BeReach.
[Try it free for 14 days](https://bereach.ai/claude-skills-for-linkedin?utm_source=github&utm_medium=readme&utm_campaign=linkedin-prospecting-skills).

Contributions: see [CONTRIBUTING.md](CONTRIBUTING.md).

## License

[MIT](LICENSE)
