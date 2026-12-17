---
title: Записать выравнивание Watermark::setAlignment
description: Метод Watermark::setAlignment записывает выравнивание водяного знака по горизонтали и вертикали и возвращает сам объект.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод записывает оба выравнивания сразу: по горизонтали и по вертикали. Значения используются в расчете положения знакоместа.

Сигнатура метода в классе `Bitrix\Main\File\Image\Watermark`:

```php
public function setAlignment($hAlign, $vAlign)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| hAlign\* | `string` | Выравнивание по горизонтали — одна из констант `Watermark::ALIGN_*` |
| vAlign\* | `string` | Выравнивание по вертикали — одна из констант `Watermark::ALIGN_*` |

## Возвращаемое значение

Метод возвращает `$this`, поэтому вызовы можно выстраивать цепочкой.

## Особенности

Метод не проверяет значения. Любая строка, кроме `center` и `right`, для горизонтали означает прижатие к левому краю, кроме `center` и `bottom` — к верхнему. Опечатка в константе не вызовет ошибку, а молча сдвинет знак к левому верхнему углу.

## Примеры

**Пример.** Знак прижимается к левому верхнему углу:

```php
<?php
use Bitrix\Main\File\Image\Watermark;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$watermark = (new Watermark())->setAlignment(Watermark::ALIGN_LEFT, Watermark::ALIGN_TOP);

echo $watermark->getHorizontalAlignment() . ' ' . $watermark->getVerticalAlignment();
```

Код выведет `left top`.

## Смотрите также

- [Watermark::alignPosition](align-position.md)
