The dependency injection in Cauldron is very straight forward and was built with focus on speed. The features it offers is very small compared to other known DI frameworks.
<br/>
## What it can:
- Configuration based on attributes
- Multiple names can be assigned
- Accepts static methods and properties as component constructor
- Multiple constructors
- Property injection
- Field injection (private fields only)
- Singletons
- Transient
- List injection
## What it can't
- Custom lifetime management
- Open generic
- Constructor injection
- Scope
- Auto mocking
## What it does not explicitly can, but still tries to do
- Unregistered resolution - only works on non abstract and non interface types. This uses [reflection and compiled expression](https://capgemini.github.io/Cauldron/win32/html/M_Cauldron_ExtensionsReflection_CreateInstance_1.htm), therefor much slower then the usual instance creation. _This is however a pointless feature_

## Circular References
This is in most cases not a big deal for the Cauldron.Activator due to the fact that an AOP interceptor is used to inject the instances. This also means that injections only happen if the property or field is called.
Avoiding calling injected objects from the constructor also lesser the probability of a circular reference.

## Configuration
The configuration is done by decorating the types with the [ComponentAttribute](https://capgemini.github.io/Cauldron/win32/html/T_Cauldron_Activator_ComponentAttribute.htm).
```cs
    [Component(typeof(IStorePackage))]
    public class StorePackage : PackageBase, IStorePackage
```
It is also possible to assign multiple contract names to the type.
```cs
    [Component("Super Store Package")]
    [Component(typeof(IStorePackage))]
    public class StorePackage : PackageBase, IStorePackage
```
The component attribute can also define priority and lifetime of the component.
### Constructor
Cauldron Activator will automatically use the matching constructor based on the passed parameters. It is however possible to define a default constructor. The default constructor can be a static method or a static property.
```cs
    [Component("Super Store Package")]
    [Component(typeof(IStorePackage))]
    public class StorePackage : PackageBase, IStorePackage
    {    
        [ComponentConstructor]
        public StorePackage(string name)
        {
        }
    }
```
It is also possible to define multiple default constructors.
```cs
    [Component("Super Store Package")]
    [Component(typeof(IStorePackage))]
    public class StorePackage : PackageBase, IStorePackage
    {    
        [ComponentConstructor]
        public StorePackage(string name)
        {
        }

        [ComponentConstructor]
        public static IStorePackage Create(int index, string name)
        {
        }

        [ComponentConstructor]
        public static IStorePackage Instance => new StorePackage();
    }
```

### Injecting
The injection can be using the [InjectAttribute](https://capgemini.github.io/Cauldron/win32/html/T_Cauldron_Activator_InjectAttribute.htm) or any of the [Factory.Create](https://capgemini.github.io/Cauldron/win32/html/M_Cauldron_Activator_Factory_Create__1.htm) methods.
<br/>
The inject attribute can used to decorate a property or a private field. The injection itself will only happen if the property or field is used. That also means that property or field can be called during construction.
```cs
    [Component("Super Store Package")]
    [Component(typeof(IStorePackage))]
    public class StorePackage : PackageBase, IStorePackage
    {    
        [ComponentConstructor]
        public StorePackage(string name)
        {
            if(this.UserStuff.IsAdmin)
            {
            }
        }

        [Inject]
        public IUserStuff UserStuff { get; }
    }
```

### Ambiguous match / multiple implementation of a contract

### XML or Json configuration

## Under the hood