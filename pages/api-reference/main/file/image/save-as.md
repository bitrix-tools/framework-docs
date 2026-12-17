---
title: Сохранить в другой файл Image::saveAs
description: Метод Image::saveAs записывает загруженное изображение в указанный файл в заданном формате и с заданным качеством.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод записывает изображение в отдельный файл и не трогает исходный. Формат можно сменить: например, из PNG получить JPEG.

Сигнатура метода в классе `Bitrix\Main\File\Image`:

```php
public function saveAs(
    $file,
    $quality = 95,
    $format = null
)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| file\* | `string` | Физический путь к новому файлу |
| quality | `int` | Качество в процентах для JPEG и WebP. Значения меньше `1` и больше `100` заменяются на `95` |
| format | `int\|null` | Формат — одна из констант `Image::FORMAT_*`. По умолчанию — `null`, тогда берется формат загруженного изображения |

## Возвращаемое значение

Метод возвращает `true`, если файл записан, и `false`, если изображение не загружено, формат не поддерживается или запись не удалась.

## Особенности

Расширение файла на выбор формата не влияет: формат берут из параметра или из загруженного изображения. Чтобы получить JPEG, укажите `Image::FORMAT_JPEG` явно, иначе PNG сохранится как PNG даже с расширением `.jpg`.

Движок на GD пишет PNG, JPEG, GIF, WebP и BMP. Для WebP нужна функция `imagewebp`, иначе запись не удастся.

После успешной записи метод выставляет файлу права `BX_FILE_PERMISSIONS` и сбрасывает кеш сведений о файле.

## Примеры

**Пример.** Изображение сохраняется вторым файлом в формате JPEG:

```php
<?php
use Bitrix\Main\File\Image;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$file = tempnam(sys_get_temp_dir(), 'image') . '.png';
$result = tempnam(sys_get_temp_dir(), 'image') . '.jpg';
$resource = imagecreatetruecolor(320, 240);
imagepng($resource, $file);

$image = new Image($file);
$image->load();

var_dump($image->saveAs($result, 80, Image::FORMAT_JPEG));
$image->clear();

echo (new Image($result))->getInfo()->getMime();
echo PHP_EOL;
echo (new Image($file))->getInfo()->getMime();

unlink($file);
unlink($result);
```

Код выведет `bool(true)`, `image/jpeg` и `image/png`: исходный файл остался в формате PNG.

## Смотрите также

- [Image::save](save.md)
- [Image::getInfo](get-info.md)
