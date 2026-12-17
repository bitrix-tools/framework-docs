---
title: Проверить знак охраны авторского права TextWatermark::isCopyright
description: Метод TextWatermark::isCopyright сообщает, добавляется ли перед текстом надписи знак охраны авторского права.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод возвращает настройку, которая управляет знаком охраны авторского права перед текстом.

Сигнатура метода в классе `Bitrix\Main\File\Image\TextWatermark`:

```php
public function isCopyright()
```

## Возвращаемое значение

Метод возвращает `true`, если знак добавляется, и `false`, если нет. По умолчанию — `false`.

## Примеры

**Пример.** Настройка до и после включения:

```php
<?php
use Bitrix\Main\File\Image\TextWatermark;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$watermark = new TextWatermark('Example', '/usr/share/fonts/truetype/dejavu/DejaVuSans.ttf');

var_dump($watermark->isCopyright());

$watermark->setCopyright(true);
var_dump($watermark->isCopyright());
```

Код выведет `bool(false)` и `bool(true)`.

## Смотрите также

- [TextWatermark::setCopyright](set-copyright.md)
- [TextWatermark::getText](get-text.md)
