The fluent interface has a number of different ways to export types and assemblies for export. 



```csharp
  container.Configure(c => c.Export<SomeType>().As<ISomeInterface>());
```
* **Export&lt;T&gt;()**

* **Export(Type type)**

* **Export(IEnumerable<Type> types)**

* **ExportInstance&lt;T&gt;(T instance)**

* **ExportInstance&lt;T&gt;(ExportFunction&lt;T&gt; instanceFunction)**

* **ExportFunc&lt;T&gt;(ExportFunction&lt;T&gt; exportFunction)**

* **SimpleExport&lt;T&gt;()**

* **SimpleExport(Type type)**

* **AddExportStrategy(IExportStrategy exportStrategy)**