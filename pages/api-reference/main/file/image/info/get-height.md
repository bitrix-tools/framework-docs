---
title: Получить высоту Info::getHeight
description: Метод Info::getHeight возвращает высоту файла изображения в пикселях.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод возвращает высоту, записанную в объекте. В объект, который вернул [Image::getInfo](../get-info.md), это значение попадает из заголовка файла.

Сигнатура метода в классе `Bitrix\Main\File\Image\Info`:

```php
public function getHeight()
```

## Возвращаемое значение

Метод возвращает `int` — высоту в пикселях. Если значение не задавали, возвращается `null`.

## Примеры

**Пример.** Высота читается из сведений о файле:

```php
<?php
use Bitrix\Main\File\Image;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$file = tempnam(sys_get_temp_dir(), 'image') . '.png';
$resource = imagecreatetruecolor(320, 240);
imagepng($resource, $file);

echo (new Image($file))->getInfo()->getHeight();

unlink($file);
```

Код выведет `240`.

## Смотрите также

- [Info::getWidth](get-width.md)
- [Info::getAttributes](get-attributes.md)
