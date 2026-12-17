---
title: Рассчитать размер шрифта TextWatermark::getFontSize
description: Метод TextWatermark::getFontSize рассчитывает размер шрифта надписи по ширине изображения, коэффициенту и длине текста.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод считает, каким шрифтом рисовать надпись, чтобы она заняла разумную долю изображения и не вышла за его край.

Сигнатура метода в классе `Bitrix\Main\File\Image\TextWatermark`:

```php
public function getFontSize($width)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| width\* | `int` | Ширина изображения в пикселах |

## Возвращаемое значение

Метод возвращает число с плавающей точкой — размер шрифта в пунктах.

## Особенности

Сначала размер считается как доля от ширины изображения: коэффициент из `getRatio` делится на 100. Для размера по умолчанию это `4` процента ширины.

Затем длина текста проверяется по формуле: если произведение размера, числа символов и `0.7` больше ширины изображения, размер уменьшается до `ширина / (число символов * 0.7)`. Число символов берется функцией `mb_strlen`, поэтому многобайтовые символы считаются за один.

Длина считается по [getText](get-text.md), то есть вместе со знаком охраны авторского права, если он включен.

Метод работает только тогда, когда ширина надписи не задана через [setWidth](set-width.md). Если ширина задана и больше нуля, движки GD и Imagick этот метод не вызывают: они подбирают размер шрифта так, чтобы надпись заняла ровно эту ширину. Подробнее — на странице [setWidth](set-width.md).

## Примеры

**Пример.** Короткий и длинный текст на изображении шириной 700 пикселов:

```php
<?php
use Bitrix\Main\File\Image\TextWatermark;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$font = '/usr/share/fonts/truetype/dejavu/DejaVuSans.ttf';

echo (new TextWatermark('Example', $font))->getFontSize(700) . PHP_EOL;
echo (new TextWatermark(str_repeat('A', 50), $font))->getFontSize(700);
```

Код выведет `28` и `20`.

## Смотрите также

- [TextWatermark::getWidth](get-width.md)
- [TextWatermark::setWidth](set-width.md)
- [ImageWatermark::getRatio](../image-watermark/index.md)
