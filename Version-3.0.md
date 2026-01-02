# Version 3.0

Version 3.0 marks a significant milestone, featuring a **complete rewrite** of the plugin. This update introduces highly anticipated features, most notably **custom world support**, along with a completely optimized codebase.

**Feedback:** If you encounter any bugs or issues, please report them immediately on our **Discord**.

---

## 📝 Release Notes & Changes

### 🚀 Improvements
*   **Complete Code Rewrite:** The internal structure has been modernized for better maintainability.
*   **Performance:** Significantly improved asynchronous performance for faster teleportation handling.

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
*   `/customrtp <player> <world> <startRadius> <endRadius> <originX> <originZ> [params...]` - Teleport a player to a random location with specific parameters.