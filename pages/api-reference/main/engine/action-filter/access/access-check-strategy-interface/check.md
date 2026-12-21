---
title: Проверить право на действие AccessCheckStrategyInterface::check
description: Метод AccessCheckStrategyInterface::check проверяет право пользователя на действие по параметрам запроса и возвращает true или false.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `AccessCheckStrategyInterface::check` проверяет право на действие по параметрам запроса. Фильтр `AccessCheck` вызывает метод перед действием контроллера и останавливает действие, если метод вернул `false`.

Сигнатура метода в интерфейсе `Bitrix\Main\Engine\ActionFilter\Access\AccessCheckStrategyInterface`:

```php
public function check(
    string $action,
    array $requestData,
): bool;
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| action\* | `string` | Задает строку действия из атрибута [ActionAccess](../../attribute/access/action-access/index.md). Фильтр приводит вариант перечисления к строке. Для перечисления со значениями строка — значение варианта, для перечисления без значений — имя варианта |
| requestData\* | `array` | Задает параметры GET и POST запроса контроллера. Если параметр есть и в GET, и в POST, массив содержит значение из POST |

## Возвращаемое значение

Метод возвращает `true`, если действие разрешено, и `false`, если запрещено.

## Особенности

- Значения в `requestData` — строки и массивы из запроса, как их прислал клиент. Приводите идентификаторы к целому числу перед проверкой.
- JSON-тело запроса в `requestData` не попадает. Фильтр берет только параметры GET и POST.
- Стратегия по умолчанию `ItemIdFromRequestStrategy` берет значение параметра, имя которого задает ключ настроек `itemIdRequestKey`, и приводит это значение к целому числу, если это число. Иначе стратегия передает в [checkByItemId](../../../../access/accessible-controller/check-by-item-id.md) идентификатор `null`.
- Метод не возвращает причину отказа. Если контроллер доступа реализует [Errorable](../../../../errorable/index.md), фильтр сохраняет первую ошибку контроллера доступа. Контроллер действия эту ошибку не получает. Подробнее — в разделе [Особенности](../../attribute/access/action-access/index.md#features) страницы `ActionAccess`.

## Примеры

**Пример.** Код проверяет стратегией по умолчанию два набора параметров запроса. Во втором наборе параметра `id` нет, поэтому стратегия проверяет право без идентификатора объекта:

```php
<?php
use Bitrix\Main\Engine\ActionFilter\Access\ItemIdFromRequestStrategy;
use Bitrix\Main\UserField\Access\ActionDictionary;
use Bitrix\Main\UserField\Access\UserFieldAccessController;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$strategy = ItemIdFromRequestStrategy::create(UserFieldAccessController::getInstance(1), []);

foreach ([['id' => '15'], ['name' => 'demo']] as $requestData)
{
    var_export($strategy->check(ActionDictionary::ACTION_USER_FIELD_VIEW, $requestData));
    echo PHP_EOL;
}
```

Код выведет `true` и `true`.

Правило просмотра пользовательского поля разрешает действие и для объекта, и без него. Для другого контроллера доступа результат без идентификатора зависит от его правил.

## Смотрите также

- [AccessCheckStrategyInterface::create](create.md)
- [AccessibleController::checkByItemId](../../../../access/accessible-controller/check-by-item-id.md)
