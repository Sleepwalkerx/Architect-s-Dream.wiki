# Basic Notation

| Type | Name | Description | Default |
| --- | :---: | --- | :---: |
| _StringArray_ | `author` |  Authors of the structure | ["anonymous"] |
| _Enum_ | `rarity` | Rarity of structure<br><table><tr><th>full</th><th>lost</th><th>broken</th></tr></table> | "full" | 
| _Enum_ | `type` | Type of structure<br><table><tr><th>simple</th><th>rare</th><th>legendary</th></tr></table> | "simple" |
| _Bool_ <br> _BoolArray_  | `flip_x`<br>`flip_y`<br>`flip_z` | If the variable is a primitive, then the structure can turn in all directions.<br> If the variable is an array, then the ability to turn the structure in a certain direction is calculated according to their order in the array respectively: **SOUTH**-**EAST**-**NORTH**-**WEST** | "flip_x":"false"<br>"flip_y":"true"<br>"flip_z":"false" |
| _UIntArray_ | `size` | Structure size in the format: **Width**-**Height**-**Depth** | … |
| _UFloat_ | `version` | Structure file version | $mod_version$ |
<br>

# Object containers

| Type | Name | Description | Default |
| ---  |:---: |     ---     |  :---:  |
| _Object_ | `palette` | Entity palette with which you can create **validators**. Consists of container [key names](#keys--propertys), which in turn consist of [propertys](#keys--propertys). Appropriate indexing of objects, starting at 0. Required structure component that cannot be omitted. | … |
| _Object_ | `structure` | A container for keys whose names are associated with names in the palette. The entity index will be taken from the palette of the given key. The type of each key is **_Object_**. Mandatory component of the file. | … |
| _Object_ | `structureformless` | A container for keys whose names are associated with names in the palette. The entity index will be taken from the palette of the given key. Since specifying a validator is optional (they are all [ValidatorFormless](#validatorformless)), each key is of type **_UIntArray_**, which consists of indexes of entities from the palette. Can be omitted. | EMPTY |

# Keys & Properties
The key is the specific name of the entity type, with which all the **Properties** and **Detector** are synchronized. Next, you can see an enumeration of all possible supported entity names along with a table of their **Properties**.

### `block`
| Type | Property Name | Description | Example Json |
| ---  |    :---:      |     ---     |     ---      |
| _String_ | `reg_name` | Block registration name in ResourceLocation format | "reg_name": "minecraft:diamond_block" |
| _NumberOperation_| `light` | The lightLevel value of the block | "light": 1 |
| _BlockPropertys_ | `properties` |  | "properties": { }

### `item`
| Type | Property Name | Description | Example Json |
| ---  |    :---:      |     ---     |     ---      |
| _String_ | `reg_name` | Item registration name in ResourceLocation format | "reg_name": "minecraft:diamond_sword" |
| _NumberOperation_ | `amount` | Number of items in a stack | "amount": 2 |
| _Bool_ | `enchanted` | Is the item enchanted? | "enchanted": true |

### `biome`

### `player`

# Validator
A validator is an algorithm by which the correspondence of entities from the palette in the world is checked.
### ValidatorCoord

### ValidatorFormless

# Special data types