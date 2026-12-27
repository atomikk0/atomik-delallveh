<div align="center">

<img src="assets/banner.png" alt="atomik-delallveh" width="100%" />

Keeps your server clean by removing **abandoned vehicles** on a timer, with a warning before every cleanup.

[![Framework: QBCore](https://img.shields.io/badge/Framework-QBCore-A77BFF?style=for-the-badge&labelColor=1A1029&logo=fivem&logoColor=white)](https://github.com/qbcore-fivem/qb-core)
[![Announcements: txAdmin or chat](https://img.shields.io/badge/Announcements-txAdmin_or_chat-A77BFF?style=for-the-badge&labelColor=1A1029)](https://txadm.in)
[![Discord: Support](https://img.shields.io/badge/Discord-Support-A77BFF?style=for-the-badge&labelColor=1A1029&logo=discord&logoColor=white)](https://discord.gg/xenstore)

</div>

---

## Features

- **Automatic cleanup** at the interval you choose
- **Warnings** 1 minute and 30 seconds before the scheduled cleanup
- **Admin command** with a 30 second countdown
- Announcements through **txAdmin** or **chat**
- Vehicles with a player in the driver seat are left alone

> [!IMPORTANT]
> Every vehicle without a player in the driver seat is removed, including parked ones and NPC traffic. The warnings give players time to get in or store their vehicle.

## Requirements

- [qb-core](https://github.com/qbcore-fivem/qb-core)
- txAdmin, only if you use its announcements

## Installation

1. Download this repository and put the folder in your `resources` directory. Name the folder `atomik-delallveh`.
2. Add it to your `server.cfg`, after its dependencies:

```cfg
ensure qb-core
ensure atomik-delallveh
```

## Configuration

```lua
Config.Time = 30         -- minutes between cleanups, use more than 1
Config.Command = "dvall" -- command name
Config.Announce = "tx"   -- "tx" for txAdmin, "chat" for chat messages
```

## Command

| Command | Permission | What it does |
|---|---|---|
| `/dvall` | `admin` | Starts a 30 second countdown, then removes the vehicles |

If chat announcements cause an error with your chat resource, use the other `chatMessage` line noted at the bottom of `server.lua`. The announcements are in Turkish and can be changed in the same file.

---

<div align="center">

Made by **[Atomik](https://github.com/atomikk0)** · More scripts at **[Xen Store](https://xenshop.xyz)** · Help on **[Discord](https://discord.gg/xenstore)**

</div>
