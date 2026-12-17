---
title: Прочитать строку матрицы Mask::offsetGet
description: Метод Mask::offsetGet возвращает строку матрицы по индексу и вызывается при чтении элемента объекта как массива.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод возвращает строку матрицы по индексу. Напрямую его не вызывают: он срабатывает при чтении `$mask[0]`.

Сигнатура метода в классе `Bitrix\Main\File\Image\Mask`:

```php
#[\ReturnTypeWillChange]
public function offsetGet($offset)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| offset | `int` | Индекс строки |

## Возвращаемое значение

Метод возвращает строку матрицы массивом. Для отсутствующего индекса возвращается `null`.

## Примеры

**Пример.** Читаются существующая и отсутствующая строки:

```php
<?php
use Bitrix\Main\File\Image\Mask;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$mask = new Mask();

echo implode(' ', $mask[0]) . PHP_EOL;
var_dump($mask[9]);
```

Код выведет `1 1 1` и `NULL`.

## Смотрите также

- [Mask::getValue](get-value.md)
- [Mask::offsetExists](offset-exists.md)
