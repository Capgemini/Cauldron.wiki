# Welcome to the Cauldron wiki!
![Cauldron Logo](https://raw.githubusercontent.com/Capgemini/Cauldron/master/cauldron2.png)

# Articles
[AOP - Method and property interception in C#](https://www.codeproject.com/Articles/1223461/AOP-Method-and-property-interception-in-Csharp)
<br/>
[Passing Parameters to a running application in WPF](https://www.codeproject.com/Articles/1224031/Passing-Parameters-to-a-running-application-in-WPF)

# Interceptors (Interfaces and Implementations)
A Fody add-in that provides basic interception of methods, properties and fields.<br/>
The interceptors can be used in NET45, but the weaver still requires an installed NET461. Since the weaver itself is not part of the project, this will not affect the project's target framework version.
<br/>
The following weaver/interceptor are available
### Basic Interceptors
- [Method Interception](https://capgemini.github.io/Cauldron/netstandard/html/2c72a710-f4ec-4a97-47c5-b73b98c0ae39.htm)
- [Method Interception without try-catch-finally](https://capgemini.github.io/Cauldron/netstandard/html/a0d468a5-6abe-5c4c-73f8-f77dc0fc2c13.htm)
- [Property Interception](https://github.com/Capgemini/Cauldron/wiki/Property-interception)
- [Field Interception](https://github.com/Capgemini/Cauldron/wiki/Field-interception)
- [Constructor Interception](https://capgemini.github.io/Cauldron/netstandard/html/953318c2-bf50-a4a6-5c6c-32bc25377add.htm)
### Basic Interceptor Extensions
- [InterceptionRuleAttribute](https://capgemini.github.io/Cauldron/netstandard/html/fb0cdc04-1908-30ec-9c97-87451ca8f510.htm)
- [ISyncRoot](https://capgemini.github.io/Cauldron/netstandard/html/c486a210-4712-1bab-f62e-40d5ed30d93a.htm)
- [IPropertyInterceptorInitialize](https://capgemini.github.io/Cauldron/netstandard/html/0aba377f-eaa7-da22-794b-d19b55568f11.htm)
- [AssignMethodAttribute](https://capgemini.github.io/Cauldron/netstandard/html/28165181-e4d9-4288-323d-be75d01977f4.htm)
### Specialized Interceptors
- [CreateType](https://capgemini.github.io/Cauldron/netstandard/html/4441cef1-cbbf-5d71-441c-44eedba795e4.htm)
- [TimedCacheAttribute](https://github.com/Capgemini/Cauldron/wiki/TimedCache-interceptor)
### Interceptor Implementations
- [ExceptionLoggerAttribute](https://capgemini.github.io/Cauldron/win32/html/T_Cauldron_Core_Interceptors_ExceptionLoggerAttribute.htm)
- [ExceptionToEventLogAttribute](https://capgemini.github.io/Cauldron/win32/html/T_Cauldron_Core_Interceptors_ExceptionToEventLogAttribute.htm)
- [ExecutionTimeAttribute](https://capgemini.github.io/Cauldron/win32/html/T_Cauldron_Core_Interceptors_ExecutionTimeAttribute.htm)
- [PerformanceLoggerAttribute](https://capgemini.github.io/Cauldron/win32/html/T_Cauldron_Core_Interceptors_PerformanceLoggerAttribute.htm)
- [PropertyOnSetAttribute](https://capgemini.github.io/Cauldron/win32/html/T_Cauldron_Core_Interceptors_PropertyOnSetAttribute.htm)
- [RegistryAttribute](https://capgemini.github.io/Cauldron/win32/html/T_Cauldron_Core_Interceptors_RegistryAttribute.htm)
### Scripted Interceptors
- Activator interceptors
- WPF interceptors
- XAML/BAML resource interceptors

# Dependency Injection
The activator is a simple and easy to use dependency injection. It is based on attributes and does not require any configuration files. It also supports static methods as component constructor.
- [Inject Attribute](https://github.com/Capgemini/Cauldron/wiki/inject-attribute)
- [Component Attribute](https://github.com/Capgemini/Cauldron/wiki/component-attribute)
- [ComponentConstructor Attribute](https://github.com/Capgemini/Cauldron/wiki/componentconstructor-attribute)
- [Factory](https://github.com/Capgemini/Cauldron/wiki/factory)

# Localization
- [Localization](https://github.com/Capgemini/Cauldron/wiki/Localization)
- [Localization in WPF/XAML](https://github.com/Capgemini/Cauldron/wiki/Localization-wpf-xaml)

# Parameter Parsing
- [Parameter parsing](https://github.com/Capgemini/Cauldron/wiki/Parameter-Parser)

# MVVM
- [Navigator](https://github.com/Capgemini/Cauldron/wiki/MVVM-Navigator)
- [ViewModel Communication](https://github.com/Capgemini/Cauldron/wiki/ViewModel-communication)
- [Interactivity](https://github.com/Capgemini/Cauldron/wiki/mvvm-interactivity)
- [Validation](https://github.com/Capgemini/Cauldron/wiki/mvvm-validation)



