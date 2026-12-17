---
title: Получить красный канал Color::getRed
description: Метод Color::getRed возвращает значение красного канала цвета целым числом от 0 до 255.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод возвращает значение красного канала, которое хранится в объекте цвета.

Сигнатура метода в классе `Bitrix\Main\File\Image\Color`:

```php
public function getRed()
```

## Возвращаемое значение

Метод возвращает целое число от `0` до `255`.

## Примеры

**Пример.** Значение красного канала у цвета, созданного из каналов:

```php
<?php
use Bitrix\Main\File\Image\Color;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$color = new Color(200, 10, 20);

var_dump($color->getRed());
```

Код выведет `int(200)`.

## Смотрите также

- [Color::setRed](set-red.md)
- [Color::getGreen](get-green.md)
- [Color::getBlue](get-blue.md)
