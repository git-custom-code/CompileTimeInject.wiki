### Transient

If you annotate a class with an **Export** attribute with **Lifetime.Transient** ...

```cs
namespace Demo.Domain
{
    using CustomCode.CompileTimeInject.Annotations;

    public interface IFoo
    { }
 
    [Export(Lifetime.Transient)]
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