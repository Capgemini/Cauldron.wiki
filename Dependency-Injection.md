The dependency injection in Cauldron is very straight forward and was built with focus on speed. The features it offers is very little compared to Unity and MEF.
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
Avoiding calling injected objects from the constructor also lesser the probability of a circular reference happening.

## Configuration
The configuration is done by decorating the types with the [ComponentAttribute](https://capgemini.github.io/Cauldron/win32/html/T_Cauldron_Activator_ComponentAttribute.htm).

### Injecting

### Ambiguous match / multiple implementation of a contract

### XML or Json configuration

## Under the hood