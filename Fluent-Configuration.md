The fluent interface has a number of different ways to export types and assemblies for export. 



```csharp
  container.Configure(c => c.Export<SomeType>().As<ISomeInterface>());
```
* **Export&lt;T&gt;()**

* **Export(Type type)**

* **Export(IEnumerable<Type> types)**
