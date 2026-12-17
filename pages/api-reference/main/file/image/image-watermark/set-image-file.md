---
title: Записать файл знака ImageWatermark::setImageFile
description: Метод ImageWatermark::setImageFile записывает путь к картинке водяного знака и возвращает объект для цепочки вызовов.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод записывает в объект знака физический путь к картинке, которая будет накладываться на изображение.

Сигнатура метода в классе `Bitrix\Main\File\Image\ImageWatermark`:

```php
public function setImageFile($imageFile)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| imageFile\* | `string\|null` | Физический путь к картинке знака |

## Возвращаемое значение

Метод возвращает текущий объект `ImageWatermark`, поэтому вызовы можно выстраивать в цепочку.

## Особенности

Метод записывает путь как есть и не проверяет, существует ли файл. Если путь равен `null`, движок не загружает знак и наложение возвращает `false`.

## Примеры

**Пример.** Путь задается цепочкой вызовов вместе с прозрачностью:

```php
<?php
use Bitrix\Main\File\Image\ImageWatermark;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$watermark = (new ImageWatermark())
    ->setImageFile('/upload/logo.png')
    ->setAlpha(0.5);

echo $watermark->getImageFile();
```

Код выведет `/upload/logo.png`.

## Смотрите также

- [ImageWatermark::getImageFile](get-image-file.md)
- [ImageWatermark::setAlpha](set-alpha.md)
