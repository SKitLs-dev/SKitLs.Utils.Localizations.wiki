# SKitLs.Utils.Localizations

The project provides mechanisms for automatic localization of your application content. Using the project's capabilities, instead of hard-coded strings, you can replace text interface elements in the code with their keys and move all string values ​​into separate localization packages.
Keys will be automatically resolved in the required language and substituted before display.

[RU Home Page Available](https://github.com/SKitLs-dev/SKitLs.Utils.Localizations/wiki/Home-RU)

# Contents
* [Usage Example](#Usage-Example)
  * [Create Language Pack](#Create-Language-Pack)
  * [Access Language Packs](#Access-Language-Packs)
  * [Resolve Strings](#Resolve-Strings)
* [Model](#Model)
  * [ILocalizator](#ILocalizator)
    * [StoredLocalizator](#StoredLocalizator)
  * [LangHelper](#LangHelper)
* Real Case: [How to create localized console interface with supported language changing](#Program-Example)
  * [Code](#Code)
  * [Outputs](#Outputs)
* [Localizators Performance Comparison](#Localizators-Performance-Comparison)

[IETF-Lang]: https://en.wikipedia.org/wiki/IETF_language_tag
[IETF-Lang-MUsed]: https://en.wikipedia.org/wiki/IETF_language_tag#List_of_common_primary_language_subtags

# Usage Example

## Create Language Pack

At the moment only JSON packs are available. To create one use next pattern: `{lang}*.json` where {lang} is [IETF language tag][IETF-Lang]. You can type anything instead of '*' char (ex. `en.app.json`).

Language pack contains dictionary with the pattern: `"key": "value"`. Values supports `{0}` tags for [formatting](https://learn.microsoft.com/en-us/dotnet/api/system.string.format?view=net-8.0).

Here is example packs content:

`en.json`
```JSON
{
  "typeLang": "Type language key (or {0}):",
  "exitKey": "exit",
  "example": "Language switched to English",
  "formatMe": "You have typed: \"{0}\"",

  "excep.LangNotSupported": "This language is not supported"
}
```

`es.json`
```JSON
{
  "typeLang": "Escriba la clave de idioma (o {0}):",
  "exitKey": "salir",
  "example": "Idioma cambiado a español",
  "formatMe": "Has escrito: \"{0}\"",

  "excep.LangNotSupported": "El idioma ingresado no es compatible"
}
```

`ru.json`
```JSON
{
  "typeLang": "Введите язык (или {0}):",
  "exitKey": "выйти",
  "example": "Язык сменён на русский",
  "formatMe": "Вы ввели: \"{0}\"",

  "excep.LangNotSupported":  "Введённый язык не поддерживается"
}
```

## Access Language Packs

To get langpacks initialize a new instance of [`ILocalizator`](#ILocalizator). The only implementation at the moment is [`StoredLocalizator`](#StoredLocalizator). Create one, using the path to your saved packs.

```C#
var storage = new StoredLocalizator("locals");
```

In this example your projects' hierarchy could look like this:

> * YourProject
>   * /locals
>     * en.json
>     * es.json
>     * ru.json
>   * Program.cs

## Resolve Strings

To resolve appropriate string use `ILocalizator.ResolveString(...)` or `ILocalizator.ResolveStringOrFallback(...)` methods. You can pass `params string[]` to format resolved string.

```C#
var helloMessage = storage.ResolveString(
    lang: LanguageCode.EN,
    key: "typeLang",
    format: exitKey);
```

Assuming `exitKey = "exit"` this code will return `Type language key (or exit):` (based on [language pack](#Create-Language-Pack)).

See [Program Example section](#Program-Example) to get the real code for clarity.

_[Back to Contents](#Contents)_


# Model

| Type           | Member            | Description
| :------------: | :---------------: | ---------------
| `enum`         | LanguageCode      | Represents some of the more commonly used primary [language subtags][IETF-Lang-MUsed].
| `interface`    | [ILocalizator](#ILocalizator)            | Provides a specialized mechanism for localizing strings based on the given language key.
| `class`        | [StoredLocalizator](#StoredLocalizator ) | `ILocalizator` default implementation. Optimizes performance by preloading all localizations.
| `static class` | [LangHelper](#LangHelper)                | Provides helper methods for working with language codes.

## ILocalizator

| Type           | Member                         | Description
| :------------: | :----------------------------- | ---------------
| `string`       | `NotDefinedKey`                | The key for the "NotDefined" message.
| `LanguageCode` | `DefaultLanguage`              | The default language code.
| `string`       | `LocalsPath`                   | The path to the localization resource files.
| `string?`      | `ResolveString(...)`           | Resolves the localized string for the specified language key and key identifier.
| `string`       | `ResolveStringOrFallback(...)` | Resolves the localized string for the specified language key and key identifier or returns a fallback string.

### StoredLocalizator

The `StoredLocalizator` is `ILocalizator` default implementation.

Optimizes performance by preloading all localizations to the `Dictionary<string, Dictionary<LanguageCode, string>> Localizations` during initialization. Trading memory consumption for increased speed.

### GateLocalizator

The `GateLocalizator` is `ILocalizator` default implementation.

Reduces memory load by resolving the required dictionary during run-time. Degrades processing speed.

### FastAccessLocalizator

_**Not Implemented Yet**_

Stores part of the most used strings in-memory.

See [Localizators Performance Comparison](#Localizators-Performance-Comparison).

## LangHelper

Special static class, provides helper methods for working with language codes.

| Type           | Member                         | Description
| :------------: | :----------------------------- | ---------------
| `LanguageCode` | `FromTag(string tag)`          | Converts a language tag to a corresponding `LanguageCode` enumeration value.

# Program Example

### The idea

A localized console interface that allows you to change your language.

### Details

This code in a `while (true)` loop will ask the user to enter the language code.

After changing the language, the program will notify about this and update the default language.

If the language is not supported, an error will be thrown with a localized message code.

## Code

_v.3.0.1_

```C#
    internal class Program
    {
        static void Main(string[] args)
        {
            // Initialize new ILocalizator
            var storage = new StoredLocalizator("locals");

            while (true)
            {
                try
                {
                    // Get localization for the "exit" key
                    // Use null-lang to use default one
                    var exitKey = storage.ResolveString(
                        lang: null,
                        key: "exitKey",
                        resolveDefault: true)
                        ?? throw new ArgumentException("excep.LangNotSupported");

                    // Get Hello-Message and format with "exit" button
                    var helloMessage = storage.ResolveString(
                        lang: null,
                        key: "typeLang",
                        resolveDefault: true,
                        format: exitKey);
                    Console.WriteLine(helloMessage);

                    // Get input
                    var input = Console.ReadLine();

                    if (string.IsNullOrEmpty(input))
                        continue;
                    if (input.Equals(exitKey, StringComparison.CurrentCultureIgnoreCase))
                        break;

                    // Get lang enum from input tag
                    var lang = LangHelper.FromTag(input.Replace("+", ""));

                    string? resolved = null;
                    if (input.Contains('+'))
                    {
                        resolved = storage.ResolveStringOrFallback(lang, "notdef", true);
                    }
                    else
                    {
                        resolved = storage.ResolveString(lang, "example", false) ?? throw new ArgumentException("excep.LangNotSupported");
                        
                        // Update default language
                        storage.DefaultLanguage = lang;
                    }
                    
                    Console.WriteLine(resolved);
                }
                catch (ArgumentException e)
                {
                    var errorMes = storage.ResolveString(LanguageCode.EN, e.Message, true);
                    Console.WriteLine(errorMes);
                }
            }
        }
    }
```

## Outputs

![Output example](https://github.com/SKitLs-dev/SKitLs.Utils.Localizations/assets/133913792/c1464047-3b8f-4731-9aa7-9b4e2c9c91c6)

_[Back to Contents](#Contents)_


# Localizators Performance Comparison

The graphs below compare speed and memory usage for [StoredLocalizator](#StoredLocalizator) and [GateLocalizator](#GateLocalizator) depending on the amount of localized strings.

![Speed Comparison](https://github.com/SKitLs-dev/SKitLs.Utils.Localizations/blob/master/docs/img/SpeedC.png)

![Memory Comparison](https://github.com/SKitLs-dev/SKitLs.Utils.Localizations/blob/master/docs/img/MemoryC.png)

[Source Calculations](https://github.com/SKitLs-dev/SKitLs.Utils.Localizations/blob/master/docs/LocalizatorsComparison.xlsx)

_[Back to Contents](#Contents)_