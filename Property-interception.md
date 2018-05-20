There are 2 types of property interceptors; the __[IPropertyGetterInterceptor](https://capgemini.github.io/Cauldron/netstandard/html/e6ff19aa-45e3-f4b8-3983-05e3768fefce.htm)__ and the __[IPropertySetterInterceptor](https://capgemini.github.io/Cauldron/netstandard/html/dca3879b-58e5-e2bd-f932-e9af8364f3c4.htm)__.<br/>
The setter and getter interceptors can be combined into one attribute if it is required to intercept both getter and setter. An interface that combines both interfaces also exists: __[IPropertyInterceptor](https://capgemini.github.io/Cauldron/netstandard/html/f75b5d21-d475-8d35-f5b2-0ffe269dc39a.htm)__.
<br/>
It is also possible to force the weaver to initialize the property interceptors on object construction. To enable this, the interceptor has to implement the __[IPropertyInterceptorInitialize](https://capgemini.github.io/Cauldron/netstandard/html/0aba377f-eaa7-da22-794b-d19b55568f11.htm)__ interface.
# Example
A sample implementation of a getter and setter interceptor.
```c#
    [InterceptorOptions(AlwaysCreateNewInstance = true)]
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
        [NonSerialized]
        private PropertyInterceptionInfo propertyinterceptioninfo;

        [CompilerGenerated]
        private string sampleProperty;

        public string SampleProperty
        {
            get
            {
                var propertyInterceptorAttribute = new PropertyInterceptorAttribute();

                if(this.propertyinterceptioninfo == null)
                {
                    this.propertyinterceptioninfo = new PropertyInterceptionInfo(
                        methodof(get_SampleProperty), 
                        methodof(set_SampleProperty), 
                        "SampleProperty", 
                        typeof(string), 
                        this, 
                        null, 
                        new Action<object>(this.m_setteraction));
                }

                try
                {
                    propertyInterceptorAttribute.OnGet(this.propertyinterceptioninfo, this.sampleProperty);
                    return this.sampleProperty;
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

                if(this.propertyinterceptioninfo == null)
                {
                    this.propertyinterceptioninfo = new PropertyInterceptionInfo(
                        methodof(get_SampleProperty), 
                        methodof(set_SampleProperty), 
                        "SampleProperty", 
                        typeof(string), 
                        this, 
                        null, 
                        new Action<object>(this.m_setteraction));
                }

                try
                {
                    if (!propertyInterceptorAttribute.OnSet(this.propertyinterceptioninfo, this.sampleProperty, value))
                    {
                        this.sampleProperty = value;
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

        private void m_setteraction(object value)
        {
            this.sampleProperty = Convert.ToString(value);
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