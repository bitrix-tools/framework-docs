---
title: Доставка и отгрузки
description: "Доставка и отгрузки. Службы доставки, отгрузки, позиции отгрузки, расчет стоимости, ограничения и дополнительные услуги."
---

В модуле Интернет-магазин за доставку заказа отвечает служба доставки, а отгрузка связывает ее с товарами заказа. Через API разработчик выбирает службу доставки, распределяет товары по отгрузкам, рассчитывает стоимость, сохраняет трек-номер, разрешает доставку и списывает товары.

## Основные объекты

В работе с доставкой участвуют объекты отгрузки и классы службы доставки.

### Отгрузка заказа

#|
|| **Объект** | **Роль в сценарии** ||
|| `Bitrix\Sale\ShipmentCollection` | Хранит отгрузки заказа, создает новые отгрузки и пересчитывает стоимость доставки ||
|| `Bitrix\Sale\Shipment` | Хранит службу доставки, стоимость, статус, трек-номер, склад самовывоза и значения дополнительных услуг для одной отгрузки ||
|| `Bitrix\Sale\ShipmentItemCollection` | Хранит состав отгрузки — связь позиций корзины с количеством, которое входит в эту отгрузку ||
|| `Bitrix\Sale\ShipmentItem` | Хранит одну позицию отгрузки и количество товара из позиции корзины ||
|#

Отгрузка всегда принадлежит заказу. После изменений сохраняйте заказ через `Order::save()`. Не сохраняйте `Shipment`, `ShipmentCollection` или `ShipmentItemCollection` отдельно.

### Доставка

#|
|| **Объект** | **Роль в сценарии** ||
|| `Bitrix\Sale\Delivery\Services\Manager` | Возвращает службы доставки, проверяет ограничения и запускает расчет стоимости ||
|| `Bitrix\Sale\Delivery\Services\Base` | Базовый класс для своей службы доставки. В наследнике разработчик описывает настройки обработчика и расчет стоимости для конкретной отгрузки ||
|| `Bitrix\Sale\Delivery\CalculationResult` | Хранит результат расчета доставки — цену, стоимость дополнительных услуг, срок, описание и ошибки ||
|| `Bitrix\Sale\Delivery\Restrictions\Base` | Базовый класс ограничения доставки. Наследник проверяет, доступна ли служба доставки для отгрузки ||
|| `Bitrix\Sale\Delivery\ExtraServices` | Пространство имен дополнительных услуг доставки. Содержит типы «чекбокс», «выбор из списка», «количество», «склад самовывоза» и пользовательские типы ||
|#

{% note warning "" %}

Классы классического API доставки `CSaleDelivery`, `CSaleDeliveryHandler`, `CSaleDeliveryHelper` и `CSaleDelivery2PaySystem` могут встречаться в старых проектах. Классы `CSaleDelivery` и `CSaleDeliveryHandler` устарели.

В новых сценариях создавайте обработчики как наследников `Bitrix\Sale\Delivery\Services\Base`.

{% endnote %}

## Базовый сценарий

Чтобы оформить отгрузку, выполните шаги по порядку.

1. Загрузите или создайте заказ, как описано в статьях [Создание заказа](./order-create.md) и [Изменение заказа](./order-update.md).

2. Создайте отгрузку через `$order->getShipmentCollection()->createItem()`.

3. Добавьте позиции корзины в `ShipmentItemCollection` и установите количество.

4. Получите доступные службы через `Delivery\Services\Manager::getRestrictedObjectsList()` и назначьте выбранную службу через `Shipment::setDeliveryService()`.

5. Выберите дополнительные услуги через `Shipment::setExtraServices()`, если они нужны.

6. Рассчитайте доставку через `Delivery\Services\Manager::calculateDeliveryPrice()` или `ShipmentCollection::calculateDelivery()`.

7. Выполните финальный расчет заказа через `$order->doFinalAction(true)`. Аргумент `true` включает расчет скидок и налогов. С аргументом `false` метод выполняет только накопленные действия.

8. Если стоимость заказа изменилась, согласуйте суммы неоплаченных оплат, как описано в разделе [Выбрать действия для каждого изменения](./order-update.md#choose-actions).

9. Сохраните заказ через `$order->save()`. Ошибки сохранения отгрузки приходят в [предупреждениях](./order-create.md#save-warnings).

После сохранения в заказе появится новая отгрузка со службой доставки, составом, рассчитанной стоимостью и выбранными дополнительными услугами.

Чтобы после расчета передать отгрузку во внешнюю транспортную службу, создайте транспортную заявку. Порядок описан в статье [Транспортные заявки](./delivery-requests.md).

## Подготовить данные для отгрузки {#prepare-data}

Все примеры статьи требуют модуль `sale`. Подключите его в начале каждого скрипта, в том числе установочного:

```php
if (!\Bitrix\Main\Loader::includeModule('sale'))
{
    throw new \RuntimeException('Не удалось подключить модуль sale');
}
```

Перед шагами базового сценария соберите данные магазина и объекты заказа:

-  объект `$order` — новый или загруженный заказ с корзиной,

-  позиции корзины, которые можно передать в отгрузку через `$basketItem`,

-  идентификатор службы доставки `$deliveryId`,

-  валюту и [свойства заказа](./properties.md), если их используют ограничения или обработчик доставки,

-  идентификаторы дополнительных услуг, если сценарий выбирает значения через `Shipment::setExtraServices()`,

-  количество для частичной отгрузки, например `$firstQuantity`,

-  идентификатор склада, если сценарий списывает товары или задает склад самовывоза.

Служба доставки, ограничения и расчет читают данные через отгрузку и связанный с ней заказ. Сначала подготовьте заказ и корзину, затем создайте отгрузку, добавьте позиции и только после этого рассчитайте доставку.

## Выбрать службу доставки {#choose-delivery-service}

Служба доставки должна быть доступна для условий заказа. Менеджер служб доставки проверяет сайт, тип плательщика, [местоположение](./locations-taxes.md), сумму, вес, платежную систему и другие ограничения.

Два метода менеджера служб доставки возвращают доступные службы:

-  `getRestrictedObjectsList()` возвращает объекты служб `Delivery\Services\Base`, ключи массива — идентификаторы служб. Объект можно сразу передать в `Shipment::setDeliveryService()`. Метод не включает в результат службы с профилями, группы служб и службы, для которых `isCompatible()` вернул `false`.

-  `getRestrictedList()` возвращает массивы полей служб, ключи массива — идентификаторы служб. По умолчанию в результат попадают и службы с профилями, и группы служб.

Чтобы назначить службу отгрузке, используйте `getRestrictedObjectsList()`.

**Пример.** Код проверяет, что выбранная покупателем служба доступна для отгрузки, и назначает ее.

```php
// $shipment — отгрузка с добавленными позициями
// $deliveryId — идентификатор службы доставки, который выбрал покупатель

$availableDeliveries = \Bitrix\Sale\Delivery\Services\Manager::getRestrictedObjectsList(
    $shipment,
    \Bitrix\Sale\Services\Base\RestrictionManager::MODE_CLIENT
);

$delivery = $availableDeliveries[$deliveryId] ?? null;
if (!$delivery)
{
    throw new \RuntimeException('Служба доставки недоступна для заказа');
}

$shipment->setDeliveryService($delivery);
```

Метод `setDeliveryService()` записывает в отгрузку идентификатор и название службы. Он не возвращает результат и не рассчитывает стоимость. После назначения службы [рассчитайте доставку](#calculate-delivery).

Чтобы показать менеджеру список служб вместе с теми, что не прошли мягкое ограничение, вызовите `getRestrictedList()` в режиме `MODE_MANAGER`.

**Пример.** Код выводит идентификатор и название каждой службы и отмечает службы, которые не прошли ограничение.

```php
$availableServices = \Bitrix\Sale\Delivery\Services\Manager::getRestrictedList(
    $shipment,
    \Bitrix\Sale\Services\Base\RestrictionManager::MODE_MANAGER
);

foreach ($availableServices as $serviceFields)
{
    echo (int)$serviceFields['ID'] . ': ' . htmlspecialcharsbx($serviceFields['NAME'])
        . ($serviceFields['RESTRICTED'] ? ' (не прошла ограничение)' : '')
        . '<br>';
}
```

Второй параметр обоих методов задает режим проверки ограничений:

-  `MODE_CLIENT` оставляет только службы, которые прошли все ограничения. Метод `getRestrictedObjectsList()` применяет этот режим по умолчанию. В `getRestrictedList()` режим передавайте всегда, у параметра нет значения по умолчанию.

-  `MODE_MANAGER` оставляет и службы, которые не прошли мягкое ограничение. В результате `getRestrictedList()` у таких служб ключ `RESTRICTED` равен `true`, у остальных — `false`.

Ограничение, которое служба не прошла, бывает мягким или строгим. По умолчанию в режиме менеджера ограничение мягкое, а в режиме клиента — строгое. Ограничения по сайту и по типу плательщика строгие в обоих режимах. Службы, которые не прошли строгое ограничение, не попадают в результат ни в одном режиме. Чтобы отметить службы, которые не прошли мягкое ограничение, используйте `getRestrictedList()` и ключ `RESTRICTED`.

Константы `Delivery\Restrictions\Manager::MODE_*`, `Services\PaySystem\Restrictions\Manager::MODE_*` и `Bitrix\Sale\Services\Base\RestrictionManager::MODE_*` имеют одинаковые значения.

Служба доставки связана с заказом через отгрузку. Она не заменяет свойства заказа. Адрес, местоположение, телефон и другие данные покупателя хранятся в [свойствах заказа](./properties.md).

## Коллекция отгрузок {#shipment-collection}

Заказ может содержать несколько отгрузок. Разработчик создает их, если товары отправляют разными службами доставки, с разных складов или несколькими партиями.

В коллекции всегда есть системная отгрузка. Она хранит товары, которые еще не распределены по пользовательским отгрузкам. Когда разработчик добавляет позицию корзины в пользовательскую отгрузку, количество этой позиции в системной отгрузке уменьшается.

**Пример.** Метод `getNotSystemItems()` возвращает пользовательские отгрузки без системной. Код выводит номер каждой отгрузки.

```php
$shipmentCollection = $order->getShipmentCollection();

foreach ($shipmentCollection->getNotSystemItems() as $shipment)
{
    echo htmlspecialcharsbx($shipment->getField('ACCOUNT_NUMBER')) . '<br>';
}
```

Если нужно получить конкретную отгрузку, используйте методы коллекции:

-  `getItemById($id)` возвращает отгрузку по идентификатору. Если передать ноль, метод выбросит `ArgumentNullException`,

-  `getItemByIndex($index)` возвращает отгрузку по внутреннему индексу коллекции,

-  `getItemByShipmentCode($code)` возвращает отгрузку по коду из `Shipment::getShipmentCode()`. У сохраненной отгрузки код совпадает с идентификатором, у новой это временный внутренний номер.

Если отгрузка не найдена, все три метода возвращают `null`.

## Создать отгрузку в заказе

Метод `ShipmentCollection::createItem()` добавляет объект `Shipment` в коллекцию и связывает его с заказом.

Если службу выбирает покупатель или идентификатор службы пришел из запроса, создайте отгрузку без службы доставки. До назначения другой службы у такой отгрузки стоит служба «Без доставки». Добавьте в отгрузку позиции и назначьте службу из списка доступных. Порядок описан в разделе [Выбрать службу доставки](#choose-delivery-service).

**Пример.** Код создает отгрузку без службы доставки.

```php
// $order — новый или загруженный объект \Bitrix\Sale\Order

$shipmentCollection = $order->getShipmentCollection();
$shipment = $shipmentCollection->createItem();
```

Если службу проверили раньше, например на предыдущем шаге оформления заказа, передайте ее объект в `createItem()`. Метод `getObjectById()` загружает службу по идентификатору и ограничения не проверяет.

```php
// $deliveryId — идентификатор службы доставки, доступность которой уже проверена

$delivery = \Bitrix\Sale\Delivery\Services\Manager::getObjectById($deliveryId);
if (!$delivery)
{
    throw new \RuntimeException('Служба доставки не найдена');
}

$shipment = $order->getShipmentCollection()->createItem($delivery);
```

Дальше добавьте в отгрузку позиции. Если службу не передали в `createItem()`, назначьте ее, как описано в разделе [Выбрать службу доставки](#choose-delivery-service), и перейдите к расчету доставки.

## Добавить позиции в отгрузку

Объект `ShipmentItemCollection` хранит состав отгрузки. Каждая позиция ссылается на позицию корзины и хранит количество товара для доставки.

**Пример.** Код добавляет в отгрузку все позиции корзины с полным количеством.

```php
$shipmentItemCollection = $shipment->getShipmentItemCollection();

foreach ($order->getBasket() as $basketItem)
{
    $shipmentItem = $shipmentItemCollection->createItem($basketItem);
    if (!$shipmentItem)
    {
        throw new \RuntimeException('Не удалось создать позицию отгрузки');
    }

    $result = $shipmentItem->setQuantity($basketItem->getQuantity());
    if (!$result->isSuccess())
    {
        throw new \RuntimeException(implode('; ', $result->getErrorMessages()));
    }
}
```

Метод `createItem($basketItem)` возвращает существующую позицию, если эта позиция корзины уже есть в отгрузке. Если по отгрузке уже списаны товары (`DEDUCTED = 'Y'`), метод возвращает `null`.

Метод `setQuantity()` берет товар из системной отгрузки. Если нераспределенного количества не хватает, он возвращает ошибку с кодом `SALE_SHIPMENT_ITEM_LESS_AVAILABLE_QUANTITY`. Сначала уменьшите количество в другой отгрузке.

Для комплектов в составе отгрузки используйте специальные методы:

-  `getShippableItems()` возвращает позиции, которые участвуют в отгрузке, без родительских позиций комплекта и без услуг,

-  `getSellableItems()` возвращает фактически продаваемые позиции, без состава комплекта.

## Создать частичную отгрузку

Частичная отгрузка нужна, когда заказ отправляют не целиком. В этом сценарии разработчик добавляет в одну отгрузку только часть количества из позиции корзины, а остаток хранится в системной отгрузке или переходит в другую отгрузку.

**Пример.** Код переносит часть количества позиции в первую отгрузку, а остаток — во вторую отгрузку с другой службой доставки.

```php
// $order — новый или загруженный объект \Bitrix\Sale\Order
// $shipment — первая пользовательская отгрузка заказа с назначенной службой доставки
// $basketItem — позиция из $order->getBasket(), которую делим между отгрузками
// $firstQuantity — количество для первой отгрузки
// $secondDeliveryId — идентификатор второй службы доставки

if ($firstQuantity <= 0 || $firstQuantity >= $basketItem->getQuantity())
{
    throw new \RuntimeException('Количество для первой отгрузки должно быть больше нуля и меньше количества в корзине');
}

$firstShipmentItem = $shipment
    ->getShipmentItemCollection()
    ->createItem($basketItem)
;

if (!$firstShipmentItem)
{
    throw new \RuntimeException('Не удалось создать позицию первой отгрузки');
}

$result = $firstShipmentItem->setQuantity($firstQuantity);
if (!$result->isSuccess())
{
    throw new \RuntimeException(implode('; ', $result->getErrorMessages()));
}

$secondDelivery = \Bitrix\Sale\Delivery\Services\Manager::getObjectById($secondDeliveryId);
if (!$secondDelivery)
{
    throw new \RuntimeException('Вторая служба доставки не найдена');
}

$secondShipment = $order->getShipmentCollection()->createItem($secondDelivery);
$secondShipmentItem = $secondShipment
    ->getShipmentItemCollection()
    ->createItem($basketItem)
;

if (!$secondShipmentItem)
{
    throw new \RuntimeException('Не удалось создать позицию второй отгрузки');
}

$result = $secondShipmentItem->setQuantity($basketItem->getQuantity() - $firstQuantity);
if (!$result->isSuccess())
{
    throw new \RuntimeException(implode('; ', $result->getErrorMessages()));
}
```

Код примера загружает вторую службу через `getObjectById()` и не проверяет ее ограничения. Если вторую службу выбирает покупатель, создайте вторую отгрузку без службы, добавьте в нее позицию и назначьте службу из списка доступных. Порядок описан в разделе [Выбрать службу доставки](#choose-delivery-service).

**Пример.** Код проверяет, что суммарное количество позиции в пользовательских отгрузках не превышает количество в корзине.

```php
$distributedQuantity = $order
    ->getShipmentCollection()
    ->getBasketItemDistributedQuantity($basketItem)
;

if ($distributedQuantity > $basketItem->getQuantity())
{
    throw new \RuntimeException('Количество в отгрузках больше количества в корзине');
}
```

После изменения состава отгрузок рассчитайте доставку, выполните финальный расчет и сохраните заказ. В сохраненном заказе методы `createItem()`, `setQuantity()`, `doFinalAction()` и `save()` не рассчитывают стоимость доставки. Без вызова `calculateDelivery()` вторая отгрузка сохранится с нулевой ценой, а у первой останется прежняя. Подробнее о методе — в разделе [Рассчитать стоимость доставки](#calculate-delivery).

```php
$deliveryResult = $order->getShipmentCollection()->calculateDelivery();
if (!$deliveryResult->isSuccess())
{
    throw new \RuntimeException(implode('; ', $deliveryResult->getErrorMessages()));
}

$calculateResult = $order->doFinalAction(true);
if (!$calculateResult->isSuccess())
{
    throw new \RuntimeException(implode('; ', $calculateResult->getErrorMessages()));
}

$saveResult = $order->save();
if (!$saveResult->isSuccess())
{
    throw new \RuntimeException(implode('; ', $saveResult->getErrorMessages()));
}
```

## Рассчитать стоимость доставки {#calculate-delivery}

Метод `Delivery\Services\Manager::calculateDeliveryPrice()` возвращает стоимость одной отгрузки в объекте `Bitrix\Sale\Delivery\CalculationResult`. Метод принимает отгрузку, идентификатор службы доставки и значения дополнительных услуг. Последние два аргумента необязательные, по умолчанию метод берет службу и услуги из отгрузки. Ограничения службы метод не проверяет.

Чтобы сохранить рассчитанную цену в отгрузке, запишите результат `getPrice()` в поле `BASE_PRICE_DELIVERY`.

**Пример.** Код рассчитывает стоимость отгрузки с выбранными дополнительными услугами и записывает итоговую цену в поле `BASE_PRICE_DELIVERY`.

```php
$calculationResult = \Bitrix\Sale\Delivery\Services\Manager::calculateDeliveryPrice(
    $shipment,
    $deliveryId,
    $shipment->getExtraServices()
);

if (!$calculationResult->isSuccess())
{
    throw new \RuntimeException(implode('; ', $calculationResult->getErrorMessages()));
}

$result = $shipment->setField('BASE_PRICE_DELIVERY', $calculationResult->getPrice());
if (!$result->isSuccess())
{
    throw new \RuntimeException(implode('; ', $result->getErrorMessages()));
}
```

Результат `CalculationResult` хранит стоимость, срок и описание:

-  `getDeliveryPrice()` — стоимость доставки без дополнительных услуг,

-  `getExtraServicesPrice()` — стоимость выбранных дополнительных услуг,

-  `getPrice()` — итоговая стоимость доставки с дополнительными услугами,

-  `getPeriodFrom()` — начало срока доставки,

-  `getPeriodTo()` — конец срока доставки,

-  `getPeriodType()` — единица срока. Константы класса `CalculationResult` — `PERIOD_TYPE_MIN` для минут, `PERIOD_TYPE_HOUR` для часов, `PERIOD_TYPE_DAY` для дней, `PERIOD_TYPE_MONTH` для месяцев,

-  `getDescription()` и `getPeriodDescription()` — описание расчета и срока.

Чтобы пересчитать все пользовательские отгрузки заказа, используйте метод коллекции `ShipmentCollection::calculateDelivery()`.

```php
$result = $order->getShipmentCollection()->calculateDelivery();

if (!$result->isSuccess())
{
    throw new \RuntimeException(implode('; ', $result->getErrorMessages()));
}
```

Коллекция пропускает системную отгрузку и отгрузки с `DELIVERY_ID = 0`. Отгрузка, созданная через `createItem()` без аргумента, получает службу «Без доставки» и тоже попадает в расчет. Для остальных отгрузок коллекция сама записывает итоговую цену в поле `BASE_PRICE_DELIVERY`. Если обработчик вернул отрицательную цену, результат содержит ошибку с кодом `WRONG_DELIVERY_PRICE`.

Если у отгрузки установлен флаг ручной цены `CUSTOM_PRICE_DELIVERY = 'Y'`, коллекция не вызывает обработчик доставки и берет текущую цену отгрузки. Запись в `BASE_PRICE_DELIVERY` при этом флаге не меняет цену доставки `PRICE_DELIVERY`.

**Пример.** Код задает отгрузке ручную цену доставки 300 в валюте заказа.

```php
$result = $shipment->setFields([
    'CUSTOM_PRICE_DELIVERY' => 'Y',
    'PRICE_DELIVERY' => 300,
]);

if (!$result->isSuccess())
{
    throw new \RuntimeException(implode('; ', $result->getErrorMessages()));
}
```

## Добавить дополнительную услугу

Дополнительная услуга уточняет доставку и может изменить ее стоимость. Например, дополнительной услугой может быть подъем на этаж, страховка, выбор пункта самовывоза или упаковка.

В модуле есть встроенные типы дополнительных услуг:

-  `Bitrix\Sale\Delivery\ExtraServices\Checkbox` — флаг `Y` или `N`,

-  `Bitrix\Sale\Delivery\ExtraServices\Enum` — выбор одного значения из списка,

-  `Bitrix\Sale\Delivery\ExtraServices\Quantity` — количество, умноженное на цену,

-  `Bitrix\Sale\Delivery\ExtraServices\Store` — выбор склада самовывоза.

### Создать запись дополнительной услуги

Чтобы добавить дополнительную услугу к службе доставки, вызовите `Bitrix\Sale\Delivery\ExtraServices\Table::add()`. Сначала [подключите модуль `sale`](#prepare-data). Поля записи:

-  `CODE` — символьный код услуги,

-  `NAME` — название услуги,

-  `CLASS_NAME` — класс типа услуги, например `\Bitrix\Sale\Delivery\ExtraServices\Checkbox`,

-  `PARAMS` — настройки типа. Для `Checkbox` и `Quantity` ключ `PRICE` задает цену, для `Enum` ключ `PRICES` задает варианты с ценами,

-  `RIGHTS` — права на изменение значения услуги, обязательное поле,

-  `DELIVERY_ID` — идентификатор службы доставки. Профили наследуют услуги родительской службы,

-  `INIT_VALUE` — значение услуги, пока в отгрузке не выбрано другое,

-  `ACTIVE` — активность услуги, по умолчанию `Y`,

-  `SORT` — порядок показа.

Поле `RIGHTS` — строка из трех символов `Y` или `N`. Первый символ задает право администратора, второй — менеджера, третий — клиента. Значение `YYY` разрешает изменение всем трем ролям.

Цены услуг указывайте в валюте службы доставки. При расчете модуль пересчитает их в валюту заказа.

**Пример.** Код добавляет службе доставки `$deliveryId` услугу-флаг «Подъем на этаж» и сохраняет ее идентификатор в `$extraServiceId`.

```php
$result = \Bitrix\Sale\Delivery\ExtraServices\Table::add([
    'CODE' => 'LIFT',
    'NAME' => 'Подъем на этаж',
    'CLASS_NAME' => '\Bitrix\Sale\Delivery\ExtraServices\Checkbox',
    'PARAMS' => [
        'PRICE' => 300,
    ],
    'RIGHTS' => 'YYY',
    'DELIVERY_ID' => $deliveryId,
    'INIT_VALUE' => 'N',
    'ACTIVE' => 'Y',
    'SORT' => 100,
]);

if (!$result->isSuccess())
{
    throw new \RuntimeException(implode('; ', $result->getErrorMessages()));
}

$extraServiceId = $result->getId();
```

Для типа `Enum` передайте в `PARAMS['PRICES']` массив вариантов. Ключ варианта задайте сами, его сохранит отгрузка. У варианта есть название `TITLE` и цена `PRICE`. Вариант с пустым `TITLE` покупатель не увидит.

**Пример.** Код добавляет службе доставки услугу «Упаковка» с двумя вариантами.

```php
$result = \Bitrix\Sale\Delivery\ExtraServices\Table::add([
    'CODE' => 'PACKAGE',
    'NAME' => 'Упаковка',
    'CLASS_NAME' => '\Bitrix\Sale\Delivery\ExtraServices\Enum',
    'PARAMS' => [
        'PRICES' => [
            'standard' => [
                'TITLE' => 'Обычная',
                'PRICE' => 0,
            ],
            'reinforced' => [
                'TITLE' => 'Усиленная',
                'PRICE' => 150,
            ],
        ],
    ],
    'RIGHTS' => 'YYY',
    'DELIVERY_ID' => $deliveryId,
    'INIT_VALUE' => 'standard',
    'ACTIVE' => 'Y',
    'SORT' => 200,
]);

if (!$result->isSuccess())
{
    throw new \RuntimeException(implode('; ', $result->getErrorMessages()));
}
```

Если в отгрузке указан неизвестный ключ, `Enum` возьмет цену первого варианта. Проверяйте ключ из запроса до записи в отгрузку.

Склады самовывоза для типа `Store` задает метод `ExtraServices\Manager::saveStores()`. Он принимает идентификатор службы доставки и массив идентификаторов складов. Метод создает запись услуги или обновляет существующую.

**Пример.** Код разрешает самовывоз с двух складов. Идентификаторы `$firstStoreId` и `$secondStoreId` возьмите из списка складов торгового каталога.

```php
$result = \Bitrix\Sale\Delivery\ExtraServices\Manager::saveStores(
    $deliveryId,
    [$firstStoreId, $secondStoreId]
);

if (!$result->isSuccess())
{
    throw new \RuntimeException(implode('; ', $result->getErrorMessages()));
}
```

Модуль один раз за запрос читает список услуг службы доставки. Если до добавления услуги или складов код уже обращался к услугам этой службы, изменения подействуют в следующем запросе.

### Выбрать услугу в отгрузке

Чтобы включить услугу в конкретной отгрузке, передайте значения в `Shipment::setExtraServices()`. Метод заменяет весь набор услуг отгрузки и ничего не возвращает. Чтобы сохранить уже выбранные услуги, объедините новые значения с результатом `$shipment->getExtraServices()`. Ключ массива — идентификатор дополнительной услуги. Значение зависит от типа услуги:

-  `Checkbox` — `Y` или `N`,

-  `Enum` — ключ варианта из массива `PARAMS['PRICES']`,

-  `Quantity` — целое неотрицательное количество, на которое умножается цена.

Склад самовывоза через `setExtraServices()` не выбирают. Передайте идентификатор склада в `Shipment::setStoreId($storeId)`, модуль сохранит его вместе с заказом.

**Пример.** Код включает услугу `$extraServiceId`, пересчитывает стоимость отгрузки и записывает ее в поле `BASE_PRICE_DELIVERY`.

```php
$extraServices = $shipment->getExtraServices();
$extraServices[$extraServiceId] = 'Y';
$shipment->setExtraServices($extraServices);

$calculationResult = \Bitrix\Sale\Delivery\Services\Manager::calculateDeliveryPrice(
    $shipment,
    $deliveryId,
    $shipment->getExtraServices()
);

if (!$calculationResult->isSuccess())
{
    throw new \RuntimeException(implode('; ', $calculationResult->getErrorMessages()));
}

$result = $shipment->setField('BASE_PRICE_DELIVERY', $calculationResult->getPrice());
if (!$result->isSuccess())
{
    throw new \RuntimeException(implode('; ', $result->getErrorMessages()));
}
```

Выбранные услуги сохранятся вместе с заказом.

## Расширить возможности доставки

Разработчик добавляет собственные дополнительные услуги, ограничения и обработчики. Для этого он наследует базовый класс и регистрирует его в событии модуля `sale`.

Код с `addEventHandler()` из примеров раздела разместите в файле `/local/php_interface/init.php` или в подключаемом из него файле. Такая регистрация действует только в текущем запросе, поэтому код должен выполняться на каждом. Подробнее — в разделе [Регистрация обработчиков](../../framework/events.md#register-handlers).

Обработчик события возвращает массив, в котором ключ — полное имя класса, а значение — путь к файлу класса от корня сайта. Сохраните класс по этому пути.

Менеджер служб доставки, ограничений, дополнительных услуг или трекинга регистрирует свои классы из события в автозагрузке при первом обращении к списку классов. Подключение модуля `sale` и подписка на событие для этого недостаточны. Если код обращается к своему классу напрямую, сначала вызовите метод менеджера, который загружает список классов. Для ограничений это `Delivery\Restrictions\Manager::getClassesList()`.

### Создать пользовательский тип дополнительной услуги

Пользовательский тип дополнительной услуги нужен, когда встроенных типов недостаточно. Унаследуйте класс пользовательского типа от `Bitrix\Sale\Delivery\ExtraServices\Base`.

Обязательно реализуйте `getClassTitle()` и конструктор, остальные методы переопределите по необходимости:

-  `getClassTitle()` — возвращает название типа,

-  `__construct()` — вызывает родительский конструктор и записывает в `$this->params['TYPE']` тип поля, в котором выбирают значение услуги. Например, `Y/N` выводит чекбокс. Без ключа `TYPE` форма выбросит `SystemException`,

-  `getCostShipment()` — рассчитывает стоимость услуги для отгрузки,

-  `getAdminParamsName()` — возвращает название блока с настройками услуги. В базовом классе метода нет. Если не объявить его, форма покажет стандартную подпись,

-  `prepareParamsToSave()` — подготавливает параметры перед сохранением, например приводит стоимость к числу,

-  `getAdminParamsControl()` — выводит поле настройки в административной форме службы доставки.

**Пример.** Класс `FragilePackaging` добавляет услугу «Хрупкая упаковка» со стоимостью из настроек услуги.

```php
namespace Local\Sale\Delivery\ExtraServices;

class FragilePackaging extends \Bitrix\Sale\Delivery\ExtraServices\Base
{
    public function __construct($id, array $structure, $currency, $value = null, array $additionalParams = [])
    {
        parent::__construct($id, $structure, $currency, $value, $additionalParams);

        $this->params['TYPE'] = 'Y/N';
    }

    public static function getClassTitle()
    {
        return 'Хрупкая упаковка';
    }

    public static function getAdminParamsName()
    {
        return 'Стоимость упаковки';
    }

    public static function prepareParamsToSave(array $params)
    {
        $params['PARAMS']['PRICE'] ??= 0;
        $params['PARAMS']['PRICE'] = (float)$params['PARAMS']['PRICE'];

        return $params;
    }

    public static function getAdminParamsControl($name, array $params, $currency = '')
    {
        return \Bitrix\Sale\Internals\Input\Manager::getEditHtml(
            $name . '[PARAMS][PRICE]',
            [
                'TYPE' => 'NUMBER',
            ],
            $params['PARAMS']['PRICE'] ?? 0
        ) . ($currency !== '' ? ' (' . $currency . ')' : '');
    }

    public function getCostShipment(?\Bitrix\Sale\Shipment $shipment = null)
    {
        if ($this->value !== 'Y')
        {
            return 0;
        }

        return (float)$this->getPriceShipment($shipment);
    }
}
```

Метод `getPriceShipment()` базового класса берет цену из настройки `PRICE` и пересчитывает ее из валюты службы доставки в валюту заказа.

Зарегистрируйте класс через событие `onSaleDeliveryExtraServicesClassNamesBuildList`.

```php
$eventManager = \Bitrix\Main\EventManager::getInstance();

$eventManager->addEventHandler(
    'sale',
    'onSaleDeliveryExtraServicesClassNamesBuildList',
    static function ()
    {
        return new \Bitrix\Main\EventResult(
            \Bitrix\Main\EventResult::SUCCESS,
            [
                '\Local\Sale\Delivery\ExtraServices\FragilePackaging' =>
                    '/local/php_interface/lib/sale/delivery/extra_services/fragilepackaging.php',
            ],
            'sale'
        );
    }
);
```

После регистрации укажите этот класс в `CLASS_NAME` записи дополнительной услуги.

### Создать пользовательское ограничение доставки

Ограничение доставки проверяет доступность службы доставки для конкретной отгрузки. Например, доступность службы может зависеть от значения свойства заказа или внешнего признака.

Унаследуйте класс ограничения от `Bitrix\Sale\Delivery\Restrictions\Base`. В классе реализуйте методы:

-  `getClassTitle()` и `getClassDescription()` — возвращают название и описание ограничения,

-  `getParamsStructure()` — задает настройки ограничения, которые `check()` получает в `$restrictionParams`,

-  `extractParams()` — получает данные из отгрузки,

-  `check()` — сравнивает их с настройками ограничения и возвращает `true`, если служба подходит.

Чтобы изменить строгость, переопределите статический метод `getSeverity($mode)`. Метод получает режим проверки и возвращает константу `Bitrix\Sale\Services\Base\RestrictionManager` — `SEVERITY_STRICT` для строгого ограничения, `SEVERITY_SOFT` для мягкого или `SEVERITY_NONE`, если в этом режиме проверка не нужна.

Подпись поля в `getParamsStructure()` ограничения и трекинга задает ключ `LABEL`. В настройках обработчика службы доставки для подписи используют ключ `NAME`.

**Пример.** Ограничение `ByOrderPropertyValue` разрешает службу, если свойство заказа `DELIVERY_ZONE` совпадает со значением из настроек ограничения. Если значение в настройках пустое, ограничение пропускает службу для всех заказов.

```php
namespace Local\Sale\Delivery\Restrictions;

class ByOrderPropertyValue extends \Bitrix\Sale\Delivery\Restrictions\Base
{
    public static function getClassTitle()
    {
        return 'По значению свойства заказа';
    }

    public static function getClassDescription()
    {
        return 'Проверяет значение свойства заказа для отгрузки.';
    }

    public static function check($propertyValue, array $restrictionParams, $deliveryId = 0)
    {
        if (empty($restrictionParams['VALUE']))
        {
            return true;
        }

        return (string)$propertyValue === (string)$restrictionParams['VALUE'];
    }

    protected static function extractParams(\Bitrix\Sale\Internals\Entity $entity)
    {
        if (!$entity instanceof \Bitrix\Sale\Shipment)
        {
            return '';
        }

        $order = $entity->getCollection()->getOrder();
        $property = $order
            ->getPropertyCollection()
            ->getItemByOrderPropertyCode('DELIVERY_ZONE')
        ;

        return $property ? $property->getValue() : '';
    }

    public static function getParamsStructure($entityId = 0)
    {
        return [
            'VALUE' => [
                'TYPE' => 'STRING',
                'DEFAULT' => '',
                'LABEL' => 'Допустимое значение свойства DELIVERY_ZONE',
            ],
        ];
    }
}
```

Зарегистрируйте ограничение через событие `onSaleDeliveryRestrictionsClassNamesBuildList`.

```php
$eventManager = \Bitrix\Main\EventManager::getInstance();

$eventManager->addEventHandler(
    'sale',
    'onSaleDeliveryRestrictionsClassNamesBuildList',
    static function ()
    {
        return new \Bitrix\Main\EventResult(
            \Bitrix\Main\EventResult::SUCCESS,
            [
                '\Local\Sale\Delivery\Restrictions\ByOrderPropertyValue' =>
                    '/local/php_interface/lib/sale/delivery/restrictions/byorderpropertyvalue.php',
            ],
            'sale'
        );
    }
);
```

Чтобы привязать ограничение к службе доставки программно, вызовите `save()` у класса ограничения. Метод принимает поля:

-  `SERVICE_ID` — идентификатор службы доставки,

-  `SERVICE_TYPE` — тип сервиса, для доставки `Delivery\Restrictions\Manager::SERVICE_TYPE_SHIPMENT`,

-  `SORT` — порядок проверки, по умолчанию `100`,

-  `PARAMS` — значения настроек из `getParamsStructure()`.

Без идентификатора `save()` каждый раз создает новое ограничение. Чтобы не получить дубль, найдите существующее через `Delivery\Restrictions\Manager::getList()` и передайте его идентификатор вторым аргументом. Поле `CLASS_NAME` хранит имя класса с обратным слешем в начале.

**Пример.** Код создает ограничение для службы `$deliveryId` или обновляет существующее. Перед запуском [подключите модуль `sale`](#prepare-data).

```php
// Регистрирует классы ограничений из события в автозагрузке
\Bitrix\Sale\Delivery\Restrictions\Manager::getClassesList();

$restriction = \Bitrix\Sale\Delivery\Restrictions\Manager::getList([
    'select' => ['ID'],
    'filter' => [
        '=SERVICE_ID' => $deliveryId,
        '=CLASS_NAME' => '\Local\Sale\Delivery\Restrictions\ByOrderPropertyValue',
    ],
    'limit' => 1,
])->fetch();

$restrictionId = $restriction ? (int)$restriction['ID'] : 0;

$result = \Local\Sale\Delivery\Restrictions\ByOrderPropertyValue::save([
    'SERVICE_ID' => $deliveryId,
    'SERVICE_TYPE' => \Bitrix\Sale\Delivery\Restrictions\Manager::SERVICE_TYPE_SHIPMENT,
    'SORT' => 100,
    'PARAMS' => [
        'VALUE' => 'CENTER',
    ],
], $restrictionId);

if (!$result->isSuccess())
{
    throw new \RuntimeException(implode('; ', $result->getErrorMessages()));
}
```

После этого `Delivery\Services\Manager::getRestrictedObjectsList()`, `getRestrictedList()` и `Delivery\Restrictions\Manager::checkService()` будут учитывать новое ограничение в следующих запросах. Если в текущем запросе ограничения уже проверялись, модуль использует список ограничений, прочитанный до сохранения.

### Создать собственную службу доставки

Собственная служба доставки нужна, когда проект рассчитывает доставку по своим правилам или обращается к внешнему сервису.

Унаследуйте класс службы доставки от `Bitrix\Sale\Delivery\Services\Base`.

#### Класс обработчика {#delivery-handler-class}

**Пример.** Обработчик `CityCourier` рассчитывает стоимость по базовой цене из настроек и добавляет надбавку для отгрузок тяжелее 5 кг.

```php
namespace Local\Sale\Delivery\Services;

class CityCourier extends \Bitrix\Sale\Delivery\Services\Base
{
    protected $handlerCode = 'LOCAL_CITY_COURIER';

    public static function isHandlerCompatible()
    {
        return true;
    }

    public static function whetherAdminExtraServicesShow()
    {
        return true;
    }

    public static function getClassTitle()
    {
        return 'Городской курьер';
    }

    public static function getClassDescription()
    {
        return 'Рассчитывает доставку городским курьером.';
    }

    protected function calculateConcrete(\Bitrix\Sale\Shipment $shipment)
    {
        $result = new \Bitrix\Sale\Delivery\CalculationResult();

        $basePrice = isset($this->config['MAIN']['BASE_PRICE'])
            ? (float)$this->config['MAIN']['BASE_PRICE']
            : 0
        ;

        // Вес отгрузки в граммах
        $weightPrice = $shipment->getWeight() > 5000 ? 200 : 0;

        // Пересчитываем цену из валюты службы в валюту заказа
        $price = \CCurrencyRates::convertCurrency(
            $basePrice + $weightPrice,
            $this->currency,
            $shipment->getOrder()->getCurrency()
        );

        $result->setDeliveryPrice($price);
        $result->setPeriodFrom(1);
        $result->setPeriodTo(2);
        $result->setPeriodType(\Bitrix\Sale\Delivery\CalculationResult::PERIOD_TYPE_DAY);
        $result->setPeriodDescription('1-2 дня');

        return $result;
    }

    protected function getConfigStructure()
    {
        return [
            'MAIN' => [
                'TITLE' => 'Настройки расчета',
                'DESCRIPTION' => 'Базовые параметры курьерской доставки',
                'ITEMS' => [
                    'BASE_PRICE' => [
                        'TYPE' => 'NUMBER',
                        'MIN' => 0,
                        'DEFAULT' => 500,
                        'NAME' => 'Базовая стоимость',
                    ],
                ],
            ],
        ];
    }
}
```

В обработчике важны шесть частей:

-  `$handlerCode` — задает код обработчика,

-  `isHandlerCompatible()` — разрешает показывать обработчик в списке. Базовый метод возвращает `true` не во всех регионах, поэтому переопределите его,

-  `whetherAdminExtraServicesShow()` — включает в форме службы вкладку дополнительных услуг. Базовый метод возвращает `false`,

-  `getClassTitle()` и `getClassDescription()` — возвращают название и описание для списка обработчиков,

-  `getConfigStructure()` — описывает настройки службы доставки,

-  `calculateConcrete()` — рассчитывает стоимость в валюте заказа и возвращает `CalculationResult`. Если рассчитать доставку нельзя, добавьте ошибку через `$result->addError()`.

#### Настройки обработчика

Метод `getConfigStructure()` возвращает структуру формы настроек. Ключи верхнего уровня — коды групп настроек, например `MAIN`. У группы есть ключи:

-  `TITLE` — название группы,

-  `DESCRIPTION` — описание группы,

-  `ITEMS` — поля группы. Ключ — код настройки, значение — описание поля.

При сохранении службы система сохранит значения в поле `CONFIG` с теми же группами и кодами.

Таблица описывает параметры поля настройки.

#|
|| **Параметр** | **Описание** ||
|| `TYPE`* | Тип поля. Без него форма настроек выбросит `SystemException`. По нему административный интерфейс выбирает элемент управления и способ проверки значения ||
|| `NAME` | Название поля в форме настроек службы доставки ||
|| `DEFAULT` | Значение, которое форма показывает, пока настройка не сохранена. В `$this->config` оно не попадает, поэтому проверяйте наличие настройки в `calculateConcrete()` ||
|| `VALUE` | Текущее значение. Не задавайте его в структуре, иначе оно заменит сохраненное значение из `CONFIG` ||
|| `REQUIRED` | Обязательное поле. Значение `'Y'` или `true` ||
|| `MULTIPLE` | Несколько значений в одном поле. Значение только `'Y'`. В `$this->config` попадет массив значений. Тип `ADDRESS` параметр не поддерживает ||
|| `HIDDEN` | Скрытое поле. Система хранит значение, но не показывает строку настройки. Значение `'Y'` или `true`. Чтобы показать поле, уберите параметр, потому что строка `'N'` тоже скроет его ||
|| `DISABLED` | Недоступное поле. Значение `'Y'` или `true`. Браузер не отправляет такое поле, поэтому после сохранения формы его значения не будет в `CONFIG` ||
|| `READONLY` | Поле только для чтения, браузер отправляет его значение. Значение `'Y'` или `true`. Работает для `STRING`, `NUMBER` и `DATE` ||
|| `ONCHANGE`, `ONCLICK` | Строка с JavaScript-кодом для одноименного атрибута элемента. Форма выводит ее без экранирования, поэтому не используйте в коде двойные кавычки и данные пользователя ||
|| `MIN`, `MAX`, `STEP` | Числа для поля `NUMBER` — минимум, максимум и шаг. При сохранении система не проверяет `MIN` и `MAX`, равные `0` ||
|| `OPTIONS` | Массив вариантов для `ENUM`. Ключ массива сохраняется как значение, значение массива показывается пользователю ||
|| `TIME` | Ввод времени в поле `DATE`. Значение `'Y'` ||
|| `MULTILINE` | Многострочное поле `STRING`. Значение `'Y'` ||
|| `ROWS`, `COLS` | Размеры многострочного поля `STRING`. Целые числа больше нуля ||
|| `SIZE` | Ширина однострочного поля `STRING` или число видимых строк списка `ENUM`. Целое число больше нуля ||
|| `PLACEHOLDER` | Строка-подсказка в пустом поле `STRING` или `NUMBER` ||
|| `MINLENGTH`, `MAXLENGTH`, `PATTERN` | Проверки поля `STRING` — минимальная длина, максимальная длина и регулярное выражение ||
|#

*Обязательные параметры обозначены \*.*

Для настроек доставки можно использовать стандартные типы:

-  `STRING` — текстовое поле. Подходит для строковых настроек — логина, токена, URL, кода тарифа.

-  `NUMBER` — числовое поле с проверкой значения. Поддерживает ограничения `MIN`, `MAX` и `STEP`.

-  `Y/N` — чекбокс со значением `Y` или `N`.

-  `ENUM` — выбор из списка. Варианты передают в параметре `OPTIONS`.

-  `FILE` — выбор файла. Форма службы доставки не сохраняет загруженный файл, поэтому не используйте этот тип в настройках обработчика. Сохраните файл отдельно и укажите его идентификатор в поле `NUMBER`.

-  `DATE` — поле даты. Если нужен ввод времени, используйте параметр `TIME`. Значение — строка в формате даты сайта.

-  `LOCATION` — выбор одного местоположения. Значение — строка с символьным кодом местоположения, а не его идентификатор.

-  `ADDRESS` — поле адреса. Доступно, только если установлен модуль `location`. Форма сохраняет адрес строкой JSON и не показывает его при повторном открытии, поэтому для настроек обработчика используйте `STRING` или `LOCATION`.

Также для служб доставки доступны специальные типы:

-  `DELIVERY_READ_ONLY` — значение только для просмотра. В форме показывается текст, а значение сохраняется в скрытом поле. Другой текст для показа задайте в параметре `VALUE_VIEW`. Форма выводит его без экранирования, поэтому обработайте текст через `htmlspecialcharsbx()`.

-  `DELIVERY_PERIOD` — период доставки. В параметре `ITEMS` передайте описания полей «от», «до» и единицы измерения с ключами `FROM`, `TO` и `TYPE`. Значение в `CONFIG` — массив с теми же ключами. При повторном открытии форма не показывает сохраненный период, поэтому для своего обработчика используйте два поля `NUMBER` и поле `ENUM`.

-  `DELIVERY_MULTI_CONTROL_STRING` — несколько элементов управления в одной строке. В параметре `ITEMS` передайте описания вложенных полей. Не задавайте им `NAME`, иначе форма выведет только название без элемента управления. Значение в `CONFIG` — массив с ключами из `ITEMS`.

-  `DELIVERY_BUTTON_SELECTOR` — элемент выбора с названием, кнопкой и скрытыми полями `NAME` и `VALUE`.

Типы `LOCATION_MULTI` и `LOCATION_MULTI_EXCLUDE` предназначены для ограничений по местоположению. Они хранят выбранные местоположения отдельно от `CONFIG`, поэтому в настройках обработчика их не используйте. Чтобы связать службу с местоположениями, добавьте ей ограничение `Bitrix\Sale\Delivery\Restrictions\ByLocation` или `Bitrix\Sale\Delivery\Restrictions\ExcludeLocation`.

Тип `DELIVERY_BUTTON_SELECTOR` использует ключи:

-  `NAME_DEFAULT` — название, которое форма показывает, пока элемент не выбран,

-  `VALUE_DEFAULT` — значение скрытого поля `VALUE`, пока элемент не выбран,

-  `READONLY_NAME_ID` — атрибут `id` блока с названием выбранного элемента,

-  `BUTTON` — массив с ключами `NAME` для подписи кнопки и `ONCLICK` для JavaScript-обработчика.

Кнопка и скрытые поля лежат в одном блоке. Первое скрытое поле хранит название, второе — значение. После выбора обновите оба поля и текст блока `READONLY_NAME_ID`, иначе форма сохранит прежние данные. Пока пункт не выбран, форма сохраняет в `NAME` текст из `NAME_DEFAULT`, поэтому наличие выбора проверяйте по `VALUE`.

**Пример.** Настройка показывает название выбранного пункта выдачи и кнопку «Выбрать пункт». Кнопка открывает страницу выбора в [боковой панели](../../ui/main-sidepanel.md), а после закрытия панели записывает выбранный пункт в поля формы.

```php
$openPickupPage = <<<'JS'
const block = this.parentNode;
BX.SidePanel.Instance.open('/local/tools/pickup.php', {
    cacheable: false,
    events: {
        onCloseComplete: (event) => {
            const point = event.getSlider().getData().get('pickupPoint');
            if (!point)
            {
                return;
            }

            const inputs = block.querySelectorAll('input[type=hidden]');
            inputs[0].value = point.name;
            inputs[1].value = point.value;
            block.querySelector('#city-courier-pickup-name').textContent = point.name;
        },
    },
});
JS;

$pickupPointConfig = [
    'TYPE' => 'DELIVERY_BUTTON_SELECTOR',
    'NAME' => 'Пункт выдачи',
    'NAME_DEFAULT' => 'Пункт не выбран',
    'VALUE_DEFAULT' => '',
    'READONLY_NAME_ID' => 'city-courier-pickup-name',
    'BUTTON' => [
        'NAME' => 'Выбрать пункт',
        'ONCLICK' => $openPickupPage,
    ],
];
```

В коде `ONCLICK` используйте только одинарные кавычки. Форма подставляет строку в атрибут `onclick="..."` без экранирования.

Страницу `/local/tools/pickup.php` создайте сами. В форме службы доставки расширение `main.sidepanel` уже подключено, на своей странице подключите его сами. Проверьте на странице права администратора и выведите список пунктов.

**Пример.** Функция на странице выбора передает пункт в данные боковой панели и закрывает ее. Вызовите функцию при выборе пункта.

```js
function selectPickupPoint(name, value)
{
    const slider = BX.SidePanel.Instance.getSliderByWindow(window);

    slider.getData().set('pickupPoint', { name, value });
    slider.close();
}
```

Чтобы поле появилось в форме, добавьте `$pickupPointConfig` в `ITEMS` группы `MAIN` с кодом `PICKUP_POINT`. После сохранения службы значение доступно в обработчике как `$this->config['MAIN']['PICKUP_POINT']['VALUE']`, а название — в соседнем ключе `NAME`.

#### Зарегистрировать и сохранить обработчик

Зарегистрируйте класс обработчика через событие `onSaleDeliveryHandlersClassNamesBuildList`.

```php
$eventManager = \Bitrix\Main\EventManager::getInstance();

$eventManager->addEventHandler(
    'sale',
    'onSaleDeliveryHandlersClassNamesBuildList',
    static function ()
    {
        return new \Bitrix\Main\EventResult(
            \Bitrix\Main\EventResult::SUCCESS,
            [
                '\Local\Sale\Delivery\Services\CityCourier' =>
                    '/local/php_interface/lib/sale/delivery/services/citycourier.php',
            ],
            'sale'
        );
    }
);
```

Теперь [подключите модуль `sale`](#prepare-data) и сохраните службу доставки через `Delivery\Services\Manager::add()`. Метод сам загружает классы обработчиков из события. Передайте поля:

-  `NAME` — название службы, обязательное поле,

-  `ACTIVE` — активность `Y` или `N`, обязательное поле,

-  `CLASS_NAME` — полное имя класса обработчика с обратным слешем в начале, в таком виде его сохраняет форма,

-  `CURRENCY` — валюта службы. В ней указывают цены в настройках и дополнительных услугах,

-  `SORT` — порядок сортировки,

-  `CONFIG` — значения настроек по структуре из `getConfigStructure()`. Метод `add()` не проверяет их по структуре, поэтому проверьте значения до вызова.

**Пример.** Код создает службу доставки «Городской курьер» с базовой стоимостью 500 в базовой валюте и сохраняет ее идентификатор в `$deliveryId`.

```php
$result = \Bitrix\Sale\Delivery\Services\Manager::add([
    'NAME' => 'Городской курьер',
    'ACTIVE' => 'Y',
    'CLASS_NAME' => '\Local\Sale\Delivery\Services\CityCourier',
    'CURRENCY' => \Bitrix\Currency\CurrencyManager::getBaseCurrency(),
    'SORT' => 100,
    'CONFIG' => [
        'MAIN' => [
            'BASE_PRICE' => 500,
        ],
    ],
]);

if (!$result->isSuccess())
{
    throw new \RuntimeException(implode('; ', $result->getErrorMessages()));
}

$deliveryId = $result->getId();
```

Выполните код один раз, например в установщике модуля. Каждый вызов `Manager::add()` создает новую службу, поэтому не размещайте его в `init.php`. Дополнительные услуги и ограничения через `Table::add()` и `save()` тоже добавляйте один раз.

После успешного сохранения служба появляется в списке служб доставки в административном интерфейсе. В коде ее можно получить через `Delivery\Services\Manager::getObjectById($deliveryId)`, привязать к отгрузке и рассчитать стоимость через API доставки.

#### Добавить профили на основе одного класса

Профиль — дочерняя служба доставки со своими настройками и расчетом. Сначала сохраните родительскую службу доставки. Ее идентификатор `$deliveryId` понадобится в поле `PARENT_ID` каждого профиля.

Если все профили обрабатывает один PHP-класс, добавьте в родительский обработчик три метода:

-  `canHasProfiles()` — разрешает создавать профили,

-  `getProfilesList()` — возвращает идентификаторы и названия профилей,

-  `getChildrenClassNames()` — возвращает класс, который обрабатывает профили.

Добавьте эти методы в класс `CityCourier` из раздела [Класс обработчика](#delivery-handler-class). Остальные методы класса не меняются.

**Пример.** Родительский обработчик разрешает профили `STANDARD` и `EXPRESS` и передает их обработку классу `CityCourierProfile`.

```php
namespace Local\Sale\Delivery\Services;

class CityCourier extends \Bitrix\Sale\Delivery\Services\Base
{
    public static function canHasProfiles()
    {
        return true;
    }

    public function getProfilesList()
    {
        return [
            'STANDARD' => 'Стандартная доставка',
            'EXPRESS' => 'Экспресс-доставка',
        ];
    }

    public static function getChildrenClassNames()
    {
        return [
            '\\' . CityCourierProfile::class,
        ];
    }
}
```

Класс профиля получает его идентификатор из параметров создания или из сохраненной конфигурации. Поле `PROFILE_ID` добавьте в `CONFIG`, чтобы идентификатор был доступен после загрузки профиля из базы данных.

**Пример.** Класс профиля читает код профиля и выбирает по нему стоимость.

```php
namespace Local\Sale\Delivery\Services;

class CityCourierProfile extends \Bitrix\Sale\Delivery\Services\Base
{
    protected $profileId = '';

    public function __construct(array $initParams)
    {
        parent::__construct($initParams);

        if (!empty($initParams['PROFILE_ID']))
        {
            $this->profileId = (string)$initParams['PROFILE_ID'];
        }
        elseif (!empty($this->config['MAIN']['PROFILE_ID']))
        {
            $this->profileId = (string)$this->config['MAIN']['PROFILE_ID'];
        }

        if ($this->name === '' && $this->profileId !== '')
        {
            $parentService = $this->getParentService();
            $profiles = $parentService ? $parentService->getProfilesList() : [];
            $this->name = (string)($profiles[$this->profileId] ?? '');
        }
    }

    public static function isProfile()
    {
        return true;
    }

    protected function getProfileType(): string
    {
        return $this->profileId;
    }

    protected function getConfigStructure()
    {
        return [
            'MAIN' => [
                'TITLE' => 'Настройки профиля',
                'ITEMS' => [
                    'PROFILE_ID' => [
                        'TYPE' => 'STRING',
                        'NAME' => 'Код профиля',
                        'HIDDEN' => true,
                        'DEFAULT' => $this->profileId,
                    ],
                ],
            ],
        ];
    }

    protected function calculateConcrete(\Bitrix\Sale\Shipment $shipment)
    {
        $result = new \Bitrix\Sale\Delivery\CalculationResult();
        $price = $this->profileId === 'EXPRESS' ? 900 : 500;

        // Пересчитываем цену из валюты службы в валюту заказа
        $price = \CCurrencyRates::convertCurrency(
            $price,
            $this->currency,
            $shipment->getOrder()->getCurrency()
        );

        $result->setDeliveryPrice($price);

        return $result;
    }
}
```

Метод `isProfile()` отмечает дочернюю службу как профиль. Метод `getProfileType()` возвращает код профиля, из него и `$handlerCode` родителя модуль составляет код службы, например `LOCAL_CITY_COURIER_EXPRESS`. Переопределять `isHandlerCompatible()` в профиле не нужно, модуль проверяет только родительский обработчик. В `calculateConcrete()` используйте сохраненный `$profileId`, чтобы выбрать правила расчета.

Зарегистрируйте класс профиля для автозагрузки. Разместите регистрацию в файле родительского обработчика до объявления класса `CityCourier`. Менеджер служб загружает этот файл в каждом запросе, в котором создает объекты служб, поэтому профиль будет доступен и после сохранения.

```php
\Bitrix\Main\Loader::registerAutoLoadClasses(
    null,
    [
        \Local\Sale\Delivery\Services\CityCourierProfile::class =>
            '/local/php_interface/lib/sale/delivery/services/citycourierprofile.php',
    ]
);
```

Получите сохраненный объект родительской службы и создайте для каждого профиля из `getProfilesList()` дочернюю службу класса `CityCourierProfile`. Имя класса в `CLASS_NAME` должно совпадать со значением из `getChildrenClassNames()`, включая обратный слеш в начале. По этому имени список служб в административном разделе отличает профили.

```php
$parentDelivery = \Bitrix\Sale\Delivery\Services\Manager::getObjectById($deliveryId);
if (!$parentDelivery)
{
    throw new \RuntimeException('Родительская служба доставки не найдена');
}

$profileIds = [];

foreach ($parentDelivery->getProfilesList() as $profileId => $profileName)
{
    $result = \Bitrix\Sale\Delivery\Services\Manager::add([
        'NAME' => $profileName,
        'ACTIVE' => 'Y',
        'PARENT_ID' => $deliveryId,
        'CLASS_NAME' => '\Local\Sale\Delivery\Services\CityCourierProfile',
        'CURRENCY' => \Bitrix\Currency\CurrencyManager::getBaseCurrency(),
        'SORT' => 100,
        'CONFIG' => [
            'MAIN' => [
                'PROFILE_ID' => $profileId,
            ],
        ],
    ]);

    if (!$result->isSuccess())
    {
        throw new \RuntimeException(implode('; ', $result->getErrorMessages()));
    }

    $profileIds[$profileId] = $result->getId();
}
```

Метод `Manager::add()` сохраняет каждый профиль как отдельную службу доставки с идентификатором родителя в `PARENT_ID`. Массив `$profileIds` связывает коды `STANDARD` и `EXPRESS` с идентификаторами созданных служб. В отгрузку назначайте идентификатор профиля, а не родительской службы. Перед повторным выполнением кода проверьте, что у родительской службы еще нет таких профилей, иначе код создаст дубли.

#### Добавить профили на основе разных классов

Используйте разные классы, если профилям нужны независимые настройки, расчет или интеграция с разными внешними сервисами.

Выберите класс по идентификатору профиля в методе `createProfileObject()`. Добавьте методы в класс `CityCourier` из раздела [Класс обработчика](#delivery-handler-class). Остальные методы класса не меняются.

**Пример.** Метод `createProfileObject()` выбирает класс по коду `PROFILE_ID` и создает объект профиля.

```php
namespace Local\Sale\Delivery\Services;

class CityCourier extends \Bitrix\Sale\Delivery\Services\Base
{
    private const PROFILE_CLASSES = [
        'STANDARD' => '\\' . CityCourierStandardProfile::class,
        'EXPRESS' => '\\' . CityCourierExpressProfile::class,
    ];

    public static function canHasProfiles()
    {
        return true;
    }

    public function getProfilesList()
    {
        return [
            'STANDARD' => 'Стандартная доставка',
            'EXPRESS' => 'Экспресс-доставка',
        ];
    }

    public static function getChildrenClassNames()
    {
        return array_values(self::PROFILE_CLASSES);
    }

    public function createProfileObject($fields)
    {
        $profileId = (string)($fields['PROFILE_ID'] ?? '');

        if ($profileId !== '')
        {
            if (!isset(self::PROFILE_CLASSES[$profileId]))
            {
                throw new \Bitrix\Main\SystemException(
                    'Неизвестный профиль службы доставки: ' . $profileId
                );
            }

            $fields['CLASS_NAME'] = self::PROFILE_CLASSES[$profileId];
        }

        return \Bitrix\Sale\Delivery\Services\Manager::createObject($fields);
    }
}
```

Создайте классы профилей, например `CityCourierStandardProfile` и `CityCourierExpressProfile`. Классы профилей должны наследоваться от `Bitrix\Sale\Delivery\Services\Base` и возвращать `true` из `isProfile()`. Реализуйте в каждом классе настройки и расчет стоимости, затем зарегистрируйте классы для автозагрузки, как в разделе с профилями на основе одного класса.

Передайте код профиля в `PROFILE_ID`. Сохраните имя выбранного класса в `CLASS_NAME`, а `PROFILE_ID` удалите из массива полей перед `Manager::add()`. Этот ключ нужен только для выбора класса.

**Пример.** Код создает дочернюю службу для каждого профиля и сохраняет класс, который выбрал `createProfileObject()`.

```php
$parentDelivery = \Bitrix\Sale\Delivery\Services\Manager::getObjectById($deliveryId);
if (!$parentDelivery)
{
    throw new \RuntimeException('Родительская служба доставки не найдена');
}

$profileIds = [];

foreach ($parentDelivery->getProfilesList() as $profileId => $profileName)
{
    $fields = [
        'NAME' => $profileName,
        'ACTIVE' => 'Y',
        'PARENT_ID' => $deliveryId,
        'PROFILE_ID' => $profileId,
        'CLASS_NAME' => '',
        'CURRENCY' => \Bitrix\Currency\CurrencyManager::getBaseCurrency(),
        'SORT' => 100,
        'CONFIG' => [],
    ];

    $profileObject = $parentDelivery->createProfileObject($fields);
    if (!$profileObject)
    {
        throw new \RuntimeException('Не удалось создать объект профиля доставки');
    }

    $fields['CLASS_NAME'] = '\\' . get_class($profileObject);
    unset($fields['PROFILE_ID']);

    $result = \Bitrix\Sale\Delivery\Services\Manager::add($fields);

    if (!$result->isSuccess())
    {
        throw new \RuntimeException(implode('; ', $result->getErrorMessages()));
    }

    $profileIds[$profileId] = $result->getId();
}
```

После успешного сохранения `$profileIds` содержит идентификаторы дочерних служб. Перед повторным выполнением кода проверьте существующие профили родительской службы, чтобы не создать дубли.

После создания профиля поле `CLASS_NAME` хранит выбранный класс. При последующей загрузке и расчете служба использует сохраненный класс без повторного выбора по `PROFILE_ID`.

## Разрешить доставку, списать товары и добавить трек-номер

Состояние отгрузки задают поля и методы из таблицы.

#|
|| **Поле или метод** | **Что делает** ||
|| `STATUS_ID` | Хранит статус отгрузки. Статусы отгрузки описаны в статье [Статусы и события](./statuses-events.md) ||
|| `allowDelivery()` | Устанавливает `ALLOW_DELIVERY = 'Y'`, дату `DATE_ALLOW_DELIVERY` и идентификатор текущего пользователя в `EMP_ALLOW_DELIVERY_ID`. Возвращает `Result`. Если в настройках магазина включено списание при разрешении доставки, сразу списывает товары ||
|| `disallowDelivery()` | Снимает разрешение доставки, обновляет `DATE_ALLOW_DELIVERY` и `EMP_ALLOW_DELIVERY_ID`. Возвращает `Result` ||
|| `DEDUCTED` | Показывает, списаны ли товары по отгрузке. Значения `Y` или `N` ||
|| `TRACKING_NUMBER` | Хранит трек-номер отправления ||
|| `TRACKING_STATUS` | Хранит статус отправления, константу класса `Tracking\Statuses` ||
|| `TRACKING_DESCRIPTION` | Хранит описание статуса от транспортной службы ||
|| `TRACKING_LAST_CHANGE` | Хранит дату и время последнего изменения статуса отправления ||
|| `DELIVERY_DOC_NUM` | Хранит номер документа доставки ||
|| `DELIVERY_DOC_DATE` | Хранит дату документа доставки ||
|| `setStoreId($storeId)` | Устанавливает склад самовывоза для отгрузки. Ничего не возвращает. У службы доставки должна быть активна услуга типа `Store` ||
|#

{% note warning "" %}

Методы отгрузки не проверяют права пользователя. Если изменение приходит из браузера, до загрузки заказа проверьте метод запроса `POST` и сессию через `check_bitrix_sessid()`. Затем проверьте права `PERM_DELIVERY` на разрешение доставки и `PERM_DEDUCTION` на списание через `\CSaleOrder::CanUserChangeOrderFlag()`. Примеры — в статье [Права доступа](./permissions.md).

{% endnote %}

Перед списанием проверьте, что состав отгрузки заполнен, а количество в отгрузках не превышает количество в корзине. Порядок резервирования и списания описан в статье [Резервирование и списание](./reservation-deduct.md).

**Пример.** Код разрешает доставку, записывает трек-номер и номер документа доставки, списывает товары по отгрузке и сохраняет заказ. Код работает и при включенном списании при разрешении доставки. В этом случае повторная установка `DEDUCTED = 'Y'` ничего не меняет.

```php
// $order — загруженный заказ, права на изменение которого уже проверены
// $shipment — пользовательская отгрузка из $order->getShipmentCollection()

$result = $shipment->allowDelivery();
if (!$result->isSuccess())
{
    throw new \RuntimeException(implode('; ', $result->getErrorMessages()));
}

$result = $shipment->setFields([
    'TRACKING_NUMBER' => 'TRACK-123456',
    'DELIVERY_DOC_NUM' => 'D-1024',
    'DELIVERY_DOC_DATE' => new \Bitrix\Main\Type\Date(),
]);

if (!$result->isSuccess())
{
    throw new \RuntimeException(implode('; ', $result->getErrorMessages()));
}

$result = $shipment->setField('DEDUCTED', 'Y');
if (!$result->isSuccess())
{
    throw new \RuntimeException(implode('; ', $result->getErrorMessages()));
}

$saveResult = $order->save();
if (!$saveResult->isSuccess())
{
    throw new \RuntimeException(implode('; ', $saveResult->getErrorMessages()));
}

if ($saveResult->hasWarnings())
{
    // Запишите предупреждения в журнал или покажите менеджеру
    $warnings = $saveResult->getWarningMessages();
}
```

Заказ с предупреждениями сохраняется, но его данные нужно проверить. Как их обработать, описано в разделе [Обработать предупреждения как отдельный результат](./order-create.md#save-warnings).

## Настроить трекинг

Трек-номер хранится в поле `TRACKING_NUMBER`. Проверка статуса отправления зависит от обработчика трекинга службы доставки.

### Создать класс трекинга

Унаследуйте класс трекинга напрямую от `Bitrix\Sale\Delivery\Tracking\Base`. Класс с промежуточным родителем менеджер трекинга не примет и выбросит `SystemException`. Реализуйте методы экземпляра, в отличие от классов службы доставки и ограничения они нестатические:

-  `getClassTitle()` и `getClassDescription()` — возвращают название и описание трекинга,

-  `getParamsStructure()` — описывает настройки трекинга. Сохраненные значения доступны в `$this->params`,

-  `getStatus($trackingNumber)` — запрашивает статус одного отправления и возвращает объект `StatusResult`,

-  `getStatuses(array $trackingNumbers)` — запрашивает статусы для периодической проверки. Возвращает массив, в котором ключ — трек-номер, а значение — объект `StatusResult`. Без этого метода периодическая проверка не обновит статусы.

Заполните свойства объекта `Bitrix\Sale\Delivery\Tracking\StatusResult`:

#|
|| **Свойство** | **Тип** | **Описание** ||
|| `status` | `int` | Статус отправления, константа класса `Bitrix\Sale\Delivery\Tracking\Statuses` ||
|| `description` | `string` | Описание статуса от транспортной службы ||
|| `trackingNumber` | `string` | Трек-номер отправления ||
|| `lastChangeTimestamp` | `int` | Время последнего изменения статуса в формате Unix ||
|#

Классы `StatusResult` и `Statuses` загружаются вместе с классом `Bitrix\Sale\Delivery\Tracking\Manager`. Получайте статусы через этот менеджер, а не создавайте объект трекинга сами.

Если получить статус не удалось, добавьте ошибку через `addError()`. Переведите статусы транспортной службы в константы `Statuses`:

#|
|| **Константа** | **Значение** | **Описание** ||
|| `NO_INFORMATION` | `0` | Нет информации об отправлении ||
|| `WAITING_SHIPMENT` | `10` | Отправление ожидает отгрузки ||
|| `ON_THE_WAY` | `20` | Отправление в пути ||
|| `ARRIVED` | `30` | Отправление прибыло ||
|| `HANDED` | `40` | Отправление вручено ||
|| `PROBLEM` | `50` | Возникла проблема с доставкой ||
|| `UNKNOWN` | `60` | Статус транспортной службы не удалось сопоставить ||
|| `RETURNED` | `70` | Отправление возвращено ||
|#

**Пример.** Класс `CityCourierTracking` запрашивает статус у транспортной службы. Адрес и поля ответа `status`, `description`, `changedAt` условные, замените их данными своей службы.

```php
namespace Local\Sale\Delivery\Tracking;

use Bitrix\Main\ArgumentException;
use Bitrix\Main\Error;
use Bitrix\Main\Web\HttpClient;
use Bitrix\Main\Web\Json;
use Bitrix\Sale\Delivery\Tracking\Base;
use Bitrix\Sale\Delivery\Tracking\Statuses;
use Bitrix\Sale\Delivery\Tracking\StatusResult;

class CityCourierTracking extends Base
{
    private const STATUS_MAP = [
        'created' => Statuses::WAITING_SHIPMENT,
        'in_transit' => Statuses::ON_THE_WAY,
        'arrived' => Statuses::ARRIVED,
        'delivered' => Statuses::HANDED,
        'returned' => Statuses::RETURNED,
    ];

    public function getClassTitle()
    {
        return 'Трекинг городского курьера';
    }

    public function getClassDescription()
    {
        return 'Получает статусы отправлений городского курьера.';
    }

    public function getParamsStructure()
    {
        return [
            'TOKEN' => [
                'TYPE' => 'STRING',
                'LABEL' => 'Ключ доступа',
            ],
        ];
    }

    public function getStatus($trackingNumber)
    {
        $result = new StatusResult();
        $result->trackingNumber = (string)$trackingNumber;

        $httpClient = new HttpClient([
            'socketTimeout' => 5,
            'streamTimeout' => 10,
        ]);
        $httpClient->setHeader('Authorization', 'Bearer ' . ($this->params['TOKEN'] ?? ''));

        $response = $httpClient->get(
            'https://courier.example.ru/tracking/' . rawurlencode($result->trackingNumber)
        );

        if ($response === false || $httpClient->getStatus() !== 200)
        {
            $result->addError(new Error('Транспортная служба не вернула статус'));

            return $result;
        }

        try
        {
            $data = Json::decode($response);
        }
        catch (ArgumentException)
        {
            $result->addError(new Error('Не удалось прочитать ответ транспортной службы'));

            return $result;
        }

        $result->status = self::STATUS_MAP[$data['status'] ?? ''] ?? Statuses::UNKNOWN;
        $result->description = (string)($data['description'] ?? '');
        $result->lastChangeTimestamp = (int)($data['changedAt'] ?? 0);

        return $result;
    }

    public function getStatuses(array $trackingNumbers)
    {
        $result = [];

        foreach ($trackingNumbers as $trackingNumber)
        {
            $result[$trackingNumber] = $this->getStatus($trackingNumber);
        }

        return $result;
    }
}
```

### Подключить трекинг к службе доставки

Зарегистрируйте класс трекинга в обработчике события `onSaleDeliveryTrackingClassNamesBuildList`.

```php
$eventManager = \Bitrix\Main\EventManager::getInstance();

$eventManager->addEventHandler(
    'sale',
    'onSaleDeliveryTrackingClassNamesBuildList',
    static function ()
    {
        return new \Bitrix\Main\EventResult(
            \Bitrix\Main\EventResult::SUCCESS,
            [
                '\Local\Sale\Delivery\Tracking\CityCourierTracking' =>
                    '/local/php_interface/lib/sale/delivery/tracking/citycouriertracking.php',
            ],
            'sale'
        );
    }
);
```

Назначьте класс трекинга в конструкторе обработчика службы доставки через `Delivery\Services\Base::setTrackingClass()`. Встроенные обработчики доставки могут сами указывать класс трекинга. Добавьте конструктор в класс `CityCourier` из раздела [Класс обработчика](#delivery-handler-class). Остальные методы класса не меняются.

Профиль не получает класс трекинга от родительской службы. Если отгрузке назначают профиль, добавьте такой же вызов `setTrackingClass()` в конструктор класса профиля.

```php
namespace Local\Sale\Delivery\Services;

class CityCourier extends \Bitrix\Sale\Delivery\Services\Base
{
    public function __construct(array $initParams)
    {
        parent::__construct($initParams);

        $this->setTrackingClass(\Local\Sale\Delivery\Tracking\CityCourierTracking::class);
    }
}
```

Значения из `getParamsStructure()` администратор заполняет в настройках трекинга в форме службы доставки.

### Получить статус отправления

Метод `Tracking\Manager::getStatusByShipmentId()` запрашивает статус одной отгрузки. Он не записывает статус в отгрузку. Чтобы сохранить его, вызовите `updateShipment()`.

**Пример.** Код получает статус отправления по идентификатору сохраненной отгрузки `$shipmentId` и записывает его в отгрузку.

```php
$trackingManager = \Bitrix\Sale\Delivery\Tracking\Manager::getInstance();

$statusResult = $trackingManager->getStatusByShipmentId($shipmentId);
if (!$statusResult->isSuccess())
{
    throw new \RuntimeException(implode('; ', $statusResult->getErrorMessages()));
}

$updateResult = $trackingManager->updateShipment($shipmentId, $statusResult);
if (!$updateResult->isSuccess())
{
    throw new \RuntimeException(implode('; ', $updateResult->getErrorMessages()));
}
```

Периодическую проверку включают в настройках модуля Интернет-магазин. Там же задают период в часах и соответствие статусов отправления статусам отгрузки. Проверка пропускает отправления со статусами `HANDED` и `RETURNED`.

После изменения статусов отправлений модуль вызывает событие `onSaleShipmentsTrackingStatusesChanged`. Используйте его, если нужно записать историю статусов или передать изменение во внешнюю систему. Метод события `getParameters()` возвращает массив объектов со свойствами `orderId`, `shipmentId`, `deliveryId`, `status`, `description`, `trackingNumber` и `lastChangeTimestamp`.

## Связь с транспортной заявкой в службу доставки

Отгрузка и транспортная заявка в службу доставки решают разные задачи.

-  Отгрузка хранит часть заказа — позиции, службу доставки, стоимость, статус, списание и трек-номер.

-  Транспортная заявка передает данные во внешнюю транспортную службу и хранит результат внешней операции.

После создания отгрузки и расчета доставки используйте статью [Транспортные заявки](./delivery-requests.md), чтобы отправить данные во внешнюю службу.
