# Group Managment

### `PhonixCreateGroup(groupName, gain)`
Returns: N/A
| Name      | Datatype    | Description |
| ----------| ----------- | ----------  |
| groupName      |   string          |    The name of the group, this string will be used in other functions that take `group` as a argument.         |
| gain| real | The gain of the group  |

Note: The `groupName` string **CAN'T** be `"master"`.

### `PhonixSetGroupGain(groupName, gain)`
Returns: N/A
| Name      | Datatype    | Description |
| ----------| ----------- | ----------  |
| groupName      |   string          |    The name of the group you wish to target.         |
| gain| real | The value you want to set the gain to.  |

Note: `gain` should range from 0 to 1.

### `PhonixGetGroupGain(groupName)`
Returns: real, the gain of the targeted group.
| Name      | Datatype    | Description |
| ----------| ----------- | ----------  |
| groupName      |   string          |    The name of the group you wish to target.         |

