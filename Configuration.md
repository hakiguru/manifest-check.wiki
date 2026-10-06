# ⚙️ Configuration

## <img src="https://raw.githubusercontent.com/hakiguru/manifest-check/master/.github/icons/neoforge.png" alt="NeoForge" height="20" align="absmiddle"> Client mod

The mod has a small **client** config. NeoForge creates it on the first launch:

```
config/mnf_check_neoforge-client.toml
```

| Key | Default | What it means |
|---|---|---|
| `packId` | `unknown` | 📦 Id of your modpack, for example `skyfactory` |
| `packVersion` | `0` | 🏷️ Version of your modpack, for example `1.2` |

Example:

```toml
packId = "mypack"
packVersion = "1.2"
```

> [!TIP]
> **Modpack authors:** ship this file with your pack and set both values.
> Then the proxy can tell your pack apart from others, and different versions of it.

> [!NOTE]
> Players can edit this file too. The proxy treats the answer as a hint, not as proof.
> See [What it can and can't do](How-it-works#what-it-can-and-cant-do).

## <picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/hakiguru/manifest-check/master/.github/icons/velocity-dark-theme.png"><img src="https://raw.githubusercontent.com/hakiguru/manifest-check/master/.github/icons/velocity.png" alt="Velocity" height="20" align="absmiddle"></picture> Plugin

The plugin has no config yet. 🚧 It will get one together with lobby routing.
