---
title: Получить ширину надписи TextWatermark::getWidth
description: Метод TextWatermark::getWidth возвращает заданную ширину текстовой надписи или null, если ширина не задана.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод возвращает ширину надписи, по которой движок подгоняет размер шрифта.

Сигнатура метода в классе `Bitrix\Main\File\Image\TextWatermark`:

```php
public function getWidth()
```

## Возвращаемое значение

Метод возвращает целое число — ширину надписи в пикселах. Если ширина не задана, возвращается `null`.

## Особенности

Пока ширина не задана, движок считает размер шрифта по ширине изображения через [getFontSize](get-font-size.md). Заданная ширина отменяет этот расчет: шрифт подбирается так, чтобы надпись заняла ровно столько пикселов.

Подбор идет от размера `20`: GD меряет текст функцией `imagettfbbox(20, 0, $font, $utfText)`, Imagick — методом `queryFontMetrics` при размере шрифта `20`. Затем движок умножает `20` на отношение заданной ширины к измеренной ширине текста. Порядок расчета описан на странице [setWidth](set-width.md).

## Примеры

**Пример.** Ширина до и после записи:

```php
<?php
use Bitrix\Main\File\Image\TextWatermark;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$watermark = new TextWatermark('Example', '/usr/share/fonts/truetype/dejavu/DejaVuSans.ttf');

var_dump($watermark->getWidth());
var_dump($watermark->setWidth(150)->getWidth());
```

Код выведет `NULL` и `int(150)`.

## Смотрите также

- [TextWatermark::setWidth](set-width.md)
- [TextWatermark::getFontSize](get-font-size.md)
