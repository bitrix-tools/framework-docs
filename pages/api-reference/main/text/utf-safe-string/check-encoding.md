---
title: Проверить кодировку UTF-8 UtfSafeString::checkEncoding
description: Статический метод UtfSafeString::checkEncoding проверяет, что строка или все строки массива, включая вложенные, в кодировке UTF-8.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Статический метод `UtfSafeString::checkEncoding` проверяет строку или массив строк функцией `mb_check_encoding`. В массиве метод проверяет ключи и значения на всех уровнях вложенности. Метод нужен перед записью данных из внешнего источника, например из файла или запроса.

Сигнатура метода в классе `Bitrix\Main\Text\UtfSafeString`:

```php
public static function checkEncoding($data)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| data\* | `string`, `array` | Задает строку или массив строк для проверки |

Типы в таблице описывают назначение аргумента. Сигнатура PHP не объявляет их.

## Возвращаемое значение

Метод возвращает `true`, если в данных нет байтов, недопустимых в UTF-8. Иначе метод возвращает `false`.

Для значений других типов, например чисел и `null`, метод возвращает `true` без проверки.

## Примеры

**Пример.** Код проверяет строки из файла CSV перед записью:

```php
<?php
use Bitrix\Main\Text\UtfSafeString;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$rows = [
    ['шт', 'Штука'],
    ['kg', mb_convert_encoding('Килограмм', 'Windows-1251', 'UTF-8')],
];

foreach ($rows as $index => $row)
{
    echo $index . ': ' . (UtfSafeString::checkEncoding($row) ? 'UTF-8' : 'не UTF-8') . PHP_EOL;
}
```

Вторая строка в кодировке Windows-1251. Код выведет `0: UTF-8` и `1: не UTF-8`.

## Смотрите также

- [Encoding::detectUtf8](../encoding/detect-utf8.md)
- [UtfSafeString::escapeInvalidUtf](escape-invalid-utf.md)
