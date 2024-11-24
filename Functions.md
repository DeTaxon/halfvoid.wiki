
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
<h2>Static varaibles</h2>
<h2>Template functions<h2>
<h2>Decorators</h2>
