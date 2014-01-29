Below is a list of collections that can imported and what class implements them

* **IList&lt;T&gt;** - implemented using List&lt;T&gt;
* **ICollection&lt;T&gt;** - implemented using List&lt;T&gt;
* **IEnumerable&lt;T&gt;** - implemented using List&lt;T&gt;
* **ReadOnlyCollection&lt;T&gt;** - implemented using ReadOnlyCollection&lt;T&gt;
* **IReadOnlyList&lt;T&gt;** - implemented using ReadOnlyCollection&lt;T&gt;
* **IReadOnlyCollection&lt;T&gt;** - implemented using ReadOnlyCollection&lt;T&gt;
* **T[ ]** - an array will be created with a length matching the number of imports returned
* **Custom Collections** - any class that implements ICollection&lt;T&gt; can be imported, this includes List&lt;Tgt; and ObservableCollection&lt;T&gt;


