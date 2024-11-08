<h2>Integer types</h2>

Integer type described by sign and bit size.
For example s32, u64, s8, u16.
Size must be 8,16,32 or 64 bits.
All of the sizes can be signed or unsigned.

For easier use there are some type definitions.
These types definitions does not change no matter what.

* char - u8
* short - s32
* int - s32
* long - s64

Next types depends on some type of criteria.

* size_t - have same bit size as pointer.
* c_long - This type mimics long type in C++. On Windows it's s32, on Linux it's s64.

<h2>Float types</h2>

There are two basic types.

* float - 32 bit size
* double - 64 bit size

Also you can use 'half' type, which is 16 bit size long.
Note that this type is only for storage, and there are no operators for this type.
If you say 'a + b', variables will be converted to float, and the result stays float.

<h2>Modifiers</h2>

<h3>Pointers</h3>
Modifiers are added from left to right and applyed in that order.

Pointers can be created by adding symbol ^ at the end.

```java
pointerToInt := int^
pointerToVoid := void^
pointerToPointerToPointerToVoid := void^^^

```

<h3>Static array</h3>

Static arrays are created by adding [array size] at the end.

```java
x := int[3]
buffer := u8[1024]

```

Array of size zero can be created, but can only be used as field in class.

<h3>Array view</h3>

Array view describes some kind of container of type. Created by adding symbols []. No symbols inside brackets.
This types support operator [] and function Size(). Also you can iterate over elements using cycle 'for'.

```java
x := int[]

if 5 < x.Size()
    x[5] = 0

```

Note that lines below are equal.

```java
x := int[]
y := ArrayView.{int}^

```

Array view is actualy a pointer to class. So variable **can be null** and will be by default.
But they act more like C# references. Cycle for will fail for raw pointer to class.


<h3>Optional</h3>

Optional can be created by adding symbol '?' at the end.

```java
x := int?
y := Optional.{int}

```

<h2>Str</h2>

Str type is actualy pointer to String, but methods used on String.
It designed to mimic strings like in Python. So you would not need to delete it.

```java
x := Str
x = "Hello"
x[1] = 'a'

```

Use metadata AsString to use it as string.

```java
x := Str

if x->AsString != null
    x.Str()

```

<h2>Type templates</h2>

Syntax for template usage.
TemplateName.{TemplateArguments,arg2,arg3}

<h2>Typedef</h2>

Keyword type can be used to create typedef.

```java
myInt := type int
myMap := type AVLMap.{Str,int}
```

It is also possible to create tempalte of typedef.

```java
myTempl := type.{@T} Tuple.{T,T,T}
tripleInt := myTempl.{int}

```

<h2>Range</h2>

Range is defined as 'Range'.

```java
x := range
y := x.Start
x.End = 15
```

<h2>Tuple</h2>

Tuple types is one of the builtin templates. They have operator '=' and comparetion by default.
If one of the elements is part of TGCObject, tuple will inherit GCObject properties.


```java
x := Tuple.{int,Str,int}
x.0 = 13
x.1 = "Hello"

```

<h2>Void type</h2>

Void type can be used as regular type. It is made that way to easier create templates.
Only assigment operator is supported. Also return still works with it.

```java
x := void
y := void
x = y

```

<h2>Vectors</h2>

Vectors allow you to use SIMD registers of CPU.

Here some examples of types.

```java
a := vec3f
b := vec4f
c := quantf

a.x = 0
a.w = 1.0

d := a.zyx
e := a.zzz
f := a.x000

```

<h2>Function pointers</h2>

```java
!(int,int)^->void
!(int,int,...)^^^-> int^

```

<h2>Lambda</h2>

```java
!(int,int)&->void
!(int,int,...)&-> int^

```

<h2>No reference type</h>

Reference is not a type. It's a modifier of function inputs and local variables.
