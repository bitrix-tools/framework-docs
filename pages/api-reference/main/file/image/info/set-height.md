---
title: Записать высоту Info::setHeight
description: Метод Info::setHeight записывает высоту изображения и возвращает сам объект для цепочки вызовов.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод записывает высоту в объект. Значение сохраняется как есть: тип не приводится, проверки диапазона нет.

Сигнатура метода в классе `Bitrix\Main\File\Image\Info`:

```php
public function setHeight($height)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| height\* | `int` | Высота в пикселях |

## Возвращаемое значение

Метод возвращает `$this`, поэтому вызовы можно выстраивать цепочкой.

## Примеры

**Пример.** Высота записывается вместе с шириной:

```php
<?php
use Bitrix\Main\File\Image\Info;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$info = (new Info())
    ->setWidth(800)
    ->setHeight(600);

echo $info->getHeight() . 'x' . $info->getWidth();
```

Код выведет `600x800`.

## Смотрите также

- [Info::getHeight](get-height.md)
- [Info::setWidth](set-width.md)
