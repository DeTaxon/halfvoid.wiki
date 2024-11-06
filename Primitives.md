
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

To change base system prefix needs to added.

For hex base system use 0x . It's case insensitive, so both a-f or A-F can be used.
For base of 8 you start number with zero.

```java
a := 0xFFFFFFFF
b := 0xFeabAC17
c := 0777
```


<h2>Float point values</h2>

By default number is 64 bit floating point. The other option is 32 bit number by adding suffix 'f'.

```java
a := 0.15
b := 17.4f

```

<h2>String values</h2>

String value is array of letters, ended by terminating value of zero.
There are two ways to write string.

To start a C like string, you start with one sumbol '"', and end with it.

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



<h2>Arrays</h2>
