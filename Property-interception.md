There are 2 types of property interceptors; the __[IPropertyGetterInterceptor](https://capgemini.github.io/Cauldron/netstandard/html/e6ff19aa-45e3-f4b8-3983-05e3768fefce.htm)__ and the __[IPropertySetterInterceptor](https://capgemini.github.io/Cauldron/netstandard/html/dca3879b-58e5-e2bd-f932-e9af8364f3c4.htm)__.<br/>
The setter and getter interceptors can be combined into one attribute if it is required to intercept both getter and setter. An interface that combines both interfaces also exists: __[IPropertyInterceptor](https://capgemini.github.io/Cauldron/netstandard/html/f75b5d21-d475-8d35-f5b2-0ffe269dc39a.htm)__.
<br/>
It is also possible to force the weaver to initialize the property interceptors on object construction. To enable this, the interceptor has to implement the __[IPropertyInterceptorInitialize](https://capgemini.github.io/Cauldron/netstandard/html/0aba377f-eaa7-da22-794b-d19b55568f11.htm)__ interface.
# Example
A sample implementation of a getter and setter interceptor.
```c#
    [AttributeUsage(AttributeTargets.Property, AllowMultiple = false, Inherited = false)]
    public class InterceptorGetAttribute : Attribute, IPropertyGetterInterceptor, IPropertySetterInterceptor
    {
        public void OnException(Exception e)
        {
        }

        public void OnExit()
        {
        }

        public void OnGet(PropertyInterceptionInfo propertyInterceptionInfo, object value)
        {
            if (value == null || value.ToString() == "Hello")
                propertyInterceptionInfo.SetValue("New String");
        }

        public bool OnSet(PropertyInterceptionInfo propertyInterceptionInfo, object oldValue, object newValue)
        {
            if (ComparerUtils.Equals(oldValue, newValue))
                return true;

            return false;
        }
    }
```
Your code:
```c#
    public class SampleClass
    {
        [PropertyInterceptor]
        public string SampleProperty { get; private set; }
    }
```
What gets compiled:
```c#
    public class SampleClass
    {
        [DebuggerBrowsable(DebuggerBrowsableState.Never)]
        private PropertyInterceptionInfo <SampleProperty>k_propertyinterceptioninfo;

        public string SampleProperty
        {
            get
            {
                PropertyInterceptorAttribute propertyInterceptorAttribute = new PropertyInterceptorAttribute();

                if(this.<SampleProperty>k_propertyinterceptioninfo == null)
                {
                    this.<SampleProperty>k_propertyinterceptioninfo = new PropertyInterceptionInfo(
                        MethodBase.GetMethodFromHandle(methodof(SampleClass.get_SampleProperty()).MethodHandle, typeof(SampleClass).TypeHandle), 
                        MethodBase.GetMethodFromHandle(methodof(SampleClass.set_SampleProperty(string)).MethodHandle, typeof(SampleClass).TypeHandle), 
                        "SampleProperty", 
                        typeof(string), 
                        this, 
                        null, 
                        new Action<object>(this.<SampleProperty>m_setteraction));
                }

                try
                {
                    propertyInterceptorAttribute.OnGet(this.<SampleProperty>k_propertyinterceptioninfo, this.<SampleProperty>k__BackingField);
                    return this.<SampleProperty>k__BackingField;
                }
                catch (Exception e)
                {
                    propertyInterceptorAttribute.OnException(e);
                    throw;
                }
                finally
                {
                    propertyInterceptorAttribute.OnExit();
                }
            }
            private set
            {
                PropertyInterceptorAttribute propertyInterceptorAttribute = new PropertyInterceptorAttribute();

                if(this.<SampleProperty>k_propertyinterceptioninfo == null)
                {
                    this.<SampleProperty>k_propertyinterceptioninfo = new PropertyInterceptionInfo(
                        MethodBase.GetMethodFromHandle(methodof(SampleClass.get_SampleProperty()).MethodHandle, typeof(SampleClass).TypeHandle), 
                        MethodBase.GetMethodFromHandle(methodof(SampleClass.set_SampleProperty(string)).MethodHandle, typeof(SampleClass).TypeHandle), 
                        "SampleProperty", 
                        typeof(string), 
                        this, 
                        null, 
                        new Action<object>(this.<SampleProperty>m_setteraction));
                }

                try
                {
                    if (!propertyInterceptorAttribute.OnSet(this.<SampleProperty>k_propertyinterceptioninfo, this.<SampleProperty>k__BackingField, value))
                    {
                        this.<SampleProperty>k__BackingField = value;
                    }
                }
                catch (Exception e)
                {
                    propertyInterceptorAttribute.OnException(e);
                    throw;
                }
                finally
                {
                    propertyInterceptorAttribute.OnExit();
                }
            }
        }

        private void <SampleProperty>m_setteraction(object value)
        {
            this.<SampleProperty>k__BackingField = Convert.ToString(value);
        }
    }
```
Types that implements the IEnumerable<> interface will also have a specialized implementation in the setter action method.<br/>
For example in the case of the following:
```c#
    [PropertyInterceptor]
    public List<string> Property { get; set; }
```
This is whats gets compiled for the setter action:
```c#
    private void <Property>m_setteraction(object value)
    {
        if (this.<Property>k__BackingField == null)
        {
            this.<Property>k__BackingField = new List<string>();
        }

        if (value == null)
        {
            this.<Property>k__BackingField.Clear();
        }
        else
        {
            this.<Property>k__BackingField.AddRange((value as IEnumerable).Cast<string>());
        }
    }
```