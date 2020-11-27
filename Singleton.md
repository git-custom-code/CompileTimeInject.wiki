### Singleton

If you annotate a class with an **Export** attribute with **Lifetime.Singleton** ...

```cs
namespace Demo.Domain
{
    using CustomCode.CompileTimeInject.Annotations;

    public interface IFoo
    { }
 
    [Export(Lifetime.Singleton)]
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
        public ServiceFactory(ServiceCache singletonInstances)
        {
            SingletonInstances = singletonInstances;
        }

        private ServiceCache SingletonInstances { get; }

        Demo.Domain.IFoo IServiceFactory<Demo.Domain.Foo>.CreateOrGetService()
        {
            var service = (Demo.Domain.IFoo)SingletonInstances.GetOrAdd(typeof(Demo.Domain.IFoo), _ =>
                {
                    var service = new Demo.Domain.Foo();
                    return service;
                });
            return service;
        }
    }
}
```

... and the **IocContainer**:

```cs
namespace CustomCode.CompileTimeInject.GeneratedCode
{
    public sealed class IocContainer
    {
        public IocContainer()
        { 
            SingletonInstances = new ServiceCache();
            Factory = new ServiceFactory(SingletonInstances);
        }

        private IServiceFactory Factory { get; }

        private ServiceCache SingletonInstances { get; }
    }
}
```