<div class="ogre-beta" markdown>
**OgreBot is in beta testing.** Looking for OgreBot Classic? [Click here](../../index.md).
</div>

# Profile Parts

Profile Parts lets several characters share one tab's settings: you point a tab (for example the Cast Stack) at a shared file, and every character pointed at that file reads and saves that tab there. To make one from a tab you already have, choose the Tab, type a name and press Create. Click a row in the list to change which file that tab uses.

[![Profile Parts tab](../assets/ogrebot/tab-profile-parts.png)](../assets/ogrebot/tab-profile-parts.png "Click for full size")


| Option | What it does | Default |
|---|---|---|
| **Enable Profile Parts** | Master switch. On: each tab listed below loads from, and saves to, its shared file. Off: every tab uses your own profile, and the list is kept for later.<br>*Takes effect at once by reloading your profile. Save your other changes first.* | off |
| **New file name** | Name for the new shared file, without .json. | empty |
| **Create** | Creates Profiles\Shared\<name>.json holding the chosen Tab's current settings, and adds that tab to it: the tab looks the same, and now loads from and saves to the shared file. Copy that file to another PC or character, choose it in File and press Add to use it there.<br>*Choose the Tab first. Unsaved changes on that tab go into the new file. Refuses if a file with that name already exists; pick it from the File list instead.* |  |
| **Tab:** | Which part of your profile to share: every tab is listed, even one you have not saved anything on yet, plus your class tab and any other section your profile already holds. | empty |
| **File:** | Which shared file that tab should use: the files in Profiles\Shared. | empty |
| **Add AND load tab immediately** | Points the chosen tab at the chosen file and reloads your profile, so that tab now shows and saves the shared settings. A file that does not hold that tab yet first gets the tab's current settings, so the tab never loads blank. When the chosen tab is already listed, the button says Update and moves it to the chosen file.<br>*Needs Enable Profile Parts ticked to have any effect. A file that already holds the tab is not changed: its shared settings are what load.* |  |
| **Profile Parts in use** | Each shared tab and the file it uses ('from <file>.json'). Click a row to put its tab and file in the Tab and File boxes above, to change its file and press Update. Double-click a row to switch it off or on: a struck-through row ('would use') is switched off and uses your own profile. The x stops sharing that tab. | empty |



## Profile Parts

| Control | What it does |
|---|---|
| **Click a row** | Puts that row's tab and file in the Tab and File boxes and highlights the row. The button then says Update AND load tab immediately: pick another File and press it to move that tab to the other file. |
| **Double-click a row** | Switches that mapping off (the tab goes back to your own profile) or back on. The mapping is kept either way.<br>*Reloads your profile at once.* |
| **x (stop sharing this tab)** | Removes the mapping. The tab goes back to your own profile's settings, which were never changed while it was shared.<br>*Reloads your profile at once. The shared file itself is not deleted.* |



## Good to know

- Profile Parts files live in Scripts\OgreSave\EQ2\OgreBot\Profiles\Shared. Any character pointed at the same file shares that tab: a change saved by one changes it for all of them.
- Every Profile Parts change (Enable, Add, the X, a double-click) takes effect immediately by reloading your profile from its saved files. Unsaved changes on other tabs are lost, so press Save first.
- In the list, click a row to edit it above; double-click a row to switch that mapping off or back on (a struck-through row loads and saves your own profile instead). Hover a row to see this.

