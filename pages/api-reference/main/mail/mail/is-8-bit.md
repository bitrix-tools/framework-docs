---
title: Проверить кодировку строки методом Mail::is8Bit
description: Метод Mail::is8Bit проверяет, есть ли в строке байты вне ASCII. Он возвращает true, если строка содержит многобайтовые символы.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Mail::is8Bit` проверяет, есть ли в строке байты с кодом от `0x80` до `0xFF`. Такие байты появляются в строках с символами за пределами ASCII. Метод используют [encodeMimeString](encode-mime-string.md) и [encodeHeaderFrom](encode-header-from.md).

Сигнатура метода в классе `Bitrix\Main\Mail\Mail`:

```php
public static function is8Bit($inputString)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| inputString\* | `string` | Проверяемая строка |

## Возвращаемое значение

Метод возвращает `true`, если в строке есть хотя бы один байт из диапазона `0x80`–`0xFF`. В остальных случаях метод возвращает `false`.

## Примеры

**Пример.** Код проверяет строку из ASCII и строку с кириллицей:

```php
<?php
use Bitrix\Main\Mail\Mail;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

var_dump(Mail::is8Bit('order-42'));
var_dump(Mail::is8Bit('Заказ №42'));
```

Код выведет:

```text
bool(false)
bool(true)
```

## Смотрите также

- [encodeMimeString](encode-mime-string.md)
- [encodeHeaderFrom](encode-header-from.md)
- [Mail](index.md)
