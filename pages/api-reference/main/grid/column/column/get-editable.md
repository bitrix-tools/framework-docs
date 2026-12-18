---
title: Получить настройку редактирования Column::getEditable
description: Метод Grid\Column\Column::getEditable возвращает настройку поля ввода колонки грида — объект Editable\Config или null.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Column::getEditable` возвращает настройку поля ввода, которое грид выводит в ячейке колонки при редактировании строки.

Сигнатура метода в классе `Bitrix\Main\Grid\Column\Column`:

```php
public function getEditable(): ?Config
```

## Возвращаемое значение

Метод возвращает объект [Bitrix\Main\Grid\Column\Editable\Config](../editable/config/index.md) или его наследника. Если колонку нельзя редактировать, метод возвращает `null`.

Метод возвращает тот же объект, который хранит колонка. Изменения объекта видны в колонке.

## Особенности

Компонент `main.ui.grid` передает в скрипт грида результат метода [Config::toArray](../editable/config/to-array.md). Если метод `getEditable` вернул `null`, компонент передает `false`.

## Примеры

**Пример.** Код получает настройку редактируемой колонки и делает поле недоступным для ввода:

```php
<?php
use Bitrix\Main\Grid\Column\Column;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$title = new Column('TITLE', ['editable' => true]);
$title->getEditable()?->setDisabled(true);

var_dump($title->getEditable()->toArray()['DISABLED']);

$code = new Column('CODE');

var_dump($code->getEditable());
```

Код выведет:

```text
bool(true)
NULL
```

## Смотрите также

- [Column::setEditable](set-editable.md)
- [Column::isEditable](is-editable.md)
- [Grid\Column\Editable\Config](../editable/config/index.md)
