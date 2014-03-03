The fluent interface has a number of different ways to export types and assemblies for export. 

* **Export&lt;T&gt;()** - used to export a single type for one or more interfaces. Because this method is generic it allows for lambdas to be used to specify importing of properties and method.

```csharp
  container.Configure(c => c.Export<SomeType>().As<ISomeInterface>());
```

* **Export(Type type)** - used to export a single type when it's not possible to use the Generic interface. One reason to use this method would be to register an open generic type, another use could be that you don't know the type you are going to register till runtime

```csharp
  container.Configure(c => c.Export(typeof(SomeType)).As(typeof(ISomeInterface)));
```

* **Export(IEnumerable<Type> types)** - used to register multiple types in one pass. There are a number of different options that allow you to control which types to export and by which interface.

```csharp
  container.Configure(c => c.Export(Types.FromThisAssembly()).
                             ByInterface(typeof(ISomeInterface)).
                             Select(TypesThat.HaveAttribute<SomeAttribute>()));
```
Note: Types.FromThisAssembly() is in the Grace.Net package

* **ExportInstance&lt;T&gt;(ExportFunction&lt;T&gt; instanceFunction)** - using this method you can provide a function that will be used to export rather than allowing the framework being involved. This is the preferred way to export a type using a function. 

```csharp
  container.Configure(c => c.ExportInstance((scope,context) => new SomeType()).As<ISomeInterface>());
```

* **ExportInstance&lt;T&gt;(T instance)** - this method can be used to export a specific instance under a particular interface or name.

```csharp
  container.Configure(c => c.ExportInstance(someInstance).As<ISomeInterface>());
```

* **ExportFunc&lt;T&gt;(ExportFunction&lt;T&gt; exportFunction)** - using this method you can specify how an object is constructed. It's only recommended to use this method if you need to construct and object and then specify automatic property injection or method injection.

```csharp
  container.Configure(c => c.ExportFunc((scope,context) => new SomeType()).As<ISomeInterface>());
```

* **SimpleExport&lt;T&gt;()** - using this method you can export a type as a specific name. As the name implies this method only support simple constructor injection and not property injection nor method injection. It's designed to be used when registration time is import, most of the time registration is done at start up as a one time cost. SimpleExport is designed to be used when you are registering an export on each request (such as in Nancy per request setup).

```csharp
  container.Configure(c => c.SimpleExport<SomeType>().As<ISomeInterface>());
```

* **SimpleExport(Type type)** - using this method you can export a type as a specific name. As the name implies this method only support simple constructor injection and not property injection nor method injection. It's designed to be used when registration time is import, most of the time registration is done at start up as a one time cost. SimpleExport is designed to be used when you are registering an export on each request (such as in Nancy per request setup).

```csharp
  container.Configure(c => c.SimpleExport(typeof(SomeType)).As<ISomeInterface>());
```

* **AddExportStrategy(IExportStrategy exportStrategy)** - this method allows the developer to provide their own export strategies to the container. Most developers will never need to use this but it's here just incase.

```csharp
  container.Configure(c => c.AddExportStrategy(exportStrategy));
```

* **Linq Bulk Configuration** - If you are more comfortable with Linq you can use it to select which Types to export and then configure the exports. 

```cs
DependencyInjectionContainer container = new DependencyInjectionContainer();

container.Configure(c => (from type in Types.FromThisAssembly() 
                          where type.Namespace.Contains("Simple")
                          select type)
                         .ExportTo(c)
                         .ByInterfaces());
```