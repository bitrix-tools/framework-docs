---
title: Сделать поле недоступным Config::setDisabled
description: Метод Grid\Column\Editable\Config::setDisabled делает поле ввода редактируемой колонки грида недоступным или доступным для ввода.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Config::setDisabled` делает поле ввода недоступным или доступным для ввода. Грид выводит недоступное поле в ячейке, но пользователь не может изменить значение.

Сигнатура метода в классе `Bitrix\Main\Grid\Column\Editable\Config`:

```php
public function setDisabled(bool $value): self
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| value\* | `bool` | Задает доступность поля. Значение `true` делает поле недоступным для ввода |

## Возвращаемое значение

Метод возвращает тот же объект `Config`, поэтому вызовы можно объединить в цепочку.

## Особенности

- Метод [toArray](to-array.md) записывает значение в ключ `DISABLED`. Если метод не вызывали, ключа нет. После вызова с `false` ключ содержит `false`.
- У класса нет метода для чтения признака. Значение есть только в результате `toArray`.
- Признак касается только поля ввода в браузере. Классы грида на сервере не проверяют его при сохранении. Проверяйте права и значения своим кодом.

## Примеры

**Пример.** Код запрещает менять значение колонки `CODE` в гриде:

```php
<?php
use Bitrix\Main\Grid\Column\Column;
use Bitrix\Main\Grid\Column\Editable\Config;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$config =
    (new Config('CODE'))
        ->setDisabled(true)
;

$column = new Column('CODE', ['editable' => $config]);

var_dump($column->getEditable()->toArray()['DISABLED']);
```

Код выведет `bool(true)`.

## Смотрите также

- [Config::setPlaceholder](set-placeholder.md)
- [Config::toArray](to-array.md)
