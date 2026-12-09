<h1 align="center">Aetherys</h1>

<p align="center">
  <strong>A cozy fantasy life-sim RPG for Discord.</strong>
  <br>
  Forage, fish, farm and chop wood, travel between places, collect items,
  level up your skills, and come back each day.
</p>

<p align="center"><img src="https://raw.githubusercontent.com/voidexio/aetherys/main/Aetherys-Moonlit-Sanctuary.gif" alt="Aetherys" width="100%"></p>

The long-term vision is classless, permanent progression with both active and idle play, plus optional combat.

> 🚧 **Status:** Early development. The core game, gathering and idle play are running.

## 📜 Commands

`<required>` `[optional]`

| Command | What it does |
| --- | --- |
| `/start [name]` | Create your character |
| `/forage` | Gather in the meadow and woods |
| `/fish` | Fish at the river |
| `/farm` | Tend your farm (level 6+) |
| `/travel <location>` | Move to another location |
| `/chop` | Chop wood (Whisperwood Grove, needs a hatchet) |
| `/idle` | Keep doing an activity while you're away ([wiki](../../wiki/Idle)) |
| &nbsp;&nbsp;└ `start <activity>` | Start an activity |
| &nbsp;&nbsp;└ `status` | See what's ready to collect |
| &nbsp;&nbsp;└ `claim` | Collect what you gathered |
| &nbsp;&nbsp;└ `stop [forfeit]` | Stop your away activity |
| `/daily` | Daily Aether Shards and energy |
| `/profile [user]` | Level, skills, energy, shards, streak, location |
| `/inventory [user]` | Your items, grouped by type |
| `/help` | Command list |
| `/ping` | Check the bot is online |

## 🌿 How it plays

- ⚡ **Energy:** Activities cost energy. You have up to 100, and it refills slowly over time (full in about 5 hours).
- ⭐ **Levels and skills:** Foraging, Fishing, Farming and Woodcutting level up as you practise them, up to level 99. Your level is the total of all your skill levels.
- 🌲 **Locations:** Some activities only happen in certain places. Use `/travel` to get there. Travel is free.
- 💤 **Idle play:** Start an activity with `/idle start` and it keeps going while you're away. It uses no energy and gives items and half the skill XP, but no Aether Shards. Time counts up to a limit that grows with your level (30 minutes at first, up to 8 hours).
- 🪓 **Tools:** Some activities need a tool in your inventory. Tools are never used up.
- 💎 **Aether Shards:** Crystallized aether from the realm of Aetherys, the game's currency. New players start with 25.
- 🎁 **Daily reward:** Shards and energy every day, with a bonus that grows for each day in a row (up to 7 days).
- 🛡️ **Fair play:** Actions are processed one at a time per player, so spamming commands can't duplicate rewards.

📖 More detail is in the [Wiki](../../wiki).

## 🗺️ Roadmap

| Phase | Status |
| --- | --- |
| 1. Game Foundation | ✅ Done |
| 2. World & Exploration | 🟡 Started |
| 3. Gathering & Skills | ✅ Done |
| 4. Crafting & Equipment | ⚪ Planned |
| 5. Combat & Adventure | ⚪ Planned |
| 6. Housing & Lifestyle | ⚪ Planned |
| 7. Economy & Trading | ⚪ Planned |
| 8. Social & Community | ⚪ Planned |

## 🛠️ Built with

Python, discord.py, PostgreSQL and Docker.

## 📄 Legal

[Terms of Service & Privacy Policy](https://github.com/voidexio/aetherys/blob/main/TERMS.md)
