In addition to collections there are other types that the container will auto resolve for you.

* **Lazy&lt;T&gt;** - importing a Lazy object defers the construction of T till later. 

* **Owned&lt;T&gt;** - allows the developer to control the disposal life of T and all it's children. When disposed it will dispose all children. It's especially useful when combined with Func like so Func&lt;Owned&lt;T&gt;&gt;

* **Scoped&lt;T&gt;** - similar to Owned, Scoped creates a new scope and uses it to resolves T. Also like Owned it's intended to be paired with Func&lt;Scoped&lt;T&gt;&gt;

* **Meta&lt;T&gt;** - provides meta data about the type that was imported

* **Func&lt;Type,object&gt;** - imports a func that will locate the Type from the requesting scope

* **Func&lt;T&gt;** - when importing a Func the container will create a delegate on the fly that will locate T from the requesting scope

* **Custom Delegate** - when a delegate that has a return type is requested the framework will create an export strategy that will create a delegate that will pass it's parameters through to be used during the construction of the object graph.
