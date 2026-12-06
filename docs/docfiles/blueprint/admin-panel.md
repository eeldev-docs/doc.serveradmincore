---
sidebar_position: 3
title: In-game Admin Menu
---

# In-game Admin Menu

Press **F7** as a moderator or owner to open the built-in Slate menu. Use **Esc**, **Close**, or the same key to return to the game. Change **Admin Menu Key** under **Project Settings → Plugins → Server Admin Core** to use a different key. Set it to **None** to supply your own input action and call **Toggle Admin Menu** on the local player's Server Admin Core Player Component.

The player's permissions determine which pages and buttons appear. Use **Players** to kick, temporarily mute or temporarily ban a player. Choose the action, enter a duration such as `10m` or `7d` for a timed sanction, optionally add a reason and select **Confirm**. **Sanctions** shows bans and mutes and lets authorized staff lift them. **Admin log** shows recent actions. Use **Refresh** to request current data.

To try the shortcut in the editor, choose **Play As Listen Server** with **Number of Players** set to **2**, focus the host's game window and press **F7**. The host gets owner permissions when **Listen Server Host Is Owner** is enabled. In **Standalone** or **Play As Client**, use a player with a moderator or owner assignment. See [Testing in the Editor](../getting_started/testing-in-editor).

## Building a custom panel

The [Player Component](player-component) has everything an in-game admin panel needs. Every request is answered with an
event, and every request is permission checked on the server.

| Request | Answer event | Permission |
|---|---|---|
| **Request Player List** | **On Player List Received** (Players) | `serveradmincore.players` |
| **Request Player Info** (Player Id) | **On Player Info Received** (Player, Notes) | `serveradmincore.info` (notes need `serveradmincore.notes.view`) |
| **Request Admin Logs** (Max Entries, Filter Player Id) | **On Admin Logs Received** (Entries) | `serveradmincore.logs` |
| **Request Sanctions** | **On Sanctions Received** (Bans, Mutes) | ban or mute permissions |
| **Request Commands** | **On Commands Received** (Commands) | – (returns what the player may use) |

Without permission, the player gets a **No Permission** message through **On Server Message**.

IP addresses are removed from the data unless the player has `serveradmincore.info.ip`.

## Example layout

```text
WBP_AdminPanel
 ├─ Players tab     Request Player List → list of rows (name, group, ping)
 │    └─ Row click  Request Player Info → details + notes
 │         ├─ Kick button       Execute Command "kick id:<PlayerId> <reason>"
 │         ├─ Ban button        Execute Command "ban id:<PlayerId> <duration> <reason>"
 │         ├─ Mute button       Execute Command "mute id:<PlayerId> <duration> <reason>"
 │         └─ Add note          Execute Command "note id:<PlayerId> <text>"
 ├─ Bans tab        Request Sanctions → bans and mutes, Unban / Unmute buttons
 ├─ Logs tab        Request Admin Logs
 └─ Server tab      Execute Command "announce …", "map …", "restart …"
```

:::tip
Use `id:<PlayerId>` in commands from UI buttons. It always targets exactly the right player, even when two players have
similar names.
:::

## Only show the panel to staff

In your player controller, bind **On Permissions Changed** on the component and check
**Has Permission** (`serveradmincore.players`) or any permission you choose before you create the panel or show its button.

## Refreshing

Requests are cheap. Re-request the player list when the panel opens and every few seconds while it is visible, and
request the logs after running a command (bind **On Command Output**).
