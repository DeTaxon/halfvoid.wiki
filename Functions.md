
Here is an examples how to create function.

```java

!() -> void
{

}

Function name := !(intput variables here) -> result type
{
    body of function
}

!(int x, float y) -> float
{
    return x + y
}

!(int count, ...) -> void
{
    list := va_list

    va_start(list&)

    for i : count
    {
        x := va_arg(list).{int}
        printf("value %i\n",x)
    }

    va_end(list&)
}

!(int& x) -> void
{
    x = 15
}
!(ref int x) -> void
{
    x = 15
}

!(int x) -> ref int
{
    arr := static int[100]
    return arr
}

```

Function name is optional. But compiler is still in work, and nameless functions may break compiler.


<h2>Input variables<h2>
<h3>Basics</h3>

Input variable is a pair of type and variable name. Varaible can be reference.
**Note** that reference is added automaticly if variable is class or static array.
Vector types like vec4f are passed by value(if llvm allows it).

There are two ways to make input variable a reference. This is not a mistake, and no reason to have both of them.

<h3>Default values</h3>

```java
!(int x = 0) -> void
{

}
```


Default values are computed at call. Which make it useful for commands.

```java
!(char^ fileName = #Caller()->FileName, int line = #Caller()->Line) -> void
{
    printf("i am called from %s at %i\n",fileName,line)
}

```

And default value can be static. That mean if caller did no pass variable, static variable will be created and passed to the function.
Static default value promotes input variable to reference. But value must be constant or skipped.

```java

"@once" := !(!()&->void cb, bool called = static false)
{
    if called
        return void
    called = true

    cb()
}

skipped := !(bool called = static) -> void
{

}

```

<h2>Result<h2>


```java

!() -> int
{
    return 15
}

!() -> ref int
{
    x := static int
    return x
}

!() -> ref int
{
    x := static int
    result = x&
    return void
}
```

In example above two last functions are same. Return call is setting varaible 'result' to expected value and leaving function (where in assembler result variable used).

Every function have varaible 'result'. If result is reference, result is a pointer to result type.

For simple types, result is a local varaible of that type.
For static arrays, classes and pointers to reference counted classes (extends TGCObject) varaible is created by caller. And result is a reference to that variable, passed as hidden input varaiable.


<h2>Local variables</h2>

There are two ways to create variable.
1) Creating by setting it's type.
2) Creating by assigning value, type is same type as type of result (with exceptions).

```java
main := !(char^[] args) -> void
{
    var := int
    var := 5

    varRef := ref var
}
```

If variable created by value, and type of variable is pointer to class, type of variable can change to fit some uses.
Right now only function "=" can change type of variable.

In example below variable created with type classLeft^, but assigned value of type classRight^. Usually it leads to compiler error.
But compiler changes type of variable to classBase^ to make it work for both cases.

Still work in progress. Moment where variable keeps it's original type is an accident.

```java
classBase := class extends TGCObject
{

}
classLeft := class extends classBase
{
    x := int
}
classRight := class extends classBase
{

}

main := !(char^[] args) -> void
{
    var := new classLeft
    //here type of var is classLeft^
    //but in the end, type of var is classBase^

    var.x = 15

    var = new classRight
    //here type of var is classBase^, since this type can hold both types
    //i know it makes more sence to make it classRight^, just not implemented yet

    //var.x = 16 // fails to compile
}

```

<h2>Static varaibles</h2>
<h2>Template functions<h2>
<h2>Decorators</h2>
