### Classes with inherited interfaces

If you annotate a class with a plain **Export** attribute, that implements an interface through inheritance ...

```cs
namespace Demo.Domain
{
    using CustomCode.CompileTimeInject.Annotations;

    public interface IInheritedFoo
    { }

    public interface IFoo : IInheritedFoo
    { }

    [Export]
    public sealed class Foo
    { }
}
```

... only code for directly implemented interfaces will be generated for the **ServiceFactory**:

```cs
namespace CustomCode.CompileTimeInject.GeneratedCode
{
    public sealed class ServiceFactory : IServiceFactory, IServiceFactory<Demo.Domain.IFoo>
    {
        Demo.Domain.Foo IServiceFactory<Demo.Domain.IFoo>.CreateOrGetService()
        {
            var service = new Demo.Domain.Foo();
            return service;
        }
    }
}
```