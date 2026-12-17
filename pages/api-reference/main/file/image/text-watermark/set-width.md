---
title: Записать ширину надписи TextWatermark::setWidth
description: Метод TextWatermark::setWidth задает ширину текстовой надписи в пикселах и возвращает объект для цепочки вызовов.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод записывает ширину, которую надпись должна занять на изображении.

Сигнатура метода в классе `Bitrix\Main\File\Image\TextWatermark`:

```php
public function setWidth($width)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| width\* | `int` | Ширина надписи в пикселах |

## Возвращаемое значение

Метод возвращает текущий объект `TextWatermark`, поэтому вызовы можно выстраивать в цепочку.

## Особенности

Значение приводится к целому числу. Ноль и отрицательное значение записываются как есть, но движок считает ширину заданной только при значении больше нуля.

Если ширина больше нуля, [getFontSize](get-font-size.md) не вызывается — движок сам подбирает размер шрифта под ширину. На GD он меряет текст через `imagettfbbox(20, 0, $font, $utfText)`, считает `$scale = $textWidth / ($textBox[2] - $textBox[0])` и получает размер `20 * $scale`. На Imagick он ставит размер `20`, меряет текст через `queryFontMetrics` и получает размер так же — `20 * $scale`. Перед рисованием Imagick умножает размер на `72 / 90`, поэтому на нем шрифт выходит примерно на пятую часть меньше, чем на GD.

## Примеры

**Пример.** Надпись ограничивается шириной в 150 пикселов:

```php
<?php
use Bitrix\Main\File\Image\TextWatermark;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$watermark = new TextWatermark('Example', '/usr/share/fonts/truetype/dejavu/DejaVuSans.ttf');
$watermark->setWidth(150);

var_dump($watermark->getWidth());
```

Код выведет `int(150)`.

## Смотрите также

- [TextWatermark::getWidth](get-width.md)
- [Image::drawWatermark](../draw-watermark.md)
