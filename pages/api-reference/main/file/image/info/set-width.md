---
title: Записать ширину Info::setWidth
description: Метод Info::setWidth записывает ширину изображения и возвращает сам объект для цепочки вызовов.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод записывает ширину в объект. Значение сохраняется как есть: тип не приводится, проверки диапазона нет.

Сигнатура метода в классе `Bitrix\Main\File\Image\Info`:

```php
public function setWidth($width)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| width\* | `int` | Ширина в пикселях |

## Возвращаемое значение

Метод возвращает `$this`, поэтому вызовы можно выстраивать цепочкой.

## Примеры

**Пример.** Объект заполняется вручную:

```php
<?php
use Bitrix\Main\File\Image\Info;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$info = (new Info())
    ->setWidth(800)
    ->setHeight(600);

echo $info->getWidth() . 'x' . $info->getHeight();
```

Код выведет `800x600`.

## Смотрите также

- [Info::getWidth](get-width.md)
- [Info::setHeight](set-height.md)
