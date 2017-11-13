To get request-scoped singleton in MVC, you'll need the Grace.MVC4 or Grace.MVC5 package. In your container registrations, add this:

```C#
block.ExportInstance(new WebSharedPerRequestLifestyleProvider())
    .As<IPerRequestLifestyleProvider>();
```

Then you can use Lifestyle.SingletonPerRequest(). For example:

```C#
block.Export<PerRequestThing>()
    .As<IPerRequestThing>()
    .Lifestyle.SingletonPerRequest();
```