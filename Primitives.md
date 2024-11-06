
<h2>Integer values</h2>

By default number is a 32 bit signed integer, base of 10. Basicly regular C++ number.

```java
a := 15
b := -7
```

To change bit size apply suffix.
* l - 64 bit signed
* ul - 64 bit unsigned

```java
a := 16l
b := 67ul

```

By adding prefix you can change base system.

For hex base system use 0x . It's case insensitive, so both a-f or A-F can be used.
For base of 8 you start number with zero.

```java
a := 0xFFFFFFFF
b := 0xFeabAC17
c := 0777
d := -016
```


<h2>Float point values</h2>

By default number is 64 bit floating point. The other option is 32 bit number by adding suffix 'f'.

```java
a := 0.15
b := 17.4f

```

<h2>Char values</h2>

To create char, write character surrounded with ' symbol. Symbol '\\' can be used to write spetial symbol. Same as in C like string value.

```java

a := 'a'
b := '\n'
c := '\\'

```

<h2>String values</h2>

String value is array of letters, ended by terminating value of zero.
There are two ways to write string.

To start a C like string, you start with one sumbol '"', and end line with it. Unlike C it's multiline.
There are special symbols can be used. They start with symbol '\'.
* '\n' - to write a new line
* '\t' - to wrtie tab
* '\\' - to write symbol '\'
* For other symbols first symbol '\' is ignored, so '\z' becomes 'z'

```java
a := "string value"
b := "
    Multi line string
    Second line of string
    Last line of string
    "
c := "Line\nLine2\nLine3\n"
d := "c:\\somefolder\\anotherfolder\\data.xml"

```

To start a python like string, start with triple symbol '"""' , and end line with it.
There are no special symbols, so '\n' will be kept as '\n'. Single and double symbols of '"' do no effect.

```java
line := """
    printf("line inside line\n")
"""
```

Note that both types of string are multiline. And if after start there are maybe tabs/spaces and new line AND before end there are maybe tabs/spaces, first and last line will be removed.

```java

a := "
    Single line string, this hidden new line will be addeed ->
    "
b := "This lines will be part of string
    Four line string
    Note that tabs/spaces before \" in line below will be added to string
    "
c := "
    This is\nSomehow
    Four line\nString
"
d := """
    This is\n weird
    Two line\n string
"""

```

<h2>Ranges</h2>

Range is pair of two integer values. It have start and end. While creating range both values are included.
Usually used for cycles, checks and splices.

```java
x := 1..15

for c : 'a'..'z'
{
    printf("letter %c\n",c)
    if c in 'a'..'f'
        printf("can be used as hex letter\n")
}

//splice example
strValue := StringSpan("abc Hello World! cba")
prefix := strValue[0..4] // first number is how many numbers to remove from start, second is lenght of expected string
neededValue := strValue[4..-4] // if second number is negative, it means how many letter remove from end

```

<h2>Arrays</h2>

Here is an examples of array.

```java

nums := ![1,2,3,4]
emptyArray := ![]

c := 16
d := 17
runTimeArray := ![c,c,d,d,6]

FunctionCall(![1,2,3])

```

Right now there is no way to specify type of array. First compiler checks function that uses array, and will use type of input variable.
Then it will try to find type that will be best to hold all of their types. Empty array can only be used for function calls.

If all of the input values are constants, array will be constant, and will be created at compile time.
If at least one of the inputs  is a variable, array will be created at run time.
String literals are constants so array !["abc","efg","xyz"] will be created at compile time.

<h2>Tuples</h2>

Here is an examples to create tuple.

```java
a := !{a,"abc",16}
b := !{5.6,true}
```

Tuples are always created at run time.

