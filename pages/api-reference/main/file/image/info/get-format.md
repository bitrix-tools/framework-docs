---
title: Получить формат Info::getFormat
description: Метод Info::getFormat возвращает формат изображения числом из ответа getimagesize — константой IMAGETYPE_*.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод возвращает формат изображения числом. Источник значения — третий элемент ответа `getimagesize`, то есть константа `IMAGETYPE_*` языка PHP. Константы `Bitrix\Main\File\Image::FORMAT_*` равны соответствующим `IMAGETYPE_*`, поэтому сравнение с ними работает для этих пяти форматов.

Сигнатура метода в классе `Bitrix\Main\File\Image\Info`:

```php
public function getFormat()
```

## Возвращаемое значение

Метод возвращает `int` — константу `IMAGETYPE_*`. Для форматов, у которых есть константа в [Image](../index.md), значение совпадает с `Image::FORMAT_*`:

| Константа | Значение | Формат |
| --- | --- | --- |
| `FORMAT_GIF` | `1` | GIF |
| `FORMAT_JPEG` | `2` | JPEG |
| `FORMAT_PNG` | `3` | PNG |
| `FORMAT_BMP` | `6` | BMP |
| `FORMAT_WEBP` | `18` | WebP |

Формат не ограничен этими пятью: движок распознает PSD, TIFF, ICO, JP2 и IFF, а констант в [Image](../index.md) для них нет, поэтому метод вернет соответствующую `IMAGETYPE_*`.

Если формат не задавали, возвращается `null`.

## Примеры

**Пример.** Формат сравнивается с константой класса:

```php
<?php
use Bitrix\Main\File\Image;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$file = tempnam(sys_get_temp_dir(), 'image') . '.png';
$resource = imagecreatetruecolor(320, 240);
imagepng($resource, $file);

$info = (new Image($file))->getInfo();

var_dump($info->getFormat() === Image::FORMAT_PNG);
echo $info->getFormat();

unlink($file);
```

Код выведет `bool(true)` и `3`.

## Смотрите также

- [Info::isSupported](is-supported.md)
- [Info::getMime](get-mime.md)
