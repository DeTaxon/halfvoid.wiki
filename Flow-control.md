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
Right now only enumerations uses built-in llvm ir opcode 'switch' (jump table). 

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

```java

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
}

```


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

