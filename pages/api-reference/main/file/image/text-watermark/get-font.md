---
title: Получить файл шрифта TextWatermark::getFont
description: Метод TextWatermark::getFont возвращает полный путь к файлу шрифта, которым рисуется надпись.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод возвращает путь к файлу шрифта, который записан в объекте знака.

Сигнатура метода в классе `Bitrix\Main\File\Image\TextWatermark`:

```php
public function getFont()
```

## Возвращаемое значение

Метод возвращает строку с полным путем к файлу шрифта в формате TrueType.

## Особенности

Путь проверяется не при записи, а при рисовании: если файла нет, [Image::drawWatermark](../draw-watermark.md) вернет `false`.

## Примеры

**Пример.** Путь из конструктора и путь, записанный сеттером:

```php
<?php
use Bitrix\Main\File\Image\TextWatermark;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$watermark = new TextWatermark('Example', '/usr/share/fonts/truetype/dejavu/DejaVuSans.ttf');
echo $watermark->getFont() . PHP_EOL;

$watermark->setFont('/usr/share/fonts/truetype/dejavu/DejaVuSans-Bold.ttf');
echo $watermark->getFont();
```

Код выведет оба пути.

## Смотрите также

- [TextWatermark::setFont](set-font.md)
- [Image::drawWatermark](../draw-watermark.md)
