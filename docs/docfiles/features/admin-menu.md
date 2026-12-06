---
sidebar_position: 13
title: Admin Menu
---

# Admin Menu

Server Admin Core has a built-in admin menu that works on dedicated server clients, listen server hosts and standalone games. It is a Slate widget, so it needs no assets and no Blueprint setup. It only shows what the player's group may do, and the server checks every action again, so a modified client can't do more than the group allows.

![The Players page of the admin menu](/img/admin-menu.png)

## Opening the menu

Press **F7** in game. Press **Esc**, **Close** or the same key to go back. The menu opens for players who have at least one of:

- `serveradmincore.kick` together with `serveradmincore.players`
- any ban or mute permission
- `serveradmincore.logs`
- any server control permission: `announce`, `map`, `restart`, `shutdown`, `cancel`, `whitelist` or `reload`

Otherwise a message explains that the group has no access. Opening the menu shows the mouse cursor and stops the character from moving and looking. Closing it restores both.

To use another key, change **Admin Menu Key** under **Project Settings → Plugins → Server Admin Core**. Set it to **None** to open the menu from your own input action. Call **Toggle Admin Menu** on the local player's [Player Component](../blueprint/player-component) from Blueprint.

:::note
The menu is built into the plugin and is not part of dedicated server builds.
:::

## Pages

The navigation row shows only the pages the player may use. **Refresh** reloads the current page, and a page that gets no answer within a few seconds says so, for example when you are rate limited.

| Page | What it does | Needs |
|---|---|---|
| **Live** | Server status that refreshes every 5 seconds, recent chat and a box to send chat | `players` for the status |
| **Players** | Online players with group, ping and idle time. Search, sort by name, ping or idle, and open details | `players` |
| **Sanctions** | Current bans and mutes with **Unban** and **Unmute**. Ban or mute a player by id, also when they are not online | any ban or mute permission |
| **Server** | Announcements, map change, restart, shutdown, cancel, save, reload and whitelist | the permission of each control |
| **Staff** | Staff and groups, the output of `staff` and `groups` | `players` or `group.list` |
| **Console** | Runs any command the player may use and lists those commands | – |
| **Admin log** | Recent admin actions, with search | `logs` |

The **Players**, **Sanctions** and **Admin log** pages have a search box that matches names, ids and log text.

## Actions

Select an action button on a player row. A confirmation panel opens above the list where you can fill in the duration or reason before you select **Confirm**. **Cancel** drops the action. Your own row has no action buttons.

| Button | Runs | Needs |
|---|---|---|
| **Kick** | `kick` | `kick` |
| **Mute** | `mute` or `tempmute` | `mute` or `tempmute` |
| **Ban** | `ban` or `tempban` | `ban` or `tempban` |
| **IP ban** | `ipban` | `ban.ip` |
| **Unban**, **Unmute** | `unban`, `unmute` | `unban`, `unmute` |
| **Message** | `msg` | `announce` |
| **Set group** | `setgroup` | `group.set` |
| **Add note** | `note` | `notes.add` |

### Durations

For **Mute**, **Ban** and **IP ban** the duration field decides the length:

- Empty, or `perm`: a permanent sanction. This needs `mute`, `ban` or `ban.ip`. Without it the menu asks for a duration.
- A duration such as `10m`, `12h` or `7d`: a timed sanction. It uses `tempmute` or `tempban` when the group has them, and `mute` or `ban` otherwise.

See [Durations](bans#durations) for the formats. Message, group name and note text are typed in the reason field.

## Player details

The **Info** button on a player row opens the details page. It shows the name, id, group, ping, idle time, IP address (only with `info.ip`), first and last seen, play time, join count, known names, ban, mute and whitelist state and the notes (with `notes.view`).

![The player details page](/img/admin-menu-details.png)

From the details page you can also run:

| Button | Runs | Needs |
|---|---|---|
| **Bring** | `bring` | `teleport` |
| **Go to** | `goto` | `teleport` |
| **Heal** | `heal` | `heal` |
| **Spectate**, **Stop spectating** | `spectate` | `spectate` |
| **Whitelist**, **Unwhitelist** | `whitelist add`, `whitelist remove` | `whitelist` |

**Go to** and **Spectate** close the menu so you can see the result. See [Teleport, heal and spectate](server-commands#teleport-heal-and-spectate).

## Server page

| Control | Runs | Needs |
|---|---|---|
| **Announce**, **Warn all** | `announce`, `warnall` | `announce` |
| **Change map** with a delay, **List maps** | `map`, `maps` | `map` |
| **Restart**, **Shut down** with a delay and reason | `restart`, `shutdown` | `restart`, `shutdown` |
| **Cancel scheduled action** | `cancel` | `cancel` |
| **Server status** | `status` | `players` |
| **Save data**, **Reload data** | `save`, `reload` | `reload` |
| **Whitelist on**, **Whitelist off**, **Whitelist** | `whitelist on`, `off`, `list` | `whitelist` |

Change map, restart, shutdown and reload ask for confirmation first. The command output appears below the controls.

![The Server page](/img/admin-menu-server.png)

## Console

Type a command and press **Enter** or **Run**. The command prefix is optional. Below the output the page lists the commands the player may use. Select one to put its name in the input line. The server checks permissions for every command, exactly like chat commands.

![The Console page](/img/admin-menu-console.png)

## Changes while the menu is open

If the player's permissions change, for example when someone moves them to another group, the menu closes so it never shows buttons the player no longer has.

## Keeping up with replies

Every request goes through the same rate limit as other client requests (**Rpc Burst** and **Rpc Refill Per Second**). Clicking through pages very quickly can use it up, and then a page shows that it got no answer. Wait a moment and select **Refresh**.
