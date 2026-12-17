---
title: Получить зеленый канал Color::getGreen
description: Метод Color::getGreen возвращает значение зеленого канала цвета целым числом от 0 до 255.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод возвращает значение зеленого канала, которое хранится в объекте цвета.

Сигнатура метода в классе `Bitrix\Main\File\Image\Color`:

```php
public function getGreen()
```

## Возвращаемое значение

Метод возвращает целое число от `0` до `255`.

## Примеры

**Пример.** Значение зеленого канала у цвета, созданного из каналов:

```php
<?php
use Bitrix\Main\File\Image\Color;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$color = new Color(200, 10, 20);

var_dump($color->getGreen());
```

Код выведет `int(10)`.

## Смотрите также

- [Color::setGreen](set-green.md)
- [Color::getRed](get-red.md)
- [Color::getBlue](get-blue.md)
