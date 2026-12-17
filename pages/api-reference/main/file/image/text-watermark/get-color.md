---
title: Получить цвет текста TextWatermark::getColor
description: Метод TextWatermark::getColor возвращает объект Color с цветом текста водяного знака.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод возвращает цвет, которым рисуется надпись.

Сигнатура метода в классе `Bitrix\Main\File\Image\TextWatermark`:

```php
public function getColor(): Color
```

## Возвращаемое значение

Метод возвращает объект [Color](../color/index.md). Если цвет не передавали, это непрозрачный черный цвет `new Color()`.

## Примеры

**Пример.** Цвет по умолчанию и цвет, заданный в конструкторе:

```php
<?php
use Bitrix\Main\File\Image\Color;
use Bitrix\Main\File\Image\TextWatermark;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$font = '/usr/share/fonts/truetype/dejavu/DejaVuSans.ttf';

echo (new TextWatermark('Example', $font))->getColor()->toHex() . PHP_EOL;
echo (new TextWatermark('Example', $font, new Color(255, 0, 0)))->getColor()->toHex();
```

Код выведет `#000000` и `#ff0000`.

## Смотрите также

- [TextWatermark::setColor](set-color.md)
- [Color](../color/index.md)
