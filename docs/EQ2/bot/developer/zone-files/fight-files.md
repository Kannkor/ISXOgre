<div class="ogre-beta" markdown>
**OgreBot is in beta testing.** Looking for OgreBot Classic? [Click here](../../../index.md).
</div>

# Run your own fight files

A **fight file** (an encounter file) tells the bot what to do in one named fight: where to stand, what to cast,
and what to do when the mob does something. A zone file walks the group through the zone; the fight files do the
fighting. The ones that ship are in `Scripts\Ogre\EQ2\Encounters\default\`, one file per named, in
`<Expansion>\<Zone>\<Named>.json`.

## You never run a fight file by its name

No command, button or zone file step takes a fight file's name or path. The bot picks the file itself, from
**the zone you are in** and **the named mob's name**. So to have your own file used, three things must be true:

1. The file is in the custom folder (below), at the right place.
2. Its `zone` and `named` match the zone you are in and the mob you are fighting.
3. A setup starts for that mob: by itself when the fight starts, or when you ask for one (from a button or a
   zone file, below).

## Where your fight files go

Put them in `Scripts\OgreSave\EQ2\Encounters\custom\`. Make the folder if it is not there: nothing makes it for
you. Folders inside it are fine, at any depth. The folder and file names decide nothing; the `zone` and `named`
inside the file do.

### Changing a fight that ships

Copy the shipped file into `custom` **at the same place**: `custom\<Expansion>\<Zone>\<Named>.json`, with the
same folder and file names as in `default`. Then:

- Yours is laid over the shipped one, key by key. Anything you leave out comes from the shipped file, so a file
  that only holds the part you changed works. A list or a single value you give replaces the shipped one whole.
- To have your file replace the shipped one completely instead, add `"noMerge": true` at the top of yours.

> **Same mob, different place = ignored.** A custom file at any other path that names the same mob in the same
> zone is skipped, and the load says so: `mob '<name>' in zone '<zone>' is already claimed by <file> - skipping
> duplicate`. The shipped file keeps the fight. Put yours at the shipped file's path.

### A fight that has no file yet

Any path in `custom` works, as long as no other file already claims that mob in that zone. Copying a shipped file
from a similar fight is the easiest start.

### What decides the match

| Key | What it does |
|---|---|
| `zone` | The zone's name as the game shows it, difficulty included: `"Gerion: Realm of Conquest [Untold Heroic]"`. Case does not matter, and the instance number is left off. A list covers several zones. Leave it out and the file is for any zone. |
| `named` | The mobs this fight is for, each `{ "name": "...", "aliases": ["..."], "distance": 50 }`. A setup starts when one of them is in range (`distance`). |
| `enabled` | `false` turns the file off without deleting it. |

## Loading your changes

The bot reads the fight files when it starts, and again on zone-in when a file has changed. To load them at once,
type `ogre encounter reload`.

Zone files are not checked on zone-in: after you add, delete or change one, press **Reload** in the IC window (see
[Where zone files go](where-they-go.md#loading-your-changes)).

On zone-in the console lists the fights this zone has a file for (unless **No Available Setups** is ticked on the
Settings tab). The `-ShowAvailableSetups` command prints that list any time: if your fight is not on it, the bot
did not match your file to this zone.

## When a setup starts

**By itself:** when one of the file's named is in this zone, in a fight (it has a target), and within its
`distance`. That needs:

- **Enable Raid Setups** (raid zones) or **Enable Heroic Setups** (every other zone) ticked on the Settings tab.
  With it off, no setup starts at all, by itself or by hand.
- **Disable Auto Setups** unticked, and the bot not paused. These two stop only the setups that start by
  themselves.

**By hand:** from a button, a zone file or a script, below. This works while paused and with Disable Auto Setups
ticked, but the named must still be up in this zone, and either in range or in a fight. The one exception is a file
with steps for [before the fight](#before-the-fight-starts).

## Moving somewhere and coming back

`move` runs a character to a spot, and leaves its camp spot **off**, because it is usually sent there to do something:
click a lever, wait for an effect to end. Turn the camp spot back on when that is done, and it takes the character home:

```json
{ "do": "move", "loc": [10.9, 117.5, -96.0], "await": true },
{ "do": "actorInteract", "op": "doubleClick", "name": "Bell rope", "awaitCastBar": true, "await": true, "onFail": "proceed" },
{ "do": "movement", "op": "resumeMovement" }
```

Keep `"await": true` on a click that has a cast bar: without it the next step runs before the cast has started, and the
camp spot can pull the character away from it.

With nothing to do there, put it on the move itself: `"resumeMovementAfter": true`. After several moves in a row, put it
on the last one. Either way it only turns back on what this fight's own moves turned off.

**The way back.** A character that was knocked off its camp spot walks round what is in the way, using navigation.
Navigation does not know every hazard in a fight. If it takes people through one, have them run straight back for that
fight, in `setup` (it is put back when the fight ends):

```json
{ "do": "ogreBotUIOption", "id": "checkbox_settings_disable_campspotnav", "value": true, "silent": true }
```

**Crouching.** Say which way you want the character: `"value": true` crouched, `"value": false` standing. The crouch key
only switches between the two, so without `value` a character that died and was revived in between ends up the wrong way.

```json
{ "do": "movement", "op": "crouch", "value": true }
```

## Before the fight starts

Some fights are won or lost while the named is still being spawned. `beforeFight` holds steps for that: they run while
none of the file's nameds is up, and `setup` still runs by itself once the fight starts.

```json
"beforeFight": {
  "heardLine": { "text": "gripped by an unyielding power" },
  "nearSpot": { "spots": [[267.67, 231.24, -93.93]], "within": 40 },
  "steps": [
    { "do": "ogreBotUIOption", "id": "checkbox_settings_loot_do_not_loot_corpses", "value": true }
  ]
}
```

Give `heardLine`, `nearSpot` or both:

- **`heardLine`**: a line of the game's own text starts the steps, on every character that gets the line. `text` is the line
  or a part of it; case does not matter. A line a player types does not count. If the bot is paused, the steps run when it
  resumes. With **Disable Auto Setups** ticked they do not run by themselves.
- **`nearSpot`**: a setup you ask for by hand within that distance of one of the spots runs the steps, for a character that
  missed the line. A setup that gives the named's name does the same; without a `nearSpot` it does so anywhere in the zone.

**Options go back by themselves.** Whatever the steps change with `ogreBotUIOption` returns to each character's own setting
when the named dies, when the fight ends without a kill, or when you leave the zone. Change an option on each character (no
`sendTo`): one sent to another character is not put back.

## From an MCP button

Either of these:

- **The `-SetUpFor` command.** Pick `-SetUpFor` in the button builder and set:
    - **who**: the characters to set up (the For Who, as on any button);
    - **chat**: the named's name, for example `Dagrin`. Leave it blank and each character sets up for the nearest
      or engaged named;
    - **restart**: TRUE starts the setup over if one is already running.
- **Raw mode** with `ISXOgreEQ2.Encounter:Fire["Dagrin"]`. Raw runs only on the character that clicks the
  button.

A name no fight file claims in this zone prints `Fire: no encounter owns mob '<name>'` in the console.

## From a zone file

You usually need nothing. A [named](steps.md#named) step already sets up for the fight: when the named engages, IC
tells every character in the group to set up for its engaged named, and each one finds its fight file by matching.

To set up for one mob by name at another point, run the command with a `raw` step (see
[Other actions](other-actions.md)):

```json
{ "stepId": "setup.dagrin", "do": "raw", "command": "oc !ci -SetUpFor igw:{{me}} \"Dagrin\"" }
```

The quotes around the name are escaped (`\"`) because they sit inside the JSON string.
