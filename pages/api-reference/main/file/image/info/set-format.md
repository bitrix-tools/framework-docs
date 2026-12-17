---
title: Записать формат Info::setFormat
description: Метод Info::setFormat записывает формат изображения и возвращает сам объект для цепочки вызовов.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод записывает формат изображения. Значение сохраняется как есть: тип не приводится и с константами не сверяется.

Сигнатура метода в классе `Bitrix\Main\File\Image\Info`:

```php
public function setFormat($format)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| format\* | `int` | Формат числом: константа `IMAGETYPE_*` или равная ей `Image::FORMAT_*`. Принимается любое значение, в том числе формат без константы в [Image](../index.md) |

## Возвращаемое значение

Метод возвращает `$this`, поэтому вызовы можно выстраивать цепочкой.

## Примеры

**Пример.** Формат записывается константой:

```php
<?php
use Bitrix\Main\File\Image;
use Bitrix\Main\File\Image\Info;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$info = (new Info())
    ->setWidth(320)
    ->setHeight(240)
    ->setFormat(Image::FORMAT_JPEG)
    ->setMime('image/jpeg');

var_dump($info->isSupported());
echo $info->getFormat();
```

Код выведет `bool(true)` и `2`: формат JPEG поддерживается.

## Смотрите также

- [Info::getFormat](get-format.md)
- [Info::setMime](set-mime.md)
