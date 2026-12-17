---
title: Создать водяной знак Watermark::__construct
description: Конструктор Watermark::__construct создает водяной знак с выравниванием справа снизу, средним размером и нулевым отступом.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Конструктор создает водяной знак с настройками по умолчанию: справа снизу, средний размер, отступ `0`, коэффициент не задан.

Сигнатура метода в классе `Bitrix\Main\File\Image\Watermark`:

```php
public function __construct()
```

## Возвращаемое значение

Конструктор ничего не возвращает.

## Примеры

**Пример.** Настройки нового объекта:

```php
<?php
use Bitrix\Main\File\Image\Watermark;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$watermark = new Watermark();

echo $watermark->getHorizontalAlignment() . ' ' . $watermark->getVerticalAlignment() . PHP_EOL;
var_dump($watermark->getPadding(), $watermark->getRatio());
```

Код выведет `right bottom`, `int(0)` и `NULL`.

## Смотрите также

- [Watermark::setAlignment](set-alignment.md)
- [Watermark::setPadding](set-padding.md)
