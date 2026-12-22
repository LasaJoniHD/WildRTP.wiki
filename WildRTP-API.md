# WildRTP API

With the WildRTP API, your plugin can start random teleports and decide which locations are allowed. Teleports started through the API use the server's WildRTP settings, safety checks, claim hooks, location cache, cooldown and payments.

| Method | Description |
| :--- | :--- |
| [`rtp(player)`](#start-an-rtp) | Starts an RTP with the settings of the player's world. |
| [`rtp(player, world)`](#start-an-rtp) | Starts an RTP with the settings of another world. |
| [`rtp(player, world, options)`](#change-options) | Starts an RTP with your own options. |
| [`configOptions(player, world)`](#change-options) | Creates options filled with the server's settings. |
| [`rtpWithResult(player, request, beforeTeleport)`](#wait-for-the-result) | Starts an RTP and tells you whether the player was teleported. |
| [`registerLocationFilter(plugin, filter)`](#location-filters) | Rejects locations WildRTP would otherwise use. |
| [`unregisterLocationFilters(plugin)`](#location-filters) | Removes all filters of your plugin. |

All methods are static methods of `joni.wildrtp.api.WildRTPApi`.

---

## Setup

### Gradle

```groovy
repositories {
    maven { url = 'https://api.modrinth.com/maven' }
}

dependencies {
    compileOnly 'maven.modrinth:wildrtp:4.2'
}
```

### Maven

```xml
<repository>
    <id>modrinth</id>
    <url>https://api.modrinth.com/maven</url>
</repository>
```

```xml
<dependency>
    <groupId>maven.modrinth</groupId>
    <artifactId>wildrtp</artifactId>
    <version>4.2</version>
    <scope>provided</scope>
</dependency>
```

Do not shade WildRTP into your plugin. WildRTP needs Java 17 or newer.

### plugin.yml

If your plugin cannot work without WildRTP:

```yaml
depend: [WildRTP]
```

If WildRTP is optional, use `softdepend` instead and check for it before you use the API:

```java
if (Bukkit.getPluginManager().isPluginEnabled("WildRTP")) {
    WildRTPApi.rtp(player);
}
```

---

## Start an RTP

```java
import joni.wildrtp.api.WildRTPApi;

// Use the settings of the player's current world
WildRTPApi.rtp(player);

// Use the settings of another world and teleport the player there
WildRTPApi.rtp(player, world);
```

Both methods return right away. The search and the teleport happen in the background, and the player sees the usual messages, titles and bossbars.

* If the settings of that world contain `tp-in-other-world`, the player is teleported to the world configured there.
* The API does **not** check the `wildrtp.rtp` permission or the world whitelist/blacklist. Check them yourself if you need them.
* If the player is on cooldown or already searching, they get the usual message and nothing else happens.

---

## Change Options

`configOptions` gives you the server's settings. Change what you need and keep the rest:

```java
import joni.wildrtp.api.TpOptions;
import joni.wildrtp.api.WildRTPApi;

TpOptions options = WildRTPApi.configOptions(player, world)
        .useMovetimer(false)
        .useCooldown(false)
        .chargeTeleport(25.0)
        .build();

WildRTPApi.rtp(player, world, options);
```

| Option | Description | Default of `new TpOptions.Builder()` |
| :--- | :--- | :--- |
| `useFeedback` | Start and end messages, titles, sounds, effects and bossbars, plus error and payment messages. | `true` |
| `useCooldown` | Checks the cooldown before the RTP and starts it afterwards. | `true` |
| `useMovetimer` | The player has to stand still before the RTP. The duration comes from the config. | `true` |
| `setSpawnpoint` | Sets the player's spawn point to the new location. | `false` |
| `chargeTeleport` | Fixed price per RTP. | `0` |
| `chargeDistance` | Price per horizontal block travelled within the same world. | `0` |
| `chargeWorldChange` | Fixed price if the player ends up in another world. | `0` |

* `new TpOptions.Builder()` ignores the server's settings. Start from `configOptions` unless you want that.
* Prices only apply if the Vault hook is enabled in the WildRTP config. If the RTP fails, the player gets the money back.
* Players with `wildrtp.cooldown.bypass` or `wildrtp.movetimer.bypass` skip the cooldown or movetimer even if you turn it on.
* Cooldown, "already searching" and movetimer messages are sent even with `useFeedback(false)`.

---

## Wait for the Result

Use `rtpWithResult` if you need to know whether the player was teleported, or if you want to do something right before the teleport, such as taking an item.

```java
import joni.wildrtp.WildRTP;
import joni.wildrtp.api.WildRTPApi;
import joni.wildrtp.utils.location.SafeLocationRequest;

WildRTP wildRtp = WildRTP.getInstance();
SafeLocationRequest request = new SafeLocationRequest(player, world,
        wildRtp.getConfigManager().getConfigDocument(), wildRtp.getLogger());

WildRTPApi.rtpWithResult(player, request, () -> {
    // A location was found, the player has not been teleported yet.
    boolean paid = takeTicket(player);
    return CompletableFuture.completedFuture(paid); // false cancels the RTP
}).thenAccept(teleported -> {
    // May run on any thread
    plugin.getLogger().info(player.getName() + (teleported ? " was teleported" : " was not teleported"));
});
```

* **`beforeTeleport`** runs on the player's thread. If it returns `false` or fails, the RTP is cancelled. Pass `null` if you do not need it.
* **The result** is `true` if the player was teleported. It is `false` in every other case, for example on cooldown, already searching, no safe location found or cancelled.
* The movetimer and WildRTP's feedback are always off, so you can show your own. Only the cooldown and "already searching" messages are still sent. Cooldown, payments and spawn point follow the server's settings.
* The teleport can still fail after `beforeTeleport`. If you took something there and the result is `false`, give it back.
* To respect the world whitelist/blacklist, check `request.isWorldAllowed()` first. It checks the world you passed to the request.

---

## Location Filters

A filter can reject locations, for example claims of a plugin WildRTP has no hook for:

```java
import joni.wildrtp.api.WildRTPApi;

@Override
public void onEnable() {
    WildRTPApi.registerLocationFilter(this, location -> !myClaims.isClaimed(location));
}
```

Return `true` to allow the location and `false` to reject it. WildRTP then tries another one.

Filters apply to **every** RTP: `/wild`, `/customrtp`, automatic RTPs, the GUI and Items addons, and the API. They run after WildRTP's own checks and hooks.

* **Be fast.** A filter runs for every possible location, also while the location cache fills. Do not load data from a database or wait for something.
* **Do not depend on a player.** Cached locations are shared between all players.
* **Threads:** on Paper and Folia, the filter runs on the thread that owns the location (the main thread, or the region thread on Folia), so you can read blocks there. On Spigot, it can also run on another thread, for example for `/customrtp` with a custom area.
* **Location:** you get the block the player would stand in. It is a copy, so changing it has no effect.
* **`max-tries`:** every rejected location counts as a try. If your filter rejects most of the world, RTPs fail more often.
* **Errors:** a filter that throws an exception is ignored for that location, which means the location is **allowed**. Only the first error is logged.

Filters stay active after `/wild reload` and are skipped while your plugin is disabled. To remove them yourself:

```java
WildRTPApi.unregisterLocationFilters(plugin);
```

---

## Threads and Errors

Call `rtp`, `configOptions` and `rtpWithResult` on the player's thread. On Paper and Spigot that is the main thread. On Folia, use the player's scheduler:

```java
player.getScheduler().run(plugin, task -> WildRTPApi.rtp(player), null);
```

These methods can throw an exception right away:

| Exception | Reason |
| :--- | :--- |
| `IllegalStateException` | WildRTP is installed but not enabled. |
| `NullPointerException` | A required argument is `null`. |
| `IllegalArgumentException` | The WildRTP config is invalid, for example `min` is larger than `max`, or the world in `tp-in-other-world` does not exist. |

If no safe location is found, nothing is thrown. The player gets an error message, or `rtpWithResult` returns `false`.

---

## Only Find a Location

To get a safe location without teleporting anyone, use `GetSafeRTP`. Use it on Paper or Folia only, because on Spigot it loads chunks outside the main thread.

```java
import joni.wildrtp.utils.location.GetSafeRTP;
import joni.wildrtp.utils.location.RtpProfile;
import joni.wildrtp.utils.random.RandomPointShape;

// World, shape, min radius, max radius, center x, center z, max tries
RtpProfile profile = new RtpProfile.Builder(world, RandomPointShape.CIRCLE, 500, 2000, 0, 0, 25).build();

GetSafeRTP.getSafeRtpLocationAsync(profile, plugin).whenComplete((safe, error) -> {
    // May run on any thread
    if (error != null) {
        plugin.getLogger().warning("No safe location found");
        return;
    }
    plugin.getLogger().info("Found " + safe.location() + " after " + safe.tries() + " tries");
});
```

> Only the package `joni.wildrtp.api` is made for other plugins. Other classes, including `GetSafeRTP`, `RtpProfile` and `SafeLocationRequest`, can change between versions.

WildRTP has no Bukkit events of its own. Use `rtpWithResult` to react to an RTP you started.
