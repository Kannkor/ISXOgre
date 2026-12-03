<div class="ogre-beta" markdown>
**OgreBot is in beta testing.** Looking for OgreBot Classic? [Click here](../../../../index.md).
</div>

# OgreBotAPI.CastStack.Entry

One row of the Cast Stack (${OgreBotAPI.CastStack.Entry[row]}): every option it has, whether it is on now and in the saved profile, and Enable / Disable for that row alone.

## Members

### `AbilityID`

`${OgreBotAPI.CastStack.Entry[row].AbilityID}`

The id of the ability an ability row casts, as the Cast Stack found it for this character (its best rank).

**Returns:** int64: the ability id; 0 when this character does not have the ability; NULL for an item row, a separator line or the end of the stack.

```text
echo ${OgreBotAPI.CastStack.Entry[Assault].AbilityID}
```

### `IsEnabled`

`${OgreBotAPI.CastStack.Entry[row].IsEnabled}`

Whether the row is switched on now, unsaved changes included: what the rotation runs and the OgreBot window shows.

**Returns:** bool: TRUE when switched on, FALSE when switched off.

```text
echo ${OgreBotAPI.CastStack.Entry[Assault].IsEnabled}
```

### `IsItem`

`${OgreBotAPI.CastStack.Entry[row].IsItem}`

Whether the row uses an item rather than casting an ability.

**Returns:** bool: TRUE for an item row.

```text
echo ${OgreBotAPI.CastStack.Entry[3].IsItem}
```

### `IsSavedAsEnabled`

`${OgreBotAPI.CastStack.Entry[row].IsSavedAsEnabled}`

Whether the row is switched on in the saved profile: as it was when the profile was loaded or last saved, before any unsaved change. Use it to put a row back the way the profile has it.

**Returns:** bool: TRUE when the saved profile has it switched on, FALSE when switched off; NULL for a row added since the last Save.

```text
if ${OgreBotAPI.CastStack.Entry[Assault].IsSavedAsEnabled}
    OgreBotAPI.CastStack.Entry[Assault]:Enable[${Me.Name}]
```

### `ItemName`

`${OgreBotAPI.CastStack.Entry[row].ItemName}`

The item an item row uses.

**Returns:** string: the item's name; NULL for a row that is not an item row.

```text
echo ${OgreBotAPI.CastStack.Entry[3].ItemName}
```

### `Name`

`${OgreBotAPI.CastStack.Entry[row].Name}`

The row's name: the ability, Item:&lt;item name> for an item row, or a separator line's label.

**Returns:** string: the name; "" for the end of the stack and for a separator line with no label.

```text
echo ${OgreBotAPI.CastStack.Entry[1].Name}
```

### `Option`

`${OgreBotAPI.CastStack.Entry[row].Option[key]}`

One option of the row: any key SetEntryOption takes, so every setting the Cast Stack window has. An unknown key prints why on the console.

| Parameter | Type | Default | Meaning |
|---|---|---|---|
| `key` | string |  | The option (case-insensitive): Type, Target, Named, NamedOrEpic, RD, Tag, ETag, ATag, EType, AType, ID, DT, MAX, IE, IAE, RIE, Conc, UseSolo, UseGroup, UseRaid, disabled, RW&lt;, HP&lt;, HP>, MP&lt;, MP>, N_HP&lt;, N_HP>, Aggro&lt;, Aggro>, Fervor&lt;, Fervor>, D&lt;, D>, Sav, Sav&lt;, % and #. |

**Returns:** string: the option's value. A yes/no option is TRUE or FALSE; a number option is its number; Type, Target, the tags and the tag modes are their text. NULL when the row does not have it (a number option that is off, a blank text) or for an unknown key.

```text
echo ${OgreBotAPI.CastStack.Entry[Assault].Option[HP<]}
```

### `Row`

`${OgreBotAPI.CastStack.Entry[row].Row}`

The row's number, as the Cast Stack shows it (1 is the top row).

**Returns:** int: the row number.

```text
echo ${OgreBotAPI.CastStack.Entry[Assault].Row}
```

## Methods

### `Disable`

`OgreBotAPI.CastStack.Entry[row]:Disable[fw,silent]`

Switches this one row off (SetEntry switches every row with the name), and prints a line to OgreConsole if it changed unless silent is TRUE. It takes effect at once in the rotation and the OgreBot window, and is kept in the profile only when you Save.

| Parameter | Type | Default | Meaning |
|---|---|---|---|
| `fw` | for-who |  | [for-who](ForWho.md): this runs only when this character is one it names |
| `silent` | bool | `FALSE` | TRUE skips the OgreConsole line. |

```text
OgreBotAPI.CastStack.Entry[Assault]:Disable[igw:${Me.Name},TRUE]
```

### `Enable`

`OgreBotAPI.CastStack.Entry[row]:Enable[fw,silent]`

Switches this one row on (SetEntry switches every row with the name), and prints a line to OgreConsole if it changed unless silent is TRUE. It takes effect at once in the rotation and the OgreBot window, and is kept in the profile only when you Save.

| Parameter | Type | Default | Meaning |
|---|---|---|---|
| `fw` | for-who |  | [for-who](ForWho.md): this runs only when this character is one it names |
| `silent` | bool | `FALSE` | TRUE skips the OgreConsole line. |

```text
OgreBotAPI.CastStack.Entry[4]:Enable[${Me.Name}]
```
