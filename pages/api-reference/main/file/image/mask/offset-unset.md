---
title: Удалить строку матрицы Mask::offsetUnset
description: Метод Mask::offsetUnset удаляет строку матрицы по индексу и вызывается функцией unset.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод удаляет строку матрицы. Напрямую его не вызывают: он срабатывает при вызове `unset($mask[0])`.

Сигнатура метода в классе `Bitrix\Main\File\Image\Mask`:

```php
public function offsetUnset($offset): void
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| offset | `int` | Индекс строки |

## Возвращаемое значение

Метод ничего не возвращает.

## Особенности

После удаления строки индексы остальных строк не сдвигаются. Матрица с дырой не подходит для `imageconvolution`: движок на GD ожидает три строки по три числа.

## Примеры

**Пример.** Строка удаляется, и матрица становится короче:

```php
<?php
use Bitrix\Main\File\Image\Mask;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$mask = new Mask();
unset($mask[2]);

var_dump(count($mask->getValue()));
var_dump(isset($mask[2]));
```

Код выведет `int(2)` и `bool(false)`.

## Смотрите также

- [Mask::offsetSet](offset-set.md)
