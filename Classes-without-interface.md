### Classes without interface

If you annotate a class with a plain **Export** attribute, that does not implement any interface ...

```cs
namespace Demo.Domain
{
    using CustomCode.CompileTimeInject.Annotations;

    [Export]
    public sealed class Foo
    { }
}
```

... the following code will be generated for the **ServiceFactory**:

```cs
namespace CustomCode.CompileTimeInject.GeneratedCode
{
    public sealed class ServiceFactory : IServiceFactory, IServiceFactory<Demo.Domain.Foo>
    {
        Demo.Domain.Foo IServiceFactory<Demo.Domain.Foo>.CreateOrGetService()
        {
            var service = new Demo.Domain.Foo();
            return service;
        }
    }
}
```