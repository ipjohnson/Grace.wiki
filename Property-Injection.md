Use the `[Import]` attribute on properties that you need to be injected.

To automatically populate these properties for everything in the container, call the following:

```C#
container.Configure(
    c => c.ImportMembers<object>(MembersThat.HaveAttribute<ImportAttribute>()));
```

If you only need to use it for a single type, you can do it during the type registration:

```C#
container.Configure(
    c => c.Export<Logger>()
        .ImportMembers(MembersThat.HaveAttribute<ImportAttribute>())
        .As<ILogger>());
```