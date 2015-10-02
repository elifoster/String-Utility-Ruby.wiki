Welcome to the string-utility RubyGem wiki! You can find quick documentation here! How fun.

# Methods
## separate_with
Separates the string by another string. Useful for converting integers into human-readable numbers.

### Arguments
* `string`: The string to separate.
* `count`: The number of integers to separate by. Defaults to 3.
* `separator`: The string to use as a separator. Can only be 1 character long. Will use the first character if it is greater than 1 character long. Defaults to a comma.

### Example
``` ruby
puts StringUtility.separate_with("10000000000", 5, ",)(!@)$()@($)#")
#  => 1,00000,00000
```