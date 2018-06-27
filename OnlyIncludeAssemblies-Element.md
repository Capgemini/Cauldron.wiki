Cauldron.Interception forces the loading of referenced assemblies on startup by loading them in the module initializer.
<br/>
With the __OnlyIncludeAssemblies__ it is possible to define which of the referenced assemblies are included. 
<br/>
<br/>
The following assemblies are always excluded.
- Starts with Microsoft.
- Starts with System.
- Starts with Windows.
- testhost
- mscorlib
- System
- netstandard
- WindowsBase

Example:
```xml
<Weavers VerifyAssembly="True">
  <Cauldron.Interception>
    <OnlyIncludeAssemblies>
      Cauldron. <!-- This will include all assemblies with a name that starts with Cauldron. -->
      AssemblyName <!-- This will include all assemblies with a name that starts with AssemblyName -->
    </OnlyIncludeAssemblies>
  </Cauldron.Interception>
</Weavers>
```
```xml
<Weavers VerifyAssembly="True">
  <Cauldron.Interception OnlyIncludeAssemblies="AssemblyName, Cauldron."/>
</Weavers>
```