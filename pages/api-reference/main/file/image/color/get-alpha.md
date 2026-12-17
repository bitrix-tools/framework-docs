---
title: Получить прозрачность Color::getAlpha
description: Метод Color::getAlpha возвращает коэффициент непрозрачности цвета числом от 0.0 до 1.0.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод возвращает коэффициент непрозрачности, который хранится в объекте цвета.

Сигнатура метода в классе `Bitrix\Main\File\Image\Color`:

```php
public function getAlpha()
```

## Возвращаемое значение

Метод возвращает число с плавающей точкой: `1.0` — полностью непрозрачный цвет, `0.0` — полностью прозрачный.

## Примеры

**Пример.** Прозрачность по умолчанию и заданная в конструкторе:

```php
<?php
use Bitrix\Main\File\Image\Color;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

var_dump((new Color(0, 0, 0))->getAlpha());
var_dump((new Color(0, 0, 0, 0.5))->getAlpha());
```

Код выведет `float(1)` и `float(0.5)`.

## Смотрите также

- [Color::setAlpha](set-alpha.md)
- [Color::toRgba](to-rgba.md)
