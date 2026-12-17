---
title: Получить ширину Info::getWidth
description: Метод Info::getWidth возвращает ширину файла изображения в пикселях.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод возвращает ширину, записанную в объекте. В объект, который вернул [Image::getInfo](../get-info.md), это значение попадает из заголовка файла.

Сигнатура метода в классе `Bitrix\Main\File\Image\Info`:

```php
public function getWidth()
```

## Возвращаемое значение

Метод возвращает `int` — ширину в пикселях. Если значение не задавали, возвращается `null`.

## Примеры

**Пример.** Ширина читается из сведений о файле:

```php
<?php
use Bitrix\Main\File\Image;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$file = tempnam(sys_get_temp_dir(), 'image') . '.png';
$resource = imagecreatetruecolor(320, 240);
imagepng($resource, $file);

echo (new Image($file))->getInfo()->getWidth();

unlink($file);
```

Код выведет `320`.

## Смотрите также

- [Info::getHeight](get-height.md)
- [Info::getAttributes](get-attributes.md)
