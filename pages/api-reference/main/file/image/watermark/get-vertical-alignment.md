---
title: Получить выравнивание по вертикали Watermark::getVerticalAlignment
description: Метод Watermark::getVerticalAlignment возвращает текущее выравнивание водяного знака по вертикали.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод возвращает выравнивание по вертикали — одну из констант `Watermark::ALIGN_*`.

Сигнатура метода в классе `Bitrix\Main\File\Image\Watermark`:

```php
public function getVerticalAlignment()
```

## Возвращаемое значение

Метод возвращает `string` — выравнивание по вертикали. По умолчанию `bottom`.

## Примеры

**Пример.** Выравнивание читается до и после записи:

```php
<?php
use Bitrix\Main\File\Image\Watermark;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$watermark = new Watermark();
echo $watermark->getVerticalAlignment() . PHP_EOL;

$watermark->setAlignment(Watermark::ALIGN_RIGHT, Watermark::ALIGN_CENTER);
echo $watermark->getVerticalAlignment();
```

Код выведет `bottom` и `center`.

## Смотрите также

- [Watermark::getHorizontalAlignment](get-horizontal-alignment.md)
