---
sidebar_position: 1
slug: /
title: Introduction
---

# Server Admin Core

**Server admin for Unreal Engine dedicated servers and listen servers.**

Server Admin Core is an admin and moderation toolkit for Unreal Engine multiplayer games, on **dedicated servers** and
**listen servers**. Drop it into your project, start your
server and you get everything players and server owners expect: kick, ban, mute, whitelist, admins and moderators,
server commands, announcements, map changes, restarts and shutdowns, player info, player notes and admin logs.

Everything is available from **Blueprint and C++**.

:::tip
New to the plugin? Start with [Installing the plugin](docfiles/getting_started/installing-plugin) and the
[Quick Start](docfiles/getting_started/quick-start). You can be kicking and banning in PIE within five minutes.

Want to see it first? Watch the [demo video](https://www.youtube.com/watch?v=1df_dJjGw1E) or try the [Example Project](example-project).
:::

## Features

| Feature | Description |
|---|---|
| **[Kick](docfiles/features/kick)** | Kick players with a reason. |
| **[AFK and High Ping Kick](docfiles/features/auto-kick)** | Kick idle players and players with too high ping, with warnings and staff exemptions. |
| **[Ban / Temp Ban / Unban](docfiles/features/bans)** | Permanent, timed and IP bans. Works for offline players. Enforced at login. |
| **[Mute / Temp Mute / Unmute](docfiles/features/mutes)** | Blocks text chat and voice chat. Expires automatically. |
| **[Whitelist](docfiles/features/whitelist)** | Toggle at runtime, add players before they ever join. |
| **[Admins, Moderators and Permission Groups](docfiles/features/permission-groups)** | Groups with priority, inheritance, wildcards and denials. |
| **[Server Commands](docfiles/features/server-commands)** | 38 built-in commands from chat, the server console or Blueprint. Add your own. |
| **[Server Announcements](docfiles/features/announcements)** | Instant, scheduled and welcome messages. |
| **[Change Map, Restart, Shutdown](docfiles/features/server-control)** | Countdowns with warnings, cancel at any time. |
| **[Player List and Player Info](docfiles/features/players)** | Play time, known names, ping, IP, ban and mute state. |
| **[Player Notes](docfiles/features/player-notes)** | Private staff notes per player. |
| **[Admin Logs](docfiles/features/admin-logs)** | Every action logged to memory, the output log and daily files. |
| **[Remote Control](docfiles/remote/overview)** | RCON, REST API, WebSocket events and API tokens, plus a free watchdog, Discord bot and web panel. |
| **[In-game admin menu](docfiles/blueprint/admin-panel)** | Press F7 to manage players, review bans and mutes, or read the admin log from the built-in Slate menu. |
| **[Blueprint](docfiles/blueprint/blueprint-overview) + [C++](docfiles/cpp/cpp-overview)** | Full API, events, support for custom admin panels and pluggable storage. |

## Supported engine versions

| Engine | Status |
|---|---|
| Unreal Engine 5.5 | ✅ Supported |
| Unreal Engine 5.6 | ✅ Supported |
| Unreal Engine 5.7 | ✅ Supported |
| Unreal Engine 5.8 | ✅ Supported |

## Supported server types

Server Admin Core is a runtime plugin without third party dependencies. The optional [companion tools](docfiles/remote/companion-tools) are separate downloads.

| Server type | Status |
|---|---|
| Dedicated server (Windows, Linux) | ✅ Supported |
| Listen server | ✅ Supported, see [Listen Servers](docfiles/getting_started/listen-servers) |
| Play In Editor (listen server or dedicated) | ✅ Supported |

## Get the plugin

Server Admin Core is available on [Fab](https://www.fab.com/listings/bb193f2d-058b-42a5-a0f8-e66d570bf2ab).
