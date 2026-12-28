<div class="ogre-beta" markdown>
**OgreBot is in beta testing.** Looking for OgreBot Classic? [Click here](../../index.md).
</div>

# Shiny Trader

> **:bulb: In game - the ? button on this window says**
>
> Trades your fertilizer for collectibles with the shiny trader of the zone you are in. If you are not next to the trader, you walk there first.
>
> **What you can do here**
>
> - **Trades** - how many. Leave it empty for every full set you hold.
> - **Start** - walks to the trader if needed, then trades.
> - **Stop** - stops the trading, and the walk.
> - **Send to MCP For Who** - with this ticked, Start and Stop go to every character your MCP For Who names, each with its own fertilizer.
>
> **Good to know**
>
> - One trade takes one of each fertilizer in the list. The one you have least of decides how many trades you can make.
> - You need a free bag slot for the collectibles.
> - Some traders only show up after you have done certain quests. If the trader is not there, the window says what you need.
> - It waits while you are in combat.
> - Closing the window stops it.
> - `ogre shinytrader 25` opens this window and starts 25 trades. `ogre shinytrader all` starts every set.
> - `ogre shinytrader list` shows every trader. You can add your own: the shipped file, `Scripts/Ogre/EQ2/ShinyTrader/default/ShinyTraders.json`, says how.

**Open it:** Type `ogre shinytrader` (or `ogre fert`). `ogre shinytrader 25` opens it and starts 25 trades, `ogre shinytrader all` starts every full set you hold. `oc !c -ShinyTrader igw:${Me.Name} all` starts your whole group, each with its own window.

[![Shiny Trader](../assets/shinytrader/window.png)](../assets/shinytrader/window.png "Click for full size")

## What it is for

Each expansion has an NPC who takes that expansion's fertilizer and gives you a random collectible for it. This window finds the one in your zone, walks you there, and hands over as many sets as you want.

## Trading

At the top is the trader for this zone and how far away that is. Under it is how many of each fertilizer you hold: one trade takes one of each. If this zone has no trader, it lists the zones that do. While it runs, a bar shows how many trades are done.


| Control | What it does | Default |
|---|---|---|
| **Trades** | How many trades to make. | empty, which is every full set you hold |
| **Start** | Walks to the trader if you are not there yet, then trades.<br>*It stops by itself when the count is reached, or when you run out of a fertilizer or free bag slots.* |  |
| **Stop** | Stops the trading, and the walk to the trader. |  |
| **Send to MCP For Who** | Start and Stop go to every character your MCP For Who names, each with its own fertilizer.<br>*The name after "now" is who that is at the moment.* | off |



## What the window shows

- Enough for N trades: the fertilizer you have least of decides it.

## Good to know

- Some traders only show up once a character has done certain quests. If the trader is not there, the window says what you need.
- A trade counts only when the fertilizer has left your bags. If the trader offers something it does not know, nothing is clicked and it says what was offered.
- It waits while you are in combat.
- Closing the window stops it.
- Your own traders go in `Scripts/OgreSave/EQ2/ShinyTrader/custom`, in a file with any name ending in .json. Copy a row from `Scripts/Ogre/EQ2/ShinyTrader/default/ShinyTraders.json`, then run `ogre shinytrader reload`. Your row replaces ours when the name is the same.

