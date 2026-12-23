---
title: Задать атрибут Attributes::set
description: Метод Attributes::set записывает атрибут по имени и возвращает объект, поэтому вызовы объединяют в цепочку.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Attributes::set` записывает атрибут в набор. Если атрибут с таким именем уже есть, метод заменяет его значение. Для атрибутов `data-*` есть отдельный метод [setData](set-data.md).

Сигнатура метода в классе `Bitrix\Main\Html\Attributes`:

```php
public function set(string $name, $value): self
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| name\* | `string` | Имя атрибута в том виде, в котором оно попадает в разметку, например `class` или `aria-sort` |
| value | `mixed` | Значение атрибута. Метод сохраняет значение как есть |

Сигнатура PHP не объявляет тип `value`.

## Возвращаемое значение

Метод возвращает тот же объект `Attributes`, в котором записал атрибут. Поэтому вызовы объединяют в цепочку.

## Особенности

- Метод не проверяет имя атрибута. Пустое имя или имя с символами разметки сохраняются как есть, экранирование выполняет метод `__toString` при выводе.
- Значение `null` метод записывает в набор, но в строку разметки такой атрибут не попадает. Подробнее — в разделе [Вывод в HTML](index.md#html-output).

## Примеры

**Пример.** Код проверяет, что метод возвращает тот же объект, задает второй атрибут и выводит строку объекта:

```php
<?php
use Bitrix\Main\Html\Attributes;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$attributes = new Attributes();

var_dump($attributes->set('class', 'demo-cell') === $attributes);

$attributes->set('id', 'demo-price');
var_dump($attributes->get('id'));

$single = (new Attributes())->set('id', 'demo-price');
var_dump((string)$single);
```

Код выведет:

```text
bool(true)
string(10) "demo-price"
string(17) " id="demo-price" "
```

## Смотрите также

- [Attributes::setData](set-data.md)
- [Attributes::get](get.md)
