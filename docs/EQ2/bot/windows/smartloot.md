<div class="ogre-beta" markdown>
**OgreBot is in beta testing.** Looking for OgreBot Classic? [Click here](../../index.md).
</div>

# SmartLoot

> **:bulb: In game - the ? button on this window says**
>
> Decides who gets each drop from a Leader Only loot window. You list the items, a cap for each, and which characters collect them.
>
> **What you can do here**
>
> - **Add items** by name, or from the loot window, your bags, or an examine window.
> - **Set a cap** per item: Never, a Limit (up to N each), or unlimited.
> - **Tick a character** to say they collect an item; the number is how many they already have.
> - **Set a Priority** (1 to 100) under a character's name. The lowest number gets an item first; everyone starts at 50.
> - **Cells show: Priority** turns the cell boxes into a priority for that one item. Blank (the greyed number) goes by the character's own Priority. Switch back to **Count** for the have-counts; a dot marks a cell with its own priority.
> - **+ Character** adds one column by name; **+ Group** and **+ Raid** add a column for everyone in your group or raid who does not have one yet (mercenaries left out). The number on the button is how many it would add.
> - **Save** writes your changes. **Revert** throws them away. Running `ogre smartloot` again while this is open changes nothing.
>
> **Good to know**
>
> - A drop goes to the lowest Priority number that collects it and is still under the cap. Equal numbers go in group or raid order.
> - An item's own priority is compared with everyone else's number for that item, their own or the item's.
> - With a cap above 1, the lowest number fills up to the cap before the next character gets any.
> - Loot Distribution has its own priority, on the OgreBot Loot Distribution tab.
> - It only runs on a Leader Only loot window, and only when the OgreBot Loot tab has both **Enable options below** (Leader Only) and **Smart Loot** ticked.
> - The x on a character column deletes that character's whole entry when you Save.

**Open it:** Type `ogre smartloot` or `ogre sl`. If the window is already open, this does nothing, and your unsaved changes stay. Scripts can use `OgreBotAPI.Loot:Config[all]` to open it and `OgreBotAPI.Loot:Config[all,close]` to close it.

[![SmartLoot](../assets/smartloot/window.png)](../assets/smartloot/window.png "Click for full size")

## What it is for

SmartLoot hands out drops from a Leader Only loot window. It decides who gets each item from per-item caps and a per-character list of what each character collects and how many they already have. This window edits that data: the caps and, for each character, a checkbox plus a have-count. When a Leader Only window opens, SmartLoot goes through the raid (or group), lowest priority number first, then lowest slot. It gives the item to the first character who collects it and is still under the cap, then adds 1 to their have-count.

## Save and Revert

[![Save and Revert](../assets/smartloot/header.png)](../assets/smartloot/header.png "Click for full size")

| Control | What it does |
|---|---|
| **Revert** | Throws away every unsaved edit and reloads the caps and the character list from disk. Items added this session and empty character columns disappear.<br>*Greyed out when there are no unsaved changes. Also use it after you fix a damaged file (see the red banner).* |
| **Save** | Saves only what changed: custom caps go to ItemLootCustomData.json, the character list goes to CharacterLootData.json, priorities go to CharacterLootPriority.json. Your edits are combined with the file as it is now, so have-counts SmartLoot added while the window was open are kept. SmartLoot then starts using the new data right away.<br>*Greyed out when there is nothing to save. If a file cannot be read, it is not saved and the changes stay unsaved.* |



## Filters (what you see)

[![Filters (what you see)](../assets/smartloot/filters.png)](../assets/smartloot/filters.png "Click for full size")

| Control | What it does | Default |
|---|---|---|
| **Filter items…** | Hides item rows whose name does not contain the text. Not case-sensitive. Display only; nothing is sent to the bot.<br>*Resets when the window is reopened.* | empty |
| **Filter characters (name, *Team:X)…** | Hides character columns. Separate terms with commas. A term is part of a name, a saved for-who team as *Team:Name, or a bare team name. A column shows if any term matches. Display only.<br>*Typing here cancels the single-column view you get by clicking a name. An unknown team shows 'no team named "X"' in the info text. Teams come from the saved for-who groups.* | empty |
| **My group only** | Toggle. Shows only the columns of characters in your current group (mercenaries excluded). When you are solo it shows just you. Display only.<br>*Highlighted when on. Info text says 'not grouped - showing you' when solo.* | off |
| **Show all** | Clears the character filter box, turns off My group only, and clears a clicked-on single column. Display only.<br>*Does not clear the item filter box.* |  |



## Adding items

[![Adding items](../assets/smartloot/additems.png)](../assets/smartloot/additems.png "Click for full size")

| Control | What it does | Default |
|---|---|---|
| **Add item by name…** | Text box for an item name. Pressing Enter does the same as Add. | empty |
| **Add** | Adds a row for the typed item name. If the item has no base or custom cap yet, it gets a custom cap of Limit 1. Nobody is marked as collecting it.<br>*The name is not checked against the game, so a typo makes a row that never matches loot. Matching is not case-sensitive. The box clears after you add.* |  |
| **From loot window** | Adds a row for every item in the open loot window, without colour codes in the names. Items with no existing cap get Limit 1.<br>*With no loot window open it adds nothing and the console shows 'add from loot window: 0 item(s)'.* |  |
| **From inventory** | Adds a row for every distinct item in your bags. Items with no existing cap get Limit 1.<br>*Can add a lot of rows at once. Does nothing when you are not in the game world. The console shows 'add from inventory: N new item(s) of M in bags'.* |  |
| **From examine** | Reads the item name from whichever EQ2 examine window is open and adds it as a row (Limit 1 if it has no cap).<br>*With no examine window open it adds nothing and the console shows 'add from examine: no examine window is open - open one (or type the name).'* |  |



## Who a change applies to, and characters

[![Who a change applies to, and characters](../assets/smartloot/scope.png)](../assets/smartloot/scope.png "Click for full size")

| Control | What it does | Default |
|---|---|---|
| **That character** | A checkbox or number edit in a cell changes only that cell's character.<br>*This choice is not saved. It resets to That character every time the window opens.* | selected (on) |
| **Whole group** | A cell checkbox or number edit is applied to every non-mercenary member of your current group, whichever column you clicked.<br>*If you are not in a group, nothing changes and the console says 'You are not in a group - nothing was changed.' Checking a box can add new columns for group members.* | off |
| **Whole raid** | Same as Whole group, but for every non-mercenary raid member.<br>*If you are not in a raid, nothing changes.* | off |
| **Everyone in the list** | A cell edit is applied to every character column the window knows. That is you, everyone in the loot file, and columns added this session.<br>*It ignores the column filters, so hidden columns are changed too.* | off |
| **Add character…** | Text box for a character name. Pressing Enter does the same as + Character. | empty |
| **+ Character** | Adds an empty column for the typed character. Nothing is marked as unsaved.<br>*An empty column is only saved once it has at least one checked item or a priority. Revert or reopen drops it. The same name in any letter case is treated as the same character.* |  |
| **+ Group** | Adds an empty column for everyone in your group who does not have one yet (mercenaries left out). The number on the button is how many it would add. Nothing is marked as unsaved.<br>*Greyed out when nobody is missing. Solo, your group is just you. Like + Character, a new column is only saved once it has at least one checked item or a priority.* |  |
| **+ Raid** | The same as + Group, for everyone in your raid.<br>*Greyed out when you are not in a raid, or when nobody is missing.* |  |
| **Sync from inventory** | For your current character only: for every item that has a base or custom cap, if you hold it (bag stacks summed plus equipped copies), your have-count is set to that number and you are marked as collecting it. Items you do not hold are left alone.<br>*This also marks you as collecting every capped item you hold, including base-list items capped at Never, and the tooltip says so. It never lowers a count for an item you no longer hold.* |  |



## The grid

[![The grid](../assets/smartloot/grid.png)](../assets/smartloot/grid.png "Click for full size")

| Control | What it does | Default |
|---|---|---|
| **Cells show: Count** | The box in each checked cell is how many of the item the character already has.<br>*A dot marks a cell with its own priority for that item. The window always opens on Count.* | selected (on) |
| **Cells show: Priority** | The box in each checked cell becomes the character's loot priority for that one item. The switch itself changes nothing. | off |
| **<character name>** | Click to show only this character's column. Click again to show all. Display only.<br>*Your own name is highlighted.* |  |
| **Priority** | The character's Smart Loot priority, 1 to 100. Of the characters who collect an item and are under its cap, the lowest number gets it first; equal numbers go in group or raid order. It counts for every item that has no number of its own for this character.<br>*Dim while it is 50. Blank counts as 50, and a number out of range becomes 1 or 100. It always changes this one character, whatever the scope row says. Loot Distribution has its own number, on the OgreBot Loot Distribution tab.* | 50 |
| **× (remove column)** | Removes the character's column. On Save it deletes their whole SmartLoot entry: every item they collect, every have-count and all their priorities.<br>*It is not a hide. There is no confirmation. Your own column comes back empty after reopen.* |  |
| **Group** | Marks every non-mercenary member of your group as collecting this item. Anyone who was not already collecting it starts with a have-count of 0.<br>*Disabled with the tooltip 'You are not in a group' when you are solo. It ignores the scope row.* |  |
| **Raid** | Marks every non-mercenary raid member as collecting this item.<br>*Only shown while you are in a raid.* |  |
| **Never** | Sets the item's cap to 0. SmartLoot will never assign it to anyone.<br>*If the base cap is already 0, the custom override is removed.* | cap comes from the custom file, else the base file, else 0 (Never) |
| **Limit** | Sets a numeric cap: each character collects up to N. It keeps the current N, or uses 1 when switching from Never or ∞. |  |
| **∞** | Sets the cap to -1 (unlimited). Every character who collects the item always qualifies.<br>*The footer calls this 'Unlimited'.* |  |
| **Number box (Limit only)** | The N for Limit. It takes effect as you type. Values below 1 become 1.<br>*A value equal to the base cap removes the custom override. If nobody collects the item and it was not added this session, its row can then disappear from the grid.* | 1 |
| **reset** | Removes the custom cap, so the shipped base cap applies again.<br>*Only shown (next to an orange 'default N') when a custom cap overrides a known base cap. If no one collects the item and it was not added this session, the row disappears (it only lives in the base list).* |  |
| **Checkbox (per character)** | Checked means the character collects this item, starting with a have-count of 0. Unchecking removes the item, its have-count and its own priority for that character. Follows the scope row.<br>*SmartLoot only considers checked characters.* | unchecked unless the ledger has an entry |
| **Number box (per character)** | How many of this item the character already has. It takes effect as you type. A negative number becomes 0. Follows the scope row.<br>*Hidden while the checkbox is off. It is ignored for characters who do not collect the item. SmartLoot adds 1 each time it gives the character this item.* | 0 |
| **Number box, on Priority (per character)** | The character's loot priority for this item only, 1 to 100. It replaces the character's own Priority for this item and is compared with everyone else's number for it. Follows the scope row.<br>*Clear it to go back to the character's own number. A typed 50 is a real 50, so a character at 10 can be put in the middle for one item. When a drop is wanted for an adornment on it, the adornment's own number counts. Unchecking the cell removes the number.* | blank: the character's own Priority, shown greyed |
| **× (remove item)** | Removes the row. It deletes the custom cap and unmarks every character from collecting the item (their have-counts and priorities for it are lost on Save).<br>*A base cap from the shipped list (ItemLootData.json) stays, because that file is never changed. No confirmation.* |  |



## What the window shows

- Title 'SmartLoot — X': X is the character this session is logged into. That column's header is highlighted and is always the first column.
- Dot and 'unsaved changes': orange means some edit is not saved yet. Save and Revert are enabled only then.
- Red banner: appears when a loot file could not be read. It reads '⚠ CharacterLootData.json (ledger) / ItemLootCustomData.json (custom caps) / CharacterLootPriority.json (priorities) is unreadable — Save is blocked from overwriting it. Fix or remove the file, then Revert.'
- Info text: 'showing X of Y characters' when any column filter is on, plus notes such as 'only Brutus (click the name again to show all)', 'not grouped - showing you', or 'no team named "X"'.
- Rows: items with a custom cap, plus every item any character collects, plus items added this session. It never shows the whole base list. Rows are sorted by name, ignoring case.
- Item column: the item name (hover for the full name), plus the Group and Raid mini buttons.
- Cap column: the segmented control shows the effective cap (custom, else base, else 0). A grey 'default' means the value comes from the base file. An orange 'default N' plus a 'reset' link means a custom value overrides base N (an unlimited base shows as ∞). Nothing extra appears for a custom-only item.
- Character cells: the checkbox means 'this character collects this item'. The number is its have-count, or on Cells show: Priority its loot priority for that item (greyed: the character's own number). On Count a dot marks a cell with its own priority.
- How SmartLoot uses it: only on a 'Leader Only' loot window, and only when both OgreBot Loot tab options 'Enable options below' (Leader Only) and 'Smart Loot' are on. It goes through the raid (or group), and looks at everyone who collects the item, or an adornment on it, whose cap is not 0, and who is under the cap (or the cap is unlimited). The lowest priority number gets it, lowest slot among equals: the number set for that item, else the character's own. Their have-count goes up by 1. An item with no cap in either file counts as Never.

## Good to know

- With a cap above 1, the character with the lowest priority number fills up to the cap before the next one gets any.
- The × on a character column deletes that character's whole SmartLoot entry when you Save: every item they collect and every have-count. It is not a hide, and there is no confirmation.
- The × on an item row unmarks every character from collecting that item. If the item is in the shipped base list, its base cap still applies.
- The scope row (That character / Whole group / Whole raid / Everyone in the list) changes who every checkbox and number edit in a cell hits. It resets to 'That character' each time the window opens. 'Everyone in the list' also changes characters hidden by the column filters.
- A group or raid edit made while you are not grouped or not in a raid changes nothing. The only message is in the console.
- The per-row Group and Raid buttons always act on your group or raid, whatever the scope row says.
- Sync from inventory only updates the character this session is logged into. It also marks you as collecting every capped item you hold, and never lowers a count for an item you no longer have.
- A newly added character column is not saved until at least one item is checked for it or its priority is set.
- An item with no cap anywhere counts as Never, so nobody gets it even if their box is checked.
- Using reset, or typing a Limit equal to the base cap, can make a row disappear if nobody collects the item.
- Messages from Add, From loot window, From inventory, From examine and group/raid edits go to the console, not the window.
- SmartLoot only hands out items when the OgreBot Loot tab has both 'Enable options below' (Leader Only) and 'Smart Loot' ticked. If they were never set they count as off; the Instance Controller ticks them for the group when it runs a zone.

## A different order for one item

![The cells showing priorities](../assets/smartloot/item-priority.png)

Set **Cells show** to **Priority** and type a number in the item's cell. It counts for that item only; a greyed number is the character's own Priority. The lowest number still goes first.

## When a loot file cannot be read

![The warning banner](../assets/smartloot/banner.png)

If a SmartLoot file on disk is damaged, a red banner names it and **Save** will not overwrite it. Fix or remove the file, then press **Revert**.

