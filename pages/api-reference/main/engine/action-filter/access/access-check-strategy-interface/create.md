---
title: Создать стратегию проверки AccessCheckStrategyInterface::create
description: Статический метод AccessCheckStrategyInterface::create создает стратегию проверки прав для контроллера доступа с настройками из аргумента strategyArgs атрибута ActionAccess.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Статический метод `AccessCheckStrategyInterface::create` создает стратегию проверки прав. Метод получает контроллер доступа текущего пользователя и настройки стратегии из атрибута [ActionAccess](../../attribute/access/action-access/index.md).

Сигнатура метода в интерфейсе `Bitrix\Main\Engine\ActionFilter\Access\AccessCheckStrategyInterface`:

```php
public static function create(
    AccessibleController $accessController,
    array $config,
): static;
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| accessController\* | [AccessibleController](../../../../access/accessible-controller/index.md) | Задает контроллер доступа, через который стратегия проверяет право. Фильтр берет его из метода `getAccessController` контроллера |
| config\* | `array` | Задает настройки стратегии — аргумент `strategyArgs` атрибута `ActionAccess`. Если аргумент не передали, фильтр передает пустой массив |

## Возвращаемое значение

Метод возвращает объект стратегии. Сигнатура объявляет тип возврата `static`, поэтому создавайте объект через `new static(...)`.

## Особенности

- Фильтр `AccessCheck` вызывает метод перед каждым выполнением действия. Фильтр не переиспользует стратегию между запусками.
- Стратегия сама определяет ключи массива `config`. Стратегия по умолчанию `ItemIdFromRequestStrategy` читает только ключ `itemIdRequestKey`.
- Реализации в ядре объявляют конструктор закрытым (`private`), чтобы объект создавали только методом `create`.

## Примеры

**Пример.** Код создает стратегию по умолчанию с параметром запроса `fieldId` и проверяет право на просмотр пользовательского поля:

```php
<?php
use Bitrix\Main\Engine\ActionFilter\Access\ItemIdFromRequestStrategy;
use Bitrix\Main\UserField\Access\ActionDictionary;
use Bitrix\Main\UserField\Access\UserFieldAccessController;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$strategy = ItemIdFromRequestStrategy::create(
    UserFieldAccessController::getInstance(1),
    ['itemIdRequestKey' => 'fieldId']
);

var_export($strategy->check(ActionDictionary::ACTION_USER_FIELD_VIEW, ['fieldId' => '15']));
```

Код выведет `true`.

Правило просмотра пользовательского поля разрешает действие всем пользователям.

## Смотрите также

- [AccessCheckStrategyInterface::check](check.md)
- [ActionAccess::__construct](../../attribute/access/action-access/construct.md)
