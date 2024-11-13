Note that there are no multiple inheretance and no abstract functions.
Access to field and methods are done by operator point. If variable is pointer to class, it's dereferenced by default.
Otherwise it's kinda same as C++.

<h2>Fields</h2>

Class field created by operator :=
On left side is name of variable. On right side type of variable.
Using constants is **not** implemented yet, but remeber that variables by default zeroed.

```java
className := class
{
    x := int
    y := float
}

main := !(char^[] args) -> void
{
    val := className
    val2 := className^

    val2 = val&

    val.x = 15
    val2.y = 3.5f

    val.0 = 14
    val.1 = 3.4f

    for fieldRef, fieldName : val->#AllFields
    {
        switch fieldRef is
        {
        case int
            printf("field %s is integer with value %i\n",fieldRef)
        case float
            printf("field %s is integer with value %f\n",fieldRef)
        }
    }
}
```

Note that you can use numbers to get field by index.
Also there is #AllFields metadata macros, so you could iterater over all fields in class.

<h2>Methods</h2>

It's a function. But there is a secret first parameter 'this' which is a **reference** to called object.


```java

classBefore := class
{
    TestMethod := !() -> void
    {

    }
}
className := class extends classBefore
{
    x := int
    TestMethod := !() -> void
    {
        super()

        printf("current value %i\n",x)
        printf("my address %i\n",this&)
    }
    "=" := !(int newX) -> void
    {
        x = newX
    }
    "<=>" := !(int otherX) -> int
    {
        return x <=> otherX
    }
}
main := !(char^[] args) -> void
{
    val := className

    val = 15
    val.TestMethod()
    
    if val > 4
        printf("will be called\n")
}
```

There is a keyword 'super'. This can be used to call function with same name in parent class.

It is possible to overload operators. Here is a list of operators that can be overloaded.
```java
+ - * % / div mod [] []? <+> <*> << >>
in is ->{} ->{}?
== != > >= < <= <=>
```

* Operator % was added to copy C++, but never used, replaced with operator 'mod'.
* If you overload operator spaceship, all other comparation operators will be created using it.
* Operators <+> <*> are used for vector math, vector multiplication and scalar multiplication.
* Operator [] is for accesing values, it is possible to have multiple input variables.
* Operator []? called instead if you call ? immidiatly after []. For this case it's normal to return null reference (result = null, return void).

```java
className := class
{
    staticArray := int[1024]

    "[]" := !(int x, int y) -> ref int
    {
        return staticArray[x*16 + y]
    }
    "[]?" := !(int x, int y) -> ref int
    {
        if (x + y) >= 1024
            return void
        return staticArray[x*16 + y]
    }
}

main := !(char^[] args) -> void
{
    val := className

    val[10,5] = 13

    val[2000,2000] = 13 // this line will crash program

    /*
        In line below, execution stops after checking for boundry.
        SomeFunc() will NOT be called, because execution works from left to right, and operator ? reached first.
    */
    val[2000,2000]? = SomeFunc()
}

```

<h2>Constructors</h2>

Constructor is method names 'this'. It can be used in variable creation.
Unlike C++ it can be used at any moment, any amount of times. And calling virtual methods actually uses virtual table.

Virtual table (and maybe in a future fields with constant values) applyed before calling constructor.


```java
someClass := class
{
    x := int
    this := !(int newX) -> void
    {
        x = newX
    }
}

className := class
{
    subClass := someClass
    y := int
    this := !(int newY) -> void
    {
        subClass."this"(newY - 13)
        y = newY
        subClass."this"(newY - 13)
    }
}

main := !(char^[] args) -> void
{
    val1 := className(15)

    val2 := new className(15)
    delete val2
}

```

<h3>Virtual methods</h3>

By adding keyword 'virtual', you make it virtual.
Same as C++, function of created class will be called, even if it was downcasted to parent type.

You can **not** have overloaded virtual functions. Virtual functions with same name.

<h3>Virtual fields</h3>

Also fields can be virtual. So field exist somewhere on virtual table.
Unlike fields, in this case you must use cosntants.

```java
class1 := class
{
    ClassName := virtual "MainClass"

    PrintName := !() -> void
    {
        printf("name %s\n",ClassName)
    }
}
class2 := class extend class1
{
    ClassName := virtual "SubClass"
}

```

Method PrintName is a regular function, but it will say SubClass for second class, because field itself is virtual.

<h3>Poison methods</h3>

Poison method is more like a template function. Method will be recompiled for each class who iherit it.
In example below PrintInfo will say different result. Poison works as if you copy pasted functions to classes who iherit it.

```java
class1 := class
{
    ThisClassName := virtual poison #ThisClass()->TypeName

    x := int

    PrintInfo := poison !() -> void
    {
        printf("name %s\n",#ThisClass()->TypeName)
        printf("size %i\n",#ThisClass()->TypeSize)
    }
}
class2 := class extend class1
{
    arr := int[100]

    //This code is commented. But all works as it wasn't.
    //PrintInfo := poison !() -> void
    //{
    //    printf("name %s\n",#ThisClass()->TypeName)
    //    printf("size %i\n",#ThisClass()->TypeSize)
    //}
}
main := !(char^[] args) -> void
{
    val1 := class1
    val2 := class2

    val1.PrintInfo()
    val2.PrintInfo()
}

```

Keyword 'posion' can be combined with 'virtual'. And can be applyed to virtual fields, just don't forget that right side must evaluate to constant.

<h2>Inheritance</h2>

Same as C++, but there is no multiple inheretance and virtual inheretance.
To inherit use keyword 'extends'. In source code you can see 'extend'. It's my typo, but can also be used.

<h2>Casts</h2>

There is no dynamic cast. Changing pointer type will change it even if it is incorrect.
You have to check type yourself.

Operator 'is' checks if variable is exact type.

```java
subClass := class extend TGCObject
{
    x := int
}

SomeFunction := !(TGCObject^ val) -> void
{
    if val is subClass
    {
        thisClass := val->{subClass^}
        thisClass.x = 15

        //old way of checking type
    }
    if val is subClass
    {
        val.x = 15

        //new way, variable val is automaticly casted
    }
}
```

Operator 'is in' checks if variable is this class, or other class who inherits it.

```java
subClass := class extend TGCObject
{
    x := int
}
subClass2 := class extend subClass
{
    y := int
}

SomeFunction := !(TGCObject^ val) -> void
{
    if val is in subClass
    {
        //this still will be working for subClass2
    }
}
```

For easier use you can add operator 'not' to make 'is not' and 'is not in'.

<h2>Method groups</h2>

Method groups are similare to namespaces but for classes. The idea is that you can call different functions for same class.

```java

SomeClass := class
{
    x := int

    "=" := !(int newX) -> void
    {
        x = newX
    }

    Twice := #group
    {
        "=" := !(int newX) -> void
        {
            x = newX*2
        }
    }
}

main := !(char^[] args) -> void
{
    val := SomeClass
    val = 15

    val.Twice = 20
    assert(val.x == 40)


    FileName := GetSomeName()

    switch FileName.End
    {
    case ".bmp"
        //code
    case ".webp"
        //code
    }
}


```

<h2>Packed class</h2>

Use packed_class instead class to supress field aligment.
Size of class below would be 24 bytes, but in packed version it's 16.

```java
someClass := packed_class
{
    x := int
    y := double
    z := int
}
regularClass := class
{
    x := int
    // skipped 4 bytes so next type would start alignet
    y := double
    z := int
    //extra 4 bytes because all class is aligned to 8 bytes.
}

```
<h2>Changing virtual table</h2>

Virtual table pointer is public. You can access it by metadata field ->VTable.
If on left side is varaible, then ->VTable is reference to pointer for that variable.
If on left side is type, then ->VTable is pointer to virtual table of that class.

Recomended to use function ->SetType in case in a future multiple inheritance will be implemented, and there will be multiple virtual table pointer.

And of course that functionality is not safe, only do it if you understand what you are doing.

```java

className := class
{
    SomeFunction := virtual !() -> void
    {
        printf("hello\n")
    }
}

className2 := class extend className
{
    SomeFunction := virtual !() -> void
    {
        printf("hi\n")
        this->SetType(className3)
    }
}

className3 := class extend className2
{
    SomeFunction := virtual !() -> void
    {
        printf("q\n")
    }
}

main := !(char^[] args) -> int
{
	c := className
	c.SomeFunction()
	c->SetType(className2)
	c.SomeFunction()
	c.SomeFunction()

    if c is className3
        printf("check\n")
    if c->VTable == className3->VTable //same check as above, but auto cast is skipped
        printf("check\n")
}

```
