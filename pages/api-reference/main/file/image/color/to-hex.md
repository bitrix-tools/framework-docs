---
title: Получить запись цвета hex Color::toHex
description: 'Метод Color::toHex возвращает цвет строкой вида #aabbcc из значений трех каналов; прозрачность в запись не входит.'
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод собирает запись из трех каналов в шестнадцатеричном виде: решетка и по две цифры на канал. Буквы выводятся строчными.

Сигнатура метода в классе `Bitrix\Main\File\Image\Color`:

```php
public function toHex()
```

## Возвращаемое значение

Метод возвращает строку вида `#aabbcc` — семь символов вместе с решеткой.

## Особенности

Прозрачность в запись не входит: цвет с прозрачностью `0.25` и цвет с прозрачностью `1.0` дают одну и ту же строку. Для цвета с прозрачностью есть [toRgba](to-rgba.md).

## Примеры

**Пример.** Белый цвет и черный цвет с прозрачностью:

```php
<?php
use Bitrix\Main\File\Image\Color;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

echo (new Color(255, 255, 255))->toHex() . PHP_EOL;
echo (new Color())->setAlpha(0.25)->toHex();
```

Код выведет `#ffffff` и `#000000`.

## Смотрите также

- [Color::toRgba](to-rgba.md)
- [Color::createFromHex](create-from-hex.md)
