Cauldron.Interception forces the loading of referenced assemblies on startup by loading them in the module initializer.
<br/>
With the __ExcludeAssemblies__ it is possible to define which of the referenced assemblies are excluded. 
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
    <ExcludeAssemblies>
      Cauldron. <!-- This will exclude all assemblies with a name that starts with Cauldron. -->
      AssemblyName <!-- This will exclude all assemblies with a name that starts with AssemblyName -->
    </ExcludeAssemblies>
  </Cauldron.Interception>
</Weavers>
```
```xml
<Weavers VerifyAssembly="True">
  <Cauldron.Interception ExcludeAssemblies="AssemblyName, Cauldron."/>
</Weavers>
```