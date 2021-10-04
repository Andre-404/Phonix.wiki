# Listener
The listener struct is a compact system that encompasses the audio_listener_* functions into a compact system. Below are the available public methods:

<details>
  <summary><code>.SetPosition(x, y, [z])</code></summary>

  Returns: N/A

  | Name      | Datatype    | Description |
  | ----------| ----------- | ----------  |
  | x      |real             |World space x coordinate             |
  | y      |real             |World space y coordinate             |
  | z      |real             |Optional, world space z coordinate, defaults to **0**             |

</details>

<details>
  <summary><code>.SetOrientation(array)</code></summary>

  Returns: N/A

  | Name      | Datatype    | Description |
  | ----------| ----------- | ----------  |
  | array      |array             |A array containing 6 elements in the following order: [lookat_x, lookat_y, lookat_z, up_x, up_y, up_z]|

  The default orientation can be configured with the `PHONIX_DEFAULT_LISTENER_ORIENTATION` macro in [`PhonixConfig()`](https://github.com/Andre-404/Phonix/wiki/System#phonixconfig).

</details>

<details>
  <summary><code>.GetPosition()</code></summary>

  Returns: Array with the following elements:

  | Index      | Datatype    | Description |
  | ----------| ----------- | ----------  |
  | [0]      |real             |The x coordinate of the listener|
  | [1]      |real             |The y coordinate of the listener|
  | [2]      |real             |The z coordinate of the listener|


</details>

<details>
  <summary><code>.GetOrientation()</code></summary>

  Returns: Array with the following elements:

  | Index      | Datatype    | Description |
  | ----------| ----------- | ----------  |
  | [0]      |real             |Lookat_x|
  | [1]      |real             |Lookat_y|
  | [2]      |real             |Lookat_z|
  | [3]      |real             |Up_x|
  | [4]      |real             |Up_y|
  | [5]      |real             |Up_z|


</details>



