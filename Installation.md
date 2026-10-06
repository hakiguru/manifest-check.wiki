# 📥 Installation

## <picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/hakiguru/manifest-check/master/.github/icons/velocity-dark-theme.png"><img src="https://raw.githubusercontent.com/hakiguru/manifest-check/master/.github/icons/velocity.png" alt="Velocity" height="20" align="absmiddle"></picture> Plugin (proxy)

**Requirements:** Velocity 3.5, Java 21.

1. Download `mnf_check_velocity-<version>.jar` from [Releases](https://github.com/hakiguru/manifest-check/releases/latest).
2. Put it into the `plugins/` folder of your Velocity proxy.
3. Restart the proxy.

If it worked, the console shows:

```
MNF-check is started. MODE: diagnostic
```

> [!IMPORTANT]
> The plugin goes on the **proxy only**. Backend servers (Paper, NeoForge, ...) don't need it.

## <img src="https://raw.githubusercontent.com/hakiguru/manifest-check/master/.github/icons/neoforge.png" alt="NeoForge" height="20" align="absmiddle"> Client mod

**Requirements:** Minecraft 1.21.1, NeoForge 21.1.x.

1. Download `mnf_check_neoforge-<version>.jar` from [Releases](https://github.com/hakiguru/manifest-check/releases/latest).
2. Put it into the `mods/` folder of the game (or add it to your modpack).
3. Start the game once, so the config file is created. Then see [[Configuration]].

> [!TIP]
> Players without the mod can still join. The proxy just logs `no mod` for them.

## ✅ Check that everything works

Join the proxy with the mod installed and look at the proxy console. You should see a line like:

```
[MNF-check] Steve: pack mypack v1.2, neoforge 21.1.225, MC 1.21.1, mods: 87
```

If you see something else, see [[FAQ]].
