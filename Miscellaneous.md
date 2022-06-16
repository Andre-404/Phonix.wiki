# Miscellaneous 

### `phonixValueIsValid(value)`
Returns: bool, whether the inputted value is a valid sound player struct.
  | Name      | Datatype    | Description |
  | ----------| ----------- | ----------  |
  | value      |any             |The value you wish to check.           |

### `phonixTransition(phonixSound1, phonixSound2, [fadeTimer])`
Returns: [phonix sound struct](https://github.com/Andre-404/Phonix/wiki/Pattern-creation#patterns), `phonixSound2`.
  | Name      | Datatype    | Description |
  | ----------| ----------- | ----------  |
  | phonixSound1 |[phonix sound struct](https://github.com/Andre-404/Phonix/wiki/Pattern-creation#patterns)|The sound that you're transitioning from|
  | phonixSound2 |[phonix sound struct](https://github.com/Andre-404/Phonix/wiki/Pattern-creation#patterns)|The sound that you're transitioning to|
  | fadeTimer | real | Optional, the length of the transition(in ms), larger values will create a smoother transition, with the first sound slowly fading away and the second sound fading in, defaults to 0(no fading)|


