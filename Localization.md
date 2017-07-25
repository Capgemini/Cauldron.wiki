## Cauldron.Core
The convertion extensions (ToDouble, ToFloat, ToInteger, ...) are converted using the _CurrentCulture_ in .NET Desktop and _Windows.System.UserProfile.GlobalizationPreferences.Languages[0]_ in UWP by default. There are also a built-in en-US formatted versions of the convertion extensions (ToDoubleUS, ToFloatUS, ...).
## Cauldron.XAML
Cauldron XAML uses Cauldron.Localization to localize some of the most common words (e.g. OK, Cancel, Copy, Close...) used in GUIs. These word are translated in german, english, chinese, greek, japanese, korean, lituanian, portuguese, russian, spanish, swedish, thai and french. **Feel free to add new languages or to correct existing ones.**
## Cauldron.Localization
The Locale class is a singleton dictionary that can be loaded with different translations from various sources. The source itself is required to implement the _ILocalizationSource_ interface. The [Local class](https://capgemini.github.io/Cauldron/desktop/html/T_Cauldron_Localization_Locale.htm) is also capable of converting numeric values to a readable string representation.<br/>long, int, ulong and uint are formatted using {0:#,#} format string. <br/>double, float and decimal are formatted using {0:#,#.00} format string. <br/>Enums are formatted to $"{value} - {name}".<br/>
_Locale_ adds a char to the end of the string if it was unable to find the key in any of the sources. This char can be changed with the [MissingLocalizationIndicator](https://Capgemini.github.io/Cauldron/desktop/html/P_Cauldron_Localization_Local_MissingLocalizationIndicator.htm) property.
<br/>See [Locale.Item](https://Capgemini.github.io/Cauldron/desktop/html/P_Cauldron_Localization_Locale_Item.htm).
<br/><br/>
Cauldron.Localization also comes with 2 pre-implemented localization-sources: __JsonLocalizationSourceBase\<T\>__ and __YamlLocalizationSourceBase\<T\>__.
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