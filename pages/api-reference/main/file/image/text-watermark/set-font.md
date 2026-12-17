---
title: Записать файл шрифта TextWatermark::setFont
description: Метод TextWatermark::setFont записывает полный путь к файлу шрифта для надписи и возвращает объект для цепочки вызовов.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод заменяет шрифт, которым рисуется надпись.

Сигнатура метода в классе `Bitrix\Main\File\Image\TextWatermark`:

```php
public function setFont($font)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| font\* | `string` | Полный путь к файлу шрифта в формате TrueType |

## Возвращаемое значение

Метод возвращает текущий объект `TextWatermark`, поэтому вызовы можно выстраивать в цепочку.

## Особенности

Метод записывает путь как есть и не проверяет, существует ли файл и годится ли он для рисования.

Проверка идет при рисовании: `Gd::drawTextWatermark` и `Imagick::drawTextWatermark` начинают с `file_exists($font)` и, если файла нет, возвращают `false`. [Image::drawWatermark](../draw-watermark.md) в этом случае тоже вернет `false`, а изображение останется без надписи.

## Примеры

**Пример.** Жирный шрифт подключается после создания знака:

```php
<?php
use Bitrix\Main\File\Image\TextWatermark;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$watermark = (new TextWatermark('Example', '/usr/share/fonts/truetype/dejavu/DejaVuSans.ttf'))
    ->setFont('/usr/share/fonts/truetype/dejavu/DejaVuSans-Bold.ttf');

echo $watermark->getFont();
```

Код выведет `/usr/share/fonts/truetype/dejavu/DejaVuSans-Bold.ttf`.

## Смотрите также

- [TextWatermark::getFont](get-font.md)
- [TextWatermark::setText](set-text.md)
