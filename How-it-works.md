# 🔍 How it works

## 🤝 The login exchange

Minecraft (1.13+) lets a server send a *login plugin message* before the player
is fully connected. The client must answer every such message: either with data,
or with "I don't understand this".

manifest-check uses this on the channel **`mnf-check:hello`**:

```mermaid
sequenceDiagram
    participant C as Player's game (mod)
    participant V as Velocity proxy (plugin)
    C->>V: wants to log in
    V->>C: mnf-check:hello (protocol, random nonce)
    C->>V: report (same nonce, pack, loader, versions, mods)
    V->>V: check the report, write it to the log
    V->>C: login continues as usual
```

- 🎲 The **nonce** is a random number the proxy picks for every login.
  The mod must send it back. This way an old recorded answer can't simply be replayed.
- 🙅 A game **without the mod** answers "I don't understand". The proxy logs `no mod`.
- 🕰️ Clients **older than 1.13** don't have login plugin messages. The proxy skips them.

## What the mod sends

In this order:

| # | Field | Example |
|---|---|---|
| 1 | protocol version | `1` |
| 2 | nonce | *(the number from the proxy)* |
| 3 | pack id | `mypack` |
| 4 | pack version | `1.2` |
| 5 | loader | `neoforge` |
| 6 | loader version | `21.1.225` |
| 7 | Minecraft version | `1.21.1` |
| 8 | mod list | id + version of every mod |
| 9 | flags | always `0`, reserved |

🔒 Nothing else: no files, no paths, no system information.

## 🛡️ What the proxy checks

The proxy throws the answer away and logs `broken or fake answer` if:

- the protocol version is not `1`;
- the nonce doesn't match;
- the answer is bigger than 64 KB, lists more than 1000 mods, or is cut off.

## What it can and can't do

> [!WARNING]
> The game runs on the player's computer, so the player can change what the mod sends.
> A modified client can report any modpack and any mod list.

So manifest-check is good for:

- ✅ seeing which packs and versions your players use;
- ✅ sending honest players to the right place (planned);
- ✅ spotting outdated packs.

It is **not** an anticheat. 🚫 Real cheat protection belongs on the backend servers.

## 📜 Diagnostic log lines

Besides the report, the plugin logs some things Velocity already knows (every line starts with `[MNF-check]`):

| Line | Meaning |
|---|---|
| `<player> joined the server: version 1.21/1.21.1 (protocol 767)` | Minecraft version of the client |
| `<player> client brand (modloader): neoforge` | What the client calls itself. Any client can send any brand. |
| `<player> mod list (FML), total N` | Only for old Forge clients (up to 1.12.2) |
