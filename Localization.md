The [__Locale__](https://capgemini.github.io/Cauldron/win32/html/T_Cauldron_Localization_Locale.htm) class is a singleton dictionary that can be loaded with different translations from various sources. The source itself is required to implement the [__ILocalizationSource__](https://capgemini.github.io/Cauldron/win32/html/T_Cauldron_Localization_ILocalizationSource.htm) interface. The [__Locale__](https://capgemini.github.io/Cauldron/win32/html/T_Cauldron_Localization_Locale.htm) class is also capable of converting numeric values to a readable string representation.<br/>long, int, ulong and uint are formatted using {0:#,#} format string. <br/>double, float and decimal are formatted using {0:#,#.00} format string. <br/>Enums are formatted to $"{value} - {name}".<br/>
_Locale_ adds a char to the end of the string if it was unable to find the key in any of the sources. This char can be changed with the [MissingLocalizationIndicator](https://capgemini.github.io/Cauldron/win32/html/P_Cauldron_Localization_Locale_MissingLocalizationIndicator.htm) property.
<br/>
Cauldron.Localization also comes with 2 pre-implemented localization-sources: [__JsonLocalizationSourceBase\<T\>__](https://capgemini.github.io/Cauldron/win32/html/T_Cauldron_Localization_JsonLocalizationSourceBase_1.htm) and [__YamlLocalizationSourceBase\<T\>__](https://capgemini.github.io/Cauldron/win32/html/T_Cauldron_Localization_YamlLocalizationSourceBase_1.htm).
<br/>
<br/>
The [__convertion extensions__](https://capgemini.github.io/Cauldron/win32/html/T_Cauldron_ExtensionsConvertions.htm) (ToDouble, ToFloat, ToInteger, ...) are converted using the _CurrentCulture_ in .NET Desktop and _Windows.System.UserProfile.GlobalizationPreferences.Languages[0]_ in UWP by default. There are also a built-in en-US formatted versions of the convertion extensions (ToDoubleUS, ToFloatUS, ...).
<br/>
You can change this globally by changing the culture of [__Locale.CultureInfo__](https://capgemini.github.io/Cauldron/win32/html/P_Cauldron_Localization_Locale_CultureInfo.htm)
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