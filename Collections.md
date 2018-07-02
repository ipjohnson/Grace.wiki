Below is a list of collections that can be imported and what class implements them

* **IList&lt;T&gt;** - implemented using List&lt;T&gt;
* **ICollection&lt;T&gt;** - implemented using List&lt;T&gt;
* **IEnumerable&lt;T&gt;** - implemented using List&lt;T&gt;
* **ReadOnlyCollection&lt;T&gt;** - implemented using ReadOnlyCollection&lt;T&gt;
* **IReadOnlyList&lt;T&gt;** - implemented using ReadOnlyCollection&lt;T&gt;
* **IReadOnlyCollection&lt;T&gt;** - implemented using ReadOnlyCollection&lt;T&gt;
* **T[ ]** - an array will be created with a length matching the number of imports returned
* **ImmutableList&lt;T&gt;** - System.Collections.Immutable.* classes are supported
* **Custom Collections** - any class that has a public constructor that takes `IEnumerabe<T>` or `T[]`

### Filtering Exports
In certain situation is can be useful to import only certain exports and not others. To help address this usecase you can provide a filter to be applied when locating exports. Below is an example of importing classes that are attributed with CustomAttribute. 
```CSharp
container.Configure(c => c.Export<SomeType>().
                           WithCtorCollectionParam<IReadOnlyCollection<ISomeDependency>,ISomeDependency>().
                           Consider(ExportsThat.HaveAttribute<CustomAttribute>>()));
```

### Sorting Collections
Another common use case when working with collection is applying a sort order. By default exports are ordered by priority or if no priority is specified for any of the exports then by registration order. If this order doesn't work then you have the option of applying a sort order during importing. Below is an example of sorting a readonly collection by the Name property on ISomeDependency. 
```CSharp
container.Configure(c => c.Export<SomeType>().
                           WithCtorCollectionParam<IReadOnlyCollection<ISomeDependency>,ISomeDependency>().
                           SortByProperty(x => x.Name));
```

Note: SortBy is provided so you can do more advanced sorting than just by property

### Custom IEnumerable&lt;T&gt;
By default IEnumerable&lt;T&gt; is T[]. If you want to return something different for IEnumerable&lt;T&gt; you can implement IEnumerableCreator and provide it when constructing the container 

```
var container = new DependencyInjectionContainer(
    c => c.Behaviors.CustomEnumerableCreator = new ReadOnlyCreator());

public class ReadOnlyCreator : IEnumerableCreator
{
  public IEnumerable<T> CreateEnumerable<T>(IExportLocatorScope scope, T[] array)
  {
    return new ReadOnlyCollection<T>(array);
  }
}
```