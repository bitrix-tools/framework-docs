---
title: Получить запись цвета rgba Color::toRgba
description: Метод Color::toRgba возвращает цвет строкой вида rgba(255, 0, 0, 0.5000) — каналы целыми числами и прозрачность с четырьмя знаками.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод собирает запись для CSS: имя функции, три канала целыми числами и прозрачность с четырьмя знаками после запятой.

Сигнатура метода в классе `Bitrix\Main\File\Image\Color`:

```php
public function toRgba()
```

## Возвращаемое значение

Метод возвращает строку вида `rgba(255, 0, 0, 0.5000)`.

## Особенности

Запись понимают CSS и `ImagickPixel`, поэтому ее передают в `setFillColor` и в `setBackgroundColor` при работе с Imagick. Движок на GD берет каналы через геттеры: функции `imagecolorallocate` нужны числа, а не строка.

## Примеры

**Пример.** Полупрозрачный красный и непрозрачный синий:

```php
<?php
use Bitrix\Main\File\Image\Color;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

echo (new Color(255, 0, 0, 0.5))->toRgba() . PHP_EOL;
echo (new Color(30, 144, 255))->toRgba();
```

Код выведет `rgba(255, 0, 0, 0.5000)` и `rgba(30, 144, 255, 1.0000)`.

## Смотрите также

- [Color::toHex](to-hex.md)
- [Image::rotate](../rotate.md)
