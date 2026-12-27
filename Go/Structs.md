A struct is an aggregate data type that groups together zero or more named values of arbitrary types as a single entity. Each value is called a field.

```go
type FullObject struct {
	Flag, x    bool
	Unsigned8  uint8
	Signed8    int8
	Unsigned16 uint16
	Signed16   int16
	Unsigned32 uint32
	Float32    float32
	FixedBytes [4]byte
	TextASCII  [4]byte
}
```

To create:

```go
	obj := FullObject{
		Flag:       true,
		x:          true,
		Unsigned8:  200,
		Signed8:    -42,
		Unsigned16: 1000,
		Signed16:   -1024,
		Unsigned32: 439041101,
		Float32:    -12.5,
		FixedBytes: [4]byte{0xDE, 0xAD, 0xBE, 0xEF},
		TextASCII:  [4]byte{'C', 'O', 'D', 'E'},
	}
```


To access fields:

```go
fmt.Println(obj.Signed16)
```

To use pointers:

```go
	ptr := &obj
	ptr.Flag=true
```
This is same as:

```go
	ptr:=&obj
	(*ptr).Flag=true
```


To use in functions:

```go
func EmployeeByID(id int) *Employee { /* ... */ } // returns ptr to Employee by ID

fmt.Println(EmployeeByID(dilbert.ManagerID).Position) // "Pointy-haired boss"

id := dilbert.ID
EmployeeByID(id).Salary = 0 // fired for... no real reason
```

Note that `EmployeeByID(id).Salary = 0` would not work if the return type was not a pointer, as then it would not identify a variable.


The name of a struct field is exported if it begins with a capital letter; this is Go’s main access control mechanism. A struct type may contain a mixture of exported and unexported fields.

Example implementation of binary tree:

```go
type BinaryTree struct {
	data int
	left *BinaryTree 
	right *BinaryTree
}

func add(root *BinaryTree, value int) *BinaryTree {

	if root == nil {
		t := new(BinaryTree)
		t.data = value

		return t

		// or: return &BinaryTree{data: value}
	}

	if(value <= root.data) {
		add(root.left, value)
	} else {
		add(root.right, value)
	}

	return root
}
```

The struct type with no fields is called the empty struct, written `struct{}`.

When you declare a variable without assigning a value, Go automatically sets its memory to a deterministic default ("zero value") based on its type:

- **Numbers (`int`, `float64`, etc.):** `0`
- **Booleans (`bool`):** `false`
- **Strings (`string`):** `""` (empty string)
- **Pointers, slices, maps, channels, interfaces:** `nil`

For a **struct**, Go applies these zero values to every individual field inside it.


### Struct literals

There are 2 ways to create structs:

Method 1:

```go
type Point struct{ X, Y int }

p := Point{1, 2}
```

It requires that a value be specified for every field, in the right order.

This form tends to be used only within the package that defines the struct type, or with smaller struct types for which there is an obvious field ordering convention, like `image.Point{x, y}` or `color.RGBA{red, green, blue, alpha}`.


Method 2:

```go
anim := gif.GIF{LoopCount: nframes}
```

If a field is omitted in this kind of literal, it is set to the zero value for its type. Because names are provided, the order of fields doesn’t matter.


**The two forms cannot be mixed in the same literal.**

This is also not allowed:

```go
package p
type T struct{ a, b int } // a and b are not exported

package q
import "p"
var _ = p.T{a: 1, b: 2} // compile error: can't reference a, b
var _ = p.T{1, 2} // compile error: can't reference a, b
```


### Passing structs to functions

```go
func Scale(p Point, factor int) Point {
	return Point{p.X * factor, p.Y * factor}
}

fmt.Println(Scale(Point{1, 2}, 5)) // "{5 10}"
```

Remember this is call by value, so a copy of the struct is passed. 


### Dynamically create structs

The statement:

```go
pp := &Point{1, 2}
```

is same as:

```go
pp := new(Point)
*pp = Point{1, 2}
```

So `pp` is a reference to a `Point` object on the heap.


### Comparing structs

**If all the fields of a struct are comparable, the struct itself is comparable.** 

```go
type Point struct{ X, Y int }

p := Point{1, 2}
q := Point{2, 1}

fmt.Println(p.X == q.X && p.Y == q.Y) // "false"
fmt.Println(p == q) // "false"
```

If the struct is comparable, it can be used as the key of a map:

```go
type address struct {
	hostname string
	port int
}

hits := make(map[address]int)
hits[address{"golang.org", 443}]++
```


### Struct embedding and anonymous fields

Struct embedding mechanism lets us use one named struct type as an anonymous field of another struct type, providing a convenient syntactic shortcut so that a simple dot expression like `x.f` can stand for a chain of fields like `x.d.e.f`.

Consider a 2-D drawing program that provides a library of shapes, such as rectangles, ellipses, stars, and wheels. Here are two of the types it might define:

```go
type Circle struct {
	X, Y, Radius int
}

type Wheel struct {
	X, Y, Radius, Spokes int
}
```

Better:

```go

type Point struct {
	X, Y int
}

type Circle struct {
	Center Point
	Radius int
}

type Wheel struct {
	Circle Circle
	Spokes int
}
```

But this causes more verbosity:

```go
var w Wheel
w.Circle.Center.X = 8
w.Circle.Center.Y = 8
w.Circle.Radius = 5
w.Spokes = 20
```

Go lets us declare a field with a type but no name; such fields are called **anonymous fields**. The type of the field must be a named type or a pointer to a named type:

```go
type Circle struct {
	Point
	Radius int
}
type Wheel struct {
	Circle
	Spokes int
}
```

Here, a Point is embedded within Circle, and a Circle is embedded within Wheel.

Now we can do this:

```go
var w Wheel
w.X = 8 // equivalent to w.Circle.Point.X = 8
w.Y = 8 // equivalent to w.Circle.Point.Y = 8
w.Radius = 5 // equivalent to w.Circle.Radius = 5
w.Spokes = 20
```

You cannot do this though:

```go
w = Wheel{8, 8, 5, 20} // compile error: unknown fields
w = Wheel{X: 8, Y: 8, Radius: 5, Spokes: 20} // compile error: unknown fields
```

You must do this:

```go
w = Wheel{Circle{Point{8, 8}, 5}, 20}
w = Wheel{
	Circle: Circle{
		Point: Point{X: 8, Y: 8},
		Radius: 5,
	},
	Spokes: 20, // NOTE: trailing comma necessary here (and at Radius)
}
```

Also, ‘‘anonymous’’ fields do have implicit names (same as their type), you can’t have two anonymous fields of the same type since their names would conflict.

Because the name of the field is implicitly determined by its type, so too is the visibility of the field. 

In the examples above, the `Point` and `Circle` anonymous fields are exported. Had they been unexported (point and circle), we could still use the shorthand form:

```go
w.X = 8 // equivalent to w.circle.point.X = 8 (forbidden outside of declaring package)
```

but the explicit long form would be forbidden outside the declaring package because circle and point would be inaccessible.

