# Filter Functions

|Function|Return<br>Function<br>Signature|Description of the generated function |
|--------|---------|-----------|
| fnClean() | function\($v\) | Alias for **fnIsNotEmpty\(\)** |
| fnImplements($interface) | function\($v\) | Returns _true_ if **$v** implements **$interface** |
| fnInstanceOf($className) | function\($v\) | Returns _true_ if **$v** is an instance of **$className** |
| fnIsEmpty() | function\($v\) | Returns _true_ if **$v** is empty, otherwise _false_.  |
| fnIsEqual($value) | function\($v\) | Returns _true_ if **$value** is equal to **$v** |
| fnIsEqualEqual($value) | function\($v\) | Returns _true_ if **$value** is exactly equal to **$v**, same as using a `===` comparison. |
| fnIsInArray(array $array) | function\($v\) | Returns _true_ if **$v** is in **$array** |
| fnIsInMap\(array $map\) | function\($v\) | Returns _true_ if **$map** has a key that matches **$v**. |
| fnIsNotEmpty\(\) | function\($v\) | Returns _true_ if **$v** is **NOT** empty, otherwise _false_.  |
| fnIsNotEqual($value) | function\($v\) | Returns _true_ if **$value** is not equal to **$v** |
| fnIsNotEqualEqual($value) | function\($v\) | Returns _true_ if **$value** is not equal to **$v**, same as using a `!==` comparison. |
| fnIsNotInArray() | function\($v\) | Returns _true_ if **$v** is NOT in the array |
| fnIsNotInMap($map) | function\($v\) | Returns _false_ if **$map** has a key that matches **$v**. |
| fnIsNumeric() | function\($v\) | Returns _true_ if **$v** is numeric |
| fnIsObject() | function\($v\) | Returns _true_ if **$v** is an object |
| fnIsSet\(\) | function\($v\) | Returns _true_ if **$v** is set, otherwise _false_. | 
| fnNot() | function\($v\) | Returns _true_ if **$v** is falsy, otherwise _false_. Same as using `! $v` |

