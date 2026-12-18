---
title: Получить идентификатор разделителя SeparatorAction::getId
description: Метод Grid\Row\Action\SeparatorAction::getId всегда возвращает null — у разделителя в меню строки грида нет идентификатора.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `SeparatorAction::getId` возвращает идентификатор действия. У разделителя идентификатора нет, поэтому метод всегда возвращает `null`.

Метод реализует [Action::getId](../action/get-id.md).

Сигнатура метода в классе `Bitrix\Main\Grid\Row\Action\SeparatorAction`:

```php
public static function getId(): ?string
```

## Возвращаемое значение

Метод возвращает `null`.

## Особенности

- Коллекция строк [Rows](../../rows/index.md) и провайдер [DataProvider](../data-provider/index.md) ищут действие из запроса по идентификатору. Для пустого идентификатора поиск возвращает `null`, поэтому запрос никогда не попадает к разделителю.
- В массиве метода [Rows::getActions](../../rows/get-actions.md) разделитель получает ключ `''`. Если разделителей несколько, в массив попадает только первый. Ограничение касается только этого массива. В меню строки остается каждый разделитель, который вернул метод [prepareActions](../data-provider/prepare-actions.md).

## Примеры

**Пример.** Код выводит идентификатор разделителя:

```php
<?php
use Bitrix\Main\Grid\Row\Action\SeparatorAction;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

var_dump(SeparatorAction::getId());
```

Код выведет `NULL`.

## Смотрите также

- [SeparatorAction::processRequest](process-request.md)
- [Action::getId](../action/get-id.md)
