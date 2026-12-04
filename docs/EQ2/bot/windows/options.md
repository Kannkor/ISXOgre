<div class="ogre-beta" markdown>
**OgreBot is in beta testing.** Looking for OgreBot Classic? [Click here](../../index.md).
</div>

# Ogre Options

> **:bulb: In game - the ? button on this window says**
>
> Settings for Ogre itself, shared by every character on this PC. Open it with `ogre config`.
>
> **What you can do here**
>
> - **ISXOgre Account** - your ISXOgre login. Once saved it is locked; **Edit** unlocks it and **Save** saves it. Saving it while logged out tries to log in again; logged in, the new login is used at the next load.
> - **Ogre** - the size of every window (UI scale); whether windows slide down, hide or stay where they are when the InnerSpace console covers them (the default - a window's right-click menu can give it its own); navmesh downloads (all zones, only the zones you go to, or none); and the **Session watch**: the uplink announces a session that freezes, recovers or disappears, and fires an event for uplink scripts (off by default).
> - **EQ2** - settings for EverQuest 2 only. **Background drawing**: an EverQuest 2 window that is not in front draws only once per interval (1 second unless you pick another), with an FPS limit while it is in the background. The two settings under the box apply only while it is ticked. Off by default. Save turns it on or off at once in every EverQuest 2 session on this PC.
> - **Theme** - pick a colour scheme, or change any colour. Changes show at once.
> - **Debug** - extra logging and tests for tracking down a problem, usually when Ogre's developers ask: perf log, repaint log, draw log, key trace, and three keyboard tests (no keyboard hook, B9 detector key codes, keyboard hook only while typing). All off by default. Save applies them to every game on this PC within about 5 seconds, and they stay on after a restart until you untick them. Each game's log says which are on when it loads. **Key trace** and **B9 detector key codes** write what you type to the log.
>
> **Good to know**
>
> - Nothing is kept until you press **Save**, which saves every tab. Closing undoes unsaved theme colours.
> - The UI scale, the InnerSpace console choice, the Session watch and background drawing take effect when you press Save; the Debug boxes within about 5 seconds.
> - `ogre bgrender on` or `off` changes background drawing in one session only, until it loads again.
> - `ogre config` while this window is open does nothing - what you typed stays.
> - A window you scaled yourself (right-click its title bar, then More) ignores the UI scale until you pick Scale: use default.

**Open it:** Type `ogre config` (or `ogre options` / `ogre info`) in the InnerSpace console. If it is already open, that does nothing - what you typed in it stays. It also opens by itself on the ISXOgre Account tab when your Ogre login is missing or wrong.

[![Ogre Options](../assets/options/account.png)](../assets/options/account.png "Click for full size")

## What it is for

Ogre Options holds the settings that belong to Ogre itself rather than to one character's bot: your Ogre account login, how big every window is drawn, what happens when the InnerSpace console opens over a window, the colour theme, how navmeshes are downloaded, and whether the uplink watches for frozen sessions. Everything here is shared by every session on this PC. Nothing is kept until you press Save (the Theme tab also has its own Save theme button).

## Tabs

[![Tabs](../assets/options/tabs.png)](../assets/options/tabs.png "Click for full size")

| Control | What it does | Default |
|---|---|---|
| **ISXOgre Account / Ogre / EQ2 / Theme / Debug** | Switches the page. Save saves every tab at once, not just the one you are looking at. | ISXOgre Account |



## ISXOgre Account tab

[![ISXOgre Account tab](../assets/options/account-fields.png)](../assets/options/account-fields.png "Click for full size")

| Control | What it does | Default |
|---|---|---|
| **Username** | Your ISXOgre account name - the login OgreBot checks when it loads. Locked once saved; Edit unlocks it.<br>*Saving a blank box does not erase the saved name.* | empty on a first install |
| **Password** | Your Ogre account password. If you are not logged in when you press Save, Ogre tries to log in again straight away ('Saved - logging in...'). If you are already logged in, a new password is used the next time the bot loads.<br>*Saving a blank box does not erase the saved password.* | empty on a first install |
| **Show password** | Shows the password as text instead of dots so you can check it.<br>*Display only - changes what you see, not what the bot does.* | off |
| **Edit** | A saved login comes up locked so it is not changed by accident. Edit unlocks the username and password; Save saves what you typed and locks them again. | shown only when a login is saved |



## Ogre tab

[![Ogre tab](../assets/options/ogre-scale.png)](../assets/options/ogre-scale.png "Click for full size")

| Control | What it does | Default |
|---|---|---|
| **UI scale — default for every window (right-click a window to override one)** | How big every Ogre window is drawn: 0.75, 0.9, 1 (100%), 1.1, 1.25 or 1.5. Applies to all windows as soon as you press Save. A window you scaled yourself (right-click its title bar, then More, Scale + / Scale −) keeps its own size until you pick Scale: use default on it.<br>*The list opens inside the window and pushes the setting below it down, so every size is in view.* | 1 (100%) |
| **When the InnerSpace console covers a window** | What happens to an Ogre window that the InnerSpace console covers when you open it. Slide it below the console, then put it back: it moves down out of the way and returns when the console closes. Hide it until the console closes. Leave it where it is: nothing moves.<br>*Like the UI scale, it takes effect when you press Save. This is the default for every window: a window can have its own, from its title bar's right-click menu, under More, When Console is open (Slide below, Hide or Leave in place; Use default goes back to this one).* | Slide it below the console, then put it back |
| **Navmesh downloads** | Navmeshes are the zone maps the bot uses to walk and fly. **All zones, in the background**: every zone's mesh downloads while you play, the zone you are in first. **Only the zones I go to**: a zone's mesh downloads when you enter it or a route heads there. **Off**: nothing downloads, and nav tells you when a zone has no mesh.<br>*Takes effect as soon as you press Save. It is the same setting as `ogre patch mesh all\|ondemand\|off`.* | All zones, in the background |
| **Announce sessions that freeze, recover or disappear** | Every session tells the uplink it is alive every 5 seconds. With this on, the uplink announces a session that goes silent (30 seconds, 90 while loading), comes back, or closes for any reason, and fires OgreEvent_SessionFrozen, OgreEvent_SessionRecovered and OgreEvent_SessionGone for scripts running in the uplink.<br>*Saved for the whole PC; Save also tells the uplink at once. `ogre sessions on\|off` turns it on or off until the uplink restarts.* | off |



## EQ2 tab


| Control | What it does | Default |
|---|---|---|
| **Draw the game less while it is in the background (saves CPU and GPU)** | While an EverQuest 2 window is not the one in front, it draws only once per the interval below instead of every frame. Ogre still draws every frame while it reads a game list that needs it (the Overseer, loot, zone reuse, research). Save applies it at once to every EverQuest 2 session on this PC.<br>*The two settings under it are indented to show it is their gate: they apply only while it is ticked, and they are dimmed while it is not (they can still be set ahead). `ogre bgrender on\|off` changes only the session you type it in, until that session loads again. Each session also reads the saved setting when it loads.* | off |
| **Draw in the background every** | How often a background EverQuest 2 window draws: 0.25, 0.5, 1, 2 or 5 seconds, or Never (the window stays still). | 1 second |
| **FPS limit in the background** | How many frames a second the game runs while it is in the background, drawn or not: 30, 60, 100, or No limit. Ogre's bot runs once a frame, so a lower limit saves more CPU but makes the bot react more slowly. | 100 FPS |



## Theme tab - presets

The colours of every Ogre window. Changes show at once on every open window; they are kept only when you save.

[![Theme tab - presets](../assets/options/theme-presets.png)](../assets/options/theme-presets.png "Click for full size")

| Control | What it does | Default |
|---|---|---|
| **Start from: Toxic, Ogre, Ogre Bold, Forest, Swamp, Stone, Steel Blue, Amethyst, Crimson, Amber, Nightshade, Venom** | Paints every window in that ready-made colour scheme. Any colour you change below is changed on top of the scheme you started from. The lit button is the scheme you are on; none is lit once you have changed a colour. | Toxic |



## Theme tab - colours

Each row is one colour used across all windows. Click the square to open Hue / Saturation / Lightness sliders under that row, or type a colour code (like #3f7f2b) in the box on the right.

[![Theme tab - colours](../assets/options/theme-picker.png)](../assets/options/theme-picker.png "Click for full size")

| Control | What it does |
|---|---|
| **Title bar** | The bar at the top of every window. |
| **Inset (lists, logs)** | Sunken areas such as lists, logs and the console's input box. |
| **Window body** | The main background of every window. |
| **Cards / headers** | Boxes and header strips inside a window. |
| **Inputs / rows** | Text boxes, dropdowns and list rows. |
| **Selected row** | The highlight on the row you picked in a list. |
| **Dividers** | Faint lines between sections. |
| **Borders** | Outlines around boxes and inputs. |
| **Text** | Normal text. |
| **Bright text** | Stand-out text, and the text on buttons. A light colour here gives the text on buttons and tabs a thin black outline so it stays readable. |
| **Dim text** | Labels and hints. |
| **Faint text** | The least important text, such as 'nothing here' messages. |
| **Primary button** | The main button in a window, such as Save. |
| **Button** | All other buttons. |
| **Grid buttons (MCP, For Who)** | The button grids in the Master Control Panel and the For Who picker. |
| **Focus / hover ring** | The outline on the box you are typing in or hovering over. |
| **Titles / links** | Window titles, links and the selected tab. |
| **Headings** | Section headings inside windows. |
| **Good** | Good news, such as 'Saved.' |
| **Warning** | Warnings, such as 'unsaved changes'. |
| **Bad** | Errors and problems. |
| **Colour square (opens H / S / L sliders)** | Opens sliders for that colour right under its row; the colour changes as you drag. Click the square again to close them. |
| **Colour code box (e.g. #1f9a2a)** | Type a colour code (#rgb or #rrggbb). It applies as soon as it is valid; an invalid code turns the box's border red. |



## Theme tab - saving

[![Theme tab - saving](../assets/options/theme-actions.png)](../assets/options/theme-actions.png "Click for full size")

| Control | What it does |
|---|---|
| **Save theme** | Keeps the colours you see now. The main Save button at the bottom saves them too.<br>*Other sessions on this PC pick up the new theme the next time their windows reload.* |
| **Undo changes** | Goes back to the last saved theme. |
| **saved / unsaved changes** | Tells you whether what you see has been saved. |



## Debug tab


| Control | What it does | Default |
|---|---|---|
| **Perf log** | Every 5 seconds, a line in the log with how often each game's Ogre windows were drawn and shown. | off |
| **Repaint log** | A line for every frame of Ogre's windows that was drawn: what changed, how much was repainted and why. About 5 lines a second per game, more while anything moves. | off |
| **Draw log** | Every 300 frames, a line saying Ogre's windows were drawn into the game's picture. | off |
| **Key trace** | A line for every key pressed or released, written by every game on this PC.<br>*Privacy: while a character is in the world, it writes every key typed on the PC to the log, in any program - chat, tells and passwords included. The box's hint says so.* | off |
| **No keyboard hook (B9 test)** | Ogre installs no system-wide keyboard hook in any game - a test for a keyboard-sharing program (such as Mouse without Borders) that stops sending the keyboard to another PC while an EverQuest 2 window is in front. Typing in Ogre's windows still works through the game.<br>*Read before the keyboard thread starts, so it also holds for a game started while it is on. A change unhooks or installs the hook at once.* | off |
| **B9 detector key codes** | When Ogre sees keys reach the game that its keyboard hook missed, it always writes how many. With this on, it also writes one line per key, with the key's code.<br>*Privacy: those codes are what was typed into the game (only while a character is in the world). Off, no key is noted at all.* | off |
| **Keyboard hook only while typing (B9)** | Ogre's system-wide keyboard hook is installed only while you are typing in one of Ogre's windows, and removed when you leave the field - for a keyboard-sharing program (such as Mouse without Borders) that stops sending the keyboard to another PC while an EverQuest 2 window is in front. Off, the hook is always installed, as before.<br>*"No keyboard hook" wins over it. A change applies within about 5 seconds; the hook goes in when a field gets focus and comes out once the key that left the field is released.* | off |



## Save and Close

[![Save and Close](../assets/options/footer.png)](../assets/options/footer.png "Click for full size")

| Control | What it does |
|---|---|
| **Save** | Saves every tab: your login, UI scale, the console setting, navmesh downloads, the Session watch, and the theme if you changed it. The UI scale and console setting apply right away. The text beside it shows 'Saving…', then 'Saved.', 'Saved - logging in...' or 'Save FAILED'. |
| **Close** | Closes the window without saving. Unsaved theme changes are undone. |
| **Title bar close (X)** | Same as Close. |



## What the window shows

- Every option here is for the whole PC, not one character. They live in OgreSave\Common\OgreOptions.json (UI scale, the Ogre windows choice and the Debug tab), OgreSave\Common\OgreConsole.json (the console setting), OgreSave\Common\UIState.json (the theme), OgreSave\EQ2\OgreOptions.json (the EQ2 tab) and OgreSave\patcher.json (navmesh downloads). The login is kept separately in OgreSavePrivate\Common\ISXOgre.json.
- The text to the right of Close is the result of your last Save.

## Good to know

- Nothing is kept until you press Save. Closing the window throws away unsaved changes, including theme colours you were trying out.
- Save saves every tab at once.
- A window you scaled yourself ignores the UI scale here. Right-click its title bar and pick More, then Scale: use default, to make it follow again.
- The InnerSpace console setting is about the InnerSpace console (the one you type `ogre` commands in), not OgreConsole.
- A new password is only used right away if you were not logged in. Otherwise it takes effect the next time the bot loads.
- A Debug box stays on after a restart until you untick it. Each game's log names the boxes that are on when it loads, and the console says so too when any is.

## Ogre tab

![Ogre tab](../assets/options/ogre.png)

## Theme tab

![Theme tab](../assets/options/theme.png)

