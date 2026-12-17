---
title: Записать синий канал Color::setBlue
description: Метод Color::setBlue записывает синий канал цвета и возвращает объект для цепочки вызовов; значение вне диапазона заменяется нулем.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод записывает в объект цвета новое значение синего канала.

Сигнатура метода в классе `Bitrix\Main\File\Image\Color`:

```php
public function setBlue($blue)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| blue\* | `int` | Значение синего канала от 0 до 255 |

## Возвращаемое значение

Метод возвращает текущий объект `Color`, поэтому вызовы можно выстраивать в цепочку.

## Особенности

Значение меньше `0` или больше `255` не обрезается до границы, а заменяется на `0`. Перед записью значение приводится к целому числу.

## Примеры

**Пример.** Значение из строки и значение вне диапазона:

```php
<?php
use Bitrix\Main\File\Image\Color;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$color = new Color();

$color->setBlue('12');
var_dump($color->getBlue());

$color->setBlue(256);
var_dump($color->getBlue());
```

Код выведет `int(12)` и `int(0)`.

## Смотрите также

- [Color::getBlue](get-blue.md)
- [Color::setRed](set-red.md)
- [Color::setGreen](set-green.md)
