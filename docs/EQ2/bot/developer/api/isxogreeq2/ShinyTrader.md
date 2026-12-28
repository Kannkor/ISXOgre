<div class="ogre-beta" markdown>
**OgreBot is in beta testing.** Looking for OgreBot Classic? [Click here](../../../../index.md).
</div>

# ISXOgreEQ2.ShinyTrader

## Methods

### `End`

`ISXOgreEQ2.ShinyTrader:End`

Stops a run, and the walk to the trader, and closes the window (`ogre end shinytrader`, and the window's X).

```text
ISXOgreEQ2.ShinyTrader:End
```

### `Help`

`ISXOgreEQ2.ShinyTrader:Help`

Prints the `ogre shinytrader` usage lines and where to put traders of your own.

```text
ISXOgreEQ2.ShinyTrader:Help
```

### `List`

`ISXOgreEQ2.ShinyTrader:List`

Prints every trader that is loaded: the name, zone and expansion, how many of each fertilizer they take you have, and what a character must have done before the trader shows. The one for the zone you are in is marked.

```text
ISXOgreEQ2.ShinyTrader:List
```

### `Open`

`ISXOgreEQ2.ShinyTrader:Open`

Opens the Shiny Trader window (`ogre shinytrader`): this zone's trader and how far away, the fertilizer you hold, Start and Stop, and the progress of a run. It starts nothing.

```text
ISXOgreEQ2.ShinyTrader:Open
```

### `Reload`

`ISXOgreEQ2.ShinyTrader:Reload`

Reads the trader files again, the shipped ones (Scripts/Ogre/EQ2/ShinyTrader/default) and your own (Scripts/OgreSave/EQ2/ShinyTrader/custom), and prints how many are loaded. A row of yours replaces the shipped one of the same name; a run under way keeps the row it started with.

```text
ISXOgreEQ2.ShinyTrader:Reload
```

### `Start`

`ISXOgreEQ2.ShinyTrader:Start[times]`

Starts trading with the shiny trader of the zone you are in (`ogre shinytrader 25`) and opens the window, walking to the trader first when you are not beside them. It stops when the count is reached, a full set or a free bag slot runs out, the trader is not there or does not offer the reply the row names, and says which; a trade counts only when the fertilizer has left your bags.

| Parameter | Type | Default | Meaning |
|---|---|---|---|
| `times` | string |  | how many trades; `all` is every full set in your bags. Left out, it only opens the window |

```text
ISXOgreEQ2.ShinyTrader:Start[25]
```

### `Status`

`ISXOgreEQ2.ShinyTrader:Status`

Prints who you are trading with, how many trades are done and whether you are still walking to the trader; when nothing is running, how the last run ended.

```text
ISXOgreEQ2.ShinyTrader:Status
```

### `Stop`

`ISXOgreEQ2.ShinyTrader:Stop`

Stops trading, and the walk to the trader when one is under way, and prints how many trades were made. When nothing is running it says so.

```text
ISXOgreEQ2.ShinyTrader:Stop
```
