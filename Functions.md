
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

<h2>Static variables</h2>

Like a C++ static variable, this variable is kinda same as global variable.
Same object in memory for all function calls, preserve value after function.

Static variables are per function, in function template each function will get it's own object.

```java
main := !(char^[] args) -> int
{
    x := static 5
    y := static List.{int}
}
```

<h2>Template functions<h2>

Same as C++ template.

.{} are for constants only. So no for local variables.
Types are constants.

```java
Func := !(x) -> void
{
    y := x->Type
}
Func := !(@T x) -> void
{
    y := T
}

Func := !(@T left, T right) -> void
{
    //type of right must be same as type of left
}
Func := !(@T left, @T right) -> void
{
    //type T will be of type that fits best for both of types
    // (float,int) -> float
    // (int,float) -> float

    //in case when both types are pointer to different classes, but both classes extend another class
    //type T can become parent class to hold both classes
}

Func := !(List.{@T} arr) -> void
{

}
Func := !(HashMap.{@Key,@Value} data) -> void
{

}

Func := !(int x) .{@Y} -> int
{
    return x*Y
}
Func(5).{int->TypeSize}
```

<h2>Decorators</h2>

Inspired by Python

Decorator is a prefix. When it is used, expression inside is wrapped in lambda function.

Because lambda function captures everything by reference, it is bad idea to use it after function quit.

For example in library there is a decorator @work. This call pauses current task and pass execution to thread pool.

```java

"@twice call" := !(!()&->@T cb) -> T
{
    cb()
    result = cb()
}

main := !()
{
    x := @twice printf("Hello world!\n")

    y := @work @twice printf("oh hi %i\n",2 + RandInt(1..10))

    @decorator_name expresstion_to_call
}

```


<h2>Attributes</h2>

```java
Func := !(int x) -> void
    #FilterBeConst(1)
{

}
Func(1) //works
Func(x) //fails
```

<h2>Marking functions</h2>

There is a way to apply tag to function. Compiler does nothing with it itself. It's up to user to make tag usefull.

For example there are 2 tag in standard library.
CallAtstart - function will be called at start of program.
ThreadBegin - function will be called the moment thread is created.

```java
Func := !() -> void
    #Mark("CallAtStart")
{

}
Func := !() -> void
    #Mark("ThreadBegin")
{

}
```

Here is an example of utilizing tag.

```java
SomeFunction := !() -> void
    #Mark("BlaBla")
{

}

main := !(char^[] args) -> void
{
    for cb : #MarkedFunctions("BlaBla")
    {
        cb()
    }
}
```


