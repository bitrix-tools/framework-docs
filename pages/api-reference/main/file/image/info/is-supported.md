---
title: Проверить поддержку формата Info::isSupported
description: Метод Info::isSupported проверяет, умеет ли движок обработки загружать изображение этого формата.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод проверяет, поддерживает ли движок формат, записанный в объекте. По этой проверке [Image::load](../load.md) решает, загружать ли файл.

Сигнатура метода в классе `Bitrix\Main\File\Image\Info`:

```php
public function isSupported()
```

## Возвращаемое значение

Метод возвращает `true`, если формат поддерживается, и `false` в остальных случаях, в том числе когда формат не задан.

## Особенности

PNG, JPEG, GIF и BMP поддерживаются всегда. WebP добавляется в список, только если в PHP есть функция `imagecreatefromwebp`, то есть собрано расширение GD с поддержкой WebP.

Список поддерживаемых форматов строится один раз и запоминается в статической переменной. Если расширения меняются без перезапуска PHP, изменение подхватится только в следующем запросе.

## Примеры

**Пример.** Проверяются два формата:

```php
<?php
use Bitrix\Main\File\Image;
use Bitrix\Main\File\Image\Info;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$png = (new Info())->setFormat(Image::FORMAT_PNG);
$gif = (new Info())->setFormat(Image::FORMAT_GIF);

var_dump($png->isSupported());
var_dump($gif->isSupported());
var_dump((new Info())->isSupported());
```

Код выведет `bool(true)`, `bool(true)` и `bool(false)`: у объекта без формата поддержки нет.

## Смотрите также

- [Info::getFormat](get-format.md)
- [Image::load](../load.md)
