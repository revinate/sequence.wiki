# Filter Functions

|Function|Signature|Description of the generated function |
|--------|---------|-----------|
| fnIsNotEmpty\(\) | function\($v\) | Returns _true_ if $v is empty, otherwise _false_.  |
| fnIsSet\(\) | function\($v\) | | 
| fnClean() | function\($v\) | Alias for **fnIsNotEmpty\(\)** |
| fnIsEmpty() function\($v\) | | |
| fnIsInMap\(\$map\) | function\($v\) | Returns _true_ if *$map* has a key that matches *$v*. |
| fnIsNotInMap($map) | function\($v\) | Returns _false_ if *$map* has a key that matches *$v*. |


 *
 * @param array|ArrayAccess $map
 * @return callable
 */
function fnIsNotInMap($map) {
    $fnInMap = fnIsInMap($map);
    return function ($v) use ($fnInMap) { return ! $fnInMap($v); };
}

/**
 * Generates a function that returns true if a value is equal
 *
 * @param $value
 * @return callable
 */
function fnIsEqual($value) {
    return function ($v) use ($value) { return $value == $v; };
}

/**
 * Generates a function that returns true if a value is equal
 *
 * @param $value
 * @return callable
 */
function fnIsEqualEqual($value) {
    return function ($v) use ($value) { return $value === $v; };
}

/**
 * Generates a function that returns true if a value is not equal
 *
 * @param $value
 * @return callable
 */
function fnIsNotEqual($value) {
    return function ($v) use ($value) { return $value != $v; };
}


/**
 * Generates a function that returns true if a value is not equal
 *
 * @param $value
 * @return callable
 */
function fnIsNotEqualEqual($value) {
    return function ($v) use ($value) { return $value !== $v; };
}


/**
 * Generates a function that returns true if a value is numeric
 *
 * @return callable
 */
function fnIsNumeric() {
    return function ($v) { return is_numeric($v); };
}

/**
 * @param $array
 * @return callable
 */
function fnIsInArray($array) {
    return function ($v) use ($array) { return in_array($v, $array); };
}

/**
 * @param $array
 * @return callable
 */
function fnIsNotInArray($array) {
    return function ($v) use ($array) { return ! in_array($v, $array); };
}

/**
 * Generate a function that returns true if an object implements an interface
 *
 * @param $className
 * @return callable
 */
function fnImplements($className) {
    return function ($v) use ($className) { return class_implements($v, $className); };
}

/**
 * Generate a function that returns true if a value is an object
 *
 * @return callable
 */
function fnIsObject() {
    return function ($v) { return is_object($v); };
}

