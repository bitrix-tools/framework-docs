---
title: Получить текст на языке LocalizableMessage::localize
description: Метод LocalizableMessage::localize возвращает текст фразы на заданном языке с заменами или null, если фразы нет.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `LocalizableMessage::localize` возвращает текст фразы на заданном языке. Метод реализует [LocalizableMessageInterface::localize](../localizable-message-interface/localize.md).

Сигнатура метода в классе `Bitrix\Main\Localization\LocalizableMessage`:

```php
public function localize(string $language): ?string
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| language\* | `string` | Задает код языка, например `en` |

## Возвращаемое значение

Метод возвращает текст фразы с заменами из конструктора или `null`, если фразы нет.

## Особенности

- Сначала метод ищет фразу методом [Loc::getMessage](../loc/get-message.md). Если фразы нет, метод загружает языковой файл методом [Loc::loadLanguageFile](../loc/load-language-file.md) для файла фразы из конструктора и ищет еще раз.
- Класс `Loc` загружает языковой файл сначала на языке по умолчанию, затем на заданном языке. Если на заданном языке фразы или файла нет, остается текст на языке по умолчанию. Так в примере для `de` метод вернул английский текст. Метод [Loc::getDefaultLang](../loc/get-default-lang.md) возвращает язык по умолчанию.
- Метод находит фразу с тем же кодом, если ее уже загрузили в этом запросе из другого файла. Давайте фразам коды с префиксом своего модуля, чтобы коды не совпадали.
- Язык из конструктора на метод не влияет. Он нужен только при приведении объекта к строке.

## Примеры

**Пример.** Код получает одну фразу на трех языках:

```php
<?php
use Bitrix\Main\Localization\LocalizableMessage;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$message = new LocalizableMessage(
    'MAIN_VALIDATION_LENGTH_INVALID_MIN_PLURAL_2',
    ['#MIN#' => 5],
    null,
    $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/lib/Validation/Validator/LengthValidator.php'
);

echo $message->localize('ru') . PHP_EOL;
echo $message->localize('de') . PHP_EOL;
var_dump((new LocalizableMessage('DEMO_API_UNKNOWN_PHRASE'))->localize('en'));
```

Код выведет:

```text
Длина строки должна быть не меньше, чем 5 знаков
String length must be at least 5 characters.
NULL
```

На сайте нет немецкого языкового файла, поэтому метод вернул текст на языке по умолчанию. Фразы `DEMO_API_UNKNOWN_PHRASE` нет ни в одном файле.

## Смотрите также

- [LocalizableMessage::__construct](construct.md)
- [Loc::getMessage](../loc/get-message.md)
- [Loc::getDefaultLang](../loc/get-default-lang.md)
