# Filter Functions

|Function|Signature|Description of the generated function |
|--------|---------|-----------|
| fnIsNotEmpty\(\) | function\($v\) | Returns _true_ if **$v** is **NOT** empty, otherwise _false_.  |
| fnIsSet\(\) | function\($v\) | Returns _true_ if **$v** is set, otherwise _false_. | 
| fnClean() | function\($v\) | Alias for **fnIsNotEmpty\(\)** |
| fnIsEmpty() | function\($v\) | Returns _true_ if **$v** is empty, otherwise _false_.  |
| fnIsInMap\($map\) | function\($v\) | Returns _true_ if **$map** has a key that matches **$v**. |
| fnIsNotInMap($map) | function\($v\) | Returns _false_ if **$map** has a key that matches **$v**. |
| fnIsEqual($value) | function\($v\) | Returns _true_ if **$value** is equal to **$v** |
| fnIsEqualEqual($value) | function\($v\) | Returns _true_ if **$value** is exactly equal to **$v**, same as using a `===` comparison. |
| fnIsNotEqual($value) | function\($v\) | Returns _true_ if **$value** is not equal to **$v** |
| fnIsNotEqualEqual($value) | function\($v\) | Returns _true_ if **$value** is not equal to **$v**, same as using a `!==` comparison. |
| fnIsNumeric() | function\($v\) | Returns _true_ if **$v** is numeric |
| fnIsInArray() | function\($v\) | Returns _true_ if **$v** is an array |
| fnIsNotInArray() | function\($v\) | Returns _true_ if **$v** is NOT an array |
| fnImplements($interface) | function\($v\) | Returns _true_ if **$v** implements **$interface** |
| fnIsObject() | function\($v\) | Returns _true_ if **$v** is an object |

