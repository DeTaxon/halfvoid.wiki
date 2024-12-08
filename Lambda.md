<h2>Lambda</h2>

Lambda function is a function, that can also affect variables outside it's scope.
Like in C++, lambda functions is a class with operator "()".
Also function IsFinished for generators, always returns true for regular lambda functions.

Lambda designed to be used inside function call, so it gets type of input variables and result type from called function.
Or you can provide types, so you can assign lambda type to local variable.

Lambda objects are reference counted. But on creation they are on stack. You need to call .Capture() to make a copy on heap.

```java
SpawnTask(() ==> {

})

Lamb1 := (int x) ==> int {
    return x*2
}


C := 15
Lambd2 := (int x) ==> [C] int {
    C += 1
    return x*C
}


LambdaX := (input variables) ==> [optional capture variables] opetional result type
{
    body of lambda
}

```

For simplicity there is smaller version of lambda function =>. You can't specify type of return value and captured variables.

```java
r := 3
SomeFunction(x => x*r)
```

<h2>Lambda capture</h2>

By default variables captured by reference.

To capture by value just input variable in []. Variable act like any variable, and it is preserved between function call.
So if you change variable it will be changed for next call.

For reference add & at the end. Change to variable will change variable outside scope.

Third option is to calculate new variable by using operator = and adding expression. Is is preserved between call like capture by value.

```java

x := int

SpawnTask(() ==> [x] {
    x *= 2
})
SpawnTask(() ==> [x&] {
    x *= 2
})
SpawnTask(() ==> [c = x*2] {
    c *= 2
})

```

<h2>Quick lambda</h2>

It is stolen/inspired from/by boost.lambda

Like in boost.lambda it groups operators like "==","+" into lambda function.
But with compiler support it can also group method and field calls.

To create this lambda, you need placeholder like @1, @2... , where number is a index of input variable.
Right now the idea is that placeholders group everything until they find brackets "()" of function call.
And it is required that function accepts lambda type, so compiler would know types for placeholders. So can not be used with templates.

```java
x := List.{Str}

x.DeleteIf(@1 == "")
x.DeleteIf(@1.Size() > 20)

SomeFunction(@1 + @2 + 10)
```

<h2>Function Capture()</h2>

By default lambda functions are created on stack, so it's life limited to life of function call.
Function Capture will make a copy of lambda on heap, but it's up to caller to guarantee life of captured variables.

Not that you can call Capture unlimited times, and call Capture for lambda functions created by Capture.

Values passed by value are copied. If in one of calls lambda changed value, changed values are copied, not original.
Also if it is a generator, state value is also copied, and local variables.

<h2>Generator</h2>

Lambda function can be promoted to generator. If you call 'yield' instead of 'return', next call will continue from place it was stopped.

```java
iota := () ==> int
{
    x := 0
    while true
    {
        yield x
        x += 1
    }
}

for i : 5
{
    printf("value %i\n",iota())
}
```

