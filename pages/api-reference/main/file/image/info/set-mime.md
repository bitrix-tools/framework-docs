---
title: Записать MIME-тип Info::setMime
description: Метод Info::setMime записывает MIME-тип файла изображения и возвращает сам объект для цепочки вызовов.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод записывает MIME-тип файла. Значение сохраняется как есть, без проверки по списку известных типов.

Сигнатура метода в классе `Bitrix\Main\File\Image\Info`:

```php
public function setMime($mime)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| mime\* | `string` | MIME-тип, например `image/png` |

## Возвращаемое значение

Метод возвращает `$this`, поэтому вызовы можно выстраивать цепочкой.

## Примеры

**Пример.** MIME-тип записывается вместе с остальными полями:

```php
<?php
use Bitrix\Main\File\Image;
use Bitrix\Main\File\Image\Info;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$info = (new Info())
    ->setWidth(320)
    ->setHeight(240)
    ->setFormat(Image::FORMAT_PNG)
    ->setMime('image/png');

echo $info->getMime() . ' ' . $info->getAttributes();
```

Код выведет `image/png width="320" height="240"`.

## Смотрите также

- [Info::getMime](get-mime.md)
- [Info::getAttributes](get-attributes.md)
