---
title: Записать цвет текста TextWatermark::setColor
description: Метод TextWatermark::setColor записывает цвет текста водяного знака и возвращает объект для цепочки вызовов.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод заменяет цвет, которым рисуется надпись.

Сигнатура метода в классе `Bitrix\Main\File\Image\TextWatermark`:

```php
public function setColor(Color $color)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| color\* | `Color` | Цвет текста |

## Возвращаемое значение

Метод возвращает текущий объект `TextWatermark`, поэтому вызовы можно выстраивать в цепочку.

## Особенности

Параметр объявлен как [Color](../color/index.md), поэтому передать строку с записью цвета нельзя: сначала цвет создают через [Color::createFromHex](../color/create-from-hex.md).

Движок на GD берет из цвета только каналы, поэтому прозрачность текста на GD не учитывается, а на Imagick учитывается.

## Примеры

**Пример.** Красный цвет создается из записи hex и записывается в знак:

```php
<?php
use Bitrix\Main\File\Image\Color;
use Bitrix\Main\File\Image\TextWatermark;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$watermark = (new TextWatermark('Example', '/usr/share/fonts/truetype/dejavu/DejaVuSans.ttf'))
    ->setColor(Color::createFromHex('#ff0000'));

echo $watermark->getColor()->toHex();
```

Код выведет `#ff0000`.

## Смотрите также

- [TextWatermark::getColor](get-color.md)
- [Color::createFromHex](../color/create-from-hex.md)
