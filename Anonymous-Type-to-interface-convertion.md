In some special cases (e.g. unit tests) it may be required to convert an anonymous type to a type that implements a certain interface. The _CreateType<T>(object)_ extension (**Cauldron.Interception** Fody addins) offers this functionality.<br/>
To achieve this a new type is weaved into your assembly.<br/><br/>
Example:
```c#
    private static void Main(string[] args)
    {
        var sample = new { Index = 0, Name = "Hello" }.CreateType<ISampleInterface>();
        Console.WriteLine(sample.Name);
    }
```
What gets compiled:
```c#
    private static void Main(string[] args)
    {
        var sample = AnonAssign(new
        {
            Index = 0,
            Name = "Hello"
        });
        Console.WriteLine(sample.Name);
    }
    
    [EditorBrowsable(EditorBrowsableState.Never)]
    private static SampleInterfaceCauldronAnonymousType AnonAssign(AnonymousType<int, string> anonymousType)
    {
        return new SampleInterfaceCauldronAnonymousType
        {
            Index = anonymousType.Index,
            Name = anonymousType.Name
        };
    }
```
The created type:
```c#
[EditorBrowsable(EditorBrowsableState.Never)]
[Serializable]
public sealed class SampleInterfaceCauldronAnonymousType : ISampleInterface
{
	public int Index { get; set; }
	public string Name { get; set; }
}
```