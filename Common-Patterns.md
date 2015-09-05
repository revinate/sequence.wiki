# Common Programming Patterns Using Sequence

### Extract a value

```php
$employees = SampleDataLoader::getEmployees(true);

$employeeIds = Sequence::make($employees)   // make the array into a Sequence
    ->pluck('employeeId')                   // Extract the employee id
    ->to_a();                               // Convert it into an array

print_r($employeeIds);
```


```php
$employees = SampleDataLoader::getEmployees(true);

$employeeIds = Sequence::make($employees)   // make the array into a Sequence
->map(fn\fnPluck('employeeId'))             // Extract the employee id
->to_a();                                   // Convert it into an array

print_r($employeeIds);
```
