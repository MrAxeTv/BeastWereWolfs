---
description: "Download the resource pack for your Minecraft client and enable the custom ring, tracker, and trophy artwork."
---

# Install a Pack

## Download

Pick the ZIP for your **Minecraft Java client**. Each archive has the same nine item designs, including animated tracker needles.

| Java client | Download | Pack format |
| --- | --- | --- |
| 1.20 | [BeastWereWolfs-Java-1.20.zip](https://github.com/MrAxeTv/BeastWereWolfs/releases/download/packs-0.1.0-r1/BeastWereWolfs-Java-1.20.zip) | 15 |
| 1.21.4 | [BeastWereWolfs-Java-1.21.4.zip](https://github.com/MrAxeTv/BeastWereWolfs/releases/download/packs-0.1.0-r1/BeastWereWolfs-Java-1.21.4.zip) | 46 |
| 26.3 | [BeastWereWolfs-Java-26.3.zip](https://github.com/MrAxeTv/BeastWereWolfs/releases/download/packs-0.1.0-r1/BeastWereWolfs-Java-26.3.zip) | 97.1 |

Compare your download with the published SHA-256 checksum. Use the SHA-1 entry from the pack manifest when serving the ZIP. [Checksums](https://github.com/MrAxeTv/BeastWereWolfs/releases/download/packs-0.1.0-r1/SHA256SUMS.txt) · [Pack manifest](https://github.com/MrAxeTv/BeastWereWolfs/releases/download/packs-0.1.0-r1/packs.json)

## Enable locally

1. In Minecraft, open **Options**, **Resource Packs**, then **Open Pack Folder**.
2. Move the downloaded ZIP into that folder. Keep it zipped.
3. Return to Minecraft, move the pack to the selected list, and choose **Done**.
4. Check a freshly issued Moon Anchor or tracker compass. A correctly equipped item can work even while its vanilla appearance is shown.

Server owners can distribute the matching ZIP using their host's resource-pack setup. Use a direct downloadable HTTPS address and the SHA-1 for those exact bytes. Client-version selection and pack stacking depend on the server's delivery setup.

On Java 1.21.4 and 26.3 the WereWolfs trophy uses a namespaced item model. Packs that modify the same older vanilla dispatch file may need their model overrides merged. Test your pack stack and load order on the matching client. The standalone WereWolfs 26.3 pack passed a client load check.
