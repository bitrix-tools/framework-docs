---
title: Записать размер Watermark::setSize
description: Метод Watermark::setSize записывает размер водяного знака и возвращает сам объект.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод записывает размер водяного знака. Размер влияет на коэффициент, с которым знак растягивается по картинке.

Сигнатура метода в классе `Bitrix\Main\File\Image\Watermark`:

```php
public function setSize($size)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| size\* | `string` | Размер — одна из констант `Watermark::SIZE_*` |

## Возвращаемое значение

Метод возвращает `$this`, поэтому вызовы можно выстраивать цепочкой.

## Особенности

Метод записывает значение как есть, без проверки. Прочитать записанный размер нечем: геттера размера в классе нет. Значение проявляется через коэффициент, который считает наследник.

Для [ImageWatermark](../image-watermark/index.md) при незаданном коэффициенте размер `small` дает `0.20`, `medium` — `0.50`, `big` — `0.75`. Строка `real` тоже понимается наследником и дает `1.00`.

## Примеры

**Пример.** Размер записывается в цепочке настроек:

```php
<?php
use Bitrix\Main\File\Image\Watermark;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$watermark = (new Watermark())
    ->setSize(Watermark::SIZE_BIG)
    ->setPadding(5);

echo $watermark->getPadding();
```

Код выведет `5`.

## Смотрите также

- [Watermark::setRatio](set-ratio.md)
