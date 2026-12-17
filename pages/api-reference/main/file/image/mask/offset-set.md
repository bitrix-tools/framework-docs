---
title: Записать строку матрицы Mask::offsetSet
description: Метод Mask::offsetSet записывает строку матрицы по индексу и вызывается при обращении к объекту как к массиву.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод записывает строку матрицы. Напрямую его не вызывают: он срабатывает при записи в объект как в массив — `$mask[0] = [...]`.

Сигнатура метода в классе `Bitrix\Main\File\Image\Mask`:

```php
public function offsetSet($offset, $value): void
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| offset | `int\|null` | Индекс строки. Если передан `null`, строка добавляется в конец |
| value | `array` | Строка матрицы, например `[0, -1, 0]` |

## Возвращаемое значение

Метод ничего не возвращает.

## Примеры

**Пример.** Строки матрицы записываются по индексу и добавляются в конец:

```php
<?php
use Bitrix\Main\File\Image\Mask;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$mask = new Mask();
$mask[0] = [0, -1, 0];
var_dump(count($mask->getValue()));

$mask[] = [0, -1, 0];
var_dump(count($mask->getValue()));
```

Код выведет `int(3)` и `int(4)`: первая запись заменила строку, вторая добавила новую.

## Смотрите также

- [Mask::offsetGet](offset-get.md)
- [Mask::offsetUnset](offset-unset.md)
