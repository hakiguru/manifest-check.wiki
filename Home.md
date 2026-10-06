<p align="center">
  <img src="https://raw.githubusercontent.com/hakiguru/manifest-check/master/.github/logo.png" alt="manifest-check" width="500">
</p>

**manifest-check** lets a Velocity proxy find out which modpack a player is using.
During login the proxy asks the client mod a question. The mod answers with
the modpack id and version, the loader and Minecraft versions, and the mod list.

> [!NOTE]
> The current version works in **diagnostic mode**: the proxy only writes the answers to its console.
> Nobody is kicked or redirected yet. 🧭 Routing players to a lobby by modpack is planned.

## 🗺️ Where to start

| I am... | Read |
|---|---|
| 🖥️ a server admin | [[Installation]], then [[Configuration]] |
| 📦 a modpack author | [[Configuration]] |
| 🤔 curious how it works | [[How it works\|How-it-works]] |
| 🐛 something doesn't work | [[FAQ]] |

## 🧩 Two parts

| | Part | Goes to |
|---|---|---|
| <picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/hakiguru/manifest-check/master/.github/icons/velocity-dark-theme.png"><img src="https://raw.githubusercontent.com/hakiguru/manifest-check/master/.github/icons/velocity.png" alt="Velocity" height="20" align="absmiddle"></picture> | Plugin | the **Velocity proxy**, `plugins/` folder |
| <img src="https://raw.githubusercontent.com/hakiguru/manifest-check/master/.github/icons/neoforge.png" alt="NeoForge" height="20" align="absmiddle"> | Client mod | the **player's game**, `mods/` folder |

Both are in the same [release](https://github.com/hakiguru/manifest-check/releases/latest).
