### Classes with multiple interfaces

If you annotate a class with a plain **Export** attribute, that implements multiple interfaces ...

```cs
namespace Demo.Domain
{
    using CustomCode.CompileTimeInject.Annotations;

    public interface IFirstFoo
    { }

    public interface ISecondFoo
    { }

    [Export]
    public sealed class Foo : IFirstFoo, ISecondFoo
    { }
}
```

... the following code will be generated for the **ServiceFactory** (for each implemented interface):

```cs
namespace CustomCode.CompileTimeInject.GeneratedCode
{
    public sealed class ServiceFactory : IServiceFactory, IServiceFactory<Demo.Domain.IFirstFoo>, IServiceFactory<Demo.Domain.ISecondFoo>
    {
        Demo.Domain.Foo IServiceFactory<Demo.Domain.IFirstFoo>.CreateOrGetService()
        {
            var service = new Demo.Domain.Foo();
            return service;
        }

        Demo.Domain.Foo IServiceFactory<Demo.Domain.ISecondFoo>.CreateOrGetService()
        {
            var service = new Demo.Domain.Foo();
            return service;
        }
    }
}
```