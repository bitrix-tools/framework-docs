---
title: Создать цвет из записи hex Color::createFromHex
description: 'Статический метод Color::createFromHex разбирает строку вида #1e90ff или 1e90ff в значения каналов и возвращает новый объект цвета.'
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод отбрасывает из строки все символы, кроме шестнадцатеричных цифр, и читает первые три пары как красный, зеленый и синий каналы. Прозрачность полученного цвета — `1.0`.

Сигнатура метода в классе `Bitrix\Main\File\Image\Color`:

```php
public static function createFromHex($color)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| color\* | `string` | Запись цвета: `#1e90ff`, `1e90ff` или цифры с любыми разделителями вокруг |

## Возвращаемое значение

Метод возвращает новый объект `Color` с прочитанными каналами и прозрачностью `1.0`.

## Особенности

Регистр букв не важен: `#1E90FF` и `#1e90ff` дают один и тот же цвет.

Если после чистки в строке остается не шесть шестнадцатеричных цифр, метод возвращает красный цвет `#ff0000`. Так получается и из короткой записи `#fff`, и из пустой строки.

## Примеры

**Пример.** Полная запись, запись без решетки и короткая запись:

```php
<?php
use Bitrix\Main\File\Image\Color;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

echo Color::createFromHex('#1E90FF')->toHex() . PHP_EOL;
echo Color::createFromHex('1e90ff')->toHex() . PHP_EOL;
echo Color::createFromHex('#fff')->toHex();
```

Код выведет `#1e90ff`, `#1e90ff` и `#ff0000`.

## Смотрите также

- [Color::toHex](to-hex.md)
- [Color::toRgba](to-rgba.md)
- [Color::setAlpha](set-alpha.md)
