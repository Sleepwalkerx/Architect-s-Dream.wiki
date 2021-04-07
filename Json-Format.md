| Json type | Name | Description | Default |
| --- | :---: | --- | :---: |
| _StringArray_ | `author` |  Authors of the structure | ["anonymous"] |
| _Enum_ | `rarity` | Rarity of structure<br><table><tr><th>full</th><th>lost</th><th>broken</th></tr></table> | "full" | 
| _Enum_ | `type` | Type of structure<br><table><tr><th>simple</th><th>rare</th><th>legendary</th></tr></table> | "simple" |
| _Bool_ <br> _BoolArray_  | `flip_x`<br>`flip_y`<br>`flip_z` | If the variable is a primitive, then the structure can turn in all directions.<br> If the variable is an array, then the ability to turn the structure in a certain direction is calculated according to their order in the array respectively: **SOUTH**-**EAST**-**NORTH**-**WEST** | "flip_x":"false"<br>"flip_y":"true"<br>"flip_z":"false" |
| _UIntArray_ | `size` | Structure size in the format: **Width**-**Height**-**Depth** | … |
| _UFloat_ | `version` | Structure file version | $mod_version$ |
<br>

| Json type | Name | Description | Default |
| --- | :---: | --- | :---: |