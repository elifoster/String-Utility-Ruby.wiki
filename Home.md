Welcome to the string-utility RubyGem wiki! You can find quick documentation here! How fun.

## Methods
### separate
Separates the string by another string. Useful for converting integers into human-readable numbers. This method is a monkey-patch, and you will need to be using the module in order to use it.

#### Arguments
* `count`: The number of integers to separate by. Defaults to 3.
* `separator`: The string to use as a separator. Can only be 1 character long. Will use the first character if it is greater than 1 character long. Defaults to a comma.

#### Example
``` ruby
require 'string-utility'
using StringUtility
puts "10000000000".separate(5, ",)(!@)$()@($)#")
#  => 1,00000,00000
```

### to_i_separated
Converts a separated string into an Integer or a Fixnum. This method is a monkey-patch, so you will need to be using the module in order to use it. This method is different from the normal `to_i` method, because that method only works if it is a string with nothing but digits.

#### Arguments
This method takes no arguments.

#### Example
``` ruby
require 'string-utility'
using StringUtility
int = 10000000000000 # The base int
string = int.to_s # The standard string
sep = string.separate # The separated string
sep_i = sep.to_i_separated # And back to the base int
```

### underscorify
Replaces all whitespace in the string with underscores.

#### Arguments
This method takes no arguments.

#### Example
``` ruby
require 'string-utility'
using StringUtility
string = "This is a message" # The base string
under = string.underscorify # The underscorified string: This_is_a_message
```

### spacify
Replaces all underscores in the string with whitespace.

#### Arguments
This method takes no arguments.

#### Example
``` ruby
require 'string-utility'
using StringUtility
string = 'This_is_a_message' # The base string
spaces = string.spacify # The spacified string: This is a message
```

### random_color_three
Gets a random three-digit hexidecimal web color.

### random_color_six
Gets a random six-digit hexidecimal web color.