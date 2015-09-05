# Common Programming Patterns Using Sequence

### Extract a value

Making a list of ids from an array of records is quite common.  Here are two approaches.

```php
$employeeIds = Sequence::make($employees)   // make the array into a Sequence
    ->pluck('employeeId')                   // Extract the employee id
    ->to_a();                               // Convert it into an array
```

Behind the scenes, `->pluck('fieldName')` is just an alias for:
 `->map(fn\fnPluck('fieldName')`

```php
$employeeIds = Sequence::make($employees)   // make the array into a Sequence
    ->map(fn\fnPluck('employeeId'))         // Extract the employee id
    ->to_a();                               // Convert it into an array
```

### Index an array by a field value

```php
$employeeIds = Sequence::make($employees)   // make the array into a Sequence
    ->keyBy(fn\fnPluck('employeeId'))       // Extract the employee id as assign it to the key
    ->to_a();                               // Convert it into an array
```

### Extract the keys



## Sorting

### Sort by a field

```php
$employeesSortedById = Sequence::make($employees)   // make the array into a Sequence
    ->sort(fn\fnCompareField('employeeId'))         // sort the employees by their id
    ->to_a();
```


### Sort by a field reverse

```php
$employeesSortedById = Sequence::make($employees)   // make the array into a Sequence
    ->sort(fn\fnCompareFieldRev('employeeId'))      // sort the employees by their id in reverse order
    ->to_a();
```

### Sorting and Keys

The following example will first sort the list and then key by the employee id:
```php
$employeesSortedById = Sequence::make($employees)   // make the array into a Sequence
    ->sort(fn\fnCompareField('lastName'))           // sort the employees by their last name
    ->keyBy(fn\fnPluck('employeeId'))               // key by the employee id
    ->to_a();
```

To sort and preserve the keys, use `asort` instead of `sort`:
```php
$employeesSortedById = Sequence::make($employees)   // make the array into a Sequence
    ->keyBy(fn\fnPluck('employeeId'))               // key by the employee id
    ->asort(fn\fnCompareField('lastName'))          // sort the employees by their last name
    ->to_a();
```

Warning: `sort` does NOT preserve numeric keys, the following will NOT be keyed by _employeeId_:
```php
$employeesSortedById = Sequence::make($employees)   // make the array into a Sequence
    ->keyBy(fn\fnPluck('employeeId'))               // key by the employee id
    ->sort(fn\fnCompareField('lastName'))           // **Keys are lost**
    ->to_a();
```