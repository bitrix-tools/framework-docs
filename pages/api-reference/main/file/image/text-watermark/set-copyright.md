---
title: Включить знак охраны прав TextWatermark::setCopyright
description: Метод TextWatermark::setCopyright включает или выключает знак охраны авторского права перед текстом надписи и возвращает объект.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод управляет знаком охраны авторского права: при включении перед текстом надписи добавляются символ и пробел.

Сигнатура метода в классе `Bitrix\Main\File\Image\TextWatermark`:

```php
public function setCopyright($copyright)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| copyright\* | `bool` | `true` — добавить знак, `false` — не добавлять |

## Возвращаемое значение

Метод возвращает текущий объект `TextWatermark`, поэтому вызовы можно выстраивать в цепочку.

## Особенности

Значение приводится к логическому типу, поэтому строка `'Y'` включит знак, а пустая строка выключит.

Сам символ добавляет [getText](get-text.md): это `chr(169)` и пробел перед текстом.

## Примеры

**Пример.** Знак включается и текст получает префикс:

```php
<?php
use Bitrix\Main\File\Image\TextWatermark;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$watermark = (new TextWatermark('Example', '/usr/share/fonts/truetype/dejavu/DejaVuSans.ttf'))
    ->setCopyright(true);

var_dump($watermark->isCopyright());
echo bin2hex(substr($watermark->getText(), 0, 2));
```

Код выведет `bool(true)` и `a920`: байт `0xA9` и пробел в шестнадцатеричной записи.

## Смотрите также

- [TextWatermark::isCopyright](is-copyright.md)
- [TextWatermark::getText](get-text.md)
