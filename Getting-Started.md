```csharp
   using Grace.DependencyInjection;

   DependencyInjectionContainer container = new DependencyInjectionContainer();

   container.Configure(c => c.Export<BasicService>().As<IBasicService>());

   IBasicService basicService = container.Locate<IBasicService>();
```

Above is the simplest example of using the dependency injection container. It can be broken down into three steps 

* Create the container
* Configure the container
* Locate exports from the container

## Creation
The container has one constructor that has 3 optional parameters
* **environment** - A container operates in one of three environments (RunTime, UnitTest, DesignTime). This value is used to sort multiple exports as well as to filter exports for particular environments. By default its RunTime 
* **comparer** - The Comparer is used to sort multiple exports for order, by default DependencyInjectionContainer.CompareExportStrategies is used
* **disposalScopeProvider** - If you want to provide custom disposal scopes for InjectionContexts you can provide this parameter, by default the IInjectionScope is used as the disposal scope. For MVC application this can provide a more per-formant option than using child containers when looking to do per-request cleanup.

## Configuration
When configuring the container you have a choice to make up front. Do you want to use the Fluent Interface to configure the container or do you want to use attributes (similar to MEF)

* [Fluent Configuration](https://github.com/ipjohnson/Grace/wiki/Fluent-Configuration) - Using this method you register class individually or in bulk using the fluent interface. Above is an example of registering one type using the fluent interface

* Attribute Configuration - Using this method you apply attributes to your class that direct the container on how to configure and export your type. 

Note: You can do both attribute and fluent in the same container, it's really up to you how you want to put your application together


## Location

Now it's time to locate an export, you have two choices Locate and LocateAll.

* **Locate** - Locates a single instance by either name or Type, there are multiple overloads with optional parameters for each to allow you the greatest flexibility over which exports you construct. When there are multiple exports by the name or type they are sorted based on Environment then priority and the first one meeting conditions will be returned. 
* **LocateAll** - Locates a collection of exports, if no filter is provided all exports that meet the conditions for exporting will be included in the return set. When locating by Type you can use the generic overload which returns back an IEnumerable&lt;T&gt; versus the IEnumerable&lt;object&gt; returned by other overloads. 

Note: If you don't need to filter or sort then I recommend using Locate&lt;IEnumerable&lt;T&gt;&gt; instead of LocateAll.

## Advanced Topics

* [Collections](https://github.com/ipjohnson/Grace/wiki/Collections) - importing collections is supported by grace IEnumerable, IList, Array and more
* [Special Types](https://github.com/ipjohnson/Grace/wiki/Special-Types) - Types such as Func&lt;T&gt;, Owned&lt;T&gt; and Lazy&lt;T&gt; are supported out of the box.
* [Injection Context](https://github.com/ipjohnson/Grace/wiki/Injection-Context) - Every time the container resolved an export a new Injection Context is created and used through the injection.
* [WhatDoIHave](https://github.com/ipjohnson/Grace/wiki/WhatDoIHave) - an extension to gather information about an injection scope
* [Exceptions](https://github.com/ipjohnson/Grace/wiki/Locate-Exceptions) - list of exceptions that the container can generate during Locate