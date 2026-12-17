---
title: Записать смещение по вертикали Rectangle::setY
description: Метод Rectangle::setY записывает смещение верхнего края по вертикали, приводит значение к целому числу и возвращает сам объект.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод записывает смещение по вертикали. Значение приводится к `int`, проверки на отрицательные числа нет.

Сигнатура метода в классе `Bitrix\Main\File\Image\Rectangle`:

```php
public function setY($y)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| y\* | `int` | Смещение верхнего края в пикселях |

## Возвращаемое значение

Метод возвращает `$this`, поэтому вызовы можно выстраивать цепочкой.

## Примеры

**Пример.** Водяной знак сдвигается на 10 пикселей от верхнего края:

```php
<?php
use Bitrix\Main\File\Image\Rectangle;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$position = (new Rectangle(100, 50))->setY(10);

echo $position->getX() . ',' . $position->getY();
```

Код выведет `0,10`.

## Смотрите также

- [Rectangle::getY](get-y.md)
