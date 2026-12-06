---
sidebar_position: 13
title: Server Commands
---

# Server Commands

Server Admin Core comes with 42 built-in admin commands. They can be run from three places:

| From | How | Permissions |
|---|---|---|
| **Chat** | Type the prefix (default `/`): `/kick Bob spam` | The player's permissions |
| **Server console** | Type in the dedicated server window: `kick Bob spam` | All permissions |
| **Editor console** | `sac kick Bob spam` or `ServerAdminCore kick Bob spam` | All permissions |
| **Blueprint / C++** | **Execute Command** (Caller, Command Line) | The caller's permissions |

The full list is in the [Command Reference](../reference/command-reference).

## Targeting players

Commands that take a `<player>` accept:

| Input | Example | Matches |
|---|---|---|
| Name | `Bob` | Exact name, or a unique part of a name (`bo` → `Bobby`) |
| Quoted name | `"Some Name"` | Names with spaces |
| Index | `#3` | Player number 3 in `/players` |
| Player id | `76561198000000000` | Online players, plus offline players that joined before for commands that work on offline players (not `kick` and `msg`) |
| `id:` prefix | `id:76561198000000000` | Only this exact id. `ban`, `ipban`, `tempban`, `unmute`, `whitelist add`, `setgroup`, `removegroup`, `note`, `notes` and `logs` also accept players that have never joined |

If a partial name matches several players, the command lists them and asks you to be more specific.

## The server console

Unreal's dedicated server log window is normally output only. Server Admin Core adds input to it, so you can type commands
straight into the server window and press Enter:

```text
players
ban Bob 7d Cheating
restart 5m Update
stat net
```

- **Windows:** start the server with `-log` to get the console window.
- **Linux:** start the server in a terminal, in `screen`/`tmux`, or with `docker run -it` (attach with `docker attach`).
  Commands are read from stdin. While the server runs as a background job (`./Server.sh &`) input is paused until you
  bring it back with `fg`. Under systemd or `nohup` there is no terminal, so console input is simply off. Use `screen`
  or `tmux` if you want to type commands into a server running as a service.
- Lines that are ServerAdminCore commands run as ServerAdminCore commands. Anything else runs as a normal Unreal console command.
- Console commands run as a system caller with every permission.
- Turn it off with **Enable Console Input** in the settings or `-NoServerAdminCoreConsole` on the command line.

From the **editor console**, or from tools that send Unreal console commands (RCON plugins, hosting panels), use the
`sac` prefix: `sac players`, `sac ban Bob 7d Cheating`.

## Teleport, heal and spectate

| Command | Usage | Permission | What it does |
|---|---|---|---|
| `bring` | `<player>` | `serveradmincore.teleport` | Teleports the player to you, a short distance in front of your pawn |
| `goto` | `<player>` | `serveradmincore.teleport` | Teleports you to the player |
| `heal` | `<player> [amount]` | `serveradmincore.heal` | Asks your game to heal the player. An amount of 0 or no amount means a full heal |
| `spectate` | `<player\|off>` | `serveradmincore.spectate` | Moves your camera to the player. `spectate off` returns it to your own pawn |

`bring`, `goto` and `spectate` only work for a player who is in the game and has a pawn. They are refused from the server console and from the remote interfaces. `bring` respects the same rules as `kick`: a player can't bring someone of the same or a higher rank, and owners can't be targeted. All three are written to the [admin log](admin-logs).

Server Admin Core doesn't know how your game stores health, so `heal` does nothing by itself. Bind **On Heal Request** (Target, Amount, Caller) on the Server Admin Core subsystem and apply the heal there. Without a binding the command replies that nothing can be healed. `heal` works from the console and the remote interfaces too.

## Help

```text
/help
/help ban
/whoami
```

`/help` only lists the commands the player is allowed to use.

## Custom commands

Add your own commands from [Blueprint](../blueprint/custom-commands-blueprint) or [C++](../cpp/custom-commands-cpp).
They get permission checks, aliases, usage help and appear in `/help` automatically.
