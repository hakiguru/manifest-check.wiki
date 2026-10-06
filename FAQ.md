# ❓ FAQ

<details>
<summary><b>The log says <code>no mod</code>, but I installed it</b></summary>

- Check that the jar is in the `mods/` folder of the **game**, not of a server.
- Check that the game is **Minecraft 1.21.1 with NeoForge**. Other versions and loaders are not supported yet.
</details>

<details>
<summary><b>The log says <code>broken or fake answer</code></b></summary>

The mod answered, but the proxy didn't accept the answer. First make sure the mod and the plugin
come from the same release: future versions may change the format of the answer.

If they match, the client may have been modified. See
[What it can and can't do](How-it-works#what-it-can-and-cant-do).
</details>

<details>
<summary><b>The log shows <code>pack unknown v0</code></b></summary>

The modpack doesn't set its id and version. See [[Configuration]].
</details>

<details>
<summary><b>Nothing is logged for some players</b></summary>

Clients older than Minecraft 1.13 are skipped: they can't receive the question at all.
</details>

<details>
<summary><b>Will players without the mod be kicked?</b></summary>

No. 🙂 In the current version the plugin only logs. Kicking or redirecting is not implemented.
</details>

<details>
<summary><b>Can this replace an anticheat?</b></summary>

No. The player controls their game and can fake the answer.
See [What it can and can't do](How-it-works#what-it-can-and-cant-do).
</details>

<details>
<summary><b>What data does the mod send? 🔒</b></summary>

Only the modpack id and version, the loader and Minecraft versions, and the ids and versions of installed mods.
Full list: [What the mod sends](How-it-works#what-the-mod-sends).
</details>

---

🐛 Didn't find your answer? [Open an issue](https://github.com/hakiguru/manifest-check/issues).
