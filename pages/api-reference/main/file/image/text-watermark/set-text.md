---
title: Записать текст надписи TextWatermark::setText
description: Метод TextWatermark::setText записывает текст водяного знака и возвращает объект для цепочки вызовов.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод заменяет текст надписи, не меняя остальные настройки знака.

Сигнатура метода в классе `Bitrix\Main\File\Image\TextWatermark`:

```php
public function setText($text)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| text\* | `string` | Текст надписи в кодировке сайта |

## Возвращаемое значение

Метод возвращает текущий объект `TextWatermark`, поэтому вызовы можно выстраивать в цепочку.

## Особенности

Текст хранится как есть, без проверки длины и кодировки. Перевод в UTF-8 делает [getUtfText](get-utf-text.md), он же нужен рисованию.

## Примеры

**Пример.** Текст меняется после создания знака:

```php
<?php
use Bitrix\Main\File\Image\TextWatermark;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$watermark = new TextWatermark('Example', '/usr/share/fonts/truetype/dejavu/DejaVuSans.ttf');
echo $watermark->setText('Example site')->getText();
```

Код выведет `Example site`.

## Смотрите также

- [TextWatermark::getText](get-text.md)
- [TextWatermark::setCopyright](set-copyright.md)
