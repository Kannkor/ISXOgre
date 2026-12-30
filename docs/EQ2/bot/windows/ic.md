<div class="ogre-beta" markdown>
**OgreBot is in beta testing.** Looking for OgreBot Classic? [Click here](../../index.md).
</div>

# Instance Controller

> **:bulb: In game - the ? button on this window says**
>
> Runs zones for your group, one after another: travels in, fights through the zone, and moves on to the next.
>
> **What you can do here**
>
> - **Queue zones**: double-click a zone on the left. **Add all**, under the Zones list, queues every zone the list is showing (this folder, after the search and the variant filter), in its order. Drag rows to reorder.
> - **Queue by name** from the console: `ogre ic queue add ${Zone.Name}` queues the zone you are in, and `ogre ic queue add Oogothl Sprawl: Ver'Bohten Atoll [Heroic]` any zone - its name with the difficulty, the way the game writes it.
> - **Sort** (beside the Zones heading): the zones are listed by their number by default (**Sort: #**); click it for **Sort: A-Z**, by zone name. It is remembered, and Add all follows it.
> - **Remove** and **Clear** sit beside the Queue heading. Remove takes out the highlighted row (click a row first; right-clicking the highlighted row does the same), Clear empties the queue. Each is greyed out until there is something for it to do.
> - **A narrow window** (under 640 px wide) puts the Zones list above the Queue instead of beside it.
> - **Stop after this zone** (shown while a list runs): the zone you are in finishes, then the list stops and the end-of-list actions run (call to the guild hall or home, camp). Run clears it.
> - **Run** starts the list. **Pause** holds the Instance Controller only (OgreBot keeps running). **End** stops the run. While the end-of-list actions run (guild hall, home, camp), End cancels them: nothing more starts, and the client is not closed.
> - **Where a run starts**, in the zone you are standing in: **named #** starts at that named's walk, **step #** at that step of the zone file (the number the log and the row show, such as "stopped at step 23 (walk6)"), and **Resume** where the last run stopped. 1 in either box starts from the top. With none of them, IC works it out: the walk to the first named still standing; with no named standing, the first step that begins where you stand (within 30 m, on your level), in a zone that runs in order; otherwise the top. Zoning in always starts from the top.
> - **Options** decide what happens in and after each zone: loop the list, reset zones first, call home at the end, and more. **Hide options** above them hides them so the lists get the room (it is remembered); hidden, the line names what is ticked.
> - **Summon merc if solo** (on by default): once you are inside the zone with nobody else in your group, it summons your mercenary (`merc resume`). On a zone-in that happens as you land, so the mercenary gets the rebuff time too.
> - **Avoid aggro mobs on the run back** (on by default): a group member who revives and runs back to the group keeps 30 m away from every aggressive mob. The way round may be up to 100 m longer. With no such way it goes past as few mobs as it can.
> - **Every option is also a command**: `ogre ic -skipshinies` turns one on, `ogre ic -skipshinies=off` turns it off, and one command can carry several. `ogre ic options` lists them all.
> - **Zone file**: IC File Option 1-3 and IC File Args are for the zone you run. The zone file names the options and reads them.
> - **Startup Options** are commands sent at the start of every zone, then undone when the run ends.
> - **Recovery**: **Retry an expired (0.0) instance** (on by default) is for when the game throws the group out as it zones in, with "This instance will expire in 0.0 seconds". IC waits until everyone has finished zoning and is back in the group, then zones in again, up to 3 times in all.
> - **Recovery** also gets a lost toon back while a list runs, the one running IC included, and then goes on where it was. **Log back in from character select** is on by default. Pick a **Game profile** (the one you start your clients with) and it can also **relaunch a closed client** and **restart a frozen one**. The group holds where it is for up to 15 minutes (you can change that), then the list stops and its end of list options run. Pause IC before you close or camp a client yourself.
> - **Advanced** has the zone reset names. A few zones have a different name in the game's zone reset window, and a reset only works by that name. If a zone never resets, go into it once, press **Read the window**, click the zone on the left and its name on the right, then **Save**.
>
> **Good to know**
>
> - Zone files are read once: after you add, delete or change one (your custom folder too), press **Reload** at the top, or type `ogre ic reload`. Reopening OgreBot does not read them again. A zone already running keeps the steps it started with.
> - **Minimize** (the title-bar button) shrinks the window to a small box: **Pause** and **Expand**, and under them what it is doing and which zone. The run goes on.
> - Closing this window stops a running list, the same as End.
> - If a zone fails, the group stays in that zone and the list stops, so it can be looked at.
> - **Go on after a failed zone** (End of each zone, off by default) is for a list nobody is watching, such as overnight. When a zone fails and everyone is alive and in it, the group evacuates and tries the zone once more. Otherwise, or if that fails too, everyone is revived, the **After a lost zone** choice runs, and the list moves on. If 3 zones in a row are given up, the list stops.
> - Every zone file must say how it leaves the zone (a `zoneOut` step). A zone file with a problem still shows in the list, in red and marked "not valid": click it, and the bar under the list says what to fix. It cannot be queued until it is fixed.
> - While IC travels the group to a zone, the bots keep running and fight what they meet on the way. Nobody follows anyone during the trip: each toon walks its own route. On arrival everyone has a few seconds to rebuff before the zone starts.
> - **Pause the group for the trip** (under Zone in first, off by default): OgreBot is paused while IC travels the group, so buffs that drop at each zone line are not recast out in the world. A toon that gets attacked on the way is resumed to fight, then paused again. On arrival everyone is resumed.
> - Settings (including the max time for one fight and without a named kill) and the queue are saved, and shared by every character on this PC.

**Open it:** Type `ogre ic` (or `ogre ic panel`) in the console. It opens at 775x460. If the window is already open, the command does nothing.

[![Instance Controller](../assets/ic/run.png)](../assets/ic/run.png "Click for full size")

## What it is for

The Instance Controller (IC) runs a list of instanced zones for you, one after another. You browse the zone files, queue the zones you want (each stamped with a variant such as [Heroic]), then press Run. For each row IC travels the group to the zone (resetting it first if asked), applies your Startup Options, walks the zone file's steps (paths, nameds, chests, shinies) and zones out, then moves to the next row. When the list is done it can call the group home, camp out, or loop back to the top.

## Title bar and tabs

[![Title bar and tabs](../assets/ic/titlebar.png)](../assets/ic/titlebar.png "Click for full size")

| Control | What it does | Default |
|---|---|---|
| **▼ / ▲ (minimize)** | Shrinks the window to a small box: the title bar, **Pause** and **Expand** on the left, and under them two short lines - what it is doing (with the list row and the step) and the zone. The buttons never move, whatever the lines say. Clicking again restores it. Double-clicking the title bar does the same. Display only - changes what you see, not what the bot does.<br>*Hold the mouse over the two lines for the full zone name. The window opens at its normal size, unless you used Save Position while it was minimized. Restoring it gives back the size it had.* | normal size |
| **Close (X)** | Closing the window STOPS everything the Instance Controller is doing, exactly like End (the reason shown is 'ended'), and turns IC's pause off: a running list, a list waiting for its next zone, and the end-of-list actions. `ogre end ic` does exactly the same.<br>*Closing is not just hiding the window: it stops the whole Instance Controller at once. That includes end-of-list actions already running (a call to the guild hall, a camp), which are cancelled the same way End cancels them.* |  |
| **Run / Startup Options / Settings** | Switches the page you see. Display only. | Run |



## Minimized

[![Minimized](../assets/ic/shrunk.png)](../assets/ic/shrunk.png "Click for full size")

| Control | What it does |
|---|---|
| **Pause / Resume** | Same as the Pause button at the bottom. Turns IC's own pause on or off. OgreBot's pause is not touched.<br>*Only visible while the window is minimized.* |
| **Expand** | Restores the full window. |



## Run tab - choosing zones

[![Run tab - choosing zones](../assets/ic/run-topbar.png)](../assets/ic/run-topbar.png "Click for full size")

| Control | What it does | Default |
|---|---|---|
| **Root dropdown (e.g. "custom (4)")** | Picks which content root to browse, default or custom. Each shows how many files it has. Picking one goes to that root's top folder and clears the selected file. The choice is saved.<br>*Browse choice only. The roots have no priority order. The count is the files that load; a root can also list files that are not valid (red).* | default; on first ever open it auto-jumps to the first root that has files |
| **Up** | Goes up one folder in the browse list and clears the selected file.<br>*Disabled at a root's top level.* |  |
| **search** | Filters the browse list to files whose zone name or path contains the text. Not case-sensitive. It applies about 0.2 seconds after you stop typing.<br>*Not saved, so it clears when the extension reloads.* | empty |
| **any variant / [Solo] / [Heroic] / ...** | Two jobs. (1) Hides files that do not have this variant. (2) Every zone you queue is tagged with this variant, which decides which instance the zone-in travels to. 'any variant (browse only)' turns the filter off and tags nothing. The choices are every variant found in the loaded zone files. Saved.<br>*With 'any', queuing a file that has 2+ variants pops up a pick-one menu at the row.* | any variant |
| **Reload** | Re-reads every zone file from the content roots (your custom folder too). IC reads them once, the first time it is used, so a zone file you add, delete or change shows up only after Reload (or `ogre ic reload`) - reopening OgreBot does not read them again, and there is no need to reload ISXOgreX. Prints 'N zone(s) from M file(s) - X skipped, Y warning(s)'. The selected file is cleared if it no longer exists. A zone file with a problem (for example one that does not say how it leaves the zone) is not valid: it shows in the list in red, and clicking it says why (see Write your own zone files).<br>*A queued row whose file vanished fails with 'press Reload' when the row starts.* |  |



## Run tab - the zone list

[![Run tab - the zone list](../assets/ic/run-zones.png)](../assets/ic/run-zones.png "Click for full size")

| Control | What it does | Default |
|---|---|---|
| **Sort: # / Sort: A-Z** | Flips the order of the Zones list: by the files' number (Sort: #, the default) or by zone name (Sort: A-Z). The button names the order shown. Add all queues in the same order. Saved. | Sort: # |
| **Folder row (name + file count)** | Single click opens that folder. |  |
| **Zone row (click)** | Selects the file. The add bar then shows its name, and its difficulty menu if it has one.<br>*Zone files marked as disabled are hidden.* |  |
| **Zone row (double-click)** | Adds the zone to the end of the queue, tagged with the chosen variant and the remembered difficulty. With no variant chosen: a file with 0 or 1 variants is added directly; a file with 2 or more opens a pick-one popup at the row. The pick is checked against the zone file; a pick it does not allow is refused, and the error lists the allowed values. The new row becomes the highlighted one.<br>*The popup pick is one-off. It does not change the variant filter. A zone file that is not valid shows in red with a "not valid" chip: a click selects it and the bar under the list gives every reason; it cannot be queued (a double-click says why). Also from the console, by the zone's name with its difficulty: `ogre ic queue add Oogothl Sprawl: Ver'Bohten Atoll [Heroic]`, or `ogre ic queue add ${Zone.Name}` for the zone you are in. The console says which file it picked; a name with no difficulty, for a file that covers several, is refused with a line that lists them. `ogre ic queue add <root> <path>` adds a file by its path.* |  |



## Run tab - the queue

[![Run tab - the queue](../assets/ic/run-queue.png)](../assets/ic/run-queue.png "Click for full size")

| Control | What it does |
|---|---|
| **Queue row (click)** | Highlights the row. This is the target for Remove and for right-click remove. It does NOT choose where Run starts. |
| **Drag a row** | Press a row and drag it up or down to reorder the queue - anywhere on the row; the drag starts once the mouse moves a few pixels, so a click is never taken for a drag. It is a move, not a swap: rows in between shift one place. The moved row becomes highlighted. Saved.<br>*It works even while a list is running.* |
| **Right-click a row** | Removes the row, but only if it is already the highlighted one. A right-click on any other row does nothing (it is only noted in the log).<br>*The highlight is the confirmation step.* |
| **Remove** | Removes the highlighted queue row (right-clicking the highlighted row does the same). Saved.<br>*Greyed out until a row is highlighted - click one first. Not blocked while a list runs.* |
| **Clear** | Empties the whole queue, with no confirmation. Saved.<br>*Greyed out while the queue is empty. Not blocked while a list runs.* |



## Run tab - adding to the queue

[![Run tab - adding to the queue](../assets/ic/run-addbar.png)](../assets/ic/run-addbar.png "Click for full size")

| Control | What it does | Default |
|---|---|---|
| **Difficulty ('choose…' until set)** | A difficulty that stays chosen while you browse. It is added to rows queued from files that have a difficulty menu, and checked against that file when you add. The bot does NOT use it during a run yet: when the row starts, IC only logs 'the difficulty on this row is recorded but not acted on yet'.<br>*Only shown when the selected file has a difficulty menu (a list of choices). Saved.* | empty |
| **Difficulty number box (e.g. '1-80')** | Same as the Difficulty dropdown, for files that use a number range. It takes effect when you press Enter or click away. Also recorded only, not used yet.<br>*Only shown when the selected file uses a range. The range is checked when you add, not while you type.* | empty |
| **Add all** | Queues every zone the Zones list is showing (this folder, after the search and the variant filter), in the list's order, each tagged with the variant chosen up top and the remembered difficulty. With no variant chosen, a file with 2 or more variants is left out. One console line says how many were added and why any were left out (already queued, needs a variant, refused).<br>*Greyed out when the list shows no zone files (folders are not zones). A zone already in the queue is not added again.* |  |



## Run tab - options

When the window is too short for every option, the option grid scrolls (the lists and the footer stay on screen). The picture here is the grid as it opens; the next section's picture is the same grid scrolled down. Every tick-box is also a console switch, and `ogre ic options` lists them all.

[![Run tab - options](../assets/ic/run-options.png)](../assets/ic/run-options.png "Click for full size")

| Control | What it does | Default |
|---|---|---|
| **Hide options / Show options** | Hides the option columns below it, or shows them again, so the Zones and Queue lists get the room. Hidden, the line says how many options are ticked and names them. View only: no option changes.<br>*Saved.* | shown |
| **Loop list** | After the last row finishes, the list starts again at row 1. It is read again before each next row, so unticking it during a list ends the list at its last row. When a whole pass only skipped zones (every zone on the list locked), the list waits until the first lockout ends instead of going round again at once. It is turned OFF automatically when a safety check stops the list: fewer than 10 free inventory slots, the group shrank, or a member is dead.<br>*A zone never starts again inside the instance it just finished. If a zone's exit did not take the group out, the list stops and says why; Stop and Run starts it where you stand. Also a console switch: `ogre ic -loop` (`=off` turns it off).* | off |
| **Ogre IM** | At the end of a zone, at most once every 30 minutes, runs the Inventory Manager (`ogre im -destroy -tse`) and the list waits for it. It runs inside the zone, before the zone-out. With Call to GH after each zone, or when the list ends after this zone with At end of list: call to guild hall, it runs in the guild hall instead, where it also uses the depot and sells (`-depot -sell`), then the group repairs. The first one is due 30 minutes after the list starts. One that comes due while you are flying or dead is skipped until the next 30 minutes. Tick After each zone to run it after every zone instead.<br>*Only for a zone that ran (not one that was skipped), and not when Stop after this zone ends the list. A zone given up after a wipe gets it wherever the group then stands. If the IM is still going after 30 minutes, the list goes on without it; while it runs inside the zone, neither time limit counts. Also a console switch: `ogre ic -im` (`=off` turns it off).* | off |
| **After each zone** | With Ogre IM: the IM runs after every zone that ran, instead of at most once every 30 minutes. Everything else is as Ogre IM: what it runs, the guild hall's depot and sell, and the list waiting for it. Flying or dead after a zone: that zone is skipped, and the IM runs after the next one.<br>*Does nothing with Ogre IM off. Unticked during a list, the 30 minutes count from the last IM. Also a console switch: `ogre ic -imAfterEachZone` (`=off` turns it off).* | off |
| **All characters in the group** | With Ogre IM: every character in the group runs the same Ogre IM as you, not only you, for a group that shares loot round robin. The list waits until all of them are done (at most 30 minutes, then it goes on and names who is still going); a character with no bot loaded to answer is not waited for.<br>*Does nothing with Ogre IM off. Also a console switch: `ogre ic -imAllGroup` (`=off` turns it off).* | off |
| **Summon Mender bot to sell** | With Ogre IM, outside a guild hall: the IM also sells to a mender bot (`-sell`). A mender bot already within 10 m is used; otherwise, when a Mechanized Platinum Repository of Reconstruction is in your bags and ready, IC uses it to summon one. The bot is targeted so the sell picks it. The sell waits (up to a minute) for the automatic repair at the bot to end, because that repair closes the bot's window.<br>*No item, item not ready, or no bot 15 seconds after the summon: the IM runs without the sell, and the log says why. Does nothing in a guild hall (it has its own merchant) or with Ogre IM off. Also a console switch: `ogre ic -summonMenderToSell` (`=off` turns it off).* | off |
| **Zone in first** | When a row starts and you are not standing in its zone, the travel system takes the whole group there (the queued variant picks the instance), and the file starts on arrival. The bots keep running on the way and fight what they meet; nobody follows anyone during the trip, each toon walks its own route (Pause the group for the trip pauses them instead). On arrival IC waits for the group (up to 2 minutes, then it names who is missing and goes on), resumes everyone and gives 8 seconds to rebuff before the file starts. If there is no route, the zone counts as failed and IC says why. Off = IC never travels: you take the group in yourself, and Run refuses to start a zone you are not standing in, with the reason in this window.<br>*Zoning in always runs the file from the top; a named # or Resume point is dropped. Zone-in gives up after 20 minutes. Also a console switch: `ogre ic -zoneIn` (`=off` turns it off).* | ON |
| **Pause the group for the trip** | With Zone in first: OgreBot is paused on the whole group while the travel system takes it to the zone, so buffs that drop at each zone line are not recast out in the world. A toon that gets attacked on the way is resumed to fight, then paused again once the fight is over. On arrival everyone is resumed. Off = the bots keep running and fight on the way.<br>*Only the trip into the zone; the call to the guild hall or home still pauses the group for its cast. Also a console switch: `ogre ic -pauseToTravelIn` (`=off` turns it off).* | OFF |
| **Avoid aggro on the way in: Zone file decides / Always / Never** | With Zone in first: whether the group keeps away from aggressive mobs while it travels to the zone. 'Zone file decides' = only when the zone file asks for it. 'Always' = every member keeps 30 m from every aggressive mob, and each walk of the trip may be up to 100 m longer for it (a zone file's own numbers are used when it has them). 'Never' = the short way, even when the zone file asks to keep off them.<br>*On foot only: a flight is not changed. With no way round, the group goes past as few mobs as it can; a zone file can ask for strict instead, and then the trip stops there and IC says why. Also a console switch: `ogre ic -avoidAggroTravelIn=always` (or `never`, `zonefile`).* | Zone file decides (zonefile) |
| **Summon merc if solo** | Once inside the zone, when nobody else is in your group (your mercenary not out either), IC summons your mercenary (`merc resume`). On a zone-in it happens as the group lands, so the mercenary gets the rebuff time too; when you start already standing in the zone, it happens as the run starts.<br>*A character with no mercenary hired just gets the game's own one-line answer. Also a console switch: `ogre ic -summonMercIfSolo` (`=off` turns it off).* | ON |
| **Reset zones first** | Only during a zone-in. It first checks the lockout table (read again from the Zone Reuse window if the bot's copy is more than 15 minutes old; if it cannot be read within 30 seconds, the zone-in goes ahead without the check). Locked and not resettable: the zone is SKIPPED and the list moves on. Otherwise it runs 'oc !c -ResetZone igw:<you> <zone>' so every member resets, then travels. Off = lockouts are not checked; the group goes into the instance it is locked to.<br>*A locked zone that cannot be reset is skipped, not failed. This option never spends a Force reset charge. Also a console switch: `ogre ic -resetZones` (`=off` turns it off).* | ON |
| **Skip dead/missing checks** | The list does NOT stop when someone has left the group or a member is dead - checked when Run starts and before each next row. The free inventory slots check (at least 10) still stops it.<br>*Without it, either one stops the list, turns Loop list off and runs the end-of-list actions. Also a console switch: `ogre ic -skipGroupChecks` (`=off` turns it off).* | off |
| **Halt at end of zone** | When a zone's steps finish cleanly, IC pauses itself inside the zone, before the exit and zone-out steps. OgreBot keeps running. The Pause button becomes Resume; pressing it runs the zone-out and the list continues. If the group leaves the zone while held, the zone counts as done and IC stays paused until Resume.<br>*A zone file's own zone-out step can do the hold instead. That way also sends an OgreConsole message and speaks '<name> IC' aloud (text-to-speech). Not applied to a failed zone. Also a console switch: `ogre ic -haltAtEnd` (`=off` turns it off).* | off |
| **Call to GH after each zone** | When a zone's steps are done (after any Halt at end of zone), the group is called to the guild hall INSTEAD of zoning out: the group's bots are paused, you run GetToGH and the rest of the group is sent the same, and the bots are resumed when everyone has landed. If the group is in a fight, the call waits for it to end first (5 minutes at most). Nothing of the zone file's exit runs; the next zone starts from the guild hall. A call that fails, or takes more than 180 seconds, ends the zone all the same (a carry-on failure, like a failed exit).<br>*When it is on, Stay until a zone is ready is not used. Also a console switch: `ogre ic -callGHAfterEachZone` (`=off` turns it off).* | off |
| **Stay until a zone is ready** | When a zone's steps are done, before the zone-out, the group waits INSIDE the zone until a zone still on the list can be run: not locked, or resettable. The zone you are in counts too: it is zoned out of, reset and run again. The lockout table is read once; when nothing is ready, it is read again when the first lockout among those zones ends. Untick it to let the group go.<br>*Not used when Call to GH after each zone is on, or when Stop after this zone is ticked (there is no next zone to wait for). Also a console switch: `ogre ic -stayInZoneUntilZoneReady` (`=off` turns it off).* | off |
| **Repair gear** | IC keeps the group's gear repaired while the list runs. In the guild hall, before the first zone, between zones and after the end of list's call to the guild hall, everyone always repairs. Anywhere else, IC asks everyone for their gear's condition between zones and after each wipe recovery, and repairs when anyone is at 50% or lower. It summons your mender bot (Mechanized Platinum Repository of Reconstruction). With no mender bot ready, the group is called to the guild hall, repairs there, and the list goes on; after a wipe that also gives the zone up. If anyone's gear breaks (0%) in a fight, the whole group is paused so it dies, and the wipe recovery takes over.<br>*The mender bot has to be in the bags of the character running IC. In the guild hall, everyone has to land within 10 meters of a mender. If gear is still at 50% or lower after a repair in the guild hall, or the call there fails, IC pauses and says who; repair, then press Resume. The condition is that of the primary weapon or the chest piece, whichever is lower, read on every death and when IC asks. A group paused for broken gear gets its bots back after 3 minutes if it is still standing. Only for IC runs. Also a console switch: `ogre ic -repairGear=off` (`-repairGear` turns it on).* | on |
| **Go on after a failed zone** | For a list nobody is watching, such as overnight. When a zone fails (a step fails, a fight file gives up, or Max time without a named kill runs out), the list does not stop. If everyone is alive and in the zone, the group evacuates (a class evac, or a Totem of Escape when no class evac is ready) and the zone starts again, leaving out what is already done. That happens once a zone. Otherwise, or when the evacuation does not work, or the zone fails again, the zone is given up: everyone is revived, the After a lost zone choice runs, and the list moves on. A zone that failed on the way in gets the same give-up. Each zone given up shows red in the queue and is said in the log and on the console. When the list ends, the zones it gave up are listed again.<br>*Off, a failed zone stops the list and leaves the group there so it can be looked at. After Max time without a named kill there is no second try. A fight past Max time for one fight has its own one start over, with or without this option. If 3 zones in a row are given up, the list stops and the end-of-list actions run. A zone that runs a script is never given up while its script still runs. Also a console switch: `ogre ic -goOnAfterFailure` (`=off` turns it off).* | off |
| **After a lost zone: Call to guild hall / Call to home / nothing** | When a zone is given up, because all its wipe-recovery tries are used or because it failed with Go on after a failed zone ticked: everyone is revived first (up to 60 seconds), then this runs. 'Call to guild hall' = go to the guild hall (GetToGH), up to 180 seconds. Anyone still in the old zone is told again every 30 seconds. 'Call to home' = cast Call to Home, up to 90 seconds. 'nothing' = revive only. The list then moves on to the next row.<br>*A zone file with its own after-wipe list replaces this completely. Also a console switch: `ogre ic -afterWipe=callgh` (or `callhome`, `none`).* | Call to guild hall (callgh) |
| **Skip the boss** | A named that the zone file marks as the boss is not fought. It ends as 'skipped - Do NOT Kill Boss is on'.<br>*Only affects nameds the zone file marks as the boss. Also a console switch: `ogre ic -skipBoss` (`=off` turns it off).* | off |
| **Skip shinies** | No shiny is looted at all: every shinies step of the zone file ends at once as 'skipped - the Skip shinies option is on', and the group's OgreBot **Do NOT loot shinies** box (Loot tab) is ticked for the run, so the shinies the trash drops are left too.<br>*Wins over whatever the zone file says about no-trade shinies, and over the setup list's row that unticks Do NOT loot shinies: the box is ticked after the list, at every zone start, and at once when you tick Skip shinies during a run. The profile reload at the run's end puts each character's own box back. Also a console switch: `ogre ic -skipShinies` (`=off` turns it off).* | off |
| **Hand out no-trade shinies** | A no-trade shiny (the saddle and bone pieces, for example) goes to a character who still needs it for their collection. The game opens these only for whoever clicks them, so your character opens it first and takes it if it is missing from its own collection. If not, IC asks the group who still needs it and sends them to the shiny one at a time: each one opens it, takes it or leaves it for the next, and goes back to where it stood. The zone's steps wait meanwhile. When nobody needs it, your character takes it.<br>*The other characters have to be running Ogre with OgreBot open and not paused, and be in the zone. A character counts as having a piece when the game says it is collected already, or when one is in its bags or bank. A fight that breaks in is waited out and the same character is sent again. If somebody needs it and nobody can get to it, the shiny is left standing and the Console says why - or, with Pause for no-trade shinies ticked, IC pauses for you. At the start of a run the game's own Auto Loot Mode (Group Options) is set to None on every character whose OgreBot loots everything from its Free For All windows, because on Greed or Accept the game takes the piece before anyone can decide. Not used when you are alone, or in a zone run by a script. Also a console switch: `ogre ic -handOutNoTradeShinies=off` (`-handOutNoTradeShinies` turns it on).* | on |
| **Pause for no-trade shinies** | For the whole IC run, whenever the auto-loot harvests a shiny whose loot window holds a no-trade item, that item is NOT looted: the rest of the window is taken, the no-trade item is left in it with the window open for you, and IC pauses itself (the group keeps playing), with a console message and a '<name> shiny' text-to-speech. Take the item, then press Resume. Only shinies: corpses and chests loot as your settings say.<br>*With Hand out no-trade shinies ticked too, a piece somebody in the group still needs is handed out first, and IC pauses only for one it could not hand out. A zone file that sets its own no-trade rule on the step overrides this option. Also a console switch: `ogre ic -pauseForNoTradeShinies` (`=off` turns it off).* | off |
| **Do not loot no-trade boss chest** | When the step for a named the zone file marks as the boss begins (before the kill), your Leader Only loot is set to take tradable items and Smart Loot only (not loot everything, no distribution, not in combat); your loot options are put back after the loot step. A Leader Only loot window that still holds a no-trade item is left open for you, with a console message and a '<name> boss chest' text-to-speech, and IC waits until it is gone.<br>*Free For All windows are not touched - each character's own loot options take them. Non-boss chests loot no-trade items as usual unless the zone file says otherwise. The zone file's own no-trade rule overrides this. Also a console switch: `ogre ic -doNotLootNoTradeBossChest` (`=off` turns it off).* | off |



## Run tab - more options (scroll down)

[![Run tab - more options (scroll down)](../assets/ic/run-options-more.png)](../assets/ic/run-options-more.png "Click for full size")

| Control | What it does | Default |
|---|---|---|
| **Call to guild hall** | When the list ends, pauses the group's bots and runs the go-to-guild-hall command (GetToGH) for you. It also sends 'oc !ci -GetToGH igwbn:<you>' so the rest of the group does the same. A fight is waited out first (5 minutes at most). Waits up to 180 seconds for the call, then moves on.<br>*Ticking it unticks Call to home (only one can be on). Runs only when the list completes or a safety check stops it: NOT after a failed zone, NOT after End, NOT when a row could not start. Also a console switch: `ogre ic -callGH` (`=off` turns it off).* | off |
| **Call to home** | When the list ends, pauses the group's bots and casts Call to Home for you and the group through a console command. Done when a zone change is seen, or after 90 seconds.<br>*Either/or with Call to guild hall. Same end-of-list triggers. Also a console switch: `ogre ic -callHome` (`=off` turns it off).* | off |
| **Camp out** | After any call to the guild hall or home, camps the whole group: the rest of the group is sent a camp-to-desktop first, then this character camps to the login screen. Each client closes once its character has left the world. If this character's camp is still busy after 120 seconds, or the character is still in the world afterwards, the camp counts as failed.<br>*Same end-of-list triggers as Call to guild hall. The others' camp is their own, with its own retry. Also a console switch: `ogre ic -campAtEnd` (`=off` turns it off).* | off |
| **Exit even if the camp fails** | Only with Camp out on. If this character's camp failed, runs 'exit' and closes the client with the character still in the world, with a loud warning in the log. The rest of the group is also sent an exit with a 90-second countdown along with its camp, so a client whose camp failed is closed too (one whose camp worked is gone by then).<br>*Does nothing without Camp out. Also a console switch: `ogre ic -exitIfCampFails` (`=off` turns it off).* | off |
| **IC File Option 1 / 2 / 3** | Three tick-boxes for the zone file you run: the zone file decides what each one means and reads it (`ISXOgreEQ2.IC.FileOption[n]` in a script, `{{ic.options.fileOption1}}` in the file). Each box shows the name the zone file gives it (its `fileOptions`, or what its running script set with `ISXOgreEQ2.IC:SetFileOptionLabel`), else 'IC File Option 1', 2 or 3. Saved.<br>*The names follow the zone that is running, else the file selected in the Zones list. A zone file that does not use them ignores them. Also console switches: `ogre ic -fileOption1` (2, 3; `=off` turns one off).* | off |
| **IC File Args** | Text for the zone file to read (`ISXOgreEQ2.IC.FileArgs` in a script, `{{ic.options.fileArgs}}` in the file). It is sent and saved when you press Enter or leave the box, not on every key.<br>*Also a console switch: `ogre ic -fileArgs=<text>`.* | empty |



## Run tab - bottom row

[![Run tab - bottom row](../assets/ic/run-footer.png)](../assets/ic/run-footer.png "Click for full size")

| Control | What it does | Default |
|---|---|---|
| **named #** | Type which named you are on (1, 2, 3...) and press Enter, or just press Run. Only works for the queue row whose zone you are standing in: that row's next run starts at that named's lead-in (its walk and pre-fight steps). The row shows 'start at step N (named X)'. Used once. 1 or blank = from the top. If you are not in a queued zone, it is ignored with a warning.<br>*The box empties once it is used. A file with no such named is refused.* | blank |
| **Stop after this zone** | Shown only while a list runs. The zone you are in finishes as always (its steps, then Halt at end of zone or Call to GH after each zone), then the list stops as if that were its last row - no Ogre IM, no loop wait, no next zone, no Stay until a zone is ready - and the end-of-list actions run. Untick it to carry on.<br>*Run clears it, and so does the list stopping. Not saved. A failed zone still stops the list without the end-of-list actions. Also a console switch: `ogre ic -stopAfterZone` (`=off` turns it off).* | off |
| **Pause / Resume** | Turns IC's own pause on or off. While paused, IC does nothing: no zone steps advance, the zone-in stops, and the list waits. Actions already started keep going. OgreBot's pause is NOT touched. Also releases a Halt at end of zone hold.<br>*The window keeps updating while IC is paused (for example when OgreBot is paused or resumed). Run also clears the pause.* | running |
| **Resume** | Only shown when you stand in a queued zone whose last run failed or was stopped before its end. That row restarts at the step where it stopped - for a named, at the walk that leads to it - then Run fires.<br>*The stop point is not saved to disk.* | hidden |
| **Run** | Starts the list. It starts at the queue row for the zone you are standing in, otherwise row 1, never the highlighted row. It clears IC's pause, checks the row's choices against the zone file again, and runs the safety checks (at least 10 free slots, nobody dead). Each row then runs in turn: zone-in, apply startup options, zone steps, exit.<br>*Greyed out while running, while the end-of-list actions of the last list are still going (press End to cancel them first), with an empty queue, or if OgreBot is not loaded with a profile. Refuses right after a zone-in while the bot is still learning what is around it. A failed zone stops the list and IC stays in the zone, unless Go on after a failed zone is ticked.* |  |
| **End** | Stops the run where it stands and clears IC's pause. A list waiting for its next zone (a loop list waiting for a lockout, Ogre IM after a zone) is stopped there too. The current step is cancelled, exit steps do NOT run, and the list stops. The stop step is remembered for Resume, and the startup options are reverted. During a zone-in, IC's travel route is stopped and the group stays put. End-of-list actions are not triggered. For a zone run by a LavishScript (.iss) file, IC stops following it but the script itself keeps running. While the end-of-list actions are running, End cancels them: nothing that has not started yet runs (no camp, no exit), and an unfinished camp is stopped so the client is not closed. A trip to the guild hall or a Call to Home already under way finishes on its own, and the group stays paused - resume OgreBot when you are ready. The console says what was left behind.<br>*Greyed out only when nothing is running, no list is waiting for its next zone, and no end-of-list action is running. If the game had already begun the /camp countdown, the camp can still take the character to the login screen; the client stays open.* |  |



## Startup Options tab

[![Startup Options tab](../assets/ic/startup.png)](../assets/ic/startup.png "Click for full size")

| Control | What it does | Default |
|---|---|---|
| **Add defaults** | Appends the 22 shipped default rows to your list. Existing rows are kept, so pressing twice gives duplicates.<br>*The very first time (before any IC settings are saved) the list starts with the defaults.* |  |
| **Reset to defaults** | Replaces your whole list with the shipped defaults. The 'Reload profile when the run ends' checkbox is left as is.<br>*No confirmation.* |  |
| **Clear** | Empties the startup list. It stays empty; the defaults are not added back.<br>*No confirmation.* |  |
| **Startup row (click)** | Highlights the row. Display only; you need it before a right-click remove. |  |
| **Checkbox** | Enables or disables the row without deleting it. A disabled row is struck through and never runs. | enabled |
| **S / D / G** | Turns on or off whether the row runs when solo, duo or grouped. Players are counted and mercenaries are not: 1 = solo, 2 = duo, 3+ = group. The mode you are in right now is ringed. You cannot turn off the last lit letter (a warning is shown). | S, D and G all on for a new row |
| **Drag a row** | Press a row (not its tick box or S/D/G chips) and drag it up or down to reorder; the drag starts once the mouse moves a few pixels. It is a move, not a swap. Order matters because rows run top to bottom. |  |
| **Right-click a row** | Deletes the row, but only if it is the highlighted one.<br>*Here the window itself does the check; for the queue the bot does it.* |  |
| **a console command, e.g. oc !ci -ChangeOgreBotUIOption igw:${Me.Name} checkbox_settings_loot TRUE** | The command for a new row. It is run exactly as written, as a console command, at the start of every zone.<br>*${Me.Name} is expanded when the row runs.* | empty |
| **label (optional)** | An optional display name for the new row. If blank, the command itself is shown. | empty |
| **Add** | Adds the typed command as a new row: enabled, runs in solo, duo and group. Refused if the command is blank.<br>*Clears both boxes after adding.* |  |
| **Reload profile when the run ends (start fresh)** | This is how startup options are undone. When a zone run ends for any reason (completed, failed, stopped, skipped) and startup rows were applied, IC reloads your OgreBot profile. If you were not solo, it also sends 'oc !ci -LoadProfile igwbn:<you> Use_UI' so every member reloads its own profile. This also throws away any change you made by hand mid-run.<br>*Skipped if the list is empty or the run ended before the rows went out.* | ON |



## Settings tab

[![Settings tab](../assets/ic/settings.png)](../assets/ic/settings.png "Click for full size")

| Control | What it does | Default |
|---|---|---|
| **Max time for one fight (seconds) + Set** | A safety limit on one fight, from the first group member in combat until nobody is. A fight that lasts longer is left like a wipe: the group evacuates (a second time if anyone is still in combat after the first, then everyone pauses, so nobody heals, until the fight drops), is revived, rests a minute, and the zone starts over without what is done. That happens once a zone: a second fight past the limit gives the zone up and the list moves on, whatever Go on after a failed zone says. 0 = no limit. Text that is not a number changes nothing; a number below 0 is set to 1, and a fraction is rounded up to whole seconds.<br>*Saved with the other IC settings (panel.json), so it survives a reload. A zone file's fightLimitMs, or a named step's own fightLimitMs, replaces it there. Still held in combat after 10 minutes paused: with everyone alive the zone is given up and the group zones out from where the evac left it (an exit within 30 m, never walked to); otherwise IC stops there with the group paused. Time IC spends paused does not count. Replaced Max wait per zone on 2026-12-20. Console: `ogre ic -fightLimit=<seconds>`.* | 3600 (60 minutes) |
| **Max time without a named kill (seconds) + Set** | A safety limit on a zone that has stopped getting anywhere. It counts all the time, fights included, from the zone's start, the last named killed (wherever it died), or a start over, and is checked only when nobody in the group is in combat. Past it the zone fails, with no second try: the list stops there, or with Go on after a failed zone the zone is given up and the list moves on. A named found already dead does not count. 0 = no limit. Text that is not a number changes nothing; a number below 0 is set to 1, and a fraction is rounded up to whole seconds. Applies to normal zone files and to zones run by a LavishScript (.iss) file, which count from their start.<br>*Saved with the other IC settings (panel.json), so it survives a reload. A zone file's namedKillLimitMs replaces it there. Time IC spends paused or halted, staying in a finished zone, or in the zone's Ogre IM does not count. Replaced Max wait per zone on 2026-12-20. Console: `ogre ic -namedKillLimit=<seconds>`.* | 3600 (60 minutes) |
| **Refresh** | Marks the bot's copy of the lockout table as out of date. It does NOT read it now: the table is re-read from the Zone Reuse window the next time a zone-in needs it.<br>*The status shows 'stale' until then.* |  |



## Recovery tab

[![Recovery tab](../assets/ic/recovery.png)](../assets/ic/recovery.png "Click for full size")

| Control | What it does | Default |
|---|---|---|
| **Retry an expired (0.0) instance** | For when the game throws the group out as it zones in, with "This instance will expire in 0.0 seconds". The zone does not start: once everyone has finished zoning and is back in the group, the Instance Controller zones in again, up to 3 times in all. After that, or if someone is not back within 5 minutes, it is a failed zone. Off: the first time is a failed zone.<br>*Saved with the other IC settings (panel.json). The zone is not reset again: a new instance is made when the group goes back in. With Skip group member dead/missing checks ticked it does not wait for someone who left the group. Console: `ogre ic -retryExpiredZone`.* | on |
| **Log back in from character select** | While a list runs: a toon of the run that has been at character select or the login screen for 10 seconds is logged back in, and its bot loaded. It keeps trying for up to 10 minutes, since the old character can take a minute or two to leave the game.<br>*Covers the toon running IC too. Off while IC is paused. Console: `ogre ic -recoverCharSelect`.* | on |
| **Game profile** | The InnerSpace game and profile a client is started with. Pick the one you start your clients with. The two options below do nothing until one is picked.<br>*The list is InnerSpace's own (its game configuration), the same one the auto-login window offers. Console: `ogre ic -recoveryProfile "<game>/<profile>"`, or `none`.* | none |
| **Relaunch a closed client** | While a list runs: a client of the run that crashed or was closed is started again in its own slot, and its toon logged in. Usually it is back in about a minute, still in the group.<br>*One client starts at a time on a PC, however many lists are running. A toon is brought back at most 3 times an hour. A client you close yourself is started again too: pause IC first. Console: `ogre ic -relaunchClosed`.* | on, once a game profile is picked |
| **Restart a frozen client** | While a list runs: a client of the run that crashed with the game's "Fatal Error" box up is ended and started again within a minute. So is one that has not answered for 2 minutes and that Windows says is not responding (5 minutes if it stopped while zoning), and one whose zone load has lasted 5 minutes.<br>*Console: `ogre ic -restartFrozen`.* | on, once a game profile is picked |
| **Wait for someone at most (minutes) + Set** | How long the group holds for a lost toon. It finishes its fight and stays where it is, with the bots running. Once everyone is back, the Startup Options are sent again and the zone goes on where it was. If the time runs out, or the toon cannot be brought back, the list stops and its end of list options run.<br>*1 to 120. Text that is not a number changes nothing. Console: `ogre ic -recoveryWait=<minutes>`.* | 15 |



## What the window shows

- Root dropdown: the root name plus its file count, e.g. "custom (4)".
- Breadcrumb: <root> or <root> / <folder>.
- Zones list header: "Zones (shown of total loaded)".
- Zones list folder rows: ▸ name, then the number of files under it.
- Zones list file rows: the zone name (or path) plus chips - one per variant (e.g. [Solo], [Heroic]) or "no variants"; a difficulty chip (a range "1-80" or choices "normal/expert"); ".iss" when the file hands the run to a LavishScript file. Hover shows the zone name and root/path.
- Zones list empty messages tell apart: "no zone files loaded", "this root is empty - try custom (4)", "nothing in this folder matches", "nothing matches the filter".
- Queue header: "Queue (n)".
- Queue rows: label (zone name + variant), and grey sub-text - "diff X" when a difficulty is set; "start at step N (named 3)" when a start point is set; otherwise "stopped at step N (stepId)" when there is a Resume point. While a list runs, a ▶ marks the row it is on.
- Add-bar text: "Double-click a zone to queue it", or "<zone> as [Heroic]", or "<zone> — double-click to choose a variant".
- Status line (the first that applies is shown): 1. orange "HELD inside the zone" - zone - press Resume to zone out; 2. orange "Instance Controller is PAUSED"; 3. while running: bold state (zoning in / launching / running), the zone or zone-in destination and current travel hop, "list r/t (loop)", the phase (enter / steps / wipe / exit) with "(wipe recovery w of max[, given up])", "/ stepId", and a note; 4. orange "END OF LIST - <call to guild hall | call to home | camp | exit> in progress"; 5. "completed <zone> - note", orange "completed with failures <zone> - N step(s) did not do their job" (for example a named never spawned), red "failed <zone> - note", or orange "stopped <zone> - note" (ended by End, the X or ogre end ic); 6. red "OgreBot is not loaded - IC drives its verbs, so it needs a profile open"; 7. otherwise "N zone(s) loaded". A skipped zone shows as "completed" with the skip reason.
- Shrunk strip: a shorter version of the same status, e.g. "IC idle - N zone(s)".
- Startup Options rows: checkbox, label, grey monospace command, and S/D/G chips (lit = runs in that mode, ringed = your current mode).
- Startup Options status: "E of T enabled · K would run now (solo|duo|group)".
- Settings - Lock table: green "fresh - N row(s)" (read in the last 15 minutes and not marked out of date), or orange "stale", plus "a refresh is armed" while a re-read is waiting.
- Settings - Content roots: default = Scripts/Ogre/EQ2/IC/default, custom = Scripts/OgreSave/EQ2/IC/custom.
- Settings - Pause: Instance Controller and OgreBot, each "running" or orange "PAUSED".

## Good to know

- Closing the IC window ends the running list, exactly like pressing End. It does not just hide the window.
- Run starts at the queue row for the zone you are standing in, otherwise at row 1. The highlighted row does not decide where Run starts.
- Pausing IC does not pause OgreBot, and pausing OgreBot does not stop IC. A paused OgreBot with IC running is the normal way to move through a zone.
- The Difficulty setting is saved on the row but a run does not use it yet.
- When the window is short, the options scroll: scroll them down for At end of list and Zone file.
- A failed zone stops the list and leaves the group in that zone so it can be looked at. No end-of-list action (guild hall, home, camp) runs. Go on after a failed zone changes that, for a list nobody is watching.
- A zone lost to a wipe is different: everyone is revived, the After a lost zone choice runs, and the list moves on.
- A fight only a few are still standing in counts as a wipe: in a group of 5 or 6 with 2 or fewer alive, or a group of 3 or 4 with one alive, and every one of them in combat, IC pauses their OgreBot so the wipe recovery can start. They get OgreBot back when the recovery starts, when the fight around them ends, after 60 seconds, or when the run ends. A group of 2 is never paused.
- End-of-list actions run only when the list completes or a safety check stops it (fewer than 10 free bag slots, someone left the group, or someone is dead). Never after End.
- End cancels the end-of-list actions while they run. Anything not yet started never runs and an unfinished camp is stopped (the client is not closed); a trip to the guild hall or a Call to Home already under way finishes on its own. Closing the window does not cancel them.
- Camp out camps the whole group, not just the IC character.
- Zoning in always runs the zone file from the top. A named # or Resume point only applies when you are already standing in that zone.
- Reload profile when the run ends (on by default) reloads the profile of every group member at the end of each zone. It also throws away any change you made by hand during the run.
- The search text is not saved.
- All IC settings (including the two time limits), the queue and the startup list live in one file, Scripts/OgreSave/EQ2/IC/panel.json, shared by every character on the PC. Each session loads it once and overwrites it on every change.
- Refresh (Zone lockouts) does not read the lockout table straight away. It is re-read the next time a zone-in needs it.
- Add defaults appends the shipped rows again, so pressing it twice gives duplicates. Reset to defaults and both Clear buttons ask no confirmation.

