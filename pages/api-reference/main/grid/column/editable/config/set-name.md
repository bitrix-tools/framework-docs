---
title: Задать имя поля Config::setName
description: Метод Grid\Column\Editable\Config::setName задает имя поля ввода, под которым грид отправляет значение ячейки на сервер.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Config::setName` задает имя поля ввода. Под этим именем грид отправляет значение ячейки на сервер после редактирования строки.

Сигнатура метода в классе `Bitrix\Main\Grid\Column\Editable\Config`:

```php
public function setName(string $value): self
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| value\* | `string` | Задает имя поля. Метод записывает строку как есть |

## Возвращаемое значение

Метод возвращает тот же объект `Config`, поэтому вызовы можно объединить в цепочку.

## Особенности

Метод [Columns::prepareEditableColumnsValues](../../columns/prepare-editable-columns-values.md) отбирает значения по идентификатору колонки, а не по имени поля. Если имя поля отличается от идентификатора колонки, метод не находит значение. Такое значение берите из данных формы своим кодом.

## Примеры

**Пример.** Код меняет имя поля в настройке, которую колонка создала сама:

```php
<?php
use Bitrix\Main\Grid\Column\Column;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$column = new Column('TITLE', ['editable' => true]);
$column->getEditable()->setName('UNIT_TITLE');

echo $column->getEditable()->toArray()['NAME'];
```

Код выведет `UNIT_TITLE`.

## Смотрите также

- [Config::getName](get-name.md)
- [Config::toArray](to-array.md)
