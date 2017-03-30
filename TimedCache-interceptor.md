The TimedCache interceptor can be used to cache a method's return value. The implementation itself is using the [System.Runtime.Caching.MemoryCache](https://msdn.microsoft.com/en-us/library/system.runtime.caching.memorycache(v=vs.110).aspx) from the .NET Framework.<br/>
The key required to identify the cached value is a hash (Sha256) from the method's full name and the method's arguments. The passed arguments needs to have a proper implementation of [Object.GetHashCode](https://msdn.microsoft.com/de-de/library/system.object.gethashcode(v=vs.110).aspx) and the [Object.ToString](https://msdn.microsoft.com/de-de/library/system.object.tostring(v=vs.110).aspx) method in order to guarantee the uniqueness of the key.<br/>



__The TimeCache interceptor is only available for the Desktop version of Cauldron.__