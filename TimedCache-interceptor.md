The TimedCache interceptor can be used to cache a method's return value for a period of time. The time period can be defined directly in the attribute. The default time-span is 30 minutes.<br/>
__The TimeCache interceptor is only available for the Net45x and Net46x version of Cauldron.__
### Implementation
The cache is implemented using the default [System.Runtime.Caching.MemoryCache](https://msdn.microsoft.com/en-us/library/system.runtime.caching.memorycache(v=vs.110).aspx) from the .NET Framework.
### Cache Key
The key required to identify the cached value is a hash (Sha256) of the method's full name and the method's arguments. The passed arguments needs to have a proper implementation of [Object.GetHashCode](https://msdn.microsoft.com/de-de/library/system.object.gethashcode(v=vs.110).aspx) and the [Object.ToString](https://msdn.microsoft.com/de-de/library/system.object.tostring(v=vs.110).aspx) (not the default type name) method in order to guarantee the uniqueness of the key.<br/>
A method with e.g. 2 arguments, both accepting null, will generate a different key depending on which of the values is null.<br/>
For example:
```cs
[TimedCache]
public string GetData(long? arg1, long? arg2)
{
...
}
``` 
The method above can be invoked like following:
```cs
GetData(null, null); // 1
GetData(null, 20); // 2
GetData(20, null); // 3
```
Call 2 and 3 will generate different keys.

### Usage Example
```cs
[TimedCache(2000 /* 2000 seconds */)]
public UserDto GetUserDto(string username, int userId)
{
    ...
}
```
```cs
[TimedCache]
public async Task<AddressDataDto> GetSenderAddressDataAsync(IUser sender)
{
    ...
}
```
```cs
[TimedCache(10)]
public IEnumerable<int> GetEverything()
{
    ...
}
```
### Reseting the cache
The cache can be reseted by invoking the [__TimedCacheChangeMonitor.Clear()__](https://capgemini.github.io/Cauldron/win32/html/M_Cauldron_Core_Interceptors_TimedCacheChangeMonitor_Clear.htm) method.

### Known issues
- It does not work on methods that returns void and Task
- It does not work on async methods without the async keyword
- Unable to dig for gold
