# Pack Pony

<div class="ogre-beta" markdown>
**OgreBot is in beta testing.** Looking for OgreBot Classic? [Click here](../../index.md).
</div>

Pack Pony sends your Artisan's Pack Pony out to gather harvests by itself. With 'Enable Pack Pony' ticked and the bot running, the bot summons the pony, hails it and answers its questions using your choices below. If the pony offers to empty its packs, the bot accepts that first and then hails it again. The bot is paused while it does this and resumed afterwards. After a successful send-out it waits 2 hours 5 minutes before trying again, 10 minutes if the pony is still out or something failed, and 1 minute if you were busy. The three groups of boxes are the answers to the pony's three questions. Tick one box per group; ticking a box unticks the others in that group.

[![Pack Pony tab](../assets/ogrebot/tab-pack-pony.png)](../assets/ogrebot/tab-pack-pony.png "Click for full size")

| Option | What it does | Default |
|---|---|---|
| **Enable Pack Pony** | While the bot is running, it sends your pack pony out whenever the wait from the last run is over. | off |
| **In Guild Hall only** | The pony is only sent out while you are in a guild hall. | off |
| **Do not dismiss when finished** | The pony stays summoned after the run. Normally the bot dismisses it when it is done.<br>*Runs started by TaskRunner still dismiss it.* | off (the pony is dismissed) |
| **Auto pick the tier by rares when near a harvest depot** | Before it summons the pony, the bot opens every harvest depot within 11.5 m, one at a time, reads each and closes it, then sends the pony to the tier whose rare harvest you have the fewest of, counting all of those depots together. A harvest no depot holds counts as 0, and a tie goes to the higher tier. With no harvest depot in reach, or every rare at the depot's cap of 99999, your own replies below are used.<br>*Shadowed, purified and mob-dropped items are not counted, nor battle plantain and victornut, which the pony cannot bring. The harvests of each tier are in Ogre/EQ2/PackPony/packpony_tiers.json.* | off |
| **Auto pick the tier by commons when near a harvest depot** | The same as the rares box, but it counts the common harvests: the pony goes to the tier whose common harvest you have the fewest of. With both boxes ticked the rares pick, and the commons only decide between tiers the rares leave tied, or pick when every rare is at the cap. | off |
| **Conversation 1 - Option 1 (level 1-59)** | When the pony asks its first question ('I need some level ... harvests'), the bot picks reply 1. | off |
| **Conversation 1 - Option 2 (level 60-99)** | When the pony asks its first question, the bot picks reply 2. | off |
| **Conversation 1 - Option 3 (level 100+)** | When the pony asks its first question, the bot picks reply 3. This is also used when no box in this group is ticked. | off (used anyway when none is ticked) |
| **Conversation 1 - Option 4 (Special Events?)** | When the pony asks its first question, the bot picks reply 4. | off |
| **Conversation 2 - Option 1 (level 1-9 / 60-69 / 100-109)** | When the pony asks its second question ('Gather level ... harvests'), the bot picks reply 1. | off |
| **Conversation 2 - Option 2 (level 10-19 / 70-79 / 110-120)** | When the pony asks its second question, the bot picks reply 2. | off |
| **Conversation 2 - Option 3 (level 20-29 / 80-89 / 120-130)** | When the pony asks its second question, the bot picks reply 3. This is also used when no box in this group is ticked. | off (used anyway when none is ticked) |
| **Conversation 2 - Option 4 (level 30-39 / 90-95 / 131-140)** | When the pony asks its second question, the bot picks reply 4. | off |
| **Conversation 3 - Option 1 (Thalumbra / Plane of Magic / Vetrovia / Rage of Cthurath)** | When the pony asks its third question ('Gather harvests from ...'), the bot picks reply 1. | off |
| **Conversation 3 - Option 2 (Elemental Planes / Renewal of Ro / Descent to Val'Zyroth)** | When the pony asks its third question, the bot picks reply 2. This is also used when no box in this group is ticked. | off (used anyway when none is ticked) |
| **Conversation 3 - Option 3 (Luclin / Zimara)** | When the pony asks its third question, the bot picks reply 3. | off |
| **Conversation 3 - Option 4 (Scars of Destruction)** | When the pony asks its third question, the bot picks reply 4. | off |

## Good to know

- The character needs the 'Summon Artisan's Pack Pony' ability, or the run does not start.
- It never starts while you are in combat, while the bot is paused, or while another conversation window is open.
- If no box in a group is ticked, the bot uses option 3 for Conversations 1 and 2, and option 2 for Conversation 3.
- The boxes follow your earlier picks, the way the pony's questions do: Conversation 2 shows the replies the pony offers after your Conversation 1 pick (six under level 1-59, five under 60-99, four under 100+), and Conversation 3 is only asked under level 100+. Where a reply is not known (Special Events, Conversation 3 below 100) the boxes read 'placeholder' and can still be picked, in case the game adds one. A reply your path does not offer is not shown, and if it was ticked it is unticked, so that group uses its default. The options listed on this page are the ones shown for 100+ harvests, 120-130.
- The wait timers are kept only while the session runs. After a reload the bot tries again straight away.
- The harvest ranges in the box names describe what each reply meant in the old bot. The bot clicks the reply by its number (Option 1 = the first reply), so check them in game if the pony's replies change.
- With an auto pick box ticked the bot answers by the reply's words, not its number. If the pony no longer offers the words the bot expects, the run stops and names them; it does not fall back to your boxes.

