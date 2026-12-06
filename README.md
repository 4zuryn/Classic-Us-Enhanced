# Classic Us Enhanced
Classic Us is a project that aims to refine the classic, old feeling of Among Us from 2020-2021, and it is based on an older look of the game with extra fun features.

Classic Us Enhanced is a standalone version built from the main source of the main game itself, providing more features that the original game doesn't have to give you better experiences and performance in the game!

# Supported Platforms
This version supports various versions!
- Windows : ✅ Supported
- Linux : ✅ Supported
- Android : ✅ Supported
- iOS : ✅ Supported
- MacOS : ✅ Supported

# Installations

<details>
<summary><h3>For Windows version</h3></summary>

Go to the Release Page and install the latest __.zip__, extract it in a standalone folder, not your Downloads. And then open `Classic Us.exe` to play like normal!

</details>

<details>
<summary><h3>For Android version</h3></summary>

Go to the Release Page and install the __.apk__, and then tap on it or use any apk installer to download. Once it's done, you'll see an app called Classic Us, open it and enjoy!

</details>

<details>
<summary><h3>For Linux (x86_64)</h3></summary>

1. Download `ClassicUs-Linux.zip` (or `.tar.gz`) from the [Releases](../../releases) page.
2. Extract the archive into a folder — **keep all files together** (do not move `ClassicUs.x86_64` out of the folder containing `ClassicUs_Data/`, `UnityPlayer.so`, and `GameAssembly.so`).
3. Make the binary executable and run it:

   **Option A — File Manager (GUI):**
   - Right-click `ClassicUs.x86_64` → **Properties** → **Permissions** → check **Allow executing file as program**.
   - Double-click `ClassicUs.x86_64` to launch.

   **Option B — Terminal:**
   ```bash
   unzip ClassicUs-Linux.zip -d ClassicUs
   cd ClassicUs
   chmod +x ClassicUs.x86_64
   ./ClassicUs.x86_64
   ```

> [!TIP]
> **Troubleshooting:**
> - **Black screen / Vulkan crash:** Run `./ClassicUs.x86_64 -force-glcore`
> - **Wayland scaling / input issues:** Run `SDL_VIDEODRIVER=x11 ./ClassicUs.x86_64`
> - **Missing libs (Ubuntu/Debian):** `sudo apt install libgtk-3-0 libasound2`
> - **Steam Deck:** Switch to **Desktop Mode**, follow the steps above, then right-click `ClassicUs.x86_64` → **Add to Steam**.

</details>

<details>
<summary><h3>For MacOS</h3></summary>

1. Download `ClassicUs-macOS.zip` from the [Releases](../../releases) page.
2. Extract the `.zip` archive to get `ClassicUs.app` (you can drag it into `/Applications`).
3. Because this build is unsigned, macOS Gatekeeper may show *"ClassicUs is damaged and can't be opened"* or *"unidentified developer"*. Open **Terminal** and remove the quarantine attribute:
   ```bash
   xattr -cr /path/to/ClassicUs.app
   ```
   *(If you moved it to Applications: `xattr -cr /Applications/ClassicUs.app`)*
4. Double-click `ClassicUs.app` to launch.

> [!TIP]
> **Troubleshooting:**
> - **Blocked by Gatekeeper without Terminal:** Right-click `ClassicUs.app` → **Open** → **Open**. On **macOS Sequoia (15+)**, go to **System Settings → Privacy & Security**, scroll down, and click **Open Anyway**.
> - **Permission denied:** Make sure the internal binary is executable:
>   ```bash
>   chmod +x /Applications/ClassicUs.app/Contents/MacOS/*
>   ```

</details>

# ⚠️ Disclaimer‼️

Classic Us is in any shape of form not officially affiliated or connected with the main Among Us and therefore it is just a fan-game for the people that loves this type of fan-projects. This is made for the love of OG Among Us & and for fun.

Classic Us Enhanced is not made by the owner or developer(s) of the main game. This standalone version is not affilicated or connected to Classic Us , so don't contact them about bugs or issues in this version , instead open an issue in GitHub , i'll check it ASAP

The whole credits for the main game and this version go to Dlovan and the AUAD Team. Thank you so much for making Classic Us Enhanced possible!

