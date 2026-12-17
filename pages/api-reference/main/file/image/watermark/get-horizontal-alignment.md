---
title: Получить выравнивание по горизонтали Watermark::getHorizontalAlignment
description: Метод Watermark::getHorizontalAlignment возвращает текущее выравнивание водяного знака по горизонтали.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод возвращает выравнивание по горизонтали — одну из констант `Watermark::ALIGN_*`.

Сигнатура метода в классе `Bitrix\Main\File\Image\Watermark`:

```php
public function getHorizontalAlignment()
```

## Возвращаемое значение

Метод возвращает `string` — выравнивание по горизонтали. По умолчанию `right`.

## Примеры

**Пример.** Выравнивание читается до и после записи:

```php
<?php
use Bitrix\Main\File\Image\Watermark;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$watermark = new Watermark();
echo $watermark->getHorizontalAlignment() . PHP_EOL;

$watermark->setAlignment(Watermark::ALIGN_CENTER, Watermark::ALIGN_TOP);
echo $watermark->getHorizontalAlignment();
```

Код выведет `right` и `center`.

## Смотрите также

- [Watermark::getVerticalAlignment](get-vertical-alignment.md)
- [Watermark::setAlignment](set-alignment.md)
