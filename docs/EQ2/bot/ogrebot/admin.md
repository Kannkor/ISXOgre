# Admin

<div class="ogre-beta" markdown>
**OgreBot is in beta testing.** Looking for OgreBot Classic? [Click here](../../index.md).
</div>

Admin is for sharing profiles. It saves a shareable copy of your current profile, and imports profiles other people give you. The Clear Item Effect Cache button makes the bot look at your usable items again. Profile Parts, which used to be here, has its own tab.

[![Admin tab](../assets/ogrebot/tab-admin.png)](../assets/ogrebot/tab-admin.png "Click for full size")

## Administration

[![Administration](../assets/ogrebot/tab-admin-s1.png)](../assets/ogrebot/tab-admin-s1.png "Click for full size")

| Option | What it does | Default |
|---|---|---|
| **Use file name** | The file name for the shareable copy, without .json. Leave blank to use 'SingleProfile' plus your class, for example SingleProfileBerserker.<br>*No slashes or '..' allowed.* | empty |
| **Use profile name** | The profile name stored inside the shareable copy. This is the name the other person sees after importing it. Leave blank to use your class name. | empty |
| **Save Custom Profile** | Writes a shareable copy of the profile you are running to Scripts\OgreSave\EQ2\OgreBot\Profiles\Samples\<file name>.json. Your Aliases and Relay Groups are left out.<br>*Refuses if that file already exists.* |  |

## Importing Profiles

[![Importing Profiles](../assets/ogrebot/tab-admin-s2.png)](../assets/ogrebot/tab-admin-s2.png "Click for full size")

| Option | What it does | Default |
|---|---|---|
| **Refresh List** | Reads the Profiles\Import folder again and shows the files you can import in the list below.<br>*The list does not update by itself; press this after dropping in a file.* |  |
| **Import Profile** | Imports the file selected in the list below: every profile in it is added next to yours (renamed with _1, _2 if the name is taken) and not loaded. With nothing selected it says so and does nothing. |  |
| **Profiles you can import** | The .json files in Scripts\OgreSave\EQ2\OgreBot\Profiles\Import. Click a name to select it (it is highlighted), then press Import Profile. Click it again to clear the selection. | empty until you press Refresh List |
| **Clear Item Effect Cache** | Forgets everything the bot learned about what your usable items do, then examines the items on your Cast Stack again right away. Use it when an item's effect changed or was read wrong.<br>*The cache is shared by every character on this PC.* |  |

## Good to know

- Save Custom Profile never overwrites. If a file with that name already exists in Profiles\Samples, it refuses; pick another name.
- The shared copy leaves out your Aliases and Relay Groups, because those name your own characters and sessions. Everything else is included as it is right now, including tabs that come from Profile Parts.
- To import, drop the .json file into Scripts\OgreSave\EQ2\OgreBot\Profiles\Import, press Refresh List, click the file's name in the list, then press Import Profile.
- Imported profiles are added next to yours and never replace one. If the name is taken, _1, _2 and so on is added. They are not loaded; pick one from the Profiles menu.
- Clear Item Effect Cache clears one file shared by every character on this PC (Scripts\OgreSave\EQ2\OgreBot\ItemEffectDB.json).

