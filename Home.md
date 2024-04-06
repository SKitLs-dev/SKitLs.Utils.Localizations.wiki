# SKitLs.Utils.Localizations

# Contents

# Usage Example

## Create Language Pack

At the moment only JSON packs are available. To create one use next pattern: `{lang}*.json` where {lang} is [IETF language tag](https://en.wikipedia.org/wiki/IETF_language_tag). You can type anything instead of '*' char (ex. `en.app.json`).

Language pack contains dictionary with the pattern: `"key": "value"`. Values supports `{0}` tags for [formatting](https://learn.microsoft.com/en-us/dotnet/api/system.string.format?view=net-8.0).

Here is example packs content:

`en.json`
```JSON
{
  "typeLang": "Type language key (or {0}):",
  "exitKey": "exit",
  "example": "Language switched to English",
  "formatMe": "You have typed: \"{0}\""
}
```

`es.json`
```JSON
{
  "typeLang": "Escriba la clave de idioma (o {0}):",
  "exitKey": "salir",
  "example": "Idioma cambiado a español",
  "formatMe": "Has escrito: \"{0}\""
}
```

`ru.json`
```JSON
{
  "typeLang": "Введите язык (или {0}):",
  "exitKey": "выйти",
  "example": "Язык сменён на русский",
  "formatMe": "Вы ввели: \"{0}\""
}
```

## Get Language Packs

To get langpacks initialize a new instance of `ILocalizator`. The only implementation at the moment is `StoredLocalizator`. Create one, using the path to your saved packs.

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

To resolve appropriate string use `ILocalizator.ResolveString(...)` or `ILocalizator.ResolveStringOrFallback(...)` methods.

```C#

_[Back to Contents](#Contents)_

# Model

## Usage

1. Create locals JSON

    "path/to/locals/en.name.json"
    ```JSON
    {
        "local.KeyNotDefined": "String with a key {1} is not defined in language {0} ({2}). Format params: ",
        "welcome_message": "Welcome to the project!",
        "greeting": "Welcome, {0}!",
        "farewell_message": "See you soon!"
    }
    ```

    "path/to/locals/ru.name.json"
    ```JSON
    {
        "local.KeyNotDefined": "Строка с ключом {1} не определена в языковом пакете {0} ({2}). Параметры форматирования: ",
        "welcome_message": "Добро пожаловать в проект!",
        "greeting": "Добро пожаловать, {0}!",
        "farewell_message": "До встречи!"
    }
    ```

    "path/to/locals/fr.name.json"
    ```JSON
    {
        "local.KeyNotDefined": "La chaîne avec une clé {1} n'est pas définie dans le langage {0} ({2}). Paramètres de format: ",
        "welcome_message": "Bienvenue dans le projet!",
        "greeting": "Bienvenue, {0}!",
    }
    ```

    "path/to/locals/es.name.json"
    ```JSON
    { }
    ```

2. Initialize the DefaultLocalizator:

    ```C#
    ILocalizator localizator = new DefaultLocalizator("path/to/locals"); // "resources/locals" by default
    ```

3. Resolve Localized Strings:

    ```C#
    // Example: Resolve a localized string for the English language (EN) with a specific key.
    string localizedString = localizator.ResolveString(LangKey.EN, "welcome_message");
    // -> Welcome to the project!

    // Example: Resolve a localized string with format parameters.
    string formattedString = localizator.ResolveString(LangKey.RU, "greeting", "John Doe");
    // -> Добро пожаловать, John Doe!
    ```

4. Fallback Localization:

    ```C#
    // Example: Fallback to English (EN) if the string is not defined in the specified language.
    string fallbackString = localizator.ResolveString(LangKey.FR, "farewell_message");
    // [FR.farewell_message = None] => [EN.farewell_message]
    // -> See you soon!

    // Example: Fallback to a predefined "Not Defined" string with format parameters.
    string notDefinedString = localizator.ResolveString(LangKey.ES, "invalid_input", "param1", "param2");
    // [ES.invalid_input = None] => [EN.invalid_input = None] => [EN.NotDefined]
    // -> String with a key invalid_input is not defined in language ES ("path/to/locals"). Format params: param1, param2.
    ```

By following these steps, you can seamlessly integrate the localization framework into your project, ensuring a smooth and localized user experience.

Customize the localization resource files to cater to different language options and enhance the international appeal of your application.