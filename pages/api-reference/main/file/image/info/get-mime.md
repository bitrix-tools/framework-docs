---
title: Получить MIME-тип Info::getMime
description: Метод Info::getMime возвращает MIME-тип файла изображения строкой, например image/png.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод возвращает MIME-тип файла. Значение приходит из функции `getimagesize` вместе с размерами, поэтому его не нужно определять отдельно.

Сигнатура метода в классе `Bitrix\Main\File\Image\Info`:

```php
public function getMime()
```

## Возвращаемое значение

Метод возвращает `string` с MIME-типом, например `image/png` или `image/jpeg`. Если значение не задавали, возвращается `null`.

## Примеры

**Пример.** MIME-тип читается из сведений о файле:

```php
<?php
use Bitrix\Main\File\Image;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$file = tempnam(sys_get_temp_dir(), 'image') . '.jpeg';
$resource = imagecreatetruecolor(320, 240);
imagejpeg($resource, $file);

echo (new Image($file))->getInfo()->getMime();

unlink($file);
```

Код выведет `image/jpeg`.

## Смотрите также

- [Info::getFormat](get-format.md)
- [Info::setMime](set-mime.md)
