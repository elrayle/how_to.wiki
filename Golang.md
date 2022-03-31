**Reference**
* [golang.org](https://golang.org) (official website)
  * Docs ([language spec](https://go.dev/ref/spec)) ([tutorials](https://go.dev/doc/))
  * Packages ([search](https://pkg.go.dev/)) ([standard library](https://pkg.go.dev/std))
  * [Sandbox](https://go.dev/play/)
* [github/golang](https://github.com/golang) (go language)
* [Project Layout](https://github.com/golang-standards/project-layout)
* [Go Frameworks](https://github.com/avelino/awesome-go)

## Language Basics

### Declaring Variables

Reference:
* [Types](https://go.dev/ref/spec#Types)
* [strings pkg](https://pkg.go.dev/strings)

_NOTE: Double quotes are used for strings. Single quotes are used for a rune._ 

Strictly typed, but with some provisions for inferred typing.  Either way, once typed, the type cannot be changed.

Strictly type:
```go
var s string
s = "Hello World"              // setting value after declaration

var s string = "Hello Again"   // setting initial value at declaration
```

Inferred type:
```go
s := "And Again"               // infers type is string from the value assigned
i := 1                         // infers type is int from the value assigned
f := 2.3                       // infers type is float64 from the value assigned
```

Multiple defined at once:

```go
var (
    s = "Hello"                // infers type is string from the value assigned
    i = 1                      // infers type is int from the value assigned
	f = 2.3                    // infers type is float64 from the value assigned
)
```

### Constants

Prefix constant declarations with the keyword `const`.

```go
const s string = "Always Hello"
s = "Nice Try"                 // results in compile-time error `cannot assign to x` 
```

### Multi-item Variables

#### Arrays

Characteristics:
* assigned length at declaration
* memory auto-allocates to the size of the array
* length never changes
* all values are the same type

```go
var x [5]int                   // allocate a 5-item array of integers
x[0] = 1                       // array values are [1 0 0 0 0]
x[2] = 3                       // array values are [1 0 3 0 0]
x[4] = 5                       // array values are [1 0 3 0 5]
x[5] = 6                       // results in compile-time error `array index 5 out of bounds [0:5]`
xl := len(x)                   // returns 5 as the length of the array

y := [5]int { 1, 2, 3 }        // allocate a 5-item array initialized with values [1 2 3 0 0]
yl := len(y)                   // returns 5 as the length of the array

z := [4]int{
        1,
        2,
        3,
}                              // allocate a 4-item array initialized with values [1 2 3 0]
zl := len(z)                   // returns 4 as the length of the array

ze := [2]int{
        1,
        2,
        3,
}                              // results in compile-time error `index 2 is out of bounds (>= 2)`
```

#### Slices

Slices can be thought of as a slice out of an array.

Characteristics:
* length is not assigned at declaration
* a slice can be created from an existing array by referencing a range of the array (capacity = size of array)
* a slice can be created from an inferred array, in which case the slice is the full array and is at capacity
* a slice can be created using the make method and passing parameters type, initial size, and optionally capacity 
  (where capacity = initial size if unspecified)
* size can change upto the capacity
* slice does not have to start at index 0 of the backing array

_NOTE: When specifying a range, the bottom of the range is inclusive, but the top of the range is exclusive
(e.g. [3:5] includes items 3 and 4, but not 5)._

```go
a := [5]int { 0, 1, 2, 3, 4 }  // allocate a 5-item array with initialized with values [0 1 2 3 4]
slc := a[0:3]                  // creates a 3-item slice with capacity 5 with values [0 1 2]
slc = [3:5]                    // sets slice to 2-items with capacity 5 and values [3 4]
al := len(a)                   // 5 - length of array a
slcl := len(slc)               // 2 - length of slice slc

inf_slc := []int { 0, 1, 2 }   // allocate a 3-item slice with capacity 3 and values [0 1 2]
sub_slc := inf_slc[1:3]        // creates a 2-item slice with capacity 3 and values [1 2]

min_slc := make([]int, 3)      // allocate a 3-item slice with capacity 3 and default values [0 0 0]

lrg_slc := make([]int, 5, 500) // allocate a 5-item slice with capacity 500 and all values initialized to default 0
```

#### Maps

Unordered collection of key-value pairs.

Characteristics:
* key type is the same for all keys
* value type is the same for all values
* key type can be any type
* value type can be any type
* allocation with make creates a map with lenght 0
* can add a new item in the map without manually allocating memory
* length changes by adding/removing map items

Create with...
```go
m := make(map[string]int)      // allocate a 0-item map with string keys and int values
m["January"] = 1               // add item to map with key "January" and value 1; map now has length 1
m["February"] = 2              // add item to map with key "February" and value 2; map now has length 2

metric := map[string]string {
        "mm": "millimeter", 
		"m":  "meter", 
		"km": "kilometer",
}                              // allocate a 3-item map with string keys and string values initialized with values

imonths := map[int][2]string {
1: [2]string{ "Jan", "January" },
2: [2]string{ "Feb", "February" },
}                              // allocate a 2-item map with int keys and 2-string array values initialized with values

smonths := map[[2]string]int {
	    [2]string{ "Jan", "January" }: 1,
        [2]string{ "Feb", "February" }: 2,
}                              // allocate a 2-item map with int keys and 2-string array values initialized with values
```

Access item with...
```go
m["January"]                   // returns 1
metric["km"]                   // returns "kilometer"
imonths[2]                     // returns ["Feb" "February"]
smonths[[2]string{ "Jan", "January" }] // returns 1
```

Delete item with...
```go
delete(metric, "mm")           // deletes item "mm" from metric map
metric["mm"]                   // accessing after delete returns blank for type (e.g. "" for string, 0 for int, etc.)
```

#### Structs

This section describes `structs` as a basic multi-value type.  See the [Advanced](#advanced) for more on `structs`.

Characteristics:
* can be defined to hold any mix of types

```go
var item struct {
        name    string
        desc    string
        price   float32
        on_hand int
        on_sale bool
}
item.name = "shirt"
item.desc = "a cool shirt"
item.price = 9.99
item.on_hand = 21
item.on_sale = false
```

#### Custom Defined Types

Characteristics:
* can be used to give a type name to any existing type
* can be used to give a type name to a struct (most common usage)

```go
type my_int int                // creates a new type my_int that behaves the same as int (probably don't want to do this)
var i my_int
i = 3

type Item struct {
        name    string
        desc    string
        price   float32
        on_hand int
        on_sale bool	
}                              // creates a new type Item that has the fields defined in the struct 
shirt := Item{ name: "shirt", desc: "a cool shirt", price: 9.99, on_hand: 21, on_sale: false }
shoes := Item{ name: "shoes", desc: "cool pair of shoes", price: 74.99, on_hand: 4, on_sale: true }
```

## Control

### Conditionals

#### if-else

```go
if i == 0 {
	fmt.Println "Can't divide me"
} else if i < 0 {
	fmt.Println "Imagine squaring my root"
} else {
	fmt.Println "I can do anything"
}
```

#### switch

```go
switch snum {
case "one": fmt.Println(1)
case "two": fmt.Println(2)
case "three": fmt.Println(3)
default: fmt.Println("GO")
}
```

### Looping

#### For

```go
i := 1
for i <= 3 {
	fmt.Println(i)
	i += 1
}

for i := 1; i <= 3; i++ {
	fmt.Println(i)
}
```


## Advanced

### Structs and Functions as Object Oriented Programming

#### Class

A class defines attributes and methods.  Attributes are defined by the fields in a struct type.  Methods are the 
functions that receive a parameter of the struct type.

For organizational purposes, the struct and functions can be stored in a package.

Example: Define a class to describe rectangles.

Class name: Rectangle

```go
type Rectangle struct ...
```

#### Attributes

Characteristics:
* attributes are the fields in the class' struct type  
* capitalizing the first letter of the field indicates the field is public and can be used anywhere the instance 
of the class is available.
* starting a field with a lower case indicates that only methods for the class should read/write the value of 
that field

```go
type Cat struct {
	Legs int
	has_tail   int
	sound  int
	since_epoc int
}
```

#### Methods

Methods are functions that receive the struct type representing the class.

```go
func NewRectangle(height, width int) Rectangle {
  r := Rectangle{ height, width, height * width }
}

func Expand(r *Rectangle, factor int) {
	r.area = r.height * r.width if r.area == nil
	r.area
}
```

#### Object


To support OOP, 
* struct
  * defined as a type that represents the class (e.g. Rectangle)
  * define public instance variables (e.g. `Height int`, `Width int`) - external callers can set/read directly
  * define private instance variables (e.g. `area int`) - external callers cannot set or read
* functions
  * receive the struct's type as an argument (e.g. `func (r *Rectangle)`)
  * defines public methods (e.g. `func (r *Rectanble) Area() int`) - 


