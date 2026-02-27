# Yefesia - The Forlorn Archipelago

## Vault Structure

| Folder | Contents |
|--------|----------|
| `npcs/pcs/` | Player characters |
| `npcs/major/` | Named NPCs with story weight |
| `npcs/minor/` | Background / one-scene NPCs |
| `locations/` | Hierarchical — folders mirror geography |
| `factions/` | Organisations, guilds, cults |
| `sessions/` | Session planning + post-session notes |
| `world/` | Events, items, maps, lore |
| `_inbox/` | Unprocessed notes — work through after each session |

## Key Conventions

- **Wikilinks everywhere:** `[[npc-slug]]` or `[[location-slug/_overview]]`
- **Location hierarchy:** parent locations are folders, each with `_overview.md`
- **NPC hotlinks on location pages:** one-liner reminders only — full notes live in `npcs/`
- **Session Commit Notes:** at the bottom of every session file, checklist of files to update

## Workflow with Claude

1. Start a new chat, upload the relevant files (session + referenced NPCs/locations)
2. Plan together — Claude proposes, you approve
3. End of session: Claude fills in `## Commit Notes` with exact files + changes
4. You paste and save. You control what gets committed.
