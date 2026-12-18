---
title: Получить имя поля Config::getName
description: Метод Grid\Column\Editable\Config::getName возвращает имя поля ввода редактируемой колонки грида.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Config::getName` возвращает имя поля ввода. Под этим именем грид отправляет значение ячейки на сервер.

Сигнатура метода в классе `Bitrix\Main\Grid\Column\Editable\Config`:

```php
public function getName(): string
```

## Возвращаемое значение

Метод возвращает имя, которое передали в [конструктор](construct.md) или в метод [setName](set-name.md). Если колонка создала настройку вызовом `setEditable(true)`, имя совпадает с идентификатором колонки.

## Примеры

**Пример.** Код выводит имя поля в настройке, которую колонка создала сама:

```php
<?php
use Bitrix\Main\Grid\Column\Column;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$column = new Column('TITLE', ['editable' => true]);

echo $column->getEditable()->getName();
```

Код выведет `TITLE`.

## Смотрите также

- [Config::setName](set-name.md)
- [Column::setEditable](../../column/set-editable.md)
