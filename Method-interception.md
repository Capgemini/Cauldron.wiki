The __IMethodInterceptor__ interface provides three methods that resembles a try-catch-finally. A class that implements this interface must also inherit from the __Attribute__ class.
For more information regarding the interface [click here](https://capgemini.github.io/Cauldron/netstandard/html/2c72a710-f4ec-4a97-47c5-b73b98c0ae39.htm) 
## Example:
The interceptor attribute implementation.
```c#
    [AttributeUsage(AttributeTargets.Method, AllowMultiple = false, Inherited = false)]
    public class InterceptorAttribute : Attribute, IMethodInterceptor
    {
        public InterceptorAttribute(string name)
        {
            this.Name = name;
        }

        public string Name { get; private set; }

        public void OnEnter(Type declaringType, object instance, MethodBase methodbase, object[] values)
        {
        }

        public void OnException(Exception e)
        {
        }

        public void OnExit()
        {
        }
    }
```
Your code:
```c#
    public class SampleClass
    {
        [Interceptor("Any valid attribute parameter types")]
        public void SampleMethod()
        {
            Debug.WriteLine("Blablablablablabla");
        }
    }
```
What gets compiled.
```c#
    public class SampleClass
    {
        public void SampleMethod()
        {
            var interceptorAttribute = new InterceptorAttribute("Any valid attribute parameter types");

            try
            {
                interceptorAttribute.OnEnter(typeof(SampleClass), this, MethodBase.GetMethodFromHandle(methodof(SampleClass.SampleMethod()).MethodHandle, typeof(SampleClass).TypeHandle), new object[0]);
                Debug.WriteLine("Blablablablablabla");
            }
            catch (Exception e)
            {
                interceptorAttribute.OnException(e);
                throw;
            }
            finally
            {
                interceptorAttribute.OnExit();
            }
        }
    }
```