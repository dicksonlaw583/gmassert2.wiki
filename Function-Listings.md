# Function Listings

## Basic Boolean Assertions

### `assert(got, [msg])`

Assert that the gotten expression is true.

**Example**
```
assert(3 < 5); //Assertion OK
assert(5 < 3); //Assertion failed
```

### `assert_fail(got, [msg])`

Assert that the gotten expression is false.

**Example**
```
assert_fail(3 > 5); //Assertion OK
assert_fail(5 > 3); //Assertion failed
```

## Equivalence/Non-Equivalence

### `assert_equal(got, expected, [msg])`

Assert that the gotten expression is equal to the expected expression.

**Example**
```
var total = 3+5;
assert_equal(total, 8); //Assertion OK
assert_equal(total, "8"); //Assertion failed
```

### `assert_equalish(got, expected, [msg])`

Assert that the gotten expression is approximately equal to the expected expression.

**Example**
```
assert_equalish(math_get_epsilon(), 0); //Assertion OK
assert_equalish(0.1, 0); //Assertion failed
```

### `assert_not_equal(got, expected, [msg])`

Assert that the gotten expression is not equal to the expected expression.

**Example**
```
var total = 583+907;
assert_not_equal(total, 2016); //Assertion OK
assert_not_equal(total, 1490); //Assertion failed
```

### `assert_not_equalish(got, expected, [msg])`

Assert that the gotten expression is not approximately equal to the expected expression.

**Example**
```
assert_not_equalish(0.5, 0); //Assertion OK
assert_not_equalish(math_get_epsilon(), 0); //Assertion failed
```

### `assert_isnt(got, expected, [msg])`

Assert that the gotten expression is not exactly equal to the expected expression (as compared using `==`).

**Example**
```
var arrayA, arrayB;
arrayA[0] = 5;
arrayB[0] = 5;
arrayA[1] = 8;
arrayB[1] = 8;
assert_isnt(arrayA, arrayB); //Assertion OK
assert_isnt(arrayA, arrayA); //Assertion failed
```

## Arithmetic Comparisons

### `assert_greater_than(got, expected, [msg])`

Assert that the gotten expression is greater than the expected expression.

**Example**
```
var result = sin(pi/3); //sqrt(3)/2
assert_greater_than(result, 0.5); //Assertion OK
assert_greater_than(result, 1); //Assertion failed
```

### `assert_less_than(got, expected, [msg])`

Assert that the gotten expression is less than the expected expression.

**Example**
```
var list = ds_list_create();
ds_list_add(list, 1, 2, 3);
assert_less_than(ds_list_size(list), 5); //Assertion OK
assert_less_than(ds_list_size(list), 3); //Assertion failed
```

### `assert_greater_than_or_equal(got, expected, [msg])`

Assert that the gotten expression is greater than or equal to the expected expression..

**Example**
```
var spd = 5,
    dir = 90;
assert_greater_than_or_equal(lengthdir_x(spd, dir), 0); //Assertion OK
assert_greater_than_or_equal(lengthdir_y(spd, dir), 0); //Assertion failed
```

### `assert_less_than_or_equal(got, expected, [msg])`

Assert that the gotten expression is less than or equal to the expected expression.

**Example**
```
assert_less_than_or_equal(dcos(220), 0); //Assertion OK
assert_less_than_or_equal(dcos(330), 0); //Assertion failed
```

## Type Checking

### `assert_is_string(got, [msg])`

Assert that the gotten expression is a string.

**Example**
```
var str = "waahoo",
    num = pi;
assert_is_string(str); //Assertion OK
assert_is_string(num); //Assertion failed
```

### `assert_is_real(got, [msg])`

Assert that the gotten expression is a real number.

**Example**
```
var num = pi;
assert_is_real(num); //Assertion OK
assert_is_real(string(num)); //Assertion failed
```

### `assert_is_array(got, [msg])`

Assert that the gotten expression is an array.

**Example**
```
var array;
array[0] = 5;
array[1] = 8;
var str = "waahoo";
assert_is_array(array); //Assertion OK
assert_is_array(str); //Assertion failed
```

### `assert_is_defined(got, [msg])`

Assert that the gotten expression is not undefined.

**Example**
```
var numA = 583,
    numB = undefined;
assert_is_defined(numA); //Assertion OK
assert_is_defined(numB); //Assertion failed
```

### `assert_isnt_string(got, [msg])`

Assert that the gotten expression is not a string.

**Example**
```
var str = "waahoo",
    num = pi;
assert_isnt_string(num); //Assertion OK
assert_isnt_string(str); //Assertion failed
```

### `assert_isnt_real(got, [msg])`

Assert that the gotten expression is not a real number.

**Example**
```
var str = "3.14";
assert_isnt_real(str); //Assertion OK
assert_isnt_real(real(str)); //Assertion failed
```

### `assert_isnt_array(got, [msg])`

Assert that the gotten expression is not an array.

**Example**
```
var array;
array[0] = 5;
array[1] = 8;
var str = "waahoo";
assert_isnt_array(str); //Assertion OK
assert_isnt_array(array); //Assertion failed
```

### `assert_isnt_defined(got, [msg])`

Assert that the gotten expression is undefined.

**Example**
```
var numA = 583,
    numB = undefined;
assert_isnt_defined(numB); //Assertion OK
assert_isnt_defined(numA); //Assertion failed
```

## Set Operations

### `assert_in_range(got, lower, upper, [msg])`

Assert that the gotten expression is within the inclusive range between `lower` and `upper`.

**Example**
```
assert_in_range(pi, 3, 4); //Assertion OK
assert_in_range(exp(1), 3, 4); //Assertion failed
```

### `assert_not_in_range(got, lower, upper, [msg])`

Assert that the gotten expression is not within the inclusive range between `lower` and `upper`.

**Example**
```
assert_not_in_range(sin(pi/4), 0, 1/2); //Assertion OK
assert_not_in_range(sin(pi/8), 0, 1/2); //Assertion failed
```

### `assert_contains(got, content, [msg])`

Assert that the gotten string, list or array contains a value exactly equal to `content`.

**Example**
```
var list = ds_list_create();
ds_list_add(list, 1, 2, "waahoo", 3, 4);
assert_contains(list, "waahoo"); //Assertion OK
assert_contains(list, "WAAHOO"); //Assertion failed
```

### `assert_contains_exact(got, content, [msg])`

Assert that the gotten string, list or array contains a value exactly equal to `content` (as compared using `==`).

**Example**
```
var sentence = "The quick brown fox jumps over the lazy dog";
assert_contains_exact(sentence, "fox"); //Assertion OK
assert_contains_exact(sentence, "armadillo"); //Assertion failed
```

### `assert_doesnt_contain(got, content, [msg])`

Assert that the gotten string, list or array does not contain a value equal to `content`.

**Example**
```
var animals;
animals[0] = "ant";
animals[1] = "bear";
animals[2] = "cat";
assert_doesnt_contain(animals, "butterfly"); //Assertion OK
assert_doesnt_contain(animals, "bear"); //Assertion failed
```

### `assert_doesnt_contain_exact(got, content, [msg])`

Assert that the gotten string, list or array does not contain a value exactly equal to `content` (as compared using `==`).

**Example**
```
var list = ds_list_create();
ds_list_add(list, 1, 2, "waahoo", 3, 4);
assert_doesnt_contain_exact(list, "WAAHOO"); //Assertion OK
assert_doesnt_contain_exact(list, 4); //Assertion failed
```
