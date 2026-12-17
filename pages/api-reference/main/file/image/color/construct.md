---
title: Создать цвет Color::__construct
description: Конструктор Color::__construct принимает значения красного, зеленого и синего каналов и прозрачность и записывает их через сеттеры класса.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Конструктор создает цвет из четырех значений. Все аргументы необязательны: без них получается непрозрачный черный цвет.

Сигнатура метода в классе `Bitrix\Main\File\Image\Color`:

```php
public function __construct($red = 0, $green = 0, $blue = 0, $alpha = 1.0)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| red | `int` | Значение красного канала от 0 до 255. По умолчанию — `0` |
| green | `int` | Значение зеленого канала от 0 до 255. По умолчанию — `0` |
| blue | `int` | Значение синего канала от 0 до 255. По умолчанию — `0` |
| alpha | `float` | Коэффициент непрозрачности от 0.0 до 1.0, где `1.0` — непрозрачный цвет. По умолчанию — `1.0` |

## Возвращаемое значение

Конструктор ничего не возвращает.

## Особенности

Свойства конструктор не записывает напрямую, а вызывает [setRed](set-red.md), [setGreen](set-green.md), [setBlue](set-blue.md) и [setAlpha](set-alpha.md). Поэтому значение канала вне диапазона от 0 до 255 превращается в `0`, как и при прямом вызове сеттера.

Цвет из строки вида `#1e90ff` создает статический метод [createFromHex](create-from-hex.md).

## Примеры

**Пример.** Цвет по умолчанию и полупрозрачный цвет:

```php
<?php
use Bitrix\Main\File\Image\Color;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$default = new Color();
echo $default->toRgba() . PHP_EOL;

$color = new Color(10, 20, 30, 0.5);
echo $color->toRgba();
```

Код выведет `rgba(0, 0, 0, 1.0000)` и `rgba(10, 20, 30, 0.5000)`.

## Смотрите также

- [Color::createFromHex](create-from-hex.md)
- [Color::toRgba](to-rgba.md)
- [Color::setAlpha](set-alpha.md)
