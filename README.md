# Solomon - Test Builds

Client mod for **Minecraft (Fabric)**, available for **two Minecraft versions**. Pick the one that matches the server/version you play on.

## Video guides

New to Solomon? Watch the short video guides in your browser: **[https://davvio.github.io/solomon-dist/](https://davvio.github.io/solomon-dist/)**
(players, builders, quartermasters, admins).

| Minecraft | Release | Java |
|---|---|---|
| **1.20.1** | [**`testing`**](https://github.com/Davvio/solomon-dist/releases/tag/testing) | 17 (launcher-provided) |
| **1.21.11** | [**`testing-1.21`**](https://github.com/Davvio/solomon-dist/releases/tag/testing-1.21) | 21 (launcher-provided) |

## Download

Open the release for your Minecraft version (links above) and grab **one** file:

- **`Solomon-<version>.mrpack`** - easiest. Install the [Modrinth App](https://modrinth.com/app), open the file, then **Install -> Play**. Minecraft + Fabric + all mods are set up for you.
- **`Solomon-<version>-dropin.zip`** - if you already use Fabric. Unzip and follow the included `README.txt`.
- **`Solomon.jar`** - the bare mod (needs Fabric API + a matching Fabric Loader for your Minecraft version).

## Quick start

1. Match your **Minecraft version** to the right release above.
2. Grab the **`.mrpack`** and open it in the Modrinth App -> **Install** -> **Play**.
3. In game, press **K** to open the Solomon dashboard.

## FAQ

**Which version do I download?**
Match your server. On **1.20.1** use the `testing` release; on **1.21.11** use the `testing-1.21` release. The two are separate builds - a 1.20.1 jar will not load on 1.21.11 and vice-versa.

**Do I need to install Java?**
No. The normal Minecraft launcher provides the right Java automatically (17 for 1.20.1, 21 for 1.21.11).

**Nothing happens / how do I open the UI?**
Press **K** in game to open the dashboard.

**First launch is slow or needs internet?**
Yes - on the first run the mod downloads its UI renderer once (a few seconds), then caches it. Later launches are offline-friendly.

**Do I need MaLiLib?**
No - it's bundled inside `Solomon.jar`. Do **not** add a separate MaLiLib mod; a second copy can cause a duplicate-mod crash.

**Do I need to configure a server address?**
No. The mod connects to the production server automatically.

**"fabric-api" crash on startup?**
If you used the drop-in zip or bare jar, make sure the `fabric-api` jar is in your `mods` folder and that you launched the `fabric-loader-<version>` profile (not vanilla).

**Use a genuine account.**
Solomon requires a genuine Minecraft: Java Edition account.
