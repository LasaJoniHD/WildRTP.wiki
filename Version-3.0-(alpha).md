# Version 3.0 (Alpha)

Version 3.0 marks a significant milestone, featuring a **complete rewrite** of the plugin. This update introduces highly anticipated features, most notably **custom world support**, along with a completely optimized codebase.

### ⚠️ Alpha Status Warning
While this version is designed to be stable and largely bug-free, it is currently in **Alpha**. 
*   It has not yet been fully battle-tested; unexpected bugs may occur.
*   It is **not feature-complete**; some internal functions and planned features are still being finalized.

**Feedback:** If you encounter any bugs or issues, please report them immediately on our **Discord**.

---

## 📝 Release Notes & Changes

### 🚀 Improvements
*   **Complete Code Rewrite:** The internal structure has been modernized for better maintainability.
*   **Performance:** Significantly improved asynchronous performance for faster teleportation handling.

### ⚡ Breaking Changes & Migration
*   **Configuration Reset Required:** The structure of configuration files (`config.yml` and language files) has changed. **You must recreate these files.**
    *   *Action:* Delete or rename your old config folder, let the plugin generate new files, and manually migrate your settings.

### 🚧 Known Limitations
*   **Custom RTP:** The custom RTP feature is currently limited. It strictly supports the following argument structure for now:
    *   `/customrtp <player> <world> <startRadius> <endRadius> <originX> <originZ>`

---

## 🔐 Permissions

| Permission Node | Description | Default |
| :--- | :--- | :--- |
| `wildrtp.rtp` | Allows the user to run the `/wild` command. | **True** |
| `wildrtp.cooldown.bypass` | Bypass the teleport cooldown. | False |
| `wildrtp.movetimer.bypass` | Bypass the movement waiting timer. | False |
| `wildrtp.reload` | Allows reloading the configuration files. | Op |
| `wildrtp.custom` | Allows access to the `/customrtp` command. | Op |
| `wildrtp.updates` | Receive update notifications when running commands (if enabled). | Op |

---

## 💻 Commands

*   `/wild` - Randomly teleport within the current world.
*   `/wild reload` - Reload the plugin configuration and language files.
*   `/wild info` - Display plugin information.
*   `/wild help` - Show the help menu.
*   `/wild updates` - Check for available updates.
*   `/customrtp <player> <world> <startRadius> <endRadius> <originX> <originZ>` - Teleport a player to a random location with specific parameters.