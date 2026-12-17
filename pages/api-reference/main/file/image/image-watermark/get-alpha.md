---
title: Получить прозрачность ImageWatermark::getAlpha
description: "Метод ImageWatermark::getAlpha возвращает степень прозрачности водяного знака: 1.0 — непрозрачный знак, 0.0 — полностью прозрачный."
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод возвращает коэффициент прозрачности, который записан в объекте знака.

Сигнатура метода в классе `Bitrix\Main\File\Image\ImageWatermark`:

```php
public function getAlpha()
```

## Возвращаемое значение

Метод возвращает число с плавающей точкой: `1.0` — знак непрозрачный, `0.0` — знак полностью прозрачный.

## Примеры

**Пример.** Прозрачность по умолчанию и прозрачность, заданная в объекте:

```php
<?php
use Bitrix\Main\File\Image\ImageWatermark;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$watermark = new ImageWatermark();

var_dump($watermark->getAlpha());
var_dump($watermark->setAlpha(0.3)->getAlpha());
```

Код выведет `float(1)` и `float(0.3)`.

## Смотрите также

- [ImageWatermark::setAlpha](set-alpha.md)
- [ImageWatermark](../index.md)
