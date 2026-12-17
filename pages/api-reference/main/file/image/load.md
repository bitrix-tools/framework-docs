---
title: Загрузить изображение Image::load
description: Метод Image::load читает файл изображения в память, после чего работают поворот, масштабирование, фильтры и сохранение.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод загружает изображение из файла в память. Все операции над картинкой работают только после успешной загрузки.

Сигнатура метода в классе `Bitrix\Main\File\Image`:

```php
public function load()
```

## Возвращаемое значение

Метод возвращает `true`, если изображение загружено, и `false` в остальных случаях: файл не указан, файл отсутствует, формат не поддерживается или чтение не удалось.

## Особенности

Перед загрузкой метод освобождает изображение, которое уже было в памяти, поэтому повторный вызов заменяет картинку, а не добавляет вторую.

Формат берется из [getInfo](get-info.md), а поддерживаемые форматы перечисляет [Info::isSupported](info/is-supported.md): PNG, JPEG, GIF и BMP, а также WebP при наличии функции `imagecreatefromwebp`. Файл неподдерживаемого формата не загружается, даже если он есть на диске.

При загрузке JPEG движок включает директиву `gd.jpeg_ignore_warning`, чтобы поврежденные файлы читались без предупреждений.

## Примеры

**Пример.** После загрузки доступны размеры изображения:

```php
<?php
use Bitrix\Main\File\Image;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$file = tempnam(sys_get_temp_dir(), 'image') . '.png';
$resource = imagecreatetruecolor(640, 480);
imagepng($resource, $file);

$image = new Image($file);
var_dump($image->load());
echo $image->getWidth() . 'x' . $image->getHeight();

$image->clear();
unlink($file);
```

Код выведет `bool(true)` и `640x480`.

## Смотрите также

- [Image::getInfo](get-info.md)
- [Image::save](save.md)
- [Image::clear](clear.md)
