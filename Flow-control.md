<h2>If</h2>

```java

if x > y
    printf("here\n")

if x > y
{

}

if x > y
    printf("here\n")
else
    printf("not here\n")

if x > y
{
    printf("here\n")
} else {
    printf("not here\n")
}
```

Note that if 'if' statement evaluates to constant, 'if' acts like 'if constexpr'. Only one branch will be compiled depending on constant.
But right now it's hard to tell which expression are constant or not.

```java
if #OS() == "Linux"
{
    // compiles only if this is compiled for linux
    mmap(...)
}
if long_c->TypeSize == 8
{

}
if long_c->TypeSize == 999999
{
    never compiles, i dont event need to mark it as a comment
}

```

<h3>Ternary operator</h3>

```java

x := 3
y := 4

a := x > y ?: x : y

(x > y ?: x : y) *= 2

b := x > y ?: x : y
c := ref (x > y ?: x : y)

```

If result can be a reference, it will be. But in example above variable 'b' is not a reference, it's a copy. 

<h2>While</h2>

```java

while x != 0
{

}

while false
{
    //still compiles, just unreachable code
    //there are no while constexpr
    x += 1
}

```

<h2>Switch</h2>

Switch operator is just macros for else-if chain. See example below.

```java

switch x 
{
    case 1
        y := x*200
    case z
        z += 1
    case in 4..200
        printf("in range")
    case void
        printf("default route")
}

if x == 1 {
    y := x*200
} else if x == z {
    z += 1
}else if x in 4..200 {
    printf("in range")
}else {
    printf("default route")
}

```

There is no way to continue to next block. And at the end of the block code breaks out of switch operator.
Switch works with everything that implements operator '==', or operator 'in' for 'case in' variants.
'case void' is a default route if none of the cases worked.

If 'switch' operator can be optimized, it will be. But one of the requirements for optimizations, all 'case' objects must be constants.
Right now only enumerations uses built-in llvm ir opcode 'switch' (jump table, fastest solution). 

<h2>Switch is</h2>

Same as switch, but checking **type** of variable at runtime.

```java
switch x is
{
    case in String
    case StringSpan
}
```

If function class implements operator 'is', switch operator works fine.

```java

x := Variant.{int,float,Str}

switch RandInt(1..3)
{
    case 1 x = 15
    case 2 x = 3.14
    case 3 x = "Hello"
}

switch x is 
{
    case int
        x += 2
    case float
        x *= 2
    case Str
        x = ""
}

```

<h2>For</h2>

Foreach cycle designed to iterate over all elements. If iterator does not provide index, it will be created as count from 0 to infinity.

```java

for element, optional_index : iteratable_object
{

}

for it : 5
{
    printf("value %i\n",it) // called for 0 1 2 3 4
}

for it, ind : 5..7
{
    printf("value %i\n",it) // called with 5 6 7
    printf("indexes %i\n",ind) // called with 0 1 2
}

c := HashMap.{Str,int}

c["Hello"] = 15
c["World"] = 16

for it, ind : c
{
    printf("pair %s %i\n",ind,it)
    //result: "pair Hello 15"
    //result: "pair World 16"
}

```

Iterator is an object that implements some methods.

Mandatory function "()" returns current value of iterator, it is called only once per cycle.

Pair of functions "HaveValue","IsFinised" - determine when cycle ends. You need to implement at least one of them.
If both functions are implemented - "HaveValue" take priority and "IsFinished" is ignored.
"HaveValue" is called before function "()", and "IsFinished" called after.
The reason for both of them to exist is generators. It makes sense to only use "HaveValue", since you can't call "()" when there are no elements.
But generators can't see future, and predict if this is the end, so they implement "IsFinished".
Not that "IsFinished" returns true not when operator "()" emits last element, but when iterator is beyond end and "()" return's garbage.

Optional function "Inc". Optional because you can move to next value in function "()". Also it can be **REALLY** small optimization, since it can be skipped when break is called.


```java

ContainerIterator := class
{
    NowValue := int
    EndValue := int

    HaveValue := !() -> bool
    {
        return NowValue <= EndValue
    }
    "()" := !() -> int
    {
        return NowValue
    }
    Inc := !() -> void //optional
    {

    }
    //IsFinished := !() -> bool
    //{
    //    return NowValue <= EndValue
    //}

}
ContainerClass := class
{
    "for" := !() -> ContinerIterator
    {
        result.NowValue = 5
        result.EndValue = 10
    }
}

main := !(char[] args) -> int
{
    c := ContainerClass

    for it : c
    {
        //block
    }

    iter := c."for"()
    while iter.HaveValue() 
    {
        it := ref iter()
        //block
        iter.Inc()
    }

    while true
    {
        it := ref iter()
        if iter.IsFinished()
            break
        //block
        iter.Inc()
    }
}
```

As another way to implement iterator is a generators. Every lambda function implements functions "()" and "IsFinished".

```java
ContainerClass := class
{
    "for" := !() -> !()&->int
    {
        lambda := () ==> int
        {
            for i : 5
            {
                yield i*2
            }
        }
        return almbda.Capture()
    }
}

main := !(char[] args) -> int
{
    c := ContainerClass

    for it : c
    {
        //block
    }

    iter := c."for"()

    while true
    {
        it := ref iter()
        if iter.IsFinished()
            break
        //block
    }
}
```


<h2>Auto cast</h2>

Auto cast is copy of smart cast from kotlin. If you check variable for it's type, compiler changes type of this variable.

```java

Interface := class 
{
}

TestClass := class extends Interface
{
    x := int
}

main := !(char^[] args) -> void
{
    value := new TestClass->{Interface^}

    if value is TestClass
        value.x = 15 //value casted to TestClass because it was checked in linve above

    if value is not TestClass
        return 0

    value.x = 7 //value casted to TestClass^, because compiler know that return above ensures type of variable

    arrayOfClasses := ![value,value,new Interface,value,value] //type of variable is Interface^[5]

    for it : arrayOfClasses
    {
        if it is not TestClass
            continue
        //variable 'it' casted to TestClass, because 'continue' above ensures it, same for 'break'
        it.x += 1
    }
}

```

There is more to auto cast. You can add auto cast to method of class, but method must return bool type. And exception is operator "?" where you return null for bad case.
Function used to cast is quick lambda, right now i find it enough, but maybe in a future it can be any function or lambda.

```java
Optional := class .{@T}
{
    isSet := bool
    value := T

    IsSet := !() -> bool
        #AddAutoCast(@1.value)
    {
        return true
    }
    // and other functions like "=","?"...
}


main := !(char^[] args) -> void
{
    c := int?

    if c.IsSet()
        c = 15

    c = 15

    if c? == 15
        c *= 12

}
```
