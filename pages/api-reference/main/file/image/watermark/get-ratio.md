---
title: Получить коэффициент Watermark::getRatio
description: Метод Watermark::getRatio возвращает коэффициент водяного знака или null, если коэффициент не задан.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод возвращает коэффициент, с которым водяной знак масштабируется относительно картинки.

Сигнатура метода в классе `Bitrix\Main\File\Image\Watermark`:

```php
public function getRatio()
```

## Возвращаемое значение

Метод возвращает `float` — записанный коэффициент. Если коэффициент не задавали, возвращается `null`.

## Особенности

Базовый класс ничего не вычисляет: он отдает только то, что записал [setRatio](set-ratio.md), или `null`. Значение по умолчанию из размера подставляет наследник — например, [ImageWatermark](../image-watermark/index.md) возвращает `0.20` для `small`, `0.50` для `medium`, `0.75` для `big` и `1.00` для `real`.

## Примеры

**Пример.** Коэффициент читается до и после записи:

```php
<?php
use Bitrix\Main\File\Image\Watermark;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$watermark = new Watermark();
var_dump($watermark->getRatio());

$watermark->setRatio(0.3);
var_dump($watermark->getRatio());
```

Код выведет `NULL` и `float(0.3)`.

## Смотрите также

- [Watermark::setRatio](set-ratio.md)
- [Watermark::setSize](set-size.md)
