---
title: Поменять стороны местами Info::swapSides
description: Метод Info::swapSides меняет ширину и высоту местами и возвращает сам объект.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод меняет ширину и высоту местами. Его применяют к сведениям о файле, который развернули на 90 градусов: размеры файла при этом уже другие.

Сигнатура метода в классе `Bitrix\Main\File\Image\Info`:

```php
public function swapSides()
```

## Возвращаемое значение

Метод возвращает `$this` с уже поменянными значениями.

## Особенности

Метод меняет только ширину и высоту. Формат и MIME-тип остаются прежними.

## Примеры

**Пример.** После обмена сторон ширина и высота меняются местами:

```php
<?php
use Bitrix\Main\File\Image\Info;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$info = (new Info())
    ->setWidth(320)
    ->setHeight(240);

echo $info->getWidth() . 'x' . $info->getHeight() . PHP_EOL;
$info->swapSides();
echo $info->getWidth() . 'x' . $info->getHeight();
```

Код выведет `320x240` и `240x320`.

## Смотрите также

- [Info::getWidth](get-width.md)
- [Info::getHeight](get-height.md)
