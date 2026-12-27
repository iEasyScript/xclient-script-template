<p align="center">
  <img src="https://raw.githubusercontent.com/iEasyScript/xclient-script-template/main/.github/crest.png" width="120" alt="Project X">
</p>

<h1 align="center">Project X script template</h1>

<p align="center">
  A working script you can clone and build in one command.<br>
  <a href="https://xclient.dev/osrs/developer/docs">Developer docs</a> ·
  <a href="https://ieasyscript.github.io/xclient-script-api/">API reference</a> ·
  <a href="https://xclient.dev/osrs/developer">Developer portal</a>
</p>

---

Scripts are RuneLite plugins compiled against the [Project X client](https://xclient.dev).
You write them with one import, `net.runelite.client.plugins.projectx.bot.*`, which gives short names
like `Inventory`, `Bank`, `Walker`, `Objects` and `Npcs`:

```java
var rock = Objects.query().nameEquals("Copper rocks").nearestReachable();
if (rock != null) rock.interact("Mine");

Npcs.query("Cow").nearest().interact("Attack");
```

The full guide is [Scripting API guide](https://xclient.dev/osrs/developer/docs/api)
on the developer site. This repository is a complete, small script you can rename and build on. It works on an object
(a tree, a rock) until the inventory is full, banks at the nearest bank, walks back and carries
on, and it shows the parts every store script should have:

- a state-machine loop that works out what to do from the game, so it can start anywhere;
- guarded steps, a recovery handler and checkpoints from `reliability()`, so it stops itself
  cleanly instead of clicking forever when something goes wrong;
- the shared stats panel (`ScriptPanel`, `SkillTracker`) every Project X script uses;
- an inventory-setup picker in its settings, loaded with `Loadout`.

Your source stays yours. The store builds your script from it and a reviewer reads it, but players
only ever get the jar.

Full documentation, including an API cookbook and the common traps, is at
**[xclient.dev/osrs/developer/docs](https://xclient.dev/osrs/developer/docs)**.
Every class and method a script can use is in the
**[API reference](https://ieasyscript.github.io/xclient-script-api/)**, rebuilt for each client release.

## Quick start

You need **a JDK 11** installed (for example [Temurin 11](https://adoptium.net/temurin/releases/?version=11)).
Gradle uses it for the build whatever your default Java is, so it is fine to have newer ones too.

```bash
git clone https://github.com/iEasyScript/xclient-script-template.git
cd xclient-script-template
./gradlew build
```

That produces two files:

| File | What it is |
|---|---|
| `build/libs/TemplatePlugin.jar` | The script, for [testing it](#testing-it-the-dev-folder) yourself |
| `build/distributions/TemplatePlugin-source.zip` | Its source. This is what you upload; the store makes the jar from it |

## Project layout

```
src/main/java/net/runelite/client/plugins/projectx/templateplugin/
  TemplatePlugin.java    lifecycle and wiring; the @PluginDescriptor is your script's identity
  TemplateScript.java    the loop, on a background thread: states, guarded steps, recovery
  TemplateConfig.java    the settings the player can change, including the inventory setup
  TemplateOverlay.java   the stats panel
build.gradle             finds the client jar, builds the jar and the source zip
gradle.properties        pluginName and the client version to compile against
```

To make it yours:

1. Rename the package and the four classes to your script's name, e.g. `MyCoolPlugin`.
2. Set `pluginName` in `gradle.properties` to the new plugin class name. The jar is named after
   it, and the client finds your script by it.
3. Change `TemplateConfig.GROUP` to something unique to your script.
4. Pick a name nothing else on the store uses. Check the
   [live catalogue](https://xclient.dev/api/v1/hub/plugins.json): if your plugin class shares a
   name with a published script, the client treats your jar as a stale copy of that one and
   replaces it.

## Building

The build compiles against the Project X client jar. It finds one in this order:

1. `-PprojectxClientPath=/path/to/projectx-x.y.z.jar`, if you pass it;
2. the copy the Project X launcher already downloaded, `~/.projectx/projectx-<version>.jar`
   (`%USERPROFILE%\.projectx\` on Windows);
3. otherwise it downloads `projectx-<version>.jar` from the
   [client releases on xclient.dev](https://xclient.dev/api/v1/client/releases).

`<version>` is the newest client, because `projectxClientVersion` in `gradle.properties` is set to
`latest`. The first line of the build says which jar it used.

**Always build against the client players are running.** Item, object and widget ids are Java
constants, and the compiler copies their values into your classes. A jar built against an old
client keeps the old values even when it runs on a new one, which is how a script ends up
clicking the wrong widget after a game update. When a game update moves something your script
uses, rebuild it on the new client and upload a new version.

## Testing it: the dev folder

You do not have to publish to try your script. Copy the jar into

```
%USERPROFILE%\.runelite\projectx-plugins\dev\
```

(`~/.runelite/projectx-plugins/dev/` elsewhere) and restart the client. It loads from there and
stays loaded. Needs client 1.0.77 or later. Since 1.0.78 the **My Scripts** window has a Store tab
and a Local tab, and your dev-folder scripts show up under Local.

- A jar that reuses a store script's name, package or hash is refused, so give yours its own
  plugin class name.
- Restart after copying a new build over the old one.
- Do not drop test jars straight into `projectx-plugins/`: the client keeps only scripts the
  store knows about there, and switches the rest off shortly after start-up.

Also worth doing:

- **Compile against the live client.** Most mistakes in a script are calls that no longer exist
  or have a different signature, and the build catches every one of those.
- **Keep your logic easy to check.** Decide what to do from the game in one place (`decide()` in
  the template), keep each state's method short, and log state changes. The session log is in
  `~/.runelite/logs/projectx/`.
- **Submit it when it works.** Every build is reviewed before it goes live; once your first
  version is approved, each new version is a new upload on the same listing.

## Publishing to the store

1. `./gradlew build`.
2. Sign in on the [developer portal](https://xclient.dev/osrs/developer) and choose
   **Submit a script**. Upload `build/distributions/<pluginName>-source.zip`, not the jar: the store
   builds that from your code, usually in under a minute.
3. **Internal name** must be your plugin class's simple name, exactly. It cannot be changed
   later.
4. **Version** must match `version` in your `@PluginDescriptor`. Each version can be uploaded
   once, so bump it for every build.
5. Set a price for 1 week, 2 weeks and 1 month in X Tokens (zero for free). You keep 70% of every
   sale.

If the code doesn't build, your script's page shows the file and line, and you can send the same
version again. The store compiles your Java files itself and doesn't run your `build.gradle`, so
every class your script uses has to be in the zip, and it can only use libraries the client has.
Sending the same code again under a new version number is refused.

Once it builds, a reviewer reads the source, then approves or rejects with a note. For later versions, use
**Upload new version** on your script's page. The portal explains pricing and payouts in full.

### Or publish from GitHub

Keep your script in a GitHub repo (private is fine) and skip the uploads:

1. Install the Project X app on the repo from
   [Publish from GitHub](https://xclient.dev/developer/github). It can only read the repo.
2. Push a version tag: `git tag v1.2.0 && git push origin v1.2.0`. The included
   `.github/workflows/release.yml` checks that it builds and publishes a GitHub Release.
3. Submit the script with **From a GitHub Release**, or link an existing script to the repo on its
   versions page. After that, every release you publish goes to review by itself, with the release
   notes as the changelog.

The tag is the store version (`v1.2.0` is `1.2.0`). The store builds the code at the tag's
commit, and the reviewer reads the same code, so keep build output and other large files out of the repo.

## Two version numbers, and which is which

They are easy to mix up, and mixing them up stops your script loading.

| | What it is | Now | Where it goes |
|---|---|---|---|
| **Client release** | What the client is called | `latest`, the newest release | `projectxClientVersion` in `gradle.properties` |
| **Plugin API** | What the client offers scripts | `3.0.0` | `minClientVersion` in your `@PluginDescriptor` |

`minClientVersion` is the oldest plugin API your script needs. A client that offers less will not
load the script (the log says `Plugin X needs plugin API 3.0.0 or higher`), and the plugin hub
will not install it there. Set it to the API level that added the newest thing you use:

| Plugin API | Client | Added |
|---|---|---|
| `2.6.25` | 1.0.31 | `ScriptPanel`, `ScriptPanelOverlay`, `SkillTracker` |
| `2.6.29` | 1.0.47 | `ProjectX.withDirectInput`, `Prayers.flick` / `flickQuickPrayer` |
| `2.6.30` | 1.0.49 | `BoatNavigator`; `Walker.walkTo` sails to targets at sea |
| `2.6.31` | 1.0.56 | `Script.reliability()` and the `util.reliability` package |
| `2.7.0` | 1.0.79 | The simple API: the `bot` package (`Inventory`, `Objects.query()`, `Loadout`, ...) |
| `3.0.0` | 2.0.0 | Clean names only: every class and method is under its short name (`Bank`, `Npcs`, `Walker`, `ProjectX.getNpcCache()`, ...); the older prefixed names are gone from the API |

The template is written for the 3.0 names, so it declares `3.0.0`. Putting a client release number such as
`2.0.0` there is wrong: as an API level it means "anything", so nothing is checked. `isExternal = true`
must be set for the check to apply at all.

## The rules that matter

**Threads.** Three threads matter, and each has one job.

| Thread | Runs | Rule |
|---|---|---|
| Your script's executor | the loop in `run()` | The only place to click, walk or wait |
| Client thread | overlays, `@Subscribe` event handlers, `clientThread.invoke(...)` | Read and return. Never click, sleep or wait |
| Swing UI thread | `startUp()`, `shutDown()`, the config panel | Start or stop the loop and return |

1. **Never click on the client thread.** A click made there is only queued and the call returns
   at once, so the `sleepUntil` after it is measuring the wrong moment and the action looks like
   it failed. Search and click from the script thread, as the loop does:
   ```java
   var tree = Objects.query("Tree").nearest();          // the search hops threads for you
   if (tree != null) tree.interact("Chop down");        // click from the script thread
   ```
2. **Read raw client state on the client thread**, with
   `ProjectX.getClientThread().runOnClientThreadOptional(() -> ...)`. The helpers (`Inventory`, `Player`,
   `Bank` and the rest) already do this for you. Avoid `clientThread.invoke(() -> someBoolean())`: a lambda that returns a
   `boolean` picks the overload that re-runs it every tick until it returns true, and returns
   nothing.
3. **Wait on conditions, not clocks:** `sleepUntil(() -> condition, timeoutMs)`.
4. **Catch everything in the loop.** An exception that escapes the scheduled lambda cancels it
   silently: the script looks like it is running and does nothing.
5. **Clean up in `shutdown()`.** Call `super.shutdown()`, then clear your own state, so the next
   start is clean.
6. **Keep `build()` and `render()` cheap.** They run every frame. No waiting, no clicking, no
   network calls (such as `GrandExchange.getPrice`).
7. **Work in a schedule.** Players can run your script in a rotation, where the Script Queue stops
   it for a timed job and starts it again later from wherever the player is. Start from anywhere,
   fetch your own gear, and stop with `reliability().stop(reason)` when done. If your script has
   trips, call `QueueSafety.setSafeToSwitch(false)` when leaving the bank and `true` when back
   (needs `minClientVersion = "3.3.0"`). Details: "Schedules and the Script Queue" in the
   developer docs.

## Common traps

- **`Bank.withdrawX(name, amount)` only matches a bank stack holding at least `amount`.** Ask
  for 28 when the bank has 20 and nothing happens. Use `Math.min(amount, Bank.count(name, true))`.
- **Name matching differs between methods.** `Inventory.hasItem("axe")` matches a pickaxe
  (partial), while `Inventory.contains("axe")` does not (exact). Most name methods have an
  overload with a `boolean exact` parameter: pass `true` unless you mean "contains".
- **`Inventory.count(name)` counts slots**, not a stack. Use `itemQuantity(name)` for coins,
  runes and other stackables.
- **The `SkillTracker` resets whenever the start time you pass changes.** Store
  `System.currentTimeMillis()` once when the script starts and pass that; never `now - runtime`.
- **Helpers set `ProjectX.status` themselves** (opening the bank, clicking an object). Keep your
  own status field for the stats panel, as the template does.
- **Use the short names**: `Objects.query()`, `Npcs.query()`, `Inventory`, `Bank`, `Walker`. Plugin API 3.0
  has no other names for them. Scripts already compiled against an older client keep running,
  because the client renames old calls as it loads them; to bring old source over, see the
  [names that changed in 3.0](https://xclient.dev/osrs/developer/docs/api#names-before-3-0).
- **Use named ids**, such as `net.runelite.api.gameval.InterfaceID` and `ItemID`, never raw
  numbers. Game updates move widgets; the named ids move with them when you rebuild.

## Licence

BSD 2-Clause, like the client. Do what you like with this example, including keeping your own
script closed source.
