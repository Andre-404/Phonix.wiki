### `PhonixConfig()`
Returns: N/A
| Name      | Datatype    | Description |
| ----------| ----------- | ----------  |
| None      |             |             |

This script contains several macros to customize the behavior of Phonix. You should edit these macros to customize Phonix for your own purpose.

### `PhonixTick()`
Returns: N/A
| Name      | Datatype    | Description |
| ----------| ----------- | ----------  |
| None      |             |             |

This function **must** be called in a persistent object in the **end step** event.

###  `PhonixCreateListener(x, y)`
Returns: a listener struct
| Name      | Datatype    | Description |
| ----------| ----------- | ----------  |
| x         | real        | The world x coordinate|
| y         | real        | The world y coordinate|

Returns a [listener](https://github.com/Andre-404/Phonix/wiki/Listener#listener) struct which can then be modified further with the use of its methods.

### `PhonixSetMasterGain(gain)`
Returns: N/A
| Name      | Datatype    | Description |
| ----------| ----------- | ----------  |
| gain      | real        | The desired master gain|

This function sets the master gain that will affect all sounds(no matter what group they are in), the change is immediate. 

### `PhonixGetMasterGain()`
Returns: Real, the value of the master gain(0 < x < 1)
| Name      | Datatype    | Description |
| ----------| ----------- | ----------  |
| None      |             |             |
