---
title: Получить синий канал Color::getBlue
description: Метод Color::getBlue возвращает значение синего канала цвета целым числом от 0 до 255.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод возвращает значение синего канала, которое хранится в объекте цвета.

Сигнатура метода в классе `Bitrix\Main\File\Image\Color`:

```php
public function getBlue()
```

## Возвращаемое значение

Метод возвращает целое число от `0` до `255`.

## Примеры

**Пример.** Значение синего канала у цвета, созданного из каналов:

```php
<?php
use Bitrix\Main\File\Image\Color;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$color = new Color(200, 10, 20);

var_dump($color->getBlue());
```

Код выведет `int(20)`.

## Смотрите также

- [Color::setBlue](set-blue.md)
- [Color::getRed](get-red.md)
- [Color::getGreen](get-green.md)
