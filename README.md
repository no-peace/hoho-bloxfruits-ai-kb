# HoHo Helper — Blox Fruits AI Knowledge Base

Systematic, deduplicated Markdown knowledge base for **HoHo Helper**, the AI assistant for the **HoHo Hub** Roblox scripting community (`discord.gg/hohohub`).

This repository replaces the fragmented, duplicate-heavy `HoHo Knowledge.txt` and `HoHo Trainning.txt` files with modular, RAG-ready Markdown documents combining:
1. **Bot persona, behavioral guardrails, and formatting rules**
2. **HoHo Hub V4 script loader, Discord commands, key troubleshooting, and Premium/Booster documentation**
3. **A cleaned, typo-corrected HoHo Hub V4 UI navigation map** in exact `Pages > {Tab} > [{Section}] > ({Option})` format
4. **Canonical Blox Fruits Wiki reference guides** grounded in the [Blox Fruits Wiki](https://blox-fruits.fandom.com/wiki/Blox_Fruits_Wiki)

---

## Repository Structure

| File | Scope | Use Case |
|---|---|---|
| `00-system-prompt-and-rules.md` | Bot identity, 20–60 word conciseness rule, language mirroring, anti-jailbreak rules, competitor hub policy, and unbreakable safety rules | System prompt / always-loaded context |
| `01-hoho-hub-guide-and-troubleshooting.md` | Official `Loading_UI` loadstring, Discord bot commands (`$afk`, `/redeem`, `/getkey`, `/rehwidpremium`, `/getboosterkey`), supported/unsupported executors, supported games, key/ad troubleshooting, and UI v4 reset | RAG retrieval for HoHo Hub support |
| `02-hoho-v4-ui-navigation-map.md` | Complete, typo-fixed HoHo Hub V4 Blox Fruits UI navigation hierarchy (`Pages > Tab > [Section] > (Option)`) plus known buggy toggles to keep off | RAG retrieval for "where is X feature?" queries |
| `03-qa-training-pairs.md` | 32 deduplicated English Q&A training examples covering key issues, UI reset, executor compatibility, feature paths, and Blox Fruits Wiki gameplay questions | Few-shot prompting & evaluation |
| `04-multilingual-and-edge-case-qa.md` | Multilingual Q&A examples (Vietnamese, Spanish, Portuguese, Tagalog, Indonesian, Hindi) + edge-case safety, anti-ban config, and guardrail tests | Language-mirroring & guardrail alignment |
| `wiki/01-seas-and-leveling.md` | First, Second, and Third Sea progression (Lv. 1–2,800), Submerged Island, Update 30 First Sea Secret Levels (up to Lv. 3,000), sea unlock quests, and stat builds | RAG retrieval for leveling & stats |
| `wiki/02-blox-fruits-catalog.md` | All 42 canonical Blox Fruits by rarity and type, Beli/Robux costs, Normal & Mirage Dealer stock timers, Gacha rules, and Raid Awakening costs | RAG retrieval for fruits, prices & awakenings |
| `wiki/03-fighting-styles-swords-guns.md` | All 12 canonical Fighting Styles (through Godhuman & Sanguine Art) plus endgame Swords & Guns with Mastery, Beli, Fragment, and Material prerequisites | RAG retrieval for weapons & combat styles |
| `wiki/04-races-haki-and-awakenings.md` | All 7 Races (Human, Rabbit, Shark, Angel, Ghoul, Cyborg, Draco), V2/V3/V4 Temple of Time & Mirage Blue Gear, Dragon Dojo belts, Aura, Instinct V1–V2, and Rainbow Haki | RAG retrieval for races, V4 & Haki |
| `wiki/05-sea-events-bosses-and-systems.md` | Sea Danger Levels 0–6, Sea Beasts, Terrorsharks, Kitsune Island, Frozen Dimension & Leviathan, Prehistoric Island, Raid Bosses, Fishing, Scroll Enchantments, Materials, and Codes | RAG retrieval for sea events, bosses & crafting |
| `wiki/06-accessories-and-titles.md` | Accessories across all three seas & sea events with exact stat buffs, drop/craft sources, build recommendations, and Aura/Title unlocks | RAG retrieval for accessories & builds |
| `wiki/07-quests-puzzles-and-walkthroughs.md` | Step-by-step puzzle guides for Saber, Bartilo, Tushita 5 Torches, CDK 6 Scroll Trials, Soul Guitar Full Moon puzzle, Race V4 Trials, and Island Secrets | RAG retrieval for puzzle & quest walkthroughs |
| `wiki/08-trading-and-economy.md` | Trading rules (40% value difference, 5/5 trades per 8h, Gamepass/Perm rules), `$1M+` fruit thresholds, and Beli/Fragment farming strategies | RAG retrieval for trading & economy |
| `wiki/09-pvp-bounty-and-combat-mechanics.md` | Bounty/Honor tiers, 10M Summon Sea Beast unlock, PvP protection & combat tagging, Instinct Breaking vs. Tricking, movement tech, and HoHo Hub PvP/Anti-Ban settings | RAG retrieval for PvP, Bounty & combat rules |
| `wiki/10-mutations-meters-and-boats.md` | Fruit Mutations (Werewolf, Empyrean, Hellfire), Chromatic/Dragon Skins, all 15 passive Fruit Meters, and complete Boats & Shipwright catalog | RAG retrieval for mutations, meters & boats |

---

## Ingestion & Chunking Guidelines

- **System Context:** Load `00-system-prompt-and-rules.md` as the base system instruction.
- **Chunking Strategy:** Split `01` through `04` and `wiki/*` by `##` and `###` Markdown headings so each chunk retains its parent section title and exact `Pages > ...` path or wiki table.
- **Conflict Resolution:** When a user asks how to automate a Blox Fruits task inside HoHo Hub, combine the canonical game requirement from `wiki/*.md` with the exact HoHo V4 menu path from `02-hoho-v4-ui-navigation-map.md`.
