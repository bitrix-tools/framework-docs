---
title: Записать высоту Rectangle::setHeight
description: Метод Rectangle::setHeight записывает высоту прямоугольника, приводит значение к целому числу и возвращает сам объект.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод записывает высоту прямоугольника. Значение приводится к `int`, проверки на отрицательные числа и на ноль нет.

Сигнатура метода в классе `Bitrix\Main\File\Image\Rectangle`:

```php
public function setHeight($height)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| height\* | `int` | Высота в пикселях |

## Возвращаемое значение

Метод возвращает `$this`, поэтому вызовы можно выстраивать цепочкой.

## Примеры

**Пример.** Высота задается вместе с шириной:

```php
<?php
use Bitrix\Main\File\Image\Rectangle;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$rectangle = (new Rectangle())->setWidth(400)->setHeight(300);

echo $rectangle->getWidth() . 'x' . $rectangle->getHeight();
```

Код выведет `400x300`.

## Смотрите также

- [Rectangle::getHeight](get-height.md)
