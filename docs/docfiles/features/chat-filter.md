---
sidebar_position: 14
title: Chat Filter and Spam Protection
---

# Chat Filter and Spam Protection

Server Admin Core can filter chat for blocked words and mute players who flood the chat. Both are off by default and are set under **Project Settings → Plugins → Server Admin Core → Chat Filter**.

The filter applies to chat sent through Server Admin Core, after the normal mute check. Commands, system messages and messages sent through the remote interfaces are never filtered. Players with `serveradmincore.chat.bypass` are never filtered either, which includes owners.

## Blocked words

Turn on **Chat Filter Enabled** and add words or fragments to **Chat Filter Words**. Matching ignores case and looks inside words, so `ass` also matches `class`. Use whole words that don't appear inside harmless words.

| Chat Filter Censor | What happens |
|---|---|
| On (default) | Each match is replaced with `*`, and the message is still sent |
| Off | The whole message is dropped and the player is told it contains a word that is not allowed |

## Spam protection

Turn on **Chat Spam Protection** to limit how often a player may chat.

| Setting | Default | Description |
|---|---|---|
| **Chat Spam Max Messages** | `5` | Messages allowed inside the window |
| **Chat Spam Window Seconds** | `8` | Length of the window |
| **Chat Spam Mute Seconds** | `60` | How long the player is muted when they go over the limit |
| **Chat Block Duplicates** | `true` | Drops a message that repeats the player's previous message inside the window |

A player who goes over the limit is muted for **Chat Spam Mute Seconds** and told how long. The sanction shows in [Mutes](mutes) like any other mute, and a moderator can lift it with `unmute`.

## Logging

Auto mutes and dropped messages are written to the [admin log](admin-logs) with the action **ChatFilter** and the caller **Chat filter**. Censored messages are not logged.

## Example

```ini title="Config/DefaultGame.ini"
[/Script/ServerAdminCore.ServerAdminCoreSettings]
bChatFilterEnabled=True
ChatFilterWords=badword
ChatFilterWords=anotherword
bChatFilterCensor=True
bChatSpamProtection=True
ChatSpamMaxMessages=5
ChatSpamWindowSeconds=8
ChatSpamMuteSeconds=60
```
