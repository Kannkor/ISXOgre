<div class="ogre-beta" markdown>
**OgreBot is in beta testing.** Looking for OgreBot Classic? [Click here](../../../index.md).
</div>

# API reference

Every member, method, command and event a script or a user can reach, one row each: what it is for, its arguments, and an example taken from real code.

- **OgreBotAPI** - `${OgreBotAPI}` and its sub-objects: what a script asks the bot and tells it to do.
- **ISXOgreEQ2** - `${ISXOgreEQ2}`: the windows, tools and engines of the EQ2 adapter.
- **ISXOgreX** - `${ISXOgreX}`: the core - console, UI, options, patcher.

**Reading a row.** A member is read as `${Object.Member}` and may take `[arguments]`; a method is a line of its own, `Object:Method[arguments]` - to read a result, use a member. An argument shown `name=value` is optional and `value` is its default.

**The for-who.** A first argument `fw` is the [for-who](ogrebotapi/ForWho.md): the call runs only when this character is one it names. A script's call never reaches another session - to make other characters act, send the console command with `oc !c` (see [Commands](commands/index.md)).

**What is not here.** `${Me}`, `${Target}`, `${Zone}`, `${Group[1]}` and the like in the examples are ISXEQ2's own objects, not the bot's. The examples are LavishScript, the InnerSpace script language; `wait 10` waits one second. New to it? Start with [Your first script](../script-basics.md).

**For an AI assistant.** Point it at [https://kannkor.github.io/ISXOgre/EQ2/bot/llms-api.txt](https://kannkor.github.io/ISXOgre/EQ2/bot/llms-api.txt): this whole reference as plain text, one entry per member, method, command and event, with no tables or links. That file says how to read an entry and lists the rest: everything in one file, or pieces of up to 100 KB.

## OgreBotAPI

- [OgreBotAPI](ogrebotapi/OgreBotAPI.md)
- [OgreBotAPI.Abilities](ogrebotapi/Abilities.md)
- [OgreBotAPI.Access](ogrebotapi/Access.md)
- [OgreBotAPI.Actors](ogrebotapi/Actors.md)
- [OgreBotAPI.Assist](ogrebotapi/Assist.md)
- [OgreBotAPI.AutoHunt](ogrebotapi/AutoHunt.md)
- [OgreBotAPI.AutoTarget](ogrebotapi/AutoTarget.md)
- [OgreBotAPI.Bot](ogrebotapi/Bot.md)
- [OgreBotAPI.CampSpot](ogrebotapi/CampSpot.md)
- [OgreBotAPI.CastStack](ogrebotapi/CastStack.md)
- [OgreBotAPI.CastStack.Entry](ogrebotapi/CastStack.Entry.md)
- [OgreBotAPI.Client](ogrebotapi/Client.md)
- [OgreBotAPI.Combat](ogrebotapi/Combat.md)
- [OgreBotAPI.Comms](ogrebotapi/Comms.md)
- [OgreBotAPI.Comms.GroupQuery](ogrebotapi/Comms.GroupQuery.md)
- [OgreBotAPI.Consumables](ogrebotapi/Consumables.md)
- [OgreBotAPI.Craft](ogrebotapi/Craft.md)
- [OgreBotAPI.Cures](ogrebotapi/Cures.md)
- [OgreBotAPI.Debug](ogrebotapi/Debug.md)
- [OgreBotAPI.Encounter](ogrebotapi/Encounter.md)
- [OgreBotAPI.Events](ogrebotapi/Events.md)
- [OgreBotAPI.ForWho](ogrebotapi/ForWho.md)
- [OgreBotAPI.HOs](ogrebotapi/HOs.md)
- [OgreBotAPI.IM](ogrebotapi/IM.md)
- [OgreBotAPI.Inventory](ogrebotapi/Inventory.md)
- [OgreBotAPI.Loot](ogrebotapi/Loot.md)
- [OgreBotAPI.Merchant](ogrebotapi/Merchant.md)
- [OgreBotAPI.Movement](ogrebotapi/Movement.md)
- [OgreBotAPI.Options](ogrebotapi/Options.md)
- [OgreBotAPI.Overseer](ogrebotapi/Overseer.md)
- [OgreBotAPI.Paths](ogrebotapi/Paths.md)
- [OgreBotAPI.Pet](ogrebotapi/Pet.md)
- [OgreBotAPI.POI](ogrebotapi/POI.md)
- [OgreBotAPI.Position](ogrebotapi/Position.md)
- [OgreBotAPI.Quest](ogrebotapi/Quest.md)
- [OgreBotAPI.Roster](ogrebotapi/Roster.md)
- [OgreBotAPI.Session](ogrebotapi/Session.md)
- [OgreBotAPI.TempAdorns](ogrebotapi/TempAdorns.md)
- [OgreBotAPI.Travel](ogrebotapi/Travel.md)
- [OgreBotAPI.Util](ogrebotapi/Util.md)
- [OgreBotAPI.Vars](ogrebotapi/Vars.md)
- [OgreBotAPI.Windows](ogrebotapi/Windows.md)
- [OgreBotAPI.Zone](ogrebotapi/Zone.md)

## ISXOgreX

- [ISXOgreX](isxogrex.md)

## ISXOgreEQ2

- [ISXOgreEQ2](isxogreeq2/ISXOgreEQ2.md)
- [ISXOgreEQ2.AbilityDetails](isxogreeq2/AbilityDetails.md)
- [ISXOgreEQ2.AbilityEfficiency](isxogreeq2/AbilityEfficiency.md)
- [ISXOgreEQ2.AbilityUpgrades](isxogreeq2/AbilityUpgrades.md)
- [ISXOgreEQ2.Analysis](isxogreeq2/Analysis.md)
- [ISXOgreEQ2.AntiAfk](isxogreeq2/AntiAfk.md)
- [ISXOgreEQ2.Auth](isxogreeq2/Auth.md)
- [ISXOgreEQ2.AutoLogin](isxogreeq2/AutoLogin.md)
- [ISXOgreEQ2.BgRender](isxogreeq2/BgRender.md)
- [ISXOgreEQ2.Chat](isxogreeq2/Chat.md)
- [ISXOgreEQ2.ChatCmd](isxogreeq2/ChatCmd.md)
- [ISXOgreEQ2.Class](isxogreeq2/Class.md)
- [ISXOgreEQ2.Codex](isxogreeq2/Codex.md)
- [ISXOgreEQ2.Collection](isxogreeq2/Collection.md)
- [ISXOgreEQ2.Commands](isxogreeq2/Commands.md)
- [ISXOgreEQ2.ContentBuilder](isxogreeq2/ContentBuilder.md)
- [ISXOgreEQ2.Craft](isxogreeq2/Craft.md)
- [ISXOgreEQ2.CraftGm](isxogreeq2/CraftGm.md)
- [ISXOgreEQ2.CraftingMats](isxogreeq2/CraftingMats.md)
- [ISXOgreEQ2.DepotTransfer](isxogreeq2/DepotTransfer.md)
- [ISXOgreEQ2.Det](isxogreeq2/Det.md)
- [ISXOgreEQ2.EffectTracker](isxogreeq2/EffectTracker.md)
- [ISXOgreEQ2.Encounter](isxogreeq2/Encounter.md)
- [ISXOgreEQ2.EncounterRecorder](isxogreeq2/EncounterRecorder.md)
- [ISXOgreEQ2.Events](isxogreeq2/Events.md)
- [ISXOgreEQ2.Experiment](isxogreeq2/Experiment.md)
- [ISXOgreEQ2.Export](isxogreeq2/Export.md)
- [ISXOgreEQ2.ForWhoGroups](isxogreeq2/ForWhoGroups.md)
- [ISXOgreEQ2.Game](isxogreeq2/Game.md)
- [ISXOgreEQ2.GetQuest](isxogreeq2/GetQuest.md)
- [ISXOgreEQ2.HarvestLite](isxogreeq2/HarvestLite.md)
- [ISXOgreEQ2.Heartstone](isxogreeq2/Heartstone.md)
- [ISXOgreEQ2.HideEffects](isxogreeq2/HideEffects.md)
- [ISXOgreEQ2.HUDs](isxogreeq2/HUDs.md)
- [ISXOgreEQ2.IC](isxogreeq2/IC.md)
- [ISXOgreEQ2.InvOps](isxogreeq2/InvOps.md)
- [ISXOgreEQ2.Lag](isxogreeq2/Lag.md)
- [ISXOgreEQ2.LevelTransmuting](isxogreeq2/LevelTransmuting.md)
- [ISXOgreEQ2.LootScan](isxogreeq2/LootScan.md)
- [ISXOgreEQ2.MCP](isxogreeq2/MCP.md)
- [ISXOgreEQ2.MerchantCraft](isxogreeq2/MerchantCraft.md)
- [ISXOgreEQ2.MerchantOps](isxogreeq2/MerchantOps.md)
- [ISXOgreEQ2.Migrate](isxogreeq2/Migrate.md)
- [ISXOgreEQ2.Nav](isxogreeq2/Nav.md)
- [ISXOgreEQ2.NpcCast](isxogreeq2/NpcCast.md)
- [ISXOgreEQ2.OgreBot](isxogreeq2/OgreBot.md)
- [ISXOgreEQ2.OSA](isxogreeq2/OSA.md)
- [ISXOgreEQ2.Overseer](isxogreeq2/Overseer.md)
- [ISXOgreEQ2.PackPony](isxogreeq2/PackPony.md)
- [ISXOgreEQ2.Paths](isxogreeq2/Paths.md)
- [ISXOgreEQ2.Perf](isxogreeq2/Perf.md)
- [ISXOgreEQ2.Persona](isxogreeq2/Persona.md)
- [ISXOgreEQ2.PotCb](isxogreeq2/PotCb.md)
- [ISXOgreEQ2.PulseBudget](isxogreeq2/PulseBudget.md)
- [ISXOgreEQ2.PulseProf](isxogreeq2/PulseProf.md)
- [ISXOgreEQ2.Pushover](isxogreeq2/Pushover.md)
- [ISXOgreEQ2.QuestCompare](isxogreeq2/QuestCompare.md)
- [ISXOgreEQ2.QuestHelper](isxogreeq2/QuestHelper.md)
- [ISXOgreEQ2.Queue](isxogreeq2/Queue.md)
- [ISXOgreEQ2.Quiver](isxogreeq2/Quiver.md)
- [ISXOgreEQ2.Radar](isxogreeq2/Radar.md)
- [ISXOgreEQ2.Refine](isxogreeq2/Refine.md)
- [ISXOgreEQ2.ReplenishNames](isxogreeq2/ReplenishNames.md)
- [ISXOgreEQ2.SafeFall](isxogreeq2/SafeFall.md)
- [ISXOgreEQ2.Scheduler](isxogreeq2/Scheduler.md)
- [ISXOgreEQ2.ShinyTrader](isxogreeq2/ShinyTrader.md)
- [ISXOgreEQ2.Spawn](isxogreeq2/Spawn.md)
- [ISXOgreEQ2.TagTimers](isxogreeq2/TagTimers.md)
- [ISXOgreEQ2.Targeting](isxogreeq2/Targeting.md)
- [ISXOgreEQ2.TaskRunner](isxogreeq2/TaskRunner.md)
- [ISXOgreEQ2.Tour](isxogreeq2/Tour.md)
- [ISXOgreEQ2.Travel](isxogreeq2/Travel.md)
- [ISXOgreEQ2.TravelMesh](isxogreeq2/TravelMesh.md)
- [ISXOgreEQ2.Watcher](isxogreeq2/Watcher.md)
- [ISXOgreEQ2.WindowReactions](isxogreeq2/WindowReactions.md)
- [ISXOgreEQ2.ZoneReset](isxogreeq2/ZoneReset.md)

## Commands and events

- [Commands](commands/index.md)
- [Events](events.md)
