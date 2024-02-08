There are 2 kinds of filters:
* Without argument
* With Argument

# Without Arguments
* These filters are very simple, they consist of 3 key value pairs.
  * `type`: What filter to use. has to be one of the possible values in the column **`Name`** from below
  * `charProp`: What property of a character to check for. Could literally be any valid key value pair in your character list. For example the `filly` property in [Customs lists modern format documentation](https://github.com/EXtremeExploit/ponySmash/wiki/Custom-Lists#modern-format-please-use-this)
  * `against`: What to check the filter against.

## Available filters
| Name | Description | Example |
| :--: | ----------- | ------- |
| **equals** | Checks wherever the character property equals something | ```logic: { "type": "equals", "charProp": "gender", "against": "female" } ```.<br>In this case we can see that it checks if the property "gender" of a character is equal against the "female" string |
| **notEquals** | Checks wherever the character property DOES NOT equal something | Same as above but inverted |

# With Argument
TODO