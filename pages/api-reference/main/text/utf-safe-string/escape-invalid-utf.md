---
title: Заменить недопустимые байты UtfSafeString::escapeInvalidUtf
description: Статический метод UtfSafeString::escapeInvalidUtf заменяет знаком вопроса каждый байт, который не входит в символ UTF-8 длиной до трех байтов. Четырехбайтовые символы, в том числе эмодзи, метод тоже заменяет.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Статический метод `UtfSafeString::escapeInvalidUtf` заменяет знаком `?` каждый байт, который не входит в допустимый символ UTF-8 длиной от одного до трех байтов. Метод нужен, когда хранилище принимает только символы длиной до трех байтов.

Сигнатура метода в классе `Bitrix\Main\Text\UtfSafeString`:

```php
public static function escapeInvalidUtf($string)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| string\* | `string` | Задает строку |

Тип в таблице описывает назначение аргумента. Сигнатура PHP не объявляет его.

## Возвращаемое значение

Метод возвращает строку `string`. Символы ASCII, кириллицу и другие символы длиной до трех байтов метод не меняет.

Метод заменяет знаком `?`:

- байты, которые не образуют символ UTF-8,
- каждый байт четырехбайтового символа. Эмодзи займет в результате четыре знака `????`.

Чтобы сохранить эмодзи, закодируйте их методом [Emoji::encode](../emoji/encode.md) до вызова `escapeInvalidUtf`.

## Примеры

**Пример.** Код заменяет эмодзи и недопустимый байт в строке:

```php
<?php
use Bitrix\Main\Text\UtfSafeString;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

echo UtfSafeString::escapeInvalidUtf("Готово \u{1F600} \xFF ok");
```

Код выведет `Готово ???? ? ok`.

## Смотрите также

- [UtfSafeString::rtrimInvalidUtf](rtrim-invalid-utf.md)
- [UtfSafeString::checkEncoding](check-encoding.md)
- [Emoji::encode](../emoji/encode.md)
