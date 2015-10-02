Welcome to the string-utility RubyGem wiki! You can find quick documentation here! How fun.

# Methods
## separate
Separates the string by another string. Useful for converting integers into human-readable numbers. This method is a monkey-patch, and you will need to be using the module in order to use it.

### Arguments
* `count`: The number of integers to separate by. Defaults to 3.
* `separator`: The string to use as a separator. Can only be 1 character long. Will use the first character if it is greater than 1 character long. Defaults to a comma.

### Example
``` ruby
require 'string-utility'
using StringUtility
puts "10000000000".separate_with(5, ",)(!@)$()@($)#")
#  => 1,00000,00000
```