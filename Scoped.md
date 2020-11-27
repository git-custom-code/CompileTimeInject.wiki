### Scoped

If you annotate a class with an **Export** attribute with **Lifetime.Scoped** ...

```cs
namespace Demo.Domain
{
    using CustomCode.CompileTimeInject.Annotations;

    public interface IFoo
    { }
 
    [Export(Lifetime.Scoped)]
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
        public ServiceFactory(ServiceCache scopedInstances, ServiceCache singletonInstances)
        {
            ScopedInstances = scopedInstances;
            SingletonInstances = singletonInstances;
        }

        private ServiceCache ScopedInstances { get; }

        private ServiceCache SingletonInstances { get; }

        Demo.Domain.IFoo IServiceFactory<Demo.Domain.Foo>.CreateOrGetService()
        {
            var service = (Demo.Domain.IFoo)ScopedInstances.GetOrAdd(typeof(Demo.Domain.IFoo), _ =>
                {
                    var service = new Demo.Domain.Foo();
                    return service;
                });
            return service;
        }
    }
}
```

... the **Scope**:

```cs
namespace CustomCode.CompileTimeInject.GeneratedCode
{
    public sealed class Scope : IDisposable
    {
        internal Scope(string id, Action disposeAction, ServiceCache singletonInstances)
        {
            Id = id;
            DisposeAction = disposeAction;
            ScopedInstances = new ServiceCache();
            Factory = new ServiceFactory(singletonInstances, ScopedInstances);
        }

        private IServiceFactory Factory { get; }

        public string Id { get; }

        private Action DisposeAction { get; }

        private ServiceCache ScopedInstances { get; }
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
            DefaultScope = new Scope("DefaultScope", () => { }, SingletonInstances);
            LifetimeScopes = new AsyncLocal<List<WeakReference<Scope>>>();        
        }

        private Scope DefaultScope { get; }

        private ServiceCache SingletonInstances { get; }

        private AsyncLocal<List<WeakReference<Scope>>> LifetimeScopes { get; }
    }
}
```