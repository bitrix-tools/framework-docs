---
title: Создать объект изображения Image::__construct
description: Конструктор Image::__construct запоминает путь к файлу и выбирает движок обработки — зарегистрированный в сервис-локаторе или GD.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Конструктор запоминает путь к физическому файлу и создает движок обработки. Файл при этом не читается: ни проверки существования, ни загрузки изображения в память не происходит.

Сигнатура метода в классе `Bitrix\Main\File\Image`:

```php
public function __construct(
    string|null $file = null
)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| file | `string\|null` | Физический путь к файлу изображения. По умолчанию — `null`, тогда объект создается без файла |

## Возвращаемое значение

Конструктор ничего не возвращает.

## Особенности

Движок выбирается в таком порядке: если в сервис-локаторе зарегистрирован сервис с кодом `main.imageEngine`, конструктор берет движок оттуда, иначе создает `Bitrix\Main\File\Image\Gd`. Замена движка описана на странице [Image::setEngine](set-engine.md).

Если путь передан, конструктор сразу передает его движку. Путь хранится в самом объекте `Image`, поэтому его получают методы [save](save.md) и [getExifData](get-exif-data.md).

## Примеры

**Пример.** Объект создается для временного файла, а размеры читаются из сведений о файле:

```php
<?php
use Bitrix\Main\File\Image;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$file = tempnam(sys_get_temp_dir(), 'image') . '.png';
$resource = imagecreatetruecolor(320, 240);
imagepng($resource, $file);

$image = new Image($file);
$info = $image->getInfo();

echo $info->getWidth() . 'x' . $info->getHeight();

$image->clear();
unlink($file);
```

Код выведет `320x240`.

## Смотрите также

- [Image::setEngine](set-engine.md)
- [Image::getInfo](get-info.md)
- [Image::load](load.md)
