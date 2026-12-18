<div class="ogre-beta" markdown>
**OgreBot is in beta testing.** Looking for OgreBot Classic? [Click here](../../index.md).
</div>

# Game Features

Game Features holds things the game knows about a character that the bot cannot read for itself: whether the account may use the guild hall's Neriondalon teleporter, and the Friends & Family teleporters. The bot fills most of them in by itself, and travel uses them to plan routes. Any script can ask with ${OgreBotAPI.Roster.GameFeature[<character>,<feature>]}, even far from the guild hall.

[![Game Features tab](../assets/ogrebot/tab-game-features.png)](../assets/ogrebot/tab-game-features.png "Click for full size")


| Option | What it does | Default |
|---|---|---|
| **This character's answers** | One row per feature, for the character you are playing, with its answer (Yes, No or Not set) and who gave it: you, the game, or the account features list. Hover a row to see how it is learned. | every feature Not set |
| **Reset All** | Puts every feature of this character back to Not set. It asks first. |  |



## Game Features

| Control | What it does |
|---|---|
| **Yes / No** | Saves this character's answer for that feature at once. The chosen answer is the solid button. |
| **Reset** | Puts that feature back to Not set, for when the answer has changed, such as after an account upgrade. Shown only when the feature has an answer. |



## Good to know

- Each feature has three answers: Yes, No, and Not set. Not set means nobody has said yet, and a script reads it as Unknown, never as No.
- The bot learns by itself: clicking the Neriondalon teleporter answers No when the game refuses it and Yes when its destination window opens, and the Scars of Destruction Friends & Family row comes from the game's account features list. The row says who answered.
- Your own Yes or No is never changed by the bot. Reset puts a row back to Not set, so the bot can learn it again, for example after an account upgrade.
- Travel uses the answers: Yes is a way to go and No is not. A Neriondalon teleporter that is Not set is tried, and a refusal on the way is recorded and the trip planned again. The Friends & Family rows are only used once they say Yes.
- The answers belong to the character, not the profile: each character has its own file, Scripts\OgreSave\EQ2\GameFeatures\<server>_<character>.json. Answers travel kept before are moved here by themselves.

