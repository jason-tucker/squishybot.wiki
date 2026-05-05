# Auto Voice Channels

## The hub system

One or more **hub** voice channels act as entry points. When a user joins a hub:

1. The hub channel is **renamed in place** to the user's new channel name — the user stays in it, no move needed
2. A **replacement hub** is created immediately in the same category
3. An **attached text channel** is created below the voice channel — private, only visible to members in the voice channel
4. A **control panel** is posted in the text channel with interactive buttons
5. When the channel becomes empty, both voice + text channels are deleted after 30 seconds

## Channel naming

Channel names come from the user's Discord **rich presence** (requires Presence Intent enabled in Dev Portal):

| Scenario | Channel name |
|---|---|
| Playing Valorant alone | `Tucker's Valorant` |
| Playing Fortnite, party of 2/4 | `Tucker's Fortnite (2/4)` |
| Not playing anything | `Tucker's Channel` |
| Manually renamed | Whatever name was set |

## Control panel buttons

The panel posts automatically in the private text channel. Use `/voice` from any channel to get an ephemeral copy.

| Button | Who can use | What it does |
|---|---|---|
| ✏️ Rename | Owner, hosts, sudo | Opens a modal to set a custom name |
| 🔒/🔓 Lock/Unlock | Owner, hosts, sudo | Prevents new members from joining |
| 👑 Add Host | Owner, hosts, sudo | Gives another member panel controls |
| ➖ Remove Host | Owner, hosts, sudo | Removes host controls from a member |
| 👤 Claim | Anyone in channel | Claim ownership when owner has left |
| 🗑️ Delete | Owner, hosts, sudo | Immediately deletes both channels |

## Text channel permissions

| Who | Access |
|---|---|
| @everyone | Denied (hidden) |
| Bot | Full access (send, manage) |
| Channel owner | View + send + read history |
| Hosts | View + send + read history |
| Members in voice channel | View + send + read history (added on join, removed on leave) |
| Sudo roles | View + send + manage messages |

## Ownership transfer

When the owner leaves the voice channel and others remain, ownership automatically transfers to the **longest-present remaining member**. The control panel updates to reflect the new owner. The original owner can reclaim with the 👤 Claim button if they rejoin.

## DB state tracked

Each auto channel tracks: guild ID, voice channel ID, text channel ID, owner, hosts, allowed users/roles, lock state, hidden state, user limit, auto-name on/off, manual name, control panel message ID, cleanup timestamp, source hub ID.

## Configuration

Set in `.env`:
- `AUTO_VOICE_CATEGORY_ID` — the Discord category that contains both hubs and auto channels
- `HUB_CHANNEL_IDS` — comma-separated voice channel IDs that act as hubs
- `VOICE_CLEANUP_DELAY_MS` — how long to wait before deleting empty channels (default: 30000)
