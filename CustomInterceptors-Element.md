Cauldron Interception default folder for its custom/scripted interceptors is the "Interceptors" folder, which is located in the projects root directory. With the "CustomInterceptors" element it is also possible to define a custom location for the interceptors.

- Multiple paths are possible - Each path should be separated with a line feed.
- The following placeholders can be used: $(SolutionPath) and $(ProjectDir)
- The paths are interpreted as search pattern (see [Directory.GetFiles](https://msdn.microsoft.com/en-us/library/wz42302f(v=vs.110).aspx))

Example:
```xml
<Weavers VerifyAssembly="True">
  <Cauldron.Interception>
    <CustomInterceptors>
      $(SolutionPath)MyInterceptors\Logger*.csx
      $(SolutionPath)MyInterceptors\*.dll
      D:\CoolInterceptors\*.csx
    </CustomInterceptors>
  </Cauldron.Interception>
</Weavers>
```
```xml
<Weavers VerifyAssembly="True">
  <Cauldron.Interception CustomInterceptors="$(SolutionPath)MyInterceptors\Logger*.csx, $(SolutionPath)MyInterceptors\*.dll, D:\CoolInterceptors\*.csx"/>
</Weavers>
```