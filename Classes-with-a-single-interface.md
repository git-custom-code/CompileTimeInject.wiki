### Classes with a single interface

If you annotate a class with a plain **Export** attribute, that implements a single interface ...

```cs
namespace Demo.Domain
{
    using CustomCode.CompileTimeInject.Annotations;

    public interface IFoo
    { }

    [Export]
    public sealed class Foo : IFoo
    { }
}
```

... the following code will be generated for the **ServiceFactory**:

```cs
namespace CustomCode.CompileTimeInject.GeneratedCode
{
    public sealed class ServiceFactory : IServiceFactory, IServiceFactory<Demo.Domain.IFoo>
    {
        Demo.Domain.IFoo IServiceFactory<Demo.Domain.Foo>.CreateOrGetService()
        {
            var service = new Demo.Domain.Foo();
            return service;
        }
    }
}
```