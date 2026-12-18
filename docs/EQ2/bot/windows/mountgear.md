<div class="ogre-beta" markdown>
**OgreBot is in beta testing.** Looking for OgreBot Classic? [Click here](../../index.md).
</div>

# Mount Gear

> **:bulb: In game - the ? button on this window says**
>
> Moves all the gear on your old mount onto your new one, and opens the new mount's extra barding slots first.
>
> **What you can do here**
>
> - **Take the gear off** - the mount that has the gear now. Your best trained mount is picked for you; click it to pick another.
> - **Put it on** - the mount the gear goes to. It starts on the one you have equipped.
> - **Move the gear** - checks everything first, then does it: your old mount comes out, its gear goes to your bags, your new mount comes out, its barding slots are opened and the gear goes on.
> - **Stop** - stops after the step it is on. Gear that is already off stays in your bags.
> - **Refresh** - reads your mounts and bags again.
>
> **Good to know**
>
> - You need a free bag slot for each piece (17 for a fully geared mount), and one **Extra Barding Slot** item for each extra slot the new mount is missing. They can be in your bags or your Overseer Bag, not the bank.
> - If something is missing it tells you, and nothing is moved.
> - If it is cut short, open this window again and press **Finish the move**.
> - The old mount is a guess: the game only shows a mount's gear while it is out. Check it before you start.
> - While a move runs, the bar shows how far it is and the line under it says what it is doing.
> - Closing the window stops a move that is running.
> - To skip this window, run **-MoveMountGear** with **auto** as the old mount: it moves the gear off the mount this window would pick. This window still opens to show how far it is.

**Open it:** Press the **Mount Gear** ready-made MCP button, or run `-MoveMountGear` with no mount name (`oc !c -MoveMountGear igw:${Me.Name}` opens it for your whole group, each on its own screen). To skip the window, say `auto` and it moves the gear off the mount this window would pick: `oc !c -MoveMountGear igw:${Me.Name} auto`. Or name the old mount; a part of the name is enough.

[![Mount Gear](../assets/mountgear/window.png)](../assets/mountgear/window.png "Click for full size")

## What it is for

When you get a better mount, its gear has to come off the old one and go onto the new one, piece by piece, and the new mount's extra barding slots have to be opened first. This window does all of it. Pick the two mounts, press **Move the gear** and wait.

## The two mounts

Every mount you own is in both lists, with its training rank. The best trained ones also show their potency. Type in a list to filter it.


| Control | What it does | Default |
|---|---|---|
| **Take the gear off** | The mount that has the gear on it now.<br>*It is a guess: the game only shows a mount's gear while that mount is out. Check it before you start.* | your best trained mount with the most potency, not counting the one you have equipped |
| **Put it on** | The mount the gear goes to. | the mount you have equipped |



## Moving the gear

It takes about a minute for a fully geared mount. While it runs, a bar shows how far it is (every piece off, every slot opened, every piece on), the line under it shows each step and how it ended, and the result also goes to OgreConsole. The window opens by itself whenever a move starts, with auto or a named mount too.


| Control | What it does |
|---|---|
| **Move the gear** | Checks everything, then takes the gear off the old mount, opens the new mount's extra barding slots and puts the gear on.<br>*After a move that was cut short it reads Finish the move.* |
| **Stop** | Stops the move. Gear that is already off stays in your bags, and starting again finishes it. |
| **Refresh** | Reads your mounts and bags again, and goes back to the mounts it picked. |



## What the window shows

- Extra Barding Slot items: how many are in your bags and your Overseer Bag. Each one opens one slot, and the new mount gets as many extra slots as the old one has.
- Free slots: the free slots in your bags. Every piece of gear needs one while it is off.

## Good to know

- Nothing is moved if you have too few free bag slots, too few Extra Barding Slot items, or a slot on the new mount that training has not opened yet. The window says which.
- Items in the bank or shared bank are not used. Move them to your bags first.
- Gear the new mount already wears is left alone. A piece with no free slot stays on the old mount.
- It waits while you are in combat, and stops if the fight lasts over two minutes.
- Closing the window stops a move that is running.
- With `auto`, if it cannot tell which mount is the old one, this window opens so you can pick it. If the mount it picks has no gear on, nothing is moved and it says so.

