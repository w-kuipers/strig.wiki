# Functions
| Function        | Functionality |
| ------------- | -----|
| [string](#string)       | Generates a random string |
| integer | Generates a random integer |
| password  |   Generates an alphanumeric password with at least one lowercase character, at least one uppercase character, and at least three digits |
| secret   |  Generates a random byte object |
| database  | Generates a random ID using any of the above functions, then it checks it's uniqueness against database. |

## string

The string function generates a random string value. Possible arguments are:
| Argument | Default | Type | Functionality |
| ------------- |--- |------ | -----|
| length | 6 | int | Length in characters |
| prefix | None | str | Prefix to add before the output string. The prefix will not affect the character length of the output. So the total length will be the length of the generated ID plus the length of the prefix. |
| ignore_max_length | False | bool | Normally the program will fail when the length is set to a value higher than 100000. This can be omitted by setting "ignore_max_length" to True |
| type | all | str | The function can output `letters` and `numbers`. |
| uppercase_only | False | bool | Output only uppercase letters. Numbers will stay the same. |
| lowercase_only | False | bool | Output only lowercase letters. Numbers will stay the same. |
