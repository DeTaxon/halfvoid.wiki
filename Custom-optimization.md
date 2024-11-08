WIP

This API will provide way to add optimization hints in library.
All of it can be changed.

Here is an example how to use it.
Ths code will replace printf("hello world\n") with puts("Hello world").

```java

PtrinfToPuts := !() -> void
    #OptimizationWave()
{
    fromFunc := HV.FindFunction("printf")
    toFunc := HV.FindFunction("puts")

    HV.ForEachFunction( func ==> {
        HV.ForEachFuncElement(func, (baseObj,objIndex,element) ==> {

            if element.ElementName != "FunctionCall"
                return void

            if element.GetSubElementsCount() != 1 // we only need printf with one argument
                return void

            subEl := element.GetSubElement(0)

            if subElement.ElementName != "StringValue"
                    return void

            strValue := subEl.GetStringValue()
            if strValue.End != "\n"
                return void

            newStr := HV.CreateString(subValue[0..-1])

            newCall := HV.CreateFuncCall(toFunc,![newStr])

            baseObj.ReplaceElement(objIndex,newCall)
        })
    })
}

```
