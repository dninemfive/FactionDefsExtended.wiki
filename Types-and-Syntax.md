FactionDefs Extended uses a number of custom types to store data. Generally, the format for a type `ExampleType` defined as 

```csharp
float var1;
string var2;
int var3, var4, var5;
Color var6;
ColorGenerator var7;
```

Would be 

```xml
<ExampleType>
    <var1>1.0</var1> <!-- could also be 1 -->
    <var2>A String</var2>
    <var3>2</var3>
    ...
    <var6>(255,127,0)</var6>
    <var7 Class="ColorGenerator_Single">
        <color>(0,127,255)</color>
    </var7>
</ExampleType>
```

Unless otherwise noted, as shown above, all variables for a type will be set by their own nodes; if a variable has multiple subnodes, simply write them out as in `var7`. The `Class` annotation is only needed for the following types: