---
title: Получить текст на языке LocalizableMessagePlural::localize
description: Метод LocalizableMessagePlural::localize возвращает текст фразы в форме для заданного числа на нужном языке или null, если фразы нет.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `LocalizableMessagePlural::localize` возвращает текст фразы в форме, которая согласуется с числом из конструктора. Метод реализует [LocalizableMessageInterface::localize](../localizable-message-interface/localize.md).

Сигнатура метода в классе `Bitrix\Main\Localization\LocalizableMessagePlural`:

```php
public function localize(string $language): ?string
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| language\* | `string` | Задает код языка, например `en` |

## Возвращаемое значение

Метод возвращает текст фразы с заменами из конструктора или `null`, если фразы нет. Форму выбирает метод [Loc::getPluralForm](../loc/get-plural-form.md) по числу из конструктора и заданному языку.

## Особенности

- Сначала метод ищет фразу методом [Loc::getMessagePlural](../loc/get-message-plural.md). Тот берет фразу с кодом из конструктора и окончанием `_PLURAL_<номер формы>`. Если такой фразы нет, метод берет фразу с окончанием `_PLURAL_1`, а если нет и ее — возвращает `null`.
- Если фраза не нашлась, метод загружает языковой файл методом [Loc::loadLanguageFile](../loc/load-language-file.md) для файла фразы из конструктора и ищет еще раз.
- Класс `Loc` загружает языковой файл сначала на языке по умолчанию, затем на заданном языке. Если на заданном языке фразы или файла нет, остается текст на языке по умолчанию. Метод [Loc::getDefaultLang](../loc/get-default-lang.md) возвращает язык по умолчанию.
- Метод находит фразу с тем же кодом, если ее уже загрузили в этом запросе из другого файла. Давайте фразам коды с префиксом своего модуля, чтобы коды не совпадали.
- Язык из конструктора на метод не влияет. Он нужен только при приведении объекта к строке.

## Примеры

**Пример.** Код получает фразу валидатора длины для чисел 1, 2 и 5 на русском языке, затем для числа 5 на английском языке и для несуществующего кода:

```php
<?php
use Bitrix\Main\Localization\LocalizableMessagePlural;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$phraseFile = $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/lib/Validation/Validator/LengthValidator.php';

foreach ([1, 2, 5] as $min)
{
    $message = new LocalizableMessagePlural(
        'MAIN_VALIDATION_LENGTH_INVALID_MIN',
        $min,
        ['#MIN#' => $min],
        null,
        $phraseFile
    );

    echo $message->localize('ru') . PHP_EOL;
}

$message = new LocalizableMessagePlural('MAIN_VALIDATION_LENGTH_INVALID_MIN', 5, ['#MIN#' => 5], null, $phraseFile);

echo $message->localize('en') . PHP_EOL;
var_dump((new LocalizableMessagePlural('DEMO_API_UNKNOWN_PHRASE', 2))->localize('en'));
```

Код выведет:

```text
Длина строки должна быть не меньше, чем 1 знак
Длина строки должна быть не меньше, чем 2 знака
Длина строки должна быть не меньше, чем 5 знаков
String length must be at least 5 characters.
NULL
```

Для английского языка все три формы этой фразы одинаковы, поэтому текст не зависит от числа. Для несуществующего кода метод возвращает `null`.

## Смотрите также

- [LocalizableMessagePlural::__construct](construct.md)
- [Loc::getMessagePlural](../loc/get-message-plural.md)
- [Loc::getPluralForm](../loc/get-plural-form.md)
- [LocalizableMessage::localize](../localizable-message/localize.md)
