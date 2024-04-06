# SKitLs.Utils.Localizations

Проект предоставляет механизмы для автоматической локализации контента вашего приложения. С помощью возможностей проекта вместо хард-кода строк вы можете заменить в коде текстовые элементы интерфейса на их ключи и вынести все строковые значения в отдельные пакеты локализации.
Ключи будут автоматически разрешены на нужном языке и подставлены перед отображением.

# Содержание
* [Пример Использования](#Пример-Использования)
  * [Создание Языкового Пакета](#Создание-Языкового-Пакета)
  * [Получение Доступа к Пакетам](#Получение-Доступа-к-Пакетам)
  * [Локализация Строк](#Локализация-Строк)
* [Модель](#Модель)
  * [ILocalizator](#ILocalizator)
    * [StoredLocalizator](#StoredLocalizator)
  * [LangHelper](#LangHelper)
* Кейс: [Создание консоли с локализованным интерфейсом и сменой языка](#Пример-Программы)
  * [Код](#Код)
  * [Вывод](#Вывод)

[IETF-Lang]: https://en.wikipedia.org/wiki/IETF_language_tag
[IETF-Lang-MUsed]: https://en.wikipedia.org/wiki/IETF_language_tag#List_of_common_primary_language_subtags

# Пример Использования

## Создание Языкового Пакета

На данный момент доступны только пакеты JSON. Чтобы создать пакет локализации, используйте следующий шаблон: `{lang}*.json`, где {lang} — это [языковой тег IETF][IETF-Lang]. Вместо символа '*' вы можете ввести что угодно (например, `en.app.json`).

Языковой пакет содержит словарь с парами: `"ключ": "значение"`. Значения ​​поддерживают теги `{0}` для [форматирования](https://learn.microsoft.com/en-us/dotnet/api/system.string.format?view=net-8.0).

Пример содержимого пакетов:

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

## Получение Доступа к Пакетам

Чтобы получить доступ к языковым пакетам, инициализируйте новый экземпляр [`ILocalizator`](#ILocalizator). Единственная реализация на данный момент — [`StoredLocalizator`](#StoredLocalizator). Создайте его, используя путь к сохраненным пакетам.

```C#
var storage = new StoredLocalizator("locals");
```

В этом примере иерархия вашего проекта может выглядеть следующим образом:

> * YourProject
>   * /locals
>     * en.json
>     * es.json
>     * ru.json
>   * Program.cs

## Локализация Строк

Чтобы разрешить соответствующую строку, используйте методы `ILocalizator.ResolveString(...)` или `ILocalizator.ResolveStringOrFallback(...)`. Вы можете передать `params string[]` для форматирования полученной строки.

```C#
var helloMessage = storage.ResolveString(
    lang: LanguageCode.EN,
    key: "typeLang",
    resolveDefault: true,
    format: exitKey);
```

Считая, что `exitKey = "exit"`, код вернет строку `Type language key (or exit):` (на основе [языкового пакета](#Создание-Языкового-Пакета)).

См. раздел [Пример программы](#Пример-Программы), чтобы получить реальный код для ясности.

_[К содержанию](#Содержание)_


# Модель

В таблице ниже приведены основные элементы проекта.

| Type           | Member            | Description
| :------------: | :---------------: | ---------------
| `enum`         | LanguageCode      | Представляет некоторые из наиболее часто используемых основных [языковых субтегов][IETF-Lang-MUsed].
| `interface`    | [ILocalizator](#ILocalizator)            | Предоставляет механизм локализации строк на основе заданного языкового ключа.
| `class`        | [StoredLocalizator](#StoredLocalizator ) | Реализация `ILocalizator`. Оптимизирует производительность за счет предварительной загрузки всех локализаций.
| `static class` | [LangHelper](#LangHelper)                | Предоставляет вспомогательные методы для работы с языковыми кодами.

## ILocalizator

| Type           | Member                         | Description
| :------------: | :----------------------------- | ---------------
| `string`       | `NotDefinedKey`                | Ключ для сообщения «NotDefined».
| `LanguageCode` | `DefaultLanguage`              | Код языка по умолчанию.
| `string`       | `LocalsPath`                   | Путь к файлам ресурсов локализации.
| `string?`      | `ResolveString(...)`           | Разрешает локализованную строку для указанного языка по ключу.
| `string`       | `ResolveStringOrFallback(...)` | Разрешает локализованную строку для указанного языка по ключу или возвращает строку-предупреждение.

### StoredLocalizator

`StoredLocalizator` — одна из реализаций `ILocalizator`.

Оптимизирует производительность за счет предварительной загрузки всех локализаций в `Dictionary<string, Dictionary<LanguageCode, string>> Localizations` во время инициализации. Увеличивает скорость обработки, потребляя больше памяти.

## LangHelper

Специальный статический класс, предоставляет вспомогательные методы для работы с языковыми кодами.

| Type           | Member                         | Description
| :------------: | :----------------------------- | ---------------
| `LanguageCode` | `FromTag(string tag)`          | Преобразует языковой тег в соответствующее значение enum `LanguageCode`.

# Пример Программы

### Идея

Локализованный интерфейс консоли, позволяющий менять язык.

### Детали

Этот код в цикле while (true) попросит пользователя ввести код языка.

После смены языка программа обновляет язык по умолчанию и уведомляет об этом пользователя.

Если язык не поддерживается, будет выдана ошибка с локализованным по коду сообщением.

## Код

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

## Вывод

![Output example](https://github.com/SKitLs-dev/SKitLs.Utils.Localizations/assets/133913792/c1464047-3b8f-4731-9aa7-9b4e2c9c91c6)

_[Back to Contents](#Contents)_