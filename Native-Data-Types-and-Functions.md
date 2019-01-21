Trident offers a set of functions that you can use within interpolation blocks to manipulate data.

# Data Types
## integer
(Immutable)
Can represent whole numbers from -2^31 to 2^31-1.
### Can cast to:
1. real
2. nbt (defaults to tag_int)
3. All numeric NBT tags: tag_byte, tag_short, tag_int, tag_float, tag_double, tag_long

## real
(Immutable)
Can represent floating point numbers (internally a double).
### Can cast to:
1. integer
2. nbt (defaults to tag_double)
3. Floating-point numeric NBT tags: tag_float, tag_double

## boolean
(Immutable)
Can represent true/false values

## string
(Immutable)
Can represent a sequence of characters.
### Members:
1. **length** : integer. The number of characters in the string.
2. **substring** : function(start, end). Takes either 1 or 2 integer parameters (end is optional). Returns the sequence of characters between the start (inclusive) and the end (exclusive) as a new string. If end is not specified, it defaults to the length of the string.
3. **contains** : function(str). Returns true if the string contains the given argument at least once, false otherwise.
4. **matches** : function(str). Returns true if the entire string matches the given regex string.
5. **indexOf** : function(str). Returns the first index at which the given string is found inside the original string, searching from the beginning. Returns -1 if not found.
6. **lastIndexOf** : function(str). Returns the last index at which the given string is found inside the original string, searching from the end. Returns -1 if not found.
7. **startsWith** : function(str). Returns true if the first characters of the string match the entirety of the given argument, false otherwise.
8. **endsWith** : function(str). Returns true if the last characters of the string match the entirety of the given argument, false otherwise.
9. **split** : function(delimiter). Splits the string wherever it finds the given delimiter, and returns a list containing those substrings.
10. **replace** : function(target, replacement). Replaces all occurrences of the target string with the replacement string, and returns the result.
11. **replaceFirst** : function(target, replacement). Replaces the first occurrence of the target string with the replacement string, and returns the result.
12. **toUpperCase** : function(). Returns the string, replacing all letters with their uppercase counterpart.
13. **toLowerCase** : function(). Returns the string, replacing all letters with their lowercase counterpart.
14. **trim** : function(). Returns the string, removing all leading and trailing whitespace from it.

### Indexer:
str[index] Returns a string containing the single character at the given index.

### Can cast to:
1. tag_string
2. entity - Creates a fake player whose name is the string's contents. Must be non-empty and shouldn't contain whitespace
3. resource - Creates a resource location with the string's contents. Must adhere to Minecraft's resource location format: lowercase letters, numbers, dashes (-), underscores (_), and dots (.) allowed in the namespace (if excluded, defaults to minecraft), and all previous characters and slashes (/) allowed after the namespace. 
4. text_component - Creates a simple string text component out of the string's contents. That is, creates a text component where the `text` property is set to the current string.

## int_range
(Immutable)
Represents a range with optional integer bounds, such as 5..9, 3.., ..17

### Members:
1. min : integer. The minimum value of this range. May be null.
2. max : integer. The maximum value of this range. May be null.
3. range : integer. max - min. If either are null, the null parts are assumed to be the maximum or minimum values that an integer can hold, respectively.
4. deriveMin : function(newMin). Returns a new integer range with the given minimum value, and which shares the maximum value with this one.
5. deriveMax : function(newMax). Returns a new integer range with the given maximum value, and which shares the minimum value with this one.

## dictionary
(Mutable)
Represents a collection of key-value pairs. Keys must be strings, values can be of any type allowed in a variable.
### Members:
*. [any identifier] : The value associated with the given identifier key. Returns null if doesn't exist, and can be set.
1. map : function(filter). For each key-value pair in the dictionary, it sends them through the filter callback function, and adds the return value of that callback function into a new dictionary under the original key name, which is then returned. The filter is a function of the form: function(key, value)
2. merge: function(other). Creates a new dictionary containing values combined from this dictionary and the one given. Tags from the `other` dictionary take priority over those from the executing dictionary. Returns the merged dictionary.
3. remove: function(key). Removes an element with the given key, if it exists.
4. clear: function(). Removes all elements from this dictionary.

### Indexer
dict[key] Returns the value associated with the given key, except retrieved from a string literal or value, rather than an identifier.

### Iterator
An iteration value for a dictionary is another dictionary with "key" and "value" properties set accordingly to one of the original dictionary's key-value pairs. The order of iteration is arbitrary.

## list
(Mutable)
Represents an ordered collection of values. Values can be of any type allowed in a variable.
### Members:
1. length : integer. The number of elements in the list.
2. add : function(value). Appends the given value to the end of this list.
3. insert : function(value, index). Inserts the given value at the specified index. Elements at the given index and above will be moved one index up to make space for the new value.
4. contains : function(value). Returns true if the list contains the given value as an element, false otherwise.
5. remove : function(value). Removes the first instance of the given value from the list, if it exists. Otherwise, it does nothing.
6. indexOf : function(value). Returns the first index at which the given value is found inside the list, searching from the beginning. Returns -1 if not found.
7. lastIndexOf : function(value). Returns the last index at which the given value is found inside the list, searching from the end. Returns -1 if not found.
8. isEmpty : function(). Returns true if there are no elements in this list, false otherwise.
9. map : function(filter). For each element in the list, it sends it through the filter callback function, and adds the return value of that callback function into a new list, which is then returned. The filter is a function of the form: function(elem)

### Indexer
list[index] Returns the element at the given index.

### Iterator
Iteration values for a list are each of the elements inside that list. The order of iteration is in ascending index.

## tag_compound
(Immutable)
### Members:
1. toDictionary : function(). Returns a dictionary object containing similar contents to this compound. It recursively replaces all nbt tags with regular values. For instance, tag_int becomes integer, tag_string becomes string, tag_float becomes real, tag_byte becomes integer, tag_compound becomes dictionary via the same process, etc.
2. merge: function(other). Creates a new compound tag containing values combined from this compound and the one given. Tags from the `other` compound take priority over those from the executing compound. Returns the merged compound.

### Indexer
compound[key] Returns the tag with the given key. Null if it doesn't exist.

## block
(Mutable)
Represents a block with a type, an NBT tag and a blockstate.

### Members:
1. blockType : resource. The type of this block. Must be a valid existing non-null block type.
2. blockTag : tag_compound. The NBT tag of this block. May be null.
3. blockState : dictionary. A dictionary representing the blockstate of this block, where the key and value are both strings. May be null. Internally, this is an property with a getter and a setter, so changes to the dictionary retrieved with `get` will not be applied to this block's blockstate; and should instead be `set` back to this block.

## item
(Mutable)
Represents an item with a type and an NBT tag.

### Members:
1. itemType : resource. The type of this item. Must be a valid existing non-null item type.
2. itemTag : tag_compound. The NBT tag of this item. May be null.

# Constructors
* new int_range(min, max) : Creates an integer range with the specified min and max. Both min and max are optional.
* new real_range(min, max) : Creates a real range with the specified min and max. Both min and max are optional.

***

* new text_component() : Creates an empty text component with an empty string.
* new text_component(str) : Creates a text component out of the given string as `text`. Equivalent to `(text_component) str`.
* new text_component(dictionary) : Creates a text component out of a dictionary, as if that dictionary were a JSON object used as a text component.
* new text_component(list) : Creates a list text component out of a list, as if that list were a JSON array used as a text component.

***

* new nbt() : Creates an empty tag_compound.
* new nbt(integer) : Creates a tag_int out of the given integer.
* new nbt(real) : Creates a tag_double out of the given real number.
* new nbt(string) : Creates a tag_string out of the given string.
* new nbt(resource) : Creates a tag_string out of the given resource.
* new nbt(text_component) : Creates a tag_string out of the given text_component.
* new nbt(boolean) : Creates a tag_byte out of the given boolean; 1b for true, 0b for false.
* new nbt(dictionary, skipIncompatibleTypes) : Creates a tag_compound out of the given dictionary; trying to turn every value inside the dictionary into an nbt tag via the same process. skipIncompatibleTypes is an optional boolean that defaults to false. If skipIncompatibleTypes is true, any values that cannot be turned into an nbt tag will be ignored; otherwise an error will be thrown.
* new nbt(list, skipIncompatibleTypes) : Creates a tag_list out of the given dictionary; trying to turn every value inside the dictionary into an nbt tag of the same type via the same process. See skipIncompatibleTypes above.

# Native Objects
Trident also generates a few global objects containing useful functions. They are the following:
## Math
* PI : real. A real value close to the ratio of the circumference of a circle to its diameter.
* E : real. A real value close to Euler's number, the base of the natural logarithms.
* pow : function(base, exponent). Returns the value of the first argument raised to the power of the second argument.
* min : function(a, b). Returns the lesser of the two arguments.
* max : function(a, b). Returns the greater of the two arguments.
* abs : function(x). Returns the absolute value of the given argument.
* floor : function(x). Returns the largest real value that is less than or equal to the argument and is equal to a mathematical integer.
* ceil : function(x). Returns the smallest real value that is greater than or equal to the argument and is equal to a mathematical integer.
* round : function(x). Returns the closest integer to the argument, with ties to positive infinity.
* floorMod: function(x, y). Returns the floor modulus of the integer arguments. The floor modulus is `x - (floorDiv(x, y) * y)}`, has the same sign as the divisor `y`, and is in the range of `-abs(y) < r < abs(y)`.
* floorDiv: function(x, y). Returns the largest integer value that is less than or equal to the algebraic quotient.
* signum: function(x). Returns the signum function of the argument; zero if the argument is zero, 1 if the argument is greater than zero, -1 if the argument is less than zero.
* sin: function(a). Returns the trigonometric sine of an angle in radians.
* cos: function(a). Returns the trigonometric cosine of an angle in radians.
* tan: function(a). Returns the trigonometric tangent of an angle in radians.
* sinh: function(a). Returns the hyperbolic sine of an angle in radians.
* cosh: function(a). Returns the hyperbolic cosine of an angle in radians.
* tanh: function(a). Returns the hyperbolic tangent of an angle in radians.
* asin: function(a). Returns the inverse trigonometric sine of a value, result in radians.
* acos: function(a). Returns the inverse trigonometric cosine of a value, result in radians.
* atan: function(a). Returns the inverse trigonometric tangent of a value, result in radians.
* atan2: function(x, y). Returns the angle _theta _from the conversion of rectangular coordinates (`x`, `y`) to polar coordinates (r, _theta_).
* log: function(a). Returns the natural logarithm (base _e_) of a `real` value.
* log10: function(a). Returns the base 10 logarithm of a `real` value.
* log2: function(a). Returns the base 2 logarithm of a `real` value.
* toRadians: function(deg). Converts an angle measured in degrees to an approximately equivalent angle measured in radians.
* toDegrees: function(rad). Converts an angle measured in radians to an approximately equivalent angle measured in degrees.
* sqrt : function(x). Returns the square root of the given argument.
* cbrt : function(x). Returns the cube root of the given argument.
* exp : function(x). Returns Euler's number e raised to the power of a real argument.
* random : function(x). Returns a pseudo-random real number between 0.0 (inclusive) and 1.0 (exclusive) with an approximately uniform distribution.

## Text
* parse : function(raw_text). Parses the given raw json text string and tries to turn it into a text component.

## Block
* exists : function(loc). Returns true if the given resource location represents a block, false otherwise.