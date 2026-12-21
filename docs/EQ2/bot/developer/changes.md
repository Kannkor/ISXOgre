<div class="ogre-beta" markdown>
**OgreBot is in beta testing.** Looking for OgreBot Classic? [Click here](../../index.md).
</div>

# What changed in your files

Changes to the bot that can affect a zone file, a fight file or a script you wrote yourself. Each one says who it affects, how to tell whether your file is one of them, what happens now, and what to write to keep the old behaviour.

Using an AI assistant to update your files? Point it at [llms-changes.txt](../llms-changes.txt): the same list, written for it.

## A `named` step's `limitMs` is now `fightLimitMs`

- **Released in:** 2026.12.20.002
- **Who it affects:** zone files with a `named` step that sets `limitMs`.
- **How to tell:** `"limitMs"` inside a step with `"do": "named"`.
- **What happens now:** the zone file is refused when it loads, and the message names this change. A named's fight is timed by the Instance Controller's fight limit (an hour unless the IC window or the zone file's `fightLimitMs` says otherwise), counted from the first group member in combat until nobody is. A `named` step's own `fightLimitMs` sets it for that named: the same number of milliseconds, `0` for no limit. Past it the group leaves the fight like a wipe and the zone starts over once, where `limitMs` used to fail the step.
- **To keep the old behaviour:** rename the key: `limitMs` becomes `fightLimitMs`, same value. Leave it out to use the zone's limit.

**Before:**

```json
{ "stepId": "boss", "do": "named", "name": "Molkyrn", "limitMs": 5400000 }
```

**After:**

```json
{ "stepId": "boss", "do": "named", "name": "Molkyrn", "fightLimitMs": 5400000 }
```

## Max wait per zone is gone - it became two limits: one fight, and the time without a named kill

- **Released in:** 2026.12.20.002
- **Who it affects:** anyone who set Max wait per zone in the IC window, or a script or command that uses `ogre ic -maxWait=`, `ISXOgreEQ2.IC:SetMaxWait`, `ISXOgreEQ2.IC:Options[-maxWait=...]` or `${ISXOgreEQ2.IC.MaxWait}`. Zone files are not affected.
- **How to tell:** `maxWait` / `-maxWait=` / `SetMaxWait` / `IC.MaxWait` in a script, an alias or a command line; a saved Max wait per zone in Scripts/OgreSave/EQ2/IC/panel.json.
- **What happens now:** two limits replace it, each an hour until you set it, 0 for no limit: Max time for one fight (`-fightLimit=<seconds>`, `IC:SetFightLimit[<seconds>]`, `${ISXOgreEQ2.IC.FightLimit}`) and Max time without a named kill (`-namedKillLimit=<seconds>`, `IC:SetNamedKillLimit[<seconds>]`, `${ISXOgreEQ2.IC.NamedKillLimit}`). A fight past its limit is left like a wipe and the zone starts over once; a zone with no named kill in time fails, checked only out of combat. `-maxWait` is refused with a line naming this change, `IC.MaxWait` and `IC:SetMaxWait` no longer exist, and a saved Max wait per zone is not carried over: the first load says so, and both limits start at an hour.
- **To keep the old behaviour:** nothing carries over. What used to be Max wait per zone is closest to Max time without a named kill, so a value you raised (for a long zone) usually belongs there; set Max time for one fight too if one fight takes longer than an hour.

**Before:**

```json
ogre ic -maxWait=7200      ISXOgreEQ2.IC:SetMaxWait[7200]      ${ISXOgreEQ2.IC.MaxWait}
```

**After:**

```json
ogre ic -namedKillLimit=7200      ISXOgreEQ2.IC:SetNamedKillLimit[7200]      ${ISXOgreEQ2.IC.NamedKillLimit}   (and -fightLimit= / SetFightLimit / IC.FightLimit for one fight)
```

## A zone file's `chatMatch` is refused - wait for a chat line with `heardLine`

- **Released in:** 2026.12.11.001
- **Who it affects:** zone files (the Instance Controller's) with a `chatMatch` condition anywhere in a step: a `wait`, a `when`, or a loop's `until`. Fight files are not affected.
- **How to tell:** `"chatMatch"` in a zone file.
- **What happens now:** the zone file is refused when it loads, and the message says what to write instead. In a zone file `chatMatch` was never true: it reads the chat a fight file collects, and nothing collects it outside a fight, so a wait on it always ran out. The new `heardLine` condition hears every chat line, in a fight or not. It works only as a wait step's own condition, and it hears lines from the moment the wait begins.
- **To keep the old behaviour:** nothing to write.

**Before:**

```json
{ "wait": { "chatMatch": { "field": "message", "mode": "substring", "needle": "avenge my father" } }, "limitMs": 600000, "onTimeout": "fail" }   (never true in a zone file)
```

**After:**

```json
{ "wait": { "heardLine": { "text": "avenge my father" } }, "limitMs": 600000, "onTimeout": "fail" }
```

## Walking to something and clicking it: who walks back

- **Released in:** 2026.12.06.002
- **Who it affects:** zone files and fight files with `walkToActorAndInteract` in `"mode": "nav"`.
- **How to tell:** a `walkToActorAndInteract` step with `"mode": "nav"` and no `"keepCamp": true`.
- **What happens now:** in a zone file the character stays where it clicked and the file's next step starts from there. In a fight file it walks back to the camp spot after the click, and the step ends only once that walk is over. Before, both walked back, and in a zone file that walk blocked the next `path` step.
- **To keep the old behaviour:** in a fight file that must not walk back (a joust, say), add `"keepCamp": true`. In a zone file that wants the walk back, add a `{ "do": "campSpot", "op": "return" }` step after it.

**Before:**

```json
{ "do": "walkToActorAndInteract", "mode": "nav", "find": { "name": "a door" }, "dist": 14 }
```

**After:**

```json
{ "do": "walkToActorAndInteract", "mode": "nav", "find": { "name": "a door" }, "dist": 14, "keepCamp": true }
```

## A file's walk never turns a camp spot back on that was off

- **Released in:** 2026.12.06.002
- **Who it affects:** fight files and zone files with a nav walk step (`movement` `navTo` or `navInRange`, `walkToActor` or `walkToActorAndInteract` in `"mode": "nav"`) or a `campSpot` `return` (or `clearRelative` with `"nav": true`).
- **How to tell:** one of those steps run while the camp spot is off: turned off, held by a joust, or left off by an earlier walk ("off until Resume").
- **What happens now:** the camp spot stays off. The walk sets no temporary camp spot where it stops, and `campSpot` `return` moves nobody and says so in the log. Before, a camp spot left off by an earlier walk still counted as on: the walk turned it back on where it stopped, and `return` walked to it and turned it on, even when it had been switched off.
- **To keep the old behaviour:** to go back to a camp spot that is off, turn it on first: `{ "do": "campSpot", "op": "enable" }` (or resume it), then `{ "do": "campSpot", "op": "return" }`.

**Before:**

```json
{ "do": "campSpot", "op": "return" }   (walked to the camp spot and turned it on, even when it was off)
```

**After:**

```json
{ "do": "campSpot", "op": "enable" }
{ "do": "campSpot", "op": "return" }
```

## A zone file's own walks belong to the bot, not to a fight

- **Released in:** 2026.12.06.002
- **Who it affects:** zone files whose steps walk by nav: `movement` `navTo` or `navInRange`, `walkToActor` or `walkToActorAndInteract` in `"mode": "nav"`, `campSpot` `return`, and `movement` `jumpRoute`.
- **How to tell:** one of those steps in a zone file's plan (fight files are not changed).
- **What happens now:** the walk counts as the bot's own, the same as the zone file's `path` steps. The file's next `path` step takes over from it instead of being refused, and a group move sent by the leader can take over from it too. Pausing OgreBot holds it still and closing OgreBot stops it, as before. One case now waits: a zone file's `jumpRoute` step started while a fight file's own walk is moving the character is refused (the log says "moveexec: refused a jump route - a nav trip asked by a fight file is moving you"); before, it ran over the fight's walk.
- **To keep the old behaviour:** nothing to write: the old refusal was the fault. To finish a walk before the next step, follow it with `{ "wait": "moveFinished", "limitMs": 30000, "onTimeout": "proceed" }`. A `jumpRoute` that must run during a fight's walk belongs in that fight file.

**Before:**

```json
{ "do": "movement", "op": "navTo", "loc": [10, 2, 30] }
{ "do": "path", ... }   (the path was refused while the walk was still going)
```

**After:**

```json
{ "do": "movement", "op": "navTo", "loc": [10, 2, 30] }
{ "wait": "moveFinished", "limitMs": 30000, "onTimeout": "proceed" }
{ "do": "path", ... }
```

## A path you start yourself pauses when OgreBot closes

- **Released in:** 2026.12.06.002
- **Who it affects:** scripts that start a saved path walk (`OgreBotAPI.Paths:Start`) and count on OgreBot closing to end it.
- **How to tell:** a script that starts a path walk and then closes OgreBot (or waits for it to close) expecting the walk to stop. AutoHunt's walks are not affected.
- **What happens now:** a walk started by a person or a script is a person's: when OgreBot closes, its nav walk pauses and Resume in the nav window carries on. Before, closing OgreBot ended it. A walk by camp spot still ends.
- **To keep the old behaviour:** stop the walk yourself before closing OgreBot: `OgreBotAPI.Paths:Stop`.

**Before:**

```text
OgreBotAPI.Paths:Start[${Me.Name},"mypath"]
; ... later: closing OgreBot ended the walk
```

**After:**

```text
OgreBotAPI.Paths:Start[${Me.Name},"mypath"]
; ... later, to end it before closing OgreBot:
OgreBotAPI.Paths:Stop[${Me.Name}]
```

## A walk's distance now counts up and down too

- **Released in:** 2026.12.06.002
- **Who it affects:** fight files and zone files with a `movement navTo` step that gives `within` but no `withinHeight`; travel files with a stand whose `within` is under 3.
- **How to tell:** a `movement` step with `"op": "navTo"` and a `within` above 3, and no `withinHeight` key.
- **What happens now:** the walk counts as there when it is within that distance across and within that same distance up or down, never less than 3. Before, up or down was always 3 for a `navTo`, and a travel stand used its own `within` for height even under 3 (one shipped stand asks for 2, and now gets 3).
- **To keep the old behaviour:** add `"withinHeight": 3` to the step.

**Before:**

```json
{ "do": "movement", "op": "navTo", "loc": [10, 20, 30], "within": 8 }
```

**After:**

```json
{ "do": "movement", "op": "navTo", "loc": [10, 20, 30], "within": 8, "withinHeight": 3 }
```

## A walk given a distance stops as soon as it is that close

- **Released in:** 2026.12.06.002
- **Who it affects:** zone files and fight files with a walk that gives a distance above 2 (`dist` on walkToActor / walkToActorAndInteract, `within` on movement navTo, `howClose` on a path step) and then clicks or talks; travel files with a stand whose `within` is above 3.
- **How to tell:** a walk step with `dist`, `within` or `howClose` above 2, followed by a click, hail or interact that worked from where the walk used to end.
- **What happens now:** the walk stops the moment it is within that distance, across and up or down. Before, it counted as arrived there but kept walking to about 2 from the point. It never counts as arrived while flying: a flyer lands first. The shipped travel stands that click something now ask for 3, so they stop where they did before.
- **To keep the old behaviour:** give the walk a distance of 2 (or the distance it really needs to click from), and it stops where it did before.

**Before:**

```json
{ "do": "walkToActorAndInteract", "mode": "nav", "find": { "name": "a lever" }, "dist": 10 }
```

**After:**

```json
{ "do": "walkToActorAndInteract", "mode": "nav", "find": { "name": "a lever" }, "dist": 4 }
```

## A nav walk can bring back your camp spot or follow when it ends

- **Released in:** 2026.12.06.002
- **Who it affects:** scripts and people who start a nav walk and then turn the camp spot or follow back on by hand. Also zone files and fight files whose `movement` `navTo`, `walkToActor` or `walkToActorAndInteract` (in `"mode": "nav"`) step is followed by a step that turns the camp spot or follow back on.
- **How to tell:** `ogre nav -loc ...` or `OgreBotAPI.Movement:NavTo[...]` followed by a separate resume of the camp spot or follow once the walk is over. In a zone or fight file: a nav walk step followed by a step that resumes the camp spot or follow.
- **What happens now:** nothing changes on its own: after a nav walk the camp spot and follow still stay off until resumed. A walk can now ask for them back itself with `resumemovementafter`; it acts only when the walk ends by itself, and only on what that walk stopped. In a zone or fight file the same is the step key `"resumeMovementAfter": true`; the walk then sets no temporary camp spot where it stops. On `walkToActorAndInteract` it acts after the click (in a fight file after the walk back), so the click is never pulled away: when the camp spot was on, the walk's temporary camp spot holds the character at the actor for the click, then is dropped and the camp spot takes the character back, and follow comes back too; `{ "do": "movement", "op": "resumeMovement" }` is the same give-back as a step of its own.
- **To keep the old behaviour:** nothing to write.

**Before:**

```text
OgreBotAPI.Movement:NavTo[${Me.Name},100,5,200]
; ... then resume the camp spot by hand
```

**After:**

```text
OgreBotAPI.Movement:NavTo[${Me.Name},100,5,200,walk,resumemovementafter]
{ "do": "movement", "op": "navTo", "loc": [100, 5, 200], "resumeMovementAfter": true }
```

## A bot walk gives up after 5 minutes of getting no closer

- **Released in:** 2026.12.06.002
- **Who it affects:** zone files and fight files whose walks (a `path` step's leader, `movement navTo`, `walkToActor`, `walkToActorAndInteract`) may take a long time without getting closer, such as waiting for a boat on the way; scripts that walk through `OgreBotAPI.Movement`.
- **How to tell:** a walk that can spend more than 5 minutes without getting any closer to where it is going. Time spent fighting on the way does not count.
- **What happens now:** the walk ends after 5 minutes of getting no closer, with the reason "no nearer to the goal for 300 s", and the step's `onFail` decides what happens next. Before, such a walk could go on for ever.
- **To keep the old behaviour:** add `"noNearerMs": 0` for no limit, or a longer time such as `900000` (15 minutes). It goes on a `path` step, a `movement` `navTo` step, `walkToActor` or `walkToActorAndInteract` (in `"mode": "nav"`).

**Before:**

```json
{ "stepId": "boat.walk", "do": "path", "using": "nav", "spots": [[100, 5, 200]] }
```

**After:**

```json
{ "stepId": "boat.walk", "do": "path", "using": "nav", "spots": [[100, 5, 200]], "noNearerMs": 900000 }
```

## A `find` with no `nth` picks the nearest actor, not the lowest id

- **Released in:** 2026.12.06.002
- **Who it affects:** zone files and fight files with a `resolve` step, or a `walkToActor` / `walkToActorAndInteract` step, whose `find` has no `nth`.
- **How to tell:** a `find` with no `nth` where more than one actor can match it at once (for example several of the same light, lever or add standing at the same time).
- **What happens now:** each character takes the match nearest to itself. Before, every character took the match with the lowest actor id. When only one actor matches, nothing changes. When several match and the characters stand apart, two characters may now pick different actors. Shipped fights where several can match: Sir Rendal Cauldthorn's knight lights in Gerion - Dominion of Pain (both versions of the zone) and Gen'ra's guild queries in Siren's Grotto - Dissension.
- **To keep the old behaviour:** write `"nth": 1` in the `find`: a number still counts from the lowest actor id, so every character picks the same one.

**Before:**

```json
{ "do": "resolve", "find": { "name": "a light" }, "as": "light", "onMissing": "skip" }   (the lowest id)
```

**After:**

```json
{ "do": "resolve", "find": { "name": "a light" }, "as": "light", "onMissing": "skip" }   (the nearest)
{ "do": "resolve", "find": { "name": "a light", "nth": 1 }, "as": "light", "onMissing": "skip" }   (the lowest id, as before)
```

## `actorInteract` takes `{"find": {...}}` as its actor

- **Released in:** 2026.12.06.002
- **Who it affects:** zone files and fight files with an `actorInteract` step whose `id`, `name` or `target` is an object `{"find": {...}}`.
- **How to tell:** an `actorInteract` step with `"id": {"find": ...}` (or `name` / `target`).
- **What happens now:** the step acts on the actor the filter finds: the nearest match, or the one `nth` names. None found fails the step (its `onFail` applies) and the log names the filter. An empty filter, or a bad `nth`, is refused when the file loads. Before, such a step loaded but acted on your current target.
- **To keep the old behaviour:** nothing to write: acting on the current target was a fault. To act on your target, leave `id`, `name` and `target` out, or write `"id": "@target"`.

**Before:**

```json
{ "do": "actorInteract", "id": { "find": { "query": "Type =~ \"Special\" && Interactable" } } }   (clicked your current target)
```

**After:**

```json
{ "do": "actorInteract", "id": { "find": { "query": "Type =~ \"Special\" && Interactable" } } }   (clicks the nearest match)
```
