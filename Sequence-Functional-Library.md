# Sequence Functional Library for PHP
## About Sequence
Sequence is a basic filter/map/reduce library with an extensive set of helper functions.

Sequence was developed to provide a functional approach to working with arrays and iterators in PHP.

### Development Criteria
* Must support autocompletion in common IDEs.
* Must be PHP 5.3 compatible -- this is the reason generators are not used.
* Should be built up from first principles
* Should be kept clean and simple
* Each Method or Function should have a single purpose

## Namespaces
* Classes -- `\Revinate\Sequence`
* Helper functions -- `\Revinate\Sequence\fn`

## Sequence Class
At its root, Sequence is just an IteratorIterator with some functional method.  It is these methods that make Sequence useful.
### Creating a Sequence
#### Using `Sequence::make()`
The most common way to create a Sequence is to use `Sequence::make()`.  
Use the `Sequence::make()` factory function to easily create a Sequence from an array, ArrayObject, Iterator, or anything that is Traversable.

Example:

    $resultsById = Sequence::make($queryResults)->keyBy('id')->to_a();

#### Using `new Sequence()`
It is a little bit more complicated to create a Sequence using `new` because you must first have an Iterator.

    $array = array(array('id'=>31415926,...),...);
    $iter = new \ArrayIterator($array);
    $seq = new Sequence($iter);
    $resultsById = $seq->keyBy('id')->to_a();


### Map

### Reduce

### Filter

