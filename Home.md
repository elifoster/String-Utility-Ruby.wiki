Welcome to the String-Utility-Ruby wiki!

# Constructor
You must create an instance of StringUtility in order to work with the gem. It takes no arguments.

``` ruby
su = StringUtility.new
```

# Methods
## separate_with
Separates the string by another string. Useful for converting integers into human-readable numbers.

### Arguments
* `string`: The string to separate.
* `count`: The number of integers to separate by. Defaults to 3.
* `separator`: The string to use as a separator. Can only be 1 character long. Will use the first character if it is greater than 1 character long. Defaults to a comma.

### Example
``` ruby
puts su.separate_with("10000000000", 5, ",)(!@)$()@($)#")
#  => 1,00000,00000
```