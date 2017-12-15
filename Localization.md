## Cauldron.Core
## Cauldron.Localization
The [__Locale__](https://capgemini.github.io/Cauldron/netstandard/html/7411bc80-9dbe-bcd6-e911-34e17772c83e.htm) class is a singleton dictionary that can be loaded with different translations from various sources. The source itself is required to implement the [__ILocalizationSource__](https://capgemini.github.io/Cauldron/netstandard/html/67150fdf-a518-e917-4e76-99acfd167cc3.htm) interface. The [__Locale__](https://capgemini.github.io/Cauldron/netstandard/html/7411bc80-9dbe-bcd6-e911-34e17772c83e.htm) class is also capable of converting numeric values to a readable string representation.<br/>long, int, ulong and uint are formatted using {0:#,#} format string. <br/>double, float and decimal are formatted using {0:#,#.00} format string. <br/>Enums are formatted to $"{value} - {name}".<br/>
_Locale_ adds a char to the end of the string if it was unable to find the key in any of the sources. This char can be changed with the [MissingLocalizationIndicator](https://capgemini.github.io/Cauldron/netstandard/html/7f84e71a-b2ac-53de-1bd2-618cc1a5012b.htm) property.
<br/>
Cauldron.Localization also comes with 2 pre-implemented localization-sources: __JsonLocalizationSourceBase\<T\>__ and __YamlLocalizationSourceBase\<T\>__.
<br/>
<br/>
The [__convertion extensions__](https://capgemini.github.io/Cauldron/netstandard/html/07a9306a-f56d-21df-e851-d78992b69180.htm) (ToDouble, ToFloat, ToInteger, ...) are converted using the _CurrentCulture_ in .NET Desktop and _Windows.System.UserProfile.GlobalizationPreferences.Languages[0]_ in UWP by default. There are also a built-in en-US formatted versions of the convertion extensions (ToDoubleUS, ToFloatUS, ...).
<br/>
You can change this globally by changing the culture of [__Locale.CultureInfo__](https://capgemini.github.io/Cauldron/netstandard/html/916b1c8b-cd12-5031-b03c-b291a139f364.htm)
<br/>
#### Example of a source implementation for a JSON source:
```cs
    
    [Component(typeof(ILocalizationSource), FactoryCreationPolicy.Singleton, 1)]
    public sealed class JsonLocalizationSource : ILocalizationSource
    {
        private IEnumerable<LocalizationKeyValue> localizations;
        public JsonLocalizationSourceBase()
        {
            this.localizations = JsonConvert.DeserializeObject<List<LocalizationKeyValue>>(
                  Assemblies
                       .GetManifestResource("strings.json")
                       .TryEncode())
                  .Cast<LocalizationKeyValue>()
                  .ToArray();
        }

        public IEnumerable<LocalizationKeyValue> GetValues() => this.localizations;
    }
```