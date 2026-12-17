---
title: Получить отступ Watermark::getPadding
description: Метод Watermark::getPadding возвращает отступ водяного знака от края изображения в пикселях.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод возвращает отступ от края изображения, который используется при расчете положения знака.

Сигнатура метода в классе `Bitrix\Main\File\Image\Watermark`:

```php
public function getPadding()
```

## Возвращаемое значение

Метод возвращает `int` — отступ в пикселях. По умолчанию `0`.

## Примеры

**Пример.** Отступ читается после записи:

```php
<?php
use Bitrix\Main\File\Image\Watermark;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$watermark = (new Watermark())->setPadding(12);

echo $watermark->getPadding();
```

Код выведет `12`.

## Смотрите также

- [Watermark::setPadding](set-padding.md)
- [Watermark::alignPosition](align-position.md)
