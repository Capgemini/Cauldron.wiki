__CreateObject__ is a method extension that makes it possible to "convert" an anonymous type to a type that implements a defined interface. This can come handy in situations where it is an overkill to create a new class.<br/>
Lazy programmers will love this.</br>
### Example
```c#
public IAddressData GetAddress(IUser user)
{
   var data = Factory.Create<IDatabase>().GetAddress(user.UserId);
   return new {
       UserId = user.UserId,
       Country = GetCountryName(data.CountryCode),
       Street = $"{data.Street} {data.StreetNumber}",
       ZipCode = data.ZipCode.ToString(),
       Name = user.Fullname
   }.CreateObject<IAddressData>();
}
```
The weaver will create a new public type that implements _IAddressData_ and it will also add a new method to your class that assigns the value of the anonymous type to the public type.
```cs
private GeneratedTypeThatImplementsIAddressData Assign(TheAnonymousType anon)
{
    return new GeneratedTypeThatImplementsIAddressData
    {
        UserId = anon.UserId,
        Country = anon.Country,
        Street = anon.Street,
        ZipCode = anon.ZipCode,
        Name = anon.Name
    };
}
```
Your original implementation will be modified like the following:
```cs
public IAddressData GetAddress(IUser user)
{
   var data = Factory.Create<IDatabase>().GetAddress(user.UserId);
   return Assign(new {
       UserId = user.UserId,
       Country = GetCountryName(data.CountryCode),
       Street = $"{data.Street} {data.StreetNumber}",
       ZipCode = data.ZipCode.ToString(),
       Name = user.Fullname
   });
}
```
 