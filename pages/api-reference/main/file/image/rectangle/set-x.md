---
title: Записать смещение по горизонтали Rectangle::setX
description: Метод Rectangle::setX записывает смещение левого края по горизонтали, приводит значение к целому числу и возвращает сам объект.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод записывает смещение по горизонтали. Значение приводится к `int`, проверки на отрицательные числа нет.

Сигнатура метода в классе `Bitrix\Main\File\Image\Rectangle`:

```php
public function setX($x)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| x\* | `int` | Смещение левого края в пикселях |

## Возвращаемое значение

Метод возвращает `$this`, поэтому вызовы можно выстраивать цепочкой.

## Примеры

**Пример.** Область 400 на 300 берется из точки 50, 40:

```php
<?php
use Bitrix\Main\File\Image\Rectangle;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$source = (new Rectangle(400, 300))->setX(50)->setY(40);

echo $source->getX() . ',' . $source->getY();
```

Код выведет `50,40`.

## Смотрите также

- [Rectangle::getX](get-x.md)
