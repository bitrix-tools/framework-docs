---
title: Задать атрибут data-* Attributes::setData
description: Метод Attributes::setData добавляет к имени префикс data- и записывает атрибут в набор.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Attributes::setData` записывает атрибут `data-*`. Имя передают без префикса, поэтому вызов `setData('entity', …)` задает атрибут `data-entity`. Метод вызывает [set](set.md) с уже дополненным именем.

Сигнатура метода в классе `Bitrix\Main\Html\Attributes`:

```php
public function setData(string $name, $value): self
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| name\* | `string` | Имя атрибута без префикса `data-`, например `entity` или `active` |
| value | `mixed` | Значение атрибута. Метод сохраняет значение как есть |

Сигнатура PHP не объявляет тип `value`.

## Возвращаемое значение

Метод возвращает тот же объект `Attributes`, в котором записал атрибут. Поэтому вызовы объединяют в цепочку.

## Особенности

- Префикс `data-` метод добавляет всегда. Имя `data-entity` даст атрибут `data-data-entity`.
- Массив в значении атрибута `data-*` при выводе превращается в JSON в круглых скобках, логическое значение — в `true` или `false`. Об этом — в разделе [Вывод в HTML](index.md#html-output).

## Примеры

**Пример.** Код задает атрибут `data-entity` с массивом в значении, затем выводит значение и строку объекта:

```php
<?php
use Bitrix\Main\Html\Attributes;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$attributes = (new Attributes())->setData('entity', ['id' => 5]);

var_dump($attributes->get('data-entity'));
var_dump((string)$attributes);
```

Код выведет:

```text
array(1) {
  ["id"]=>
  int(5)
}
string(36) " data-entity="({&quot;id&quot;:5})" "
```

## Смотрите также

- [Attributes::set](set.md)
- [Attributes::get](get.md)
