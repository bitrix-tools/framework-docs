---
title: Получить смещение по вертикали Rectangle::getY
description: Метод Rectangle::getY возвращает смещение верхнего края прямоугольника по вертикали.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод возвращает смещение верхнего края по вертикали. Для исходного прямоугольника это точка, с которой начинается область, взятая из картинки.

Сигнатура метода в классе `Bitrix\Main\File\Image\Rectangle`:

```php
public function getY()
```

## Возвращаемое значение

Метод возвращает `int` — смещение в пикселях.

## Примеры

**Пример.** Смещение по вертикали равно нулю, если обрезка не нужна:

```php
<?php
use Bitrix\Main\File\Image;
use Bitrix\Main\File\Image\Rectangle;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$source = new Rectangle(1200, 800);
$source->resize(new Rectangle(200, 200), Image::RESIZE_EXACT);

echo $source->getY();
```

Код выведет `0`.

## Смотрите также

- [Rectangle::getX](get-x.md)
