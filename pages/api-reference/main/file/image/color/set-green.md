---
title: Записать зеленый канал Color::setGreen
description: Метод Color::setGreen записывает зеленый канал цвета и возвращает объект для цепочки вызовов; значение вне диапазона заменяется нулем.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод записывает в объект цвета новое значение зеленого канала.

Сигнатура метода в классе `Bitrix\Main\File\Image\Color`:

```php
public function setGreen($green)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| green\* | `int` | Значение зеленого канала от 0 до 255 |

## Возвращаемое значение

Метод возвращает текущий объект `Color`, поэтому вызовы можно выстраивать в цепочку.

## Особенности

Значение меньше `0` или больше `255` не обрезается до границы, а заменяется на `0`. Перед записью значение приводится к целому числу.

## Примеры

**Пример.** Отрицательное значение и обычное значение:

```php
<?php
use Bitrix\Main\File\Image\Color;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$color = new Color();

$color->setGreen(-5);
var_dump($color->getGreen());

$color->setGreen(255);
var_dump($color->getGreen());
```

Код выведет `int(0)` и `int(255)`.

## Смотрите также

- [Color::getGreen](get-green.md)
- [Color::setRed](set-red.md)
- [Color::setBlue](set-blue.md)
