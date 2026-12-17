---
title: Подменить движок обработки Image::setEngine
description: Метод Image::setEngine заменяет движок обработки изображения и передает ему путь к файлу, если объект создан с файлом.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод заменяет движок, который выполняет все операции над изображением. Через него подключают движок на Imagick вместо GD по умолчанию.

Сигнатура метода в классе `Bitrix\Main\File\Image`:

```php
public function setEngine(
    \Bitrix\Main\File\Image\Engine $engine
)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| engine\* | `\Bitrix\Main\File\Image\Engine` | Движок обработки. Базовый класс абстрактный, в поставке есть реализации `Gd` и `Imagick` |

## Возвращаемое значение

Метод ничего не возвращает.

## Особенности

Если объект создан с файлом, метод сразу вызывает у движка `setFile` с этим путем. Один и тот же файл передается каждому новому движку, поэтому после подмены загружать изображение нужно заново.

Базовый класс движка помечен в коде как `@internal`: собственный движок наследуют от него, но прикладной код работает только с методами `Image`.

## Примеры

**Пример.** Движок заменяется до загрузки изображения:

```php
<?php
use Bitrix\Main\File\Image;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$file = tempnam(sys_get_temp_dir(), 'image') . '.png';
$resource = imagecreatetruecolor(200, 100);
imagepng($resource, $file);

$image = new Image($file);
$image->setEngine(new Image\Gd());

var_dump($image->load());
var_dump($image->getWidth());

$image->clear();
unlink($file);
```

Код выведет `bool(true)` и `int(200)`.

## Смотрите также

- [Image::__construct](construct.md)
- [Image::load](load.md)
