FactionDefs Extended uses a number of custom types to store data. Generally, the format for a type `ExampleType` defined as 

```csharp
float var1;
string var2;
int var3, var4, var5;
Color var6;
```

Would be 

```xml
<ExampleType>
    <var1>1.0</var1> <!-- could also be 1 -->
    <var2>A String</var2>
    <var3>2</var3>
    ...
    <var6>(255,127,0)</var6>
</ExampleType>
```