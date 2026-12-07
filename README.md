# Aetherys

<p align="center"><img src="https://raw.githubusercontent.com/voidexio/aetherys/main/Aetherys-Moonlit-Sanctuary.gif" alt="Aetherys" width="100%"></p>

**A cozy fantasy life-sim RPG for Discord.** Forage, fish, farm and chop wood, travel between places, collect items, level up your skills, and come back each day.

The long-term vision is classless, permanent progression with both active and idle play, plus optional combat.

> 🚧 **Status:** Early development. The core game is running and gathering has started.

## Commands

| Command | What it does |
| --- | --- |
| `/start [name]` | Create your character (you start in the Village with a Stone Hatchet) |
| `/forage` | Gather berries, wildflowers, mushrooms and acorns (watch for a rare four-leaf clover) |
| `/fish` | Cast a line for minnows and trout (and the rare Golden Koi) |
| `/farm` | Grow turnips, carrots, strawberries and pumpkins (unlocks at level 2) |
| `/travel <location>` | Move to another place, like Whisperwood Grove |
| `/chop` | Chop oak logs, twigs and sap in Whisperwood Grove (needs a hatchet) |
| `/daily` | Claim daily Aether Shards and energy, with a streak bonus |
| `/profile [user]` | See level, skills, energy, Aether Shards, streak and location, or a friend's |
| `/inventory [user]` | Browse your items and tools, or a friend's |
| `/help`, `/ping` | Command list and bot status |

## How it plays

- **Energy:** Activities cost energy. You have up to 100, and it refills slowly over time (full in about 5 hours).
- **Levels and skills:** Every activity earns character XP. Foraging, Fishing, Farming and Woodcutting also level up on their own as you practise them.
- **Locations:** Some activities only happen in certain places. Use `/travel` to get there. Travel is free.
- **Tools:** Some activities need a tool in your inventory. Tools are never used up.
- **Aether Shards 💎:** Crystallized aether from the realm of Aetherys, the game's currency. New players start with 25.
- **Daily reward:** Shards and energy every day, with a bonus that grows for each day in a row (up to 7 days).
- **Fair play:** Actions are processed one at a time per player, so spamming commands can't duplicate rewards.

More detail is in the [Wiki](../../wiki).

## Roadmap

| Phase | Status |
| --- | --- |
| 1. Game Foundation | 🟡 Mostly built |
| 2. World & Exploration | 🟡 Started |
| 3. Gathering & Skills | 🟡 Started |
| 4. Crafting & Equipment | ⚪ Planned |
| 5. Combat & Adventure | ⚪ Planned |
| 6. Housing & Lifestyle | ⚪ Planned |
| 7. Economy & Trading | ⚪ Planned |
| 8. Social & Community | ⚪ Planned |

## Built with

Python, discord.py, PostgreSQL and Docker.

## Legal

[Terms of Service & Privacy Policy](https://gist.github.com/voidexio/88d06c1f0508893723463d24c9286b1a)
