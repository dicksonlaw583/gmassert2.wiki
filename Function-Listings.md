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

### `assert_is(got, expected, [msg])`

Assert that the gotten expression is exactly equal to the expected expression (as compared using `==`).

**Example**
```
var arrayA = [5, 5];
var arrayB = [8, 8];
var arrayC = [5, 5];
assert_is(arrayA, arrayA); //Assertion OK
assert_is(arrayA, arrayB); //Assertion failed
assert_is(arrayA, arrayC); //Assertion STILL failed --- arrayA and arrayC are not the same array!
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

### `assert_is_struct(got, [msg])`

Assert that the gotten expression is a struct.

**Example**
```
var myStruct = {x: 392, y: 784};
var myArray = ["foo", "bar", "baz"];
assert_is_struct(myStruct); //Assertion OK
assert_is_struct(myArray); //Assertion failed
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

### `assert_is_method(got, [msg])`

Assert that the gotten expression is a method (function).

**Example**
```
var helloMessage = function(name){ show_debug_message("Hello, " + name + "!"); };
var helloValue = "Hello, Dolly!";
assert_is_method(helloMessage); //Assertion OK
assert_is_method(helloValue); //Assertion failed
```

### `assert_is_instance_of(got, typeName, [msg])`

Assert that the gotten expression is of the given type. If `got` is a struct, `typeName` can be `"struct"` to accept any struct or the string name of the constructor to accept only structs made with it. If `got` is any other type, `typeName` should be one of the strings returned by the built-in `typeof()` function.

**Example**
```
function Vector2(_x, _y) constructor {
	x = _x;
	y = _y;
	mag = function() { return sqrt(x*x+y*y); };
}
var myv2 = new Vector(369, 246);
assert_is_instance_of(243, "number"); //Assertion OK
assert_is_instance_of(243, "int64"); //Assertion failed
assert_is_instance_of({x: 294, y: 588}, "struct"); //Assertion OK
assert_is_instance_of({x: 294, y: 588), "Vector2"}); //Assertion failed
assert_is_instance_of(myv2, "struct"); //Assertion OK
assert_is_instance_of(myv2, "Vector2"); //Assertion OK
```

### `assert_is_undefined(got, [msg])`

Assert that the gotten expression is undefined.

**Example**
```
var numA = undefined,
    numB = 583;
assert_is_undefined(numA); //Assertion OK
assert_is_undefined(numB); //Assertion failed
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

### `assert_isnt_struct(got, [msg])`

Assert that the gotten value is not a struct.

**Example**
```
assert_isnt_struct(583); //Assertion OK
assert_isnt_struct({foo: 583}); //Assertion failed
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

### `assert_isnt_undefined(got, [msg])`

Assert that the gotten expression isn't undefined.

**Example**
```
var numA = 583,
    numB = undefined;
assert_isnt_undefined(numA); //Assertion OK
assert_isnt_undefined(numB); //Assertion failed
```

### `assert_isnt_method(got, [msg])`

Assert that the gotten expression isn't a method.

**Example**
```
var likeMessage = function(nameA, nameB){ return nameA + " likes " + nameB + "."; };
var likeValue = "Alice likes Bob";
assert_isnt_method(likeValue); //Assertion OK
assert_isnt_method(likeMessage); //Assertion failed
```

### `assert_isnt_instance_of(got, typeName, [msg])`

Assert that the gotten expression isn't the given type. `typeName` can be any string that `typeof()` can return or the name of a constructor.

**Example**
```
function Node(_value) constructor {
	value = _value;
	children = [];
	addChild = function(_childValue) {
		children[array_length(children)] = new Node(_childValue);
	}
}
var myNode = new Node("foo");
assert_isnt_instance_of(myNode.value, "number"); //Assertion OK
assert_isnt_instance_of(myNode.value, "string"); //Assertion failed
assert_isnt_instance_of(myNode.value, "struct"); //Assertion OK
assert_isnt_instance_of(myNode, "struct"); //Assertion failed
assert_isnt_instance_of(myNode.value, "Node"); //Assertion OK
assert_isnt_instance_of(myNode, "Node"); //Assertion failed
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

### `assert_contains_2d(got, content, [msg])`

Assert that the gotten grid or 2D array contains a value equal to `content`.

**Example**
```
var grid = ds_grid_create(2, 2);
grid[# 0, 0] = 1;
grid[# 1, 0] = 2;
grid[# 0, 1] = 3;
grid[# 1, 1] = 4;
assert_contains_2d(grid, 3); //Assertion OK
assert_contains_2d(grid, 6); //Assertion failed
```

### `assert_contains_exact_2d(got, content, [msg])`

Assert that the gotten grid or 2D array contains a value exactly equal to `content` (as compared using `==`).

**Example**
```
var animals = [["aardvark", "bear"], ["crocodile", "dingo"]];
assert_contains_exact_2d(animals, "dingo"); //Assertion OK
assert_contains_exact_2d(animals, "elephant"); //Assertion failed
```

### `assert_doesnt_contain_2d(got, content, [msg])`

Assert that the gotten grid or 2D array doesn't contain a value equal to `content`.

**Example**
```
var menu_items = [["Spaghetti", "Pizza", "Roti Chicken"], ["Panzerotti", "Baguette", "Tortellini"]];
assert_doesnt_contain_2d(menu_items, "Ravioli"); //Assertion OK
assert_doesnt_contain_2d(menu_items, "Tortellini"); //Assertion failed
```

### `assert_doesnt_contain_exact_2d(got, content, [msg])`

Assert that the gotten grid or 2D array doesn't contain a value exactly equal to `content` (as compared using `==`).

**Example**
```
var grid = ds_grid_create(2, 2);
grid[# 0, 0] = "foo";
grid[# 1, 0] = "bar";
grid[# 0, 1] = "baz";
grid[# 1, 1] = "qux";
assert_doesnt_contain_exact_2d(grid, "foobar"); //Assertion OK
assert_doesnt_contain_exact_2d(grid, "foo"); //Assertion failed
```

### `assert_has_key(got, key, [msg])`

Assert that the gotten map or struct has the given key.

**Example**
```
var coords = {x: 583, y: 1166};
assert_has_key(coords, "x"); //Assertion OK
assert_has_key(coords, "y"); //Assertion OK
assert_has_key(coords, "z"); //Assertion failed
```

### `assert_has_method(got, methodName, [msg])`

Assert that the gotten struct has a method with the given name (i.e key exists and value type is method).

**Example**
```
function Vector2(_x, _y) constructor {
	x = _x;
	y = _y;
	mag = function() { return sqrt(x*x+y*y); };
}
var myv2 = new Vector2(222, 444);
assert_has_method(myv2, "mag"); //Assertion OK
assert_has_method(myv2, "norm"); //Assertion failed
```

### `assert_doesnt_have_key(got, key, [msg])`

Assert that the gotten map or struct does not have the given key.

**Example**
```
var map = ds_map_create();
ds_map_add(map, "label", "foo");
assert_doesnt_have_key(map, "text"); //Assertion OK
assert_doesnt_have_key(map, "label"); //Assertion failed
```

### `assert_doesnt_have_method(got, methodName, [msg])`

Assert that the gotten struct does not have the given method name.

**Example**
```
function Node(_value) constructor {
	value = _value;
	children = [];
	addChild = function(_childValue) {
		children[array_length(children)] = new Node(_childValue);
	};
}
var node = new Node("foo");
assert_doesnt_have_method(node, "getChildren"); //Assertion OK
assert_doesnt_have_method(node, "addChild"); //Assertion failed
```

## Exception Handling

In each of the following functions, `payload` can be one of the following:

- A function taking 0 arguments
- A 2-entry array consisting of a function taking 1 argument and a value to pass into it

### `assert_throws(payload, thrown, [msg])`

Assert that running the payload throws a value equivalent to `thrown`.

**Example**
```
var nthPercentage = function(n) {
	if (n == 0) {
		throw "Division by Zero";
	}
	return 100/n;
};
assert_throws([nthPercentage, 0], "Division by Zero"); //Assertion OK
assert_throws([nthPercentage, 0], "division by zero"); //Assertion failed
```

### `assert_throws_instance_of(payload, typeName, [msg])`

Assert that running the payload throws a value of the type `typeName`, which can be either a value that `typeof()` can return or the name of a constructor.

**Example**
```
var nthPercentage = function(n) {
	if (n == 0) {
		throw "Division by Zero";
	}
	return 100/n;
};
assert_throws_instance_of([nthPercentage, 0], "string"); //Assertion OK
assert_throws_instance_of([nthPercentage, 0], "undefined"); //Assertion failed
```

### `assert_throwless(payload, [msg])`

Assert that the payload runs smoothly without throwing anything.

**Example**
```
var nthPercentage = function(n) {
	if (n == 0) {
		throw "Division by Zero";
	}
	return 100/n;
};
assert_throwless([nthPercentage, 5]); //Assertion OK
assert_throwless([nthPercentage, 0]); //Assertion failed
```

### `assert_doesnt_throw(payload, thrown, [msg])`

Assert that running the payload would not throw a value equivalent to `thrown`.

**Example**
```
var nthPercentage = function(n) {
	if (n == 0) {
		throw "Division by Zero";
	}
	return 100/n;
};
assert_doesnt_throw([nthPercentage, 5], "Division by Zero"); //Assertion OK
assert_doesnt_throw([nthPercentage, 0], "Division by Zero"); //Assertion failed
```

### `assert_doesnt_throw_instance_of(payload, typeName, [msg])`

Assert that running the payload would not throw a value of the given type. The type can be either a value that `typeof()` can return or the name of a constructor.

**Example**
```
var nthPercentage = function(n) {
	if (n == 0) {
		throw "Division by Zero";
	}
	return 100/n;
};
assert_doesnt_throw_instance_of([nthPercentage, 5], "string"); //Assertion OK
assert_doesnt_throw_instance_of([nthPercentage, 0], "string"); //Assertion failed
```

### `assert_not_throwless(payload, [msg])`

Assert that running the given payload throws something.

**Example**
```
assert_not_throwless(function() { throw "foo"; }); //Assertion OK
assert_not_throwless(function() { return "foo"; }); //Assertion failed
```
