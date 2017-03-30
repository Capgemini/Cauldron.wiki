The TimedCache interceptor can be used to cache a method's return value for a period of time. The time period can be defined directly in the attribute. The default time-span is 30 minutes.

### Implementation
The cache is implemented using the default [System.Runtime.Caching.MemoryCache](https://msdn.microsoft.com/en-us/library/system.runtime.caching.memorycache(v=vs.110).aspx) from the .NET Framework.
### Cache Key
The key required to identify the cached value is a hash (Sha256) of the method's full name and the method's arguments. The passed arguments needs to have a proper implementation of [Object.GetHashCode](https://msdn.microsoft.com/de-de/library/system.object.gethashcode(v=vs.110).aspx) and the [Object.ToString](https://msdn.microsoft.com/de-de/library/system.object.tostring(v=vs.110).aspx) method in order to guarantee the uniqueness of the key.<br/>_
<br/>
### Example
