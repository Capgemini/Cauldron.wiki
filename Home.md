# Welcome to the Cauldron wiki!
![Cauldron Logo](https://raw.githubusercontent.com/Capgemini/Cauldron/master/cauldron2.png)

# Articles
[AOP - Method and property interception in C#](https://www.codeproject.com/Articles/1223461/AOP-Method-and-property-interception-in-Csharp)
<br/>
[Passing Parameters to a running application in WPF](https://www.codeproject.com/Articles/1224031/Passing-Parameters-to-a-running-application-in-WPF)

# FodyWeaver.xml Options
- [Verbose attribute](https://github.com/Capgemini/Cauldron/wiki/Verbose-Attribute)
- [ReferenceCopyLocal](https://github.com/Capgemini/Cauldron/wiki/ReferenceCopyLocal-Attribute)
- [CustomInterceptors](https://github.com/Capgemini/Cauldron/wiki/CustomInterceptors-Element)
- [ExcludeAssemblies](https://github.com/Capgemini/Cauldron/wiki/ExcludeAssemblies-Element)
- [OnlyIncludeAssemblies](https://github.com/Capgemini/Cauldron/wiki/OnlyIncludeAssemblies-Element)

# Interceptors (Interfaces and Implementations)
[Cauldron.Interception.Fody](https://www.nuget.org/packages/Cauldron.Interception.Fody/) is a Fody add-in that is itself using "scripts" to extend its features. This add-in rely heavily on [Cauldron.Cecilator](https://www.nuget.org/packages/Cauldron.Cecilator/) which is itself a wrapper of [Mono.Cecil](https://www.nuget.org/packages/Mono.Cecil/).
<br/>
The interceptors can be used in NET45, but the weaver still requires an installed NET461. Since the weaver itself is not part of the project, this will not affect the project's target framework version.
<br/>
[Cauldron.Interception.Fody](https://www.nuget.org/packages/Cauldron.Interception.Fody/) offers the following features:
- [Assembly-wide attribute decoration](https://github.com/Capgemini/Cauldron/wiki/Assembly-wide-AttributeDecorator)
- [Custom interceptors](https://github.com/Capgemini/Cauldron/wiki/CustomInterceptors)
<br/>

The following weaver/interceptor are available as predefined nuget packages.

### Basic Interceptors [![NuGet](https://img.shields.io/nuget/v/Cauldron.BasicInterceptors.svg)](https://www.nuget.org/packages/Cauldron.BasicInterceptors/)
- [Method Interception](https://capgemini.github.io/Cauldron/win32/html/T_Cauldron_Interception_IMethodInterceptor.htm)
- [Method Interception without try-catch-finally](https://capgemini.github.io/Cauldron/win32/html/T_Cauldron_Interception_ISimpleMethodInterceptor.htm)
- [Property Interception](https://github.com/Capgemini/Cauldron/wiki/Property-interception)
- [Field Interception](https://github.com/Capgemini/Cauldron/wiki/Field-interception)
- [Constructor Interception](https://capgemini.github.io/Cauldron/win32/html/T_Cauldron_Interception_IConstructorInterceptor.htm)
### Basic Interceptor Extensions [![NuGet](https://img.shields.io/nuget/v/Cauldron.BasicInterceptors.svg)](https://www.nuget.org/packages/Cauldron.BasicInterceptors/)
- [InterceptionRuleAttribute](https://capgemini.github.io/Cauldron/win32/html/T_Cauldron_Interception_InterceptionRuleAttribute.htm)
- [InterceptorOptionsAttribute](https://capgemini.github.io/Cauldron/win32/html/T_Cauldron_Interception_InterceptorOptionsAttribute.htm)
- [ISyncRoot](https://capgemini.github.io/Cauldron/win32/html/T_Cauldron_Interception_ISyncRoot.htm)
- [IPropertyInterceptorInitialize](https://capgemini.github.io/Cauldron/win32/html/T_Cauldron_Interception_IPropertyInterceptorInitialize.htm)
- [IMethodInterceptorOnExit](https://capgemini.github.io/Cauldron/win32/html/T_Cauldron_Interception_IMethodInterceptorOnExit.htm)
- [AssignMethodAttribute](https://capgemini.github.io/Cauldron/win32/html/T_Cauldron_Interception_AssignMethodAttribute.htm)
### Specialized Interceptors
- [CreateType](https://capgemini.github.io/Cauldron/win32/html/M_Cauldron_Interception_ExtensionsInterception_CreateType__1.htm) [![NuGet](https://img.shields.io/nuget/v/Cauldron.BasicInterceptors.svg)](https://www.nuget.org/packages/Cauldron.BasicInterceptors/)
- [TimedCacheAttribute](https://github.com/Capgemini/Cauldron/wiki/TimedCache-interceptor) [![NuGet](https://img.shields.io/nuget/v/Capgemini.Cauldron.Win32.Interceptors.svg)](https://www.nuget.org/packages/Capgemini.Cauldron.Win32.Interceptors/)
### Interceptor Implementations
- [ExceptionLoggerAttribute](https://capgemini.github.io/Cauldron/win32/html/T_Cauldron_Core_Interceptors_ExceptionLoggerAttribute.htm) [![NuGet](https://img.shields.io/nuget/v/Capgemini.Cauldron.Win32.Interceptors.svg)](https://www.nuget.org/packages/Capgemini.Cauldron.Win32.Interceptors/)
- [ExceptionToEventLogAttribute](https://capgemini.github.io/Cauldron/win32/html/T_Cauldron_Core_Interceptors_ExceptionToEventLogAttribute.htm) [![NuGet](https://img.shields.io/nuget/v/Capgemini.Cauldron.Win32.Interceptors.svg)](https://www.nuget.org/packages/Capgemini.Cauldron.Win32.Interceptors/)
- [ExecutionTimeAttribute](https://capgemini.github.io/Cauldron/win32/html/T_Cauldron_Core_Interceptors_ExecutionTimeAttribute.htm) [![NuGet](https://img.shields.io/nuget/v/Capgemini.Cauldron.Core.Interceptors.svg)](https://www.nuget.org/packages/Capgemini.Cauldron.Core.Interceptors/)
- [PerformanceLoggerAttribute](https://capgemini.github.io/Cauldron/win32/html/T_Cauldron_Core_Interceptors_PerformanceLoggerAttribute.htm) [![NuGet](https://img.shields.io/nuget/v/Capgemini.Cauldron.Win32.Interceptors.svg)](https://www.nuget.org/packages/Capgemini.Cauldron.Win32.Interceptors/)
- [PropertyOnSetAttribute](https://capgemini.github.io/Cauldron/win32/html/T_Cauldron_Core_Interceptors_PropertyOnSetAttribute.htm) [![NuGet](https://img.shields.io/nuget/v/Capgemini.Cauldron.Core.Interceptors.svg)](https://www.nuget.org/packages/Capgemini.Cauldron.Core.Interceptors/)
- [RegistryAttribute](https://capgemini.github.io/Cauldron/win32/html/T_Cauldron_Core_Interceptors_RegistryAttribute.htm) [![NuGet](https://img.shields.io/nuget/v/Capgemini.Cauldron.Win32.Interceptors.svg)](https://www.nuget.org/packages/Capgemini.Cauldron.Win32.Interceptors/)
### Interceptors that are required by other packages
- [RegisterChildrenAttribute](https://capgemini.github.io/Cauldron/win32/html/T_Cauldron_XAML_ViewModels_RegisterChildrenAttribute.htm)
- Activator interceptors
- WPF interceptors
- XAML/BAML resource interceptors

# Dependency Injection [![NuGet](https://img.shields.io/nuget/v/Capgemini.Cauldron.Activator.svg)](https://www.nuget.org/packages/Capgemini.Cauldron.Activator/)
The activator is a simple and easy to use [dependency injection](https://github.com/Capgemini/Cauldron/wiki/Dependency-Injection). It is based on attributes and does not require any configuration files. It also supports static methods as component constructor.
- [Inject Attribute](https://capgemini.github.io/Cauldron/win32/html/T_Cauldron_Activator_InjectAttribute.htm)
- [Component Attribute](https://capgemini.github.io/Cauldron/win32/html/T_Cauldron_Activator_ComponentAttribute.htm)
- [ComponentConstructor Attribute](https://capgemini.github.io/Cauldron/win32/html/T_Cauldron_Activator_ComponentConstructorAttribute.htm)
- [Factory](https://capgemini.github.io/Cauldron/win32/html/T_Cauldron_Activator_Factory.htm)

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



