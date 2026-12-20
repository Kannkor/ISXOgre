<div class="ogre-beta" markdown>
**OgreBot is in beta testing.** Looking for OgreBot Classic? [Click here](../../../../index.md).
</div>

# OgreBotAPI.Pet

## Members

### `PullOutcome`

`${OgreBotAPI.Pet.PullOutcome}`

How the last pet pull this character LED ended (the group leader's answer). Empty until one has ended here.

**Returns:** string: pulled, noPuller, noEngage, mobGone, stopped, alreadyEngaged or noReply; empty when no pull has ended here.

```text
echo ${OgreBotAPI.Pet.PullOutcome}
```

### `PullRunning`

`${OgreBotAPI.Pet.PullRunning}`

TRUE while this character has a pet pull going: it is holding the mob being pulled, it is the puller sending its pet, or it is the leader running the pull.

**Returns:** bool: TRUE while a pet pull is going on this character, FALSE otherwise.

```text
if ${OgreBotAPI.Pet.PullRunning}
	echo still pulling
```

## Methods

### `Assist`

`OgreBotAPI.Pet:Assist[fw]`

Sends the game command /pet autoassist right away, which toggles your pet assisting you. There is no check that you have a pet, and nothing happens when not in the world or the for-who does not name this character.

| Parameter | Type | Default | Meaning |
|---|---|---|---|
| `fw` | for-who |  | [for-who](ForWho.md): this runs only when this character is one it names |

```text
OgreBotAPI.Pet:Assist[igw:${Me.Name}]
```

*Was (OldBot):* `OgreBotAPI:PetAssist`

### `Attack`

`OgreBotAPI.Pet:Attack[fw]`

Sends the game command /pet attack right away, so your pet attacks your current target. There is no check that you have a pet, and nothing happens when not in the world or the for-who does not name this character.

| Parameter | Type | Default | Meaning |
|---|---|---|---|
| `fw` | for-who |  | [for-who](ForWho.md): this runs only when this character is one it names |

```text
OgreBotAPI.Pet:Attack[igw:${Me.Name}]
```

*Was (OldBot):* `OgreBotAPI:PetAttack`

### `GetLost`

`OgreBotAPI.Pet:GetLost[fw]`

Sends the game command /pet getlost right away, which dismisses your pet. There is no check that you have a pet, and nothing happens when not in the world or the for-who does not name this character.

| Parameter | Type | Default | Meaning |
|---|---|---|---|
| `fw` | for-who |  | [for-who](ForWho.md): this runs only when this character is one it names |

```text
OgreBotAPI.Pet:GetLost[all]
```

*Was (OldBot):* `OgreBotAPI:PetGetLost`

### `Off`

`OgreBotAPI.Pet:Off[fw]`

Sends the game command /pet backoff right away, so your pet stops attacking. There is no check that you have a pet, and nothing happens when not in the world or the for-who does not name this character.

| Parameter | Type | Default | Meaning |
|---|---|---|---|
| `fw` | for-who |  | [for-who](ForWho.md): this runs only when this character is one it names |

```text
OgreBotAPI.Pet:Off[igw:${Me.Name}]
```

*Was (OldBot):* `OgreBotAPI:PetOff`

### `Pull`

`OgreBotAPI.Pet:Pull[fw, flags...]`

Pet pull, sent to the whole group: the group leader picks one member with a pet (the -preferred words first, fighters last, the next one if a pet fails), that member sends only its pet and backs it off every 1-2 seconds, and every member refuses every attack, pet and merc on the mob until it is within -releaseWithin metres of its camp spot. Use it only where a zone needs it; -end -actor &lt;id> -outcome stopped ends a pull.

| Parameter | Type | Default | Meaning |
|---|---|---|---|
| `fw` | for-who |  | [for-who](ForWho.md): the whole group (igw:&lt;leader>) - every member must hold the mob |
| `flags...` | string |  | -flag value pairs: -actor &lt;id> (required); -puller auto\|&lt;for-who> (auto); -preferred shaman,enchanter (for-who words tried first); -releaseWithin &lt;metres> (15, at most 200); -engageLimit &lt;seconds> (60, at most 600); -limit &lt;seconds> after the engage (60, at most 600); -pullLoc x,y,z with -moveBy nav\|campSpot (nav) and -moveLimit &lt;seconds> (30). -end -actor &lt;id> -outcome stopped ends a pull. |

```text
OgreBotAPI.Pet:Pull[igw:${Me.Name},-actor,${Target.ID},-preferred,shaman,enchanter]
```
