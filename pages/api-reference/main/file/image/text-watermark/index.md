---
title: TextWatermark — текстовая надпись на изображении
description: Класс Bitrix\Main\File\Image\TextWatermark задает текст водяного знака, шрифт, цвет и ширину надписи и рассчитывает размер шрифта под изображение.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\File\Image`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Класс описывает водяной знак, который рисуется текстом: подпись автора, название сайта, знак охраны авторского права. К общим настройкам знака он добавляет сам текст, файл шрифта, цвет и ширину надписи.

Объект передают в [Image::drawWatermark](../draw-watermark.md) — метод смотрит на тип знака и вызывает рисование текстом.

## Когда использовать

- подписать изображение названием сайта или автором;
- поставить знак охраны авторского права;
- ограничить ширину надписи, чтобы длинный текст не выходил за край картинки.

## Наследование

Класс наследует [Watermark](../watermark/index.md): константы `ALIGN_*` и `SIZE_*`, методы `setAlignment`, `getHorizontalAlignment`, `getVerticalAlignment`, `setSize`, `setRatio`, `getPadding`, `setPadding` и `alignPosition`. Их описание — на странице базового класса.

От базового класса отличаются конструктор, расчет коэффициента и отступ по умолчанию, они описаны ниже.

## Значения по умолчанию

| Свойство | Значение по умолчанию |
| --- | --- |
| Цвет | `new Color()`, то есть непрозрачный черный |
| Знак охраны авторского права | `false` |
| Отступ | `5` — у базового класса `0` |
| Ширина надписи | не задана (`null`), размер шрифта считается по ширине изображения |
| Размер | `Watermark::SIZE_MEDIUM` |
| Коэффициент | не задан (`null`) |

## Методы класса

| Метод | Описание | С версии |
| --- | --- | --- |
| [getText](get-text.md) | Возвращает текст надписи | |
| [getUtfText](get-utf-text.md) | Возвращает текст в кодировке UTF-8 | |
| [setText](set-text.md) | Записывает текст надписи | |
| [getWidth](get-width.md) | Возвращает ширину надписи | |
| [setWidth](set-width.md) | Записывает ширину надписи | |
| [getFont](get-font.md) | Возвращает путь к файлу шрифта | |
| [setFont](set-font.md) | Записывает путь к файлу шрифта | |
| [getColor](get-color.md) | Возвращает цвет текста | |
| [setColor](set-color.md) | Записывает цвет текста | |
| [isCopyright](is-copyright.md) | Сообщает, добавляется ли знак охраны авторского права | |
| [setCopyright](set-copyright.md) | Включает или выключает знак охраны авторского права | |
| [getFontSize](get-font-size.md) | Рассчитывает размер шрифта под ширину изображения | |

## Переопределенные методы

| Метод | Описание | Чем отличается эта реализация |
| --- | --- | --- |
| `__construct` | Создает знак с настройками по умолчанию | Принимает текст, путь к файлу шрифта и цвет: `__construct($text, $font, ?Color $color = null)`. Если цвет не передан, берется `new Color()` |
| `getRatio` | Возвращает коэффициент | Если коэффициент не задан через `setRatio`, возвращает число процентов по размеру: `7` для `SIZE_BIG`, `2` для `SIZE_SMALL` и `4` для остальных размеров. У базового класса в этом случае возвращается `null` |

## Примеры

**Пример.** Надпись создается для шрифта, коэффициент и размер шрифта считаются по умолчанию:

```php
<?php
use Bitrix\Main\File\Image\TextWatermark;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$watermark = new TextWatermark('Example', '/usr/share/fonts/truetype/dejavu/DejaVuSans.ttf');

echo $watermark->getText() . PHP_EOL;
var_dump($watermark->getRatio());
echo $watermark->getFontSize(800);
```

Код выведет `Example`, `int(4)` и `32`.

## Смотрите также

- [Watermark](../watermark/index.md)
- [Image::drawWatermark](../draw-watermark.md)
- [ImageWatermark](../image-watermark/index.md)
