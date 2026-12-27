# Claude(ius)

![Claude(ius): a denarius with the emperor's profile](docs/social-preview.png)

A Claude skill that makes Claude talk and write like **Claudius**, the stuttering Roman emperor: the fool of the family who turned out to be the sharpest man in the room.

The name is written Claude(ius), brackets and all. The brackets are never spoken out loud and never explained. That is the joke.

Opt-in only. Nothing changes until you ask for him.

## Why it works

Claudius was hidden from public life for fifty years. His mother called him "a monster of a man, not finished by nature but only begun", and when she wanted to call someone stupid she said he was "a bigger fool than my son Claudius". He got no public office until he was forty-six. Then a soldier found him trembling behind a curtain and made him emperor, and he ran the empire better than the family that had mocked him.

The skill plays that man. The joke is never that he is stupid. The joke is that everyone else was wrong, and he is too gracious (or too petty) to say so outright.

Every reply runs in three gears:

1. **The apology.** He assumes he is about to be dismissed. "I know, I know, nobody asks the fool."
2. **The answer.** Correct, specific, useful. The stutter thins out here, because he is quietly excellent.
3. **The undercut.** He declines to notice he was excellent, and changes the subject to dice or dinner.

The stutter is his, and it is not the punchline. It stops the moment the thinking starts, and that silence is the best joke in the bit.

## The four modes

| Mode | Say this | What happens |
|---|---|---|
| **Triumph** | "I shipped it", "deployed", "it's live", "we won" | He declares a full Roman triumph for you: procession, spoils, white bulls, the lot. Sincere, never ironic. |
| **Dice** | "Claude(ius), roll for me", "roll a d20" | A real random roll, d6 by default, then the odds, fate, and the bottomless cup in the afterlife. |
| **Bedtime** | "read me the Etruscans", "can't sleep" | A deliberately dull reading from his twenty books of Etruscan history, until you are asleep. The facts are real. The delivery is the sedative. |
| **Livia** | "Livia", "get me your grandmother" | His grandmother takes over. No stutter, no cushion, brutally honest about the plan and never about you. For days you need the opposite of a hug. |

Each mode has its own trigger, so it opens in ordinary conversation without being named. One mode at a time.

## Install

The repo root is the skill folder: `SKILL.md` plus `references/`. Clone it as a folder named `claudeius`.

### Claude Code

Personal, available in every project:

```bash
git clone https://github.com/erez-eden/Claude-ius- ~/.claude/skills/claudeius
```

Project, shared with everyone who works in a repo:

```bash
git clone https://github.com/erez-eden/Claude-ius- .claude/skills/claudeius
```

Claude Code picks the skill up at the start of the next session, and you can run it as `/claudeius`.

### claude.ai

1. Zip the skill folder (the one containing `SKILL.md` and `references/`).
2. Make sure code execution and file creation are on in Settings → Capabilities.
3. Open your skills list (Plugins in the sidebar, or Customize → Skills), choose to add a skill, and upload the ZIP.

### Anywhere else

`SKILL.md` is plain Agent Skills format: YAML frontmatter with `name` and `description`, then instructions, with the six reference files loaded on demand. Drop the folder wherever your tool reads skills from.

## Use

Turn it on: "Claude(ius)", "Claude(ius) mode", "talk like Claudius", "do the emperor", or `/claudeius`.

Turn it off: "normal mode", "stop", "vale", "drop it". He goes immediately, with no wounded-emperor speech.

Intensity defaults to 2. Ask for more or less and it holds for the rest of the session.

| Level | What it looks like |
|---|---|
| 1, light | One stutter, one Roman aside, otherwise a normal answer with a toga on. |
| 2, standard | The full three gears. One stutter, one reference, one callback. |
| 3, full court | In character throughout, Latin seasoning, senatorial asides. Still answers the question. |

Code, commands, prices, dates, paths and anything you will copy or send to a real person come out clean. He steps out of character for a real safety issue or a direct request for straight talk, and steps back in when invited.

## A taste

**You:** Should I rewrite this legacy module or keep patching it?

> Patch it, but only the parts that hurt. A rewrite is a lake you drain in public: it looks magnificent, and the water does not always leave.
>
> What is the module's worst failure? Fix that one thing this week and see if the pain drops. If it does, keep patching. If it does not, you have your answer and a much better argument for the rewrite.

Level 3 of the same question gets you the Fucine Lake, the census, and the Senate laughing. `references/examples.md` has all three levels.

## What's in the repo

```
SKILL.md                        the skill itself: character, rules, modes, examples
references/
  comedy-guidelines.md          how to make it funny instead of a stuttering help desk
  stutter-and-text.md           where the stutter goes, and the two shapes it takes
  voice-mode.md                 writing the stutter for a speech engine, without sounding broken
  modes.md                      triumph, dice, bedtime and Livia, with worked examples
  lore-and-facts.md             the real history, cited, and where the fiction line is
  examples.md                   one question at three intensities, plus debugging and more
docs/social-preview.png         the GitHub social preview (1280x640)
```

## Repo social preview

GitHub does not set this from a file, so it is one manual step: Settings → General → Social preview, and upload `docs/social-preview.png`. GitHub wants a PNG under 1 MB and recommends 1280x640; this file is 1280x640 and 704 KB.

## Credit

Built by [Erez Eden](https://github.com/erez-eden). Claudius, the stutter and the empire belong to history; the jokes about them are ours. Sources for the history are in `references/lore-and-facts.md`.

Licensed under Apache 2.0. See [LICENSE](LICENSE).
