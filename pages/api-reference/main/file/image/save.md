---
title: Сохранить изображение Image::save
description: Метод Image::save записывает загруженное изображение обратно в исходный файл в его прежнем формате.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод записывает результат обработки в тот же файл, из которого изображение загружено. Формат остается прежним: его определяет загруженное изображение.

Сигнатура метода в классе `Bitrix\Main\File\Image`:

```php
public function save(
    $quality = 95
)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| quality | `int` | Качество в процентах. Используется для JPEG и WebP. Значения меньше `1` и больше `100` заменяются на `95` |

## Возвращаемое значение

Метод возвращает `true`, если файл записан, и `false`, если изображение не загружено или запись не удалась.

## Особенности

После успешной записи метод выставляет файлу права `BX_FILE_PERMISSIONS` и сбрасывает кеш сведений о файле, чтобы размер и время изменения читались заново.

Метод сохраняет в исходный файл, поэтому исходное изображение теряется. Если нужен отдельный результат, используйте [saveAs](save-as.md).

## Примеры

**Пример.** Повернутое изображение записывается обратно в свой файл:

```php
<?php
use Bitrix\Main\File\Image;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$file = tempnam(sys_get_temp_dir(), 'image') . '.png';
$resource = imagecreatetruecolor(320, 240);
imagepng($resource, $file);

$image = new Image($file);
$image->load();
$image->rotate(90);
var_dump($image->save());
$image->clear();

$info = new Image($file);
echo $info->getInfo()->getWidth() . 'x' . $info->getInfo()->getHeight();

unlink($file);
```

Код выведет `bool(true)` и `240x320`: файл перезаписан с новыми размерами.

## Смотрите также

- [Image::saveAs](save-as.md)
- [Image::load](load.md)
