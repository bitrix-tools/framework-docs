---
title: Получить смещение по горизонтали Rectangle::getX
description: Метод Rectangle::getX возвращает смещение левого края прямоугольника по горизонтали.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод возвращает смещение левого края по горизонтали. Для исходного прямоугольника это точка, с которой начинается область, взятая из картинки.

Сигнатура метода в классе `Bitrix\Main\File\Image\Rectangle`:

```php
public function getX()
```

## Возвращаемое значение

Метод возвращает `int` — смещение в пикселях.

## Примеры

**Пример.** Смещение читается после обрезки по центру:

```php
<?php
use Bitrix\Main\File\Image;
use Bitrix\Main\File\Image\Rectangle;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$source = new Rectangle(1200, 800);
$source->resize(new Rectangle(200, 200), Image::RESIZE_EXACT);

echo $source->getX();
```

Код выведет `200`.

## Смотрите также

- [Rectangle::getY](get-y.md)
- [Rectangle::resize](resize.md)
