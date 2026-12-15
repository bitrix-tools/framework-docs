---
title: Получить идентификатор грида Settings::getID
description: Метод Grid\Settings::getID возвращает идентификатор грида, который передали в конструктор настроек.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Settings::getID` возвращает идентификатор грида. По этому идентификатору грид находит пользовательские настройки и определяет, что запрос относится к нему.

Метод [Grid::getId](../grid/get-id.md) возвращает то же значение.

Сигнатура метода в классе `Bitrix\Main\Grid\Settings`:

```php
public function getID(): string
```

## Возвращаемое значение

Метод возвращает непустую строку — значение ключа `ID`, которое передали в конструктор [__construct](construct.md).

## Примеры

**Пример.** Код создает настройки и выводит идентификатор грида:

```php
<?php
use Bitrix\Main\Grid\Settings;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$settings = new Settings(['ID' => 'demo_units_grid']);

echo $settings->getID();
```

Код выведет `demo_units_grid`.

## Смотрите также

- [Settings::__construct](construct.md)
- [Grid::getId](../grid/get-id.md)
