---
title: Получить идентификатор группового действия GroupAction::getId
description: Метод Grid\Panel\Action\GroupAction::getId возвращает идентификатор group_action, общий для всех групповых действий панели грида.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `GroupAction::getId` возвращает идентификатор группового действия панели — `group_action`. Метод финальный (`final`), поэтому идентификатор одинаков у всех наследников `GroupAction`.

Сигнатура метода в классе `Bitrix\Main\Grid\Panel\Action\GroupAction`:

```php
final public static function getId(): string
```

## Возвращаемое значение

Метод возвращает строку `group_action`.

## Особенности

- Панель [Panel](../../panel/index.md) вызывает действие с этим идентификатором, если в запросе нет идентификатора действия панели или он не совпал ни с одним действием панели. Подробнее — на странице [Panel::processRequest](../../panel/process-request.md).
- Метод [getControl](get-control.md) использует идентификатор как `ID` и `NAME` выпадающего списка. Поэтому значение списка приходит в запросе в параметре POST `controls[group_action]`.
- Если другое действие панели вернет этот же идентификатор, панель оставит только первое из них. Не задавайте `group_action` другим действиям.

## Примеры

**Пример.** Метод статический, поэтому его можно вызвать у самого абстрактного класса:

```php
<?php
use Bitrix\Main\Grid\Panel\Action\GroupAction;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

echo GroupAction::getId();
```

Код выведет `group_action`.

## Смотрите также

- [GroupAction::processRequest](process-request.md)
- [Action::getId](../action/get-id.md)
