---
title: Записать ширину Rectangle::setWidth
description: Метод Rectangle::setWidth записывает ширину прямоугольника, приводит значение к целому числу и возвращает сам объект.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод записывает ширину прямоугольника. Значение приводится к `int`, проверки на отрицательные числа и на ноль нет.

Сигнатура метода в классе `Bitrix\Main\File\Image\Rectangle`:

```php
public function setWidth($width)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| width\* | `int` | Ширина в пикселях |

## Возвращаемое значение

Метод возвращает `$this`, поэтому вызовы можно выстраивать цепочкой.

## Примеры

**Пример.** Ширина приводится к целому числу:

```php
<?php
use Bitrix\Main\File\Image\Rectangle;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$rectangle = (new Rectangle())->setWidth(320.9);

var_dump($rectangle->getWidth());
```

Код выведет `int(320)`.

## Смотрите также

- [Rectangle::getWidth](get-width.md)
