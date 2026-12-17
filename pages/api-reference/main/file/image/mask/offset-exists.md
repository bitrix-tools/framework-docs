---
title: Проверить строку матрицы Mask::offsetExists
description: Метод Mask::offsetExists проверяет, есть ли в матрице строка с указанным индексом, и вызывается функцией isset.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод проверяет, есть ли строка с таким индексом. Напрямую его не вызывают: он срабатывает при проверке `isset($mask[0])`.

Сигнатура метода в классе `Bitrix\Main\File\Image\Mask`:

```php
public function offsetExists($offset): bool
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| offset | `int` | Индекс строки |

## Возвращаемое значение

Метод возвращает `true`, если строка с таким индексом есть, и `false`, если ее нет.

## Примеры

**Пример.** Проверяются существующая и отсутствующая строки:

```php
<?php
use Bitrix\Main\File\Image\Mask;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$mask = new Mask();

var_dump(isset($mask[0]));
var_dump(isset($mask[5]));
```

Код выведет `bool(true)` и `bool(false)`.

## Смотрите также

- [Mask::offsetGet](offset-get.md)
