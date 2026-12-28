<div class="ogre-beta" markdown>
**OgreBot is in beta testing.** Looking for OgreBot Classic? [Click here](../../../index.md).
</div>

# How a zone file runs

## The top of the file

| Key | Needed | What it does |
|---|---|---|
| `zone` | yes | The zone's name as the game shows it, without the difficulty: `"Oogothl Sprawl: Ver'Bohten Atoll"`. IC uses it to tell whether you are standing in the zone, and to travel there. |
| `variants` | yes | Every difficulty this file covers, as the game writes it: `["[Solo]", "[Heroic]"]`. Use `[]` for a zone with no difficulty in its name. The IC window offers these when you queue the file. |
| `steps` | | The main list of steps. Most files only need this one. |
| `enter`, `exit` | | Steps to run before `steps`, and after them. See [How a run goes](#how-a-run-goes). |
| `entrance` | | Where the zone-in puts you: `{ "loc": [x, y, z], "tolerance": 10 }` (tolerance in meters, 30 if left out). Wipe recovery uses it to know the group is back at the zone-in. A file with nameds and no `entrance` loads with a warning. |
| `progression` | | `"sequential"` (the default) or `"open"`. When a run starts part-way, or after a wipe, IC works out which nameds are already dead. With `sequential`, a named that is still standing means every named before it in the file is dead, and IC skips them. With `open`, nameds can die in any order, so only the ones IC saw die count. **Use `sequential` only when each named appears only after the one before it dies.** If any later named is already up when you zone in, or a named has to be spawned by an event first (a ring event, a script, anything with a `spawnWaitMs`), use `"open"`. Otherwise a run that starts with that named not spawned yet sees the later named standing and skips it. Getting `open` wrong only costs a walk over ground you already cleared; getting `sequential` wrong skips a named. |
| `enabled` | | `false` hides the file in the IC window, and it will not run. Write `true` or `false`, not `"false"`. |
| `rerunWholeZoneAfterWipe` | | `true`: after a wipe recovery, run the whole file again from the top. For zones with teleporters inside, where the group cannot walk back to where it died. Such a zone only starts where the group already stands. From the top, that means within 30 m of the `entrance` and no more than 5 m above or below it. Part-way, it means by that part's walk or named. |
| `wipeAttempts` | | How many times wipe recovery may run before IC gives the zone up: `0` to `10`, `2` if left out. |
| `fightLimitMs` | | How long one fight may run in this zone, in milliseconds: `0` for no limit. Leave it out for the IC window's **Max time for one fight** (an hour unless you set it). See [Time limits](#time-limits). |
| `namedKillLimitMs` | | How long this zone may go without a named kill, in milliseconds: `0` for no limit. Leave it out for the IC window's **Max time without a named kill** (an hour unless you set it). See [Time limits](#time-limits). |
| `onWipe` | | Your own wipe recovery steps (see [`recover`](steps.md#recover)). Leave it out for the built-in recovery. `[]` means no recovery: the first wipe gives the zone up. |
| `afterWipe` | | Your own steps for when the zone is given up: after its last wipe recovery, or after a failure when the IC window's **Go on after a failed zone** is ticked. Leave it out for the built-in ones: revive, then whatever the IC window's **After a lost zone** says. |
| `zoneIn` | | How the group travels here with **Zone in first**: `{ "avoidAggro": true }` keeps everyone 30 m away from every aggressive mob on the way, on foot, and each walk of the trip may be up to 100 m longer for it. Or give your own numbers: `{ "avoidAggro": { "distance": 30, "maxAdded": 100, "strict": false } }`. With `strict`, the trip stops where there is no way past, and the run fails and says so. The IC window's **Avoid aggro on the way in** wins over this: `Always` and `Never` ignore what the file asks. |
| `initialize` | | The helper scripts this file starts with `startScript`: `{ "scripts": [ { "name": "shade_clear", "path": "scripts/shade_clear.iss" } ] }`. See [Helper scripts](#helper-scripts). |
| `fileOptions` | | Up to 3 names for the IC window's **IC File Option 1-3** boxes: `["Skip the side named"]`. Your steps read the boxes as `{{ic.options.fileOption1}}` (`TRUE` or `FALSE`), and the **IC File Args** box as `{{ic.options.fileArgs}}`. |
| `options` | | Your own values for this file. Steps read them as `{{ic.zone.options.<name>}}`. IC itself does nothing with them. |
| `difficulty` | | A difficulty menu for the IC window: `{ "choices": ["Easy", "Hard"] }` or `{ "minValue": 1, "maxValue": 5 }`. The run does not use it yet. |
| `run` | | Hands the zone to a script instead of steps: `{ "iss": "<path under Scripts>" }`, or to another zone file in the same root: `{ "json": "<path>" }`. A file has steps or `run`, never both. A script must call `ISXOgreEQ2.IC:Complete` when it is done, or the run counts as failed. |
| `expansion`, `author` | | Notes for people. IC does not use them. |

**A key IC does not read does nothing, and Reload says so.** It is a warning, so the file still loads. The line
names the key and the nearest key IC does read (see [Checking your file](checking.md#checking-your-file)). A key starting with
`_` is a note: IC never reads it and Reload says nothing about it. Only a note whose key starts `_public_`, like
`_public_comment`, ships with Ogre; any other note stays in your own copy.

## How a run goes

- **Before the first step**, IC applies your Startup Options. After a zone-in, it waits until everyone has
  arrived, then gives the group a few seconds to rebuff.
- **The lists run in order: `enter`, then `steps`, then `exit`.** One step at a time, on the character that runs
  IC. Steps like `path`, `named`, `loot` and `zoneOut` move the whole group; most other actions act on the IC
  character alone unless they take `sendTo` (see [Other actions](other-actions.md)).
- **A step that fails** ends its list (see `onFail` below). If `enter` fails, `steps` does not run. `exit` still runs
  after a failure. With **Go on after a failed zone** ticked, a failure goes another way (see below).
- **When `steps` finish**, **Halt at end of zone** pauses IC right there, inside the zone. The zone end options
  (Call to guild hall after each zone, Stay in zone until a zone is ready) run at the `zoneOut` step.
- **A `zoneOut` that takes the group out ends its list.** Anything after it in that list is skipped.
- **End** and closing the IC window stop the run where it stands. `exit` does not run.
- **Wipes** are watched during `enter` and `steps`. IC runs the wipe recovery, then starts the zone again, leaving
  out what is already done. The built-in recovery revives everyone at the entrance, evacuates if they are not there,
  and then rests for a minute so revive sickness wears off and buffs go back up. In a zone whose revive window has no
  Entrance, each character revives at the last revive point the window lists, says which, and the recovery goes on
  from there. After `wipeAttempts` recoveries, IC gives the zone up: the `afterWipe` steps run, `exit`
  does not, and the list moves on to the next zone.
- **A lost fight counts as a wipe.** The named is on nobody, nobody in the group is in combat, and it did not die. After
  30 seconds of that with somebody dead and the named standing there again, IC runs the wipe recovery. It waits 2 minutes
  when the named is gone, or when everyone is alive.
- **A near-wipe counts as a wipe.** In a group of 5 or 6 with 2 or fewer alive, or of 3 or 4 with one alive, and
  every one of them in combat, IC pauses the survivors' OgreBot so they die and the wipe recovery runs. They get
  OgreBot back when the recovery starts, when the fight around them ends, after 60 seconds, or when the run ends.
  A group of 2 is never paused.
- **Go on after a failed zone** (an IC window option, off by default) is for a list nobody is watching, such as
  overnight. When the zone fails in `enter`, `steps` or `exit` (a step, `IC:Fail`, or no named kill in time) and everyone
  is alive and in the zone, the group evacuates and the zone starts again, leaving out what is already done. That
  happens once a zone. Otherwise, or when the zone fails again, IC gives the zone up as it does after a wipe: the
  `afterWipe` steps run, `exit` does not, and the list moves on. After no named kill in time there is no second try.
- **Starting part-way.** The IC window's **named #** starts a zone at a named: IC backs up over the steps that lead
  to it (its walk, for instance) so they run too. It only works when you are already standing in that zone. A run
  that zones in always starts from the top.

## Time limits

Two limits keep a zone from running forever. Each is an hour unless you set it: for every zone in the IC window's
Settings tab, or for one zone with `fightLimitMs` and `namedKillLimitMs` at the top of its file. `0` means no limit.

- **One fight.** A fight runs from the first group member in combat until nobody is. A fight that runs past the limit
  is left like a wipe. The group evacuates. Anyone still in combat after it gets one more evacuation, and then the
  whole group pauses, so nobody heals, until the fight drops: the mob resets, or it kills them. Then everyone is
  revived, rests a minute, and the zone starts over, leaving out what is already done. That happens once a zone. A
  second fight past the limit gives the zone up: the `afterWipe` steps run, and the list moves on, whether or not
  **Go on after a failed zone** is ticked. A `named` step's `fightLimitMs` sets the limit for that named's fight.
- **Still in combat after 10 minutes paused.** With everyone alive, IC gives the zone up and zones out from where the
  evacuation left the group: an exit of your file's `zoneOut` steps, or one named "zone exit", "exit", "zone_exit" or
  "exit_spawned", within 30 m. It never walks there. With no such exit, or with someone dead, IC stops right there
  and leaves the group paused, so you can look.
- **Without a named kill.** A zone that goes past the limit without killing a named fails. The clock counts all the
  time, fights included, from the zone's start, the last named killed, or a start over. A named killed anywhere
  counts, in its own step or not. A named found already dead does not. The limit is checked only when nobody in the
  group is in combat, so it never ends a fight. The zone fails with no second try: the list stops there, or with
  **Go on after a failed zone** the zone is given up and the list moves on.
- **Neither clock counts** time IC is paused, a stay in the zone until a zone is ready, or the Ogre IM at the end of
  the zone.
- **A `run` zone** (a script) has only the limit without a named kill, counted from its start.

## Steps

```json
{ "stepId": "named1.chest", "do": "loot", "op": "chest" }
```

Every step that does something has a **`do`**: the action. The rest of the keys belong to that action. All the
actions are listed in [The steps, one by one](steps.md).

| Key | What it does |
|---|---|
| `stepId` | The step's name. It shows in the log and the IC window, and the step's result is kept under it. |
| `onFail` | `"fail"` or `"proceed"`. With `fail`, a step that fails ends its list. With `proceed`, the list goes on. A step in a list starts as `fail`, except a `petPull`, which starts as `proceed`; a step inside a loop starts as `proceed`. |
| `when` | A condition. The step runs only when it is true; when it is false the step is skipped, and that is not a failure. The conditions are the ones fight files use (an example is in [Loops](#loops)). |
| `throttleMs` | Skips the step if it ran less than this many milliseconds ago. Handy inside loops. |
| `passage` | The name of a contraption on the route, like `"lift1"`: a lift, a cart, a lever or a gate. Put it on every step that works the contraption, one after another, and only on the zone's own `steps` list (not inside a loop, not in `enter`, `exit` or the wipe lists, never in a fight file). A run ignores it; it marks the steps a revived member has to go through to get back to the group. |

**Name your steps the way the shipped files do.** Call each named `named1`, `named2`, ..., and the steps that belong
to it `named1.walk`, `named1.chest`, `named1.said`. IC relies on this. **Skip the boss** leaves out the boss and
every step named after it. **named #** and resuming after a stop back up to the steps of the named before.
A named with no `stepId` cannot be remembered as done.

### Waiting

```json
{ "stepId": "settle", "wait": "ms", "limitMs": 1500, "onTimeout": "proceed" }
```

A `wait` step holds the list. `limitMs` and `onTimeout` are always needed: there are no defaults.

- `"wait": "ms"` is a fixed pause of `limitMs` milliseconds. Its `onTimeout` must be `"proceed"`.
- `"wait": <condition>` holds until the condition is true, for at most `limitMs`. Then `onTimeout` decides:
  `"proceed"` goes on, `"fail"` ends the list.
- `"wait": "atCampSpot"` holds until the IC character stands at its camp spot (see the loop below).
- `"wait": { "heardLine": { "text": "avenge my father" } }` holds until a chat line containing that text arrives (case does
  not matter, any speaker, an NPC's "says" line too). It hears lines from the moment the wait begins, in a fight or not.
  It works only as a wait's own condition, so a `when` or a loop's `until` refuses it. `chatMatch` is for fight files: a zone
  file refuses it.

### Loops

`repeat` runs its own `steps` again and again. `{ "times": 3 }` runs them 3 times.
`{ "until": <condition>, "max": 10 }` runs them until the condition is true, but never more than `max` times;
`max` is required.

`forEach` runs its `steps` once for each actor it finds (`"find"`) or each spot in a list
(`"spots": [[x, y, z], ...]`). `"as"` names the one being visited. Inside, `{{seq.<as>.x}}`, `.y`, `.z`, `.loc`,
`.id`, `.name` and `.distance` read it.

Here the group runs to each light the boss calls, while the lights are up and the boss is not on top of them:


```json
    {
      "stepId": "named1.lights",
      "when": [
        {
          "count": {
            "of": "actors",
            "find": {
              "query": "Name == \"boss_01_knight_light\" && Distance < 100"
            },
            "compare": ">=",
            "value": 1
          }
        },
        ...
      ],
      "repeat": {
        "until": [
          ...
        ],
        "max": 10
      },
      "steps": [
        {
          "stepId": "named1.light",
          "forEach": {
            "find": {
              "query": "Name == \"boss_01_knight_light\" && Distance < 100"
            },
            "as": "light",
            "max": 1
          },
          "steps": [
            ...
            {
              "stepId": "named1.light.go.group",
              "do": "campSpot",
              "op": "setLoc",
              "x": "{{seq.light.x}}",
              "y": "{{seq.light.y}}",
              "z": "{{seq.light.z}}",
              "sendTo": "igwbn:{{me}}"
            },
            {
              "stepId": "named1.light.there",
              "wait": "atCampSpot",
              "limitMs": 15000,
              "onTimeout": "proceed"
            },
            ...
```

`forEach` can also walk saved values: `"vars": { "prefix": "<start of the name>" }` visits every value whose name
starts with it, and `{{seq.<as>.name}}` is the rest of the name. Add `"groupMember": true` when that rest is a
character's name: only members of the group are visited, with their names spelt as the game spells them.

**Example: the first character with Escape ready casts it.** No character name is written into the file. Each member
answers for itself, and `max: 1` stops after the first yes. If nobody has it ready, nothing is cast and the zone goes on.

```json
{ "stepId": "escape.ask", "do": "groupQuery", "var": "escapeReady", "question": "abilityReady", "ability": "Escape" },
{ "stepId": "escape.first",
  "forEach": { "vars": { "prefix": "escapeReady.yes.", "groupMember": true }, "as": "caster", "max": 1 },
  "steps": [
    { "stepId": "escape.cast", "do": "castAbility", "ability": "Escape", "sendTo": "{{seq.caster.name}}" }
  ] }
```

"First" means first in alphabetical order among the members who answered yes, not first in the group.

A loop step has no `do` of its own: the work goes in its `steps`. Loops can sit inside loops.

The steps inside a loop are checked when the file loads, the same as every other step.

### Values you can use in text

Anything in `{{ }}` inside a step's text is filled in when the step runs. The `ic` ones:

| Value | What it holds |
|---|---|
| `{{ic.zone.name}}`, `{{ic.zone.variant}}`, `{{ic.zone.fullName}}` | The zone, its difficulty (`[Heroic]`), and both together. |
| `{{ic.zone.tier}}` | Which root the file came from: `default` or `custom`. |
| `{{ic.zone.file}}` | The file's path inside its root. |
| `{{ic.zone.entrance}}` | The file's `entrance`. |
| `{{ic.zone.options.<name>}}` | The file's own `options`. |
| `{{ic.options.<name>}}` | The IC window's options, as `TRUE`/`FALSE` (or text): `haltAtEnd`, `loop`, `zoneIn`, `resetZones`, `afterWipe`, `skipBoss`, `skipShinies`, `pauseForNoTradeShinies`, `doNotLootNoTradeBossChest`, `im`, `imAfterEachZone`, `imAllGroup`, `summonMenderToSell`, `callGHAfterEachZone`, `stayInZoneUntilZoneReady`, `skipGroupChecks`, `avoidAggroOnRunBack`, `avoidAggroTravelIn` (`zonefile`, `always` or `never`), `fileOption1` to `fileOption3`, `fileArgs`. |
| `{{ic.run.verdicts.<stepId>}}` | How a step ended, in one word: `killed`, `looted`, `zonedOut` and so on. Every step in [How each step ended](#how-each-step-ended) records one. |
| `{{ic.run.id}}`, `{{ic.run.attempts}}` | This run's id, and how many tries it has had (1, then one more after each wipe recovery). |
| `{{ic.run.completed}}`, `{{ic.run.skipped}}` | The steps (by `stepId`) known to be done or skipped. |
| `{{ic.list.name}}`, `{{ic.list.entry}}`, `{{ic.list.of}}` | The list this run is part of, which row it is, and how many rows there are. Empty when the zone was run on its own. |
| `{{ic.group.size}}`, `{{ic.group.mode}}` | How many are in the group, and `group` or `raid`. |
| `{{me}}` | The IC character's name. |
| `{{encounter.<name>}}` | A value saved during this run, for example a [`groupQuery`](steps.md#groupquery) answer. |

- A name that does not exist reads as empty text. Only the first word after `ic.` is checked when the file loads,
  so `{{ic.option.loop}}` is refused, but a misspelling further in (`{{ic.zone.nmae}}`) just reads empty.
- A LavishScript value is written `LavishScript["${Me.Name}"]`. A bare `${...}` is refused when the file loads.
- While a zone runs, `ogre ic value` in the console prints all of these, and `ogre ic value run.id` prints one.

### How each step ended

When one of these steps ends, its word goes into `{{ic.run.verdicts.<stepId>}}`. A step with no `stepId` records
no word, but a *carries on* failure still counts. A failed step records its word first, then its `onFail` decides what happens next. A word marked
*carries on* is a failure that does not stop the run: the run goes on and ends `completedWithFailures`.

| Step | Ended well | Failed |
|---|---|---|
| `path` | `walked`; `exited` (`exitOnActorAggro` ended the walk early) | `failed` (the console line says why) |
| `waitForCombat` | `cleared`; `movedOn` (no progress and `onNoProgress` is `moveOn`, or only mobs that will not die still hate you) | `noProgress` (`onNoProgress: "fail"`); `timedOut` (still hated at `limitMs`) |
| `named` | `killed`; `alreadyDead`; `skipped` | `neverSpawned` (*carries on*); `timedOut` |
| `loot` | `looted`; `nothingToLoot`; `skipped`; `left` (something was left behind, with a warning) | |
| `zoneOut` | `zonedOut`; `calledGH`; `notHere` (no exit here, so the file's next way out follows) | `failed` (*carries on*) |
| `waitForLoot` | `looted`; `nothingToLoot`; `lootingOff` (both loot checkboxes are off); `movedOn` (`limitMs` ran out and `onTimeout` is `proceed`) | `timedOut` (`onTimeout: "fail"`) |
| `hunt` | `spawned` (the `until` named is up); `line` (the `untilLine` chat line came); `timedOut` (`limitMs` ran out: the run goes on and the `named` step after it decides) | |
| `teleporter` | `through` | `notHere` (no teleporter of that name here); `blocked` (a member could not go); `timedOut` |
| `groupQuery` | `answered`; `notAllAnswered` (someone did not answer, with a warning) | `notSent` (the question could not be sent) |
| `trash` | `cleared`; `quiet` (`whenEmpty: "wait"` and nothing came for `quietMs`); `spawned` (the `until` named is up) | `timedOut` |
| `reward` | `taken`; `takenElsewhere` (the window closed before the step took it) | `noWindow`; `noMatch`; `noLink`; `notAReward`; `stillOpen` (the window was still open after taking) |
| `petPull` | `pulled` | `noPuller`; `noEngage`; `mobGone`; `stopped`; `alreadyEngaged`; `noReply` - each *carries on*, unless the step says `"onFail": "fail"`. A later `petPull` that ends `pulled` on that same mob takes those failures back |

## The way out

**Every zone file must say how it leaves the zone.** It needs a `zoneOut` step somewhere in `enter`, `steps` or
`exit` (inside a loop counts). A file without one is **not valid**: it still shows in the Instance Controller's zone
list, in red and marked *not valid*, but it cannot be queued or run. Click it and the bar under the list says why:

```
no way out: every zone file states its exit - add { "stepId": "exit", "do": "zoneOut", "op": "auto" } as its last step ...
```

Every other reason a file cannot load (a JSON mistake, an unknown step) is shown the same way, all of them at once.

That way a zone never just ends with the group still standing in it, and you can always see from the file how it
leaves. (Files that hand the zone to a script with `run` are left out of this rule: the script leaves its own way.)

**A zone with no exit of its own** needs nothing made up: end it with `{ "stepId": "exit", "do": "zoneOut", "op": "none" }`.
`none` still runs the Instance Controller's end of zone first, so with **Call to GH after each zone** ticked the group
is called to the guild hall; without it, the group stays in the zone.

| `op` | What it does |
|---|---|
| `door` | Clicks the exit you name: `{ "do": "zoneOut", "op": "door", "name": "Exit" }`. The name must be exact. |
| `auto` | The built-in zone out, the same as Classic's: finds the nearest clickable exit named `zone exit`, `exit`, `zone_exit` or `exit_spawned` anywhere in the zone, walks the group there and clicks it. If it finds none, the step fails, and the log lists what is clickable nearby, so you can see the exit's real name and use it with `door`. |
| `endOfZone` | Like `auto`, but only looks within `searchWithin` meters (100 if left out). For the exit that appears near the last boss once it is dead. If it is not there, that is not a failure, and the next step runs: put a fallback after it. |
| `none` | Stays in the zone, on purpose. The zone end options still run first. It takes no other keys. |

Keys for `door`, `auto` and `endOfZone`:

| Key | Default | What it does |
|---|---|---|
| `name` | `door`: required. `auto`, `endOfZone`: the four names above | The exit to click. `auto` and `endOfZone` also take a list of names. |
| `destination` | the last row | When the zone list pops up, which row to pick: its text, or its number (1 = the first). |
| `within` | `30` | How close the group must be to click. |
| `walk` | `door`: `false`. `auto`, `endOfZone`: `true` | Walk the group to the exit when it is farther than `within`. With `false`, walk there with a `path` step first. |
| `findLimitMs` | `10000` | How long to look for the exit. |
| `zoneLimitMs` | `40000` | Zoning must start this soon after the click. IC clicks once more, then gives up. |
| `groupLimitMs` | `120000` | How long to wait for everyone to arrive in the new zone. |

What happens at a `zoneOut` step, in order:

1. **Halt at end of zone**, if it is ticked: IC halts here, inside the zone, until you press Resume.
2. **Ogre IM**, when it is due: here, inside the zone. With **Call to GH after each zone**, or when the list ends
   after this zone with **At end of list: call to guild hall**, it waits and runs in the guild hall instead.
3. The zone end options: **Call to guild hall after each zone** or **Stay in zone until a zone is ready**.
4. Just before the group moves to the exit, a Paladin's Consecrate and a Berserker's Open Wounds are cancelled, so
   they do not pull more on the way.
5. Everyone clicks the exit, and the zone list's row is picked for everyone.
6. In the new zone, IC waits for the group. Anyone who lands in a different copy of the zone (Phantom Seas 3
   instead of 2) is asked to come to the leader's copy, up to three times.

A zone out that fails does not fail the zone: the run still counts as done, with a failure noted.

**With Loop on**, a zone never starts again inside the instance it just finished. If a zone's exit did not take the
group out, the list stops and says so. Stop and Run starts it again where you stand.

## Helper scripts

A zone file can start LavishScript scripts of its own on members, for a job the steps cannot do, like a scout clearing
a room. Declare each one at the top of the file, then start it with a [`startScript`](steps.md#startscript) step:

```json
"initialize": {
  "scripts": [ { "name": "shade_clear", "path": "scripts/shade_clear.iss" } ]
},
"steps": [
  { "stepId": "shades.clear", "do": "startScript", "name": "shade_clear", "sendTo": "@Scout1" }
]
```

- `path` is relative to the zone file's own folder, in the copy that runs (`custom` or `default`), so a
  script always goes with its zone file. It must be a `.iss` file, and `name` is the file's name without `.iss`.
- The script runs on each member `sendTo` names, from that member's own Scripts folder. A member on another PC needs the
  same copy of the zone file's folder there.
- Every script a run started is ended on the whole group when the run ends: finished, failed, stopped or closed. To end
  one sooner, use [`endScript`](steps.md#endscript).
- A step naming a script the file does not declare, and a declared script whose file is missing, are both reported when
  the files load.
