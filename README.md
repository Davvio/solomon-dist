# Solomon

Solomon is a client mod for **Minecraft Java Edition 1.21.11 (Fabric)** that helps a nation organise itself: building sites, storage, tasks, groups and chat, all from one in-game page (press **K**).

**Video guides:** [davvio.github.io/solomon-dist](https://davvio.github.io/solomon-dist/), short videos to watch in your browser: [install and sign in](https://davvio.github.io/solomon-dist/#install), [what's new](https://davvio.github.io/solomon-dist/#whats-new), [players](https://davvio.github.io/solomon-dist/#players), [builders](https://davvio.github.io/solomon-dist/#builders), [quartermasters](https://davvio.github.io/solomon-dist/#quartermasters) and [admins](https://davvio.github.io/solomon-dist/#admins).

## Download

Get the files from the **[latest release](https://github.com/Davvio/solomon-dist/releases/latest)** (`event-2026-12`). Take **one** of these:

| File | For |
|---|---|
| `Solomon-1.21.11.mrpack` | the easiest way: import it in the [Modrinth App](https://modrinth.com/app) or Prism Launcher |
| `Solomon-1.21.11-dropin.zip` | if you already use Fabric: copy the two jars of its `mods` folder into your `mods` folder |
| `Solomon.jar` | the bare mod (you add Fabric API yourself) |

`INSTALL.txt` in the release has the full steps, and `SHA256SUMS.txt` has the checksums.

## What you need

- Minecraft Java Edition **1.21.11** with a genuine account (Windows, macOS or Linux).
- **Fabric Loader 0.19.3** or newer: [fabricmc.net/use/installer](https://fabricmc.net/use/installer/).
- **Fabric API 0.141.3** or newer. It is already inside the `.mrpack` and the drop-in zip.

Nothing else is needed: MaLiLib and the other libraries are inside `Solomon.jar`.

## Quick start

1. Install with the `.mrpack` or the drop-in zip.
2. Start the `fabric-loader-1.21.11` profile.
3. Join the server and press **K**.

## FAQ

**The first start downloads something?**
Yes. Solomon downloads its browser files once (about 130-150 MB) from this repository and checks them. You can keep playing meanwhile; press **K** to see the progress. Keep about 1 GB free on the disk while they unpack.

**How do I sign in?**
The first time you join, Solomon opens a page in your browser to connect your Discord account (only once). Authorise it and press Confirm; after that it signs you in by itself with your Minecraft account.

**The game crashes on start.**
Make sure there is only one Solomon jar in your `mods` folder, no separate MaLiLib, and that Fabric API is there. Start the `fabric-loader-1.21.11` profile, not vanilla.

**Do I need to set a server address?**
No. The mod connects to the Solomon server by itself.

**I still have an older Solomon.**
Replace it. The old builds (`testing` for 1.20.1, `testing-1.21`) no longer connect to the server.

## Source

The Chromium library inside Solomon is LGPL; see `SOURCE-OFFER.txt` in the release for how to get its source.
