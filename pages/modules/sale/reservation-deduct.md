---
title: Резервирование и списание
description: "Резервирование товара, списание при отгрузке и связь операций с остатками торгового каталога."
---

Модуль Интернет-магазин резервирует товар по заказу до списания. Списание меняет состояние отгрузки, а провайдер товара обновляет остатки при сохранении заказа.

В объектной модели резерв связан с тремя объектами:

-  Позиция корзины хранит строки резерва по складам.

-  Позиция отгрузки хранит количество товара в конкретной отгрузке.

-  Отгрузка объединяет позиции, проверяет, зарезервированы ли они полностью, и запускает резервирование или списание через провайдер каталога.

## Основные объекты

#|
|| **Объект** | **Роль в сценарии** ||
|| `Bitrix\Sale\ReserveQuantity` | Хранит одну строку резерва позиции корзины: количество, склад, дату резерва, дату окончания резерва и пользователя, который создал резерв ||
|| `Bitrix\Sale\ReserveQuantityCollection` | Хранит строки резерва одной позиции корзины, создает новые строки, возвращает общее количество резерва и количество по складу ||
|| `Bitrix\Sale\Reservation\BasketReservationService` | Добавляет, обновляет и удаляет строки резерва в таблице резервирования, а также пишет историю резерва. Возвращает доступное к списанию количество по заказу или позиции корзины ||
|| `Bitrix\Sale\Reservation\AvailableQuantityCalculator` | Рассчитывает доступное количество по складам на основе остатков и истории резервов ||
|| `Bitrix\Sale\Helpers\ReservedProductCleaner` | Пошагово снимает просроченные резервы неоплаченных и неотмененных заказов ||
|| `Bitrix\Sale\Shipment` | Хранит отгрузку заказа. Может запускать резервирование, снимать с резерва и списывать количество ||
|| `Bitrix\Sale\ShipmentItem` | Хранит позицию отгрузки: количество в отгрузке и зарезервированное количество ||
|| `Bitrix\Sale\ShipmentItemStore` | Хранит склад и количество позиции отгрузки на этом складе. Коллекция таких объектов задает склады списания ||
|#

{% note warning "" %}

Классы классического API `CSaleBasket`, `CSaleProduct`, `CSaleStoreBarcode` и интерфейс провайдера классического API `IBXSaleProductProvider` могут встречаться в существующих проектах. В новых сценариях работайте через `Order`, `Shipment`, `ShipmentItem`, `ReserveQuantity` и сервисы пространства имен `Bitrix\Sale\Reservation`.

{% endnote %}

## Как связаны корзина, отгрузка и каталог

Позиция корзины описывает товар заказа: связь с заказом, количество, цену и служебные поля резерва. Для товаров каталога позиция обычно использует провайдер `catalog`. Провайдер учитывает настройки товара, остатки, склады, резерв и списание.

Позиция отгрузки описывает, какая часть позиции корзины входит в конкретную отгрузку. Если заказ отгружается частями, одна позиция корзины может быть распределена между несколькими отгрузками.

Резерв может храниться на двух уровнях:

-  в позиции корзины и склада — в строках `ReserveQuantity`,

-  в позиции отгрузки — в поле `RESERVED_QUANTITY`.

Когда меняется `RESERVED_QUANTITY` позиции отгрузки, объектная модель синхронизирует строки резерва позиции корзины. При увеличении резерва она создает или увеличивает строку `ReserveQuantity`. При уменьшении резерва объектная модель уменьшает существующие строки или удаляет их.

Синхронизация работает в одну сторону. Изменение строк `ReserveQuantity` не меняет `RESERVED_QUANTITY` позиции отгрузки, поэтому после ручного резерва метод `Shipment::isReserved()` вернет `false`, а `tryReserve()` посчитает потребность заново. Для одной позиции корзины выбирайте один способ резервирования. Резерв отгрузки на нужном складе создавайте через склады позиции отгрузки и `tryReserve()`, ручные строки `ReserveQuantity` используйте вместо него, а не вместе с ним.

{% note warning "" %}

Не меняйте поля резервирования напрямую в таблицах. Прямая запись не запустит провайдер товара, историю резервирования, пересчет складских остатков и проверки заказа.

{% endnote %}

## Настройки резервирования

Резервирование зависит от настроек модулей Интернет-магазин `sale` и Торговый каталог `catalog`.

### Модуль Интернет-магазин

Настройки модуля `sale` управляют автоматическим резервированием в заказе. Прочитать настройки можно методами класса `Bitrix\Sale\Configuration`.

-  `getProductReservationCondition()` возвращает одно из условий автоматического резервирования `Bitrix\Sale\Reservation\Configuration\ReserveCondition`:

   -  `ON_CREATE` — при создании заказа,

   -  `ON_PAY` — когда хотя бы одна оплата заказа имеет статус оплаченной,

   -  `ON_FULL_PAY` — после полной оплаты заказа,

   -  `ON_ALLOW_DELIVERY` — при разрешении доставки отгрузки,

   -  `ON_SHIP` — при списании отгрузки.

   По умолчанию модуль использует `ON_CREATE`. Метод возвращает `null`, если условие резервирования не задано. В этом случае автоматическое резервирование выключено.

-  `isEnableAutomaticReservation()` — показывает, включено ли автоматическое резервирование в объектной модели заказа.

-  `getProductReserveClearPeriod()` — возвращает период хранения резерва в днях. Период нужен для расчета даты окончания резерва и очистки устаревших резервов.

### Модуль Торговый каталог

Настройки модуля `catalog` влияют на остатки, складской учет и доступность товара. При работе с заказами их можно читать через методы `Bitrix\Sale\Configuration`.

-  `useStoreControl()` — показывает, используется ли складской учет модуля `catalog`.

-  `isEnabledReservation()` — проверяет настройку `catalog` `enable_reservation` и возвращает `true`, если она равна `Y`.

-  `getDefaultStoreId()` — возвращает идентификатор склада по умолчанию из настроек складов модуля `catalog`. Если складской учет не используется, возвращает `0`.

Резервирование считается выключенным, только когда одновременно выполнены три условия. Настройка `enable_reservation` равна `N`, условие резервирования `sale` не равно `ON_SHIP` и складской учет выключен. В этом случае при резерве уменьшается поле `QUANTITY` товара, а `QUANTITY_RESERVED` не растет. Складов в таком режиме нет, поэтому строки резерва относятся к товару целиком.

Если складской учет включен, резерв и списание работают по складам. Склад резерва задают в строке `ReserveQuantity`, склады списания — в коллекции `ShipmentItemStore` позиции отгрузки. Метод `Shipment::setStoreId()` хранит склад самовывоза и на списание не влияет. После операции проверяйте складские остатки через ORM-класс `StoreProductTable`.

Если складской учет выключен, провайдер работает с общими остатками товара каталога. В этом случае склад в строке резерва может быть равен `0`.

{% note tip "" %}

Настройки товаров, количественного учета и складского учета описаны в статьях [Базовые настройки каталога](./../catalog/catalog-settings.md) и [Складской учет](./../catalog/inventory-management.md).

{% endnote %}

## Базовый сценарий

Резервируйте и списывайте товар в следующей последовательности:

1. Загрузите заказ через `Bitrix\Sale\Order::load()`.

2. Получите отгрузку и позиции отгрузки.

3. Проверьте состав отгрузки. Если проект использует складской учет, задайте склады позиций отгрузки.

4. Зарезервируйте товары отгрузки через `Shipment::tryReserve()` или дайте системе сделать это автоматически по настройке резервирования.

5. Сохраните заказ через `Order::save()`.

6. При фактической отгрузке установите `DEDUCTED = 'Y'`.

7. Сохраните заказ еще раз и проверьте результат операции.

Не сохраняйте отдельно отгрузку, позицию отгрузки и строки резерва. После изменений сохраняйте заказ.

Успешный результат операции может содержать предупреждения. Например, заказ сохранен, а отгрузка или корзина — нет. В примерах ниже для краткости проверяются только ошибки, проверка предупреждений показана в примере списания. Правила описаны в разделе [Что учитывать при интеграции](#check-result).

## Подготовить заказ и отгрузку

Следующие примеры показывают отдельные шаги сценария. Чтобы использовать их в своем коде, подготовьте заказ и отгрузку:

-  `$orderId` — идентификатор существующего заказа,

-  `$shipmentId` — идентификатор отгрузки этого заказа,

-  `$shipmentItemId` — идентификатор позиции этой отгрузки,

-  `$order` — загруженный заказ,

-  `$shipment` — отгрузка, с которой работает сценарий резервирования или списания,

-  `$shipmentItem` — позиция этой отгрузки,

-  `$basketItem` — позиция корзины, которая входит в отгрузку,

-  `$productId` — идентификатор товара этой позиции.

Примеры используют классы модулей `sale` и `catalog`, поэтому подключите оба модуля и проверьте, что отгрузка несистемная.

**Пример.**

```php
use Bitrix\Main\Loader;
use Bitrix\Sale\Order;

Loader::includeModule('sale');
Loader::includeModule('catalog');

$order = Order::load($orderId);
if (!$order)
{
    throw new \RuntimeException('Заказ не найден');
}

$shipment = $order->getShipmentCollection()->getItemById($shipmentId);
if (!$shipment)
{
    throw new \RuntimeException('Отгрузка не найдена');
}

if ($shipment->isSystem())
{
    throw new \RuntimeException('Системная отгрузка не поддерживает смену полей');
}

$shipmentItem = $shipment->getShipmentItemCollection()->getItemById($shipmentItemId);
if (!$shipmentItem)
{
    throw new \RuntimeException('Позиция отгрузки не найдена');
}

$basketItem = $shipmentItem->getBasketItem();
$productId = $basketItem->getProductId();
```

Чтобы обработать все позиции отгрузки, обойдите коллекцию `getShipmentItemCollection()` циклом.

Метод `Shipment::setField()` у системной отгрузки бросает исключение `Bitrix\Main\NotSupportedException`. Системная отгрузка хранит позиции, которые еще не распределены по отгрузкам, поэтому сначала создайте обычную отгрузку.

{% note tip "" %}

Подробнее об отгрузках читайте в статье [Доставка и отгрузки](./delivery-shipments.md).

{% endnote %}

Для складских операций заранее подготовьте склад и товарные остатки в модуле `catalog`. Подробнее в статье [Складской учет](./../catalog/inventory-management.md) модуля Торговый каталог.

## Проверить резерв позиции

У позиции корзины резерв хранится в коллекции `ReserveQuantityCollection`. Метод `BasketItem::getReserveQuantityCollection()` возвращает коллекцию, а `ReserveQuantityCollection::getQuantity()` — сумму всех строк резерва позиции корзины.

Метод `getReserveQuantityCollection()` возвращает `null` у услуг и у родителей товарных наборов. Такие позиции не резервируются, поэтому для них проверьте результат метода перед работой с коллекцией.

Строка резерва содержит склад и количество. Обход коллекции показывает, как резерв позиции корзины распределен по складам.

```php
// $basketItem — объект \Bitrix\Sale\BasketItem из заказа
$reserveCollection = $basketItem->getReserveQuantityCollection();
if (!$reserveCollection)
{
    throw new \RuntimeException('Позиция корзины не поддерживает резервирование');
}

echo 'Всего зарезервировано: ' . $reserveCollection->getQuantity();

foreach ($reserveCollection as $reserve)
{
    echo sprintf(
        'Склад %d: %F',
        $reserve->getStoreId(),
        $reserve->getQuantity()
    );
}
```

Чтобы получить резерв только по одному складу, используйте метод `getQuantityByStoreId($storeId)`.

```php
// $storeId — идентификатор склада
$reservedOnStore = $reserveCollection->getQuantityByStoreId($storeId);

echo sprintf(
    'На складе %d зарезервировано: %F',
    $storeId,
    $reservedOnStore
);
```

Позиция отгрузки хранит свое зарезервированное количество в поле `RESERVED_QUANTITY`. Метод `ShipmentItem::getReservedQuantity()` возвращает это значение для конкретной позиции отгрузки. Метод `getQuantity()` в этом же примере показывает количество товара, которое входит в отгрузку.

```php
foreach ($shipment->getShipmentItemCollection() as $shipmentItem)
{
    echo sprintf(
        'Позиция корзины %d: в отгрузке %F, зарезервировано %F',
        $shipmentItem->getBasketId(),
        $shipmentItem->getQuantity(),
        $shipmentItem->getReservedQuantity()
    );
}
```

Чтобы проверить резерв всей отгрузки, используйте метод `Shipment::isReserved()`. Он вернет `true`, если у каждой позиции отгрузки зарезервированное количество `RESERVED_QUANTITY` равно количеству в отгрузке `QUANTITY`.

Метод `isReserved()` проверяет все позиции отгрузки, включая услуги и другие позиции без резерва. Если в отгрузке есть такие позиции, `isReserved()` вернет `false` даже при полном резерве товаров. В смешанной отгрузке сравнивайте `getReservedQuantity()` и `getQuantity()` только у позиций, для которых метод `BasketItem::isReservableItem()` вернул `true`.

```php
if ($shipment->isReserved())
{
    echo 'Отгрузка полностью зарезервирована';
}
```

## Зарезервировать товар {#reserve}

Чтобы зарезервировать товар в отгрузке, используйте `Shipment::tryReserve()`. Метод передает позиции отгрузки провайдеру товара, проверяет доступное количество и меняет зарезервированное количество позиций отгрузки.

Успешный результат `tryReserve()` не значит, что резерв создан полностью. Если количественный учет включен, покупка при нулевом остатке запрещена и остатка не хватает, провайдер урезает количество до доступного и не возвращает ошибку. При остатке 3 и потребности 5 метод вернет успех с резервом 3. После вызова сравните `getReservedQuantity()` и `getQuantity()` у позиций отгрузки.

Метод `tryReserve()` сверяет потребность с общим остатком товара `QUANTITY`, а не с остатком конкретного склада. Поэтому полный резерв не гарантирует, что товар есть на нужном складе: нехватка на складе проявится ошибкой при списании. При складском учете заранее проверьте остаток склада через `StoreProductTable`. Если склады позиции отгрузки не заданы, резерв создается на складе по умолчанию.

Метод `tryReserve()` пропускает услуги и позиции без резерва, метод `isReserved()` их учитывает. Для смешанной отгрузки проверяйте только резервируемые позиции, как в примере.

**Пример.**

```php
$result = $shipment->tryReserve();
if (!$result->isSuccess())
{
    throw new \RuntimeException(implode('; ', $result->getErrorMessages()));
}

foreach ($shipment->getShipmentItemCollection() as $shipmentItem)
{
    $basketItem = $shipmentItem->getBasketItem();
    if (!$basketItem->isReservableItem())
    {
        continue;
    }

    if ($shipmentItem->getReservedQuantity() < $shipmentItem->getQuantity())
    {
        echo sprintf(
            'Позиция корзины %d зарезервирована частично: %F из %F',
            $shipmentItem->getBasketId(),
            $shipmentItem->getReservedQuantity(),
            $shipmentItem->getQuantity()
        );
    }
}

$saveResult = $order->save();
if (!$saveResult->isSuccess())
{
    throw new \RuntimeException(implode('; ', $saveResult->getErrorMessages()));
}
```

При условии резервирования `ON_SHIP` метод `tryReserve()` ничего не резервирует и возвращает успех, поэтому товар списывается без резерва. Поле `RESERVED_QUANTITY` позиции отгрузки остается прежним.

Если нужно зарезервировать конкретную позицию корзины вручную, работайте через `ReserveQuantityCollection`. Сначала задайте склад, затем количество. Менять склад у строки с положительным количеством нельзя.

Ручной резерв не обновляет позиции отгрузки. Метод `isReserved()` после такого резерва вернет `false`, а последующий `tryReserve()` посчитает потребность заново. Если ручной резерв создан на другом складе, резерв задвоится. На том же складе строка резерва не превысит количество позиции корзины, но `RESERVED_QUANTITY` останется меньше количества в отгрузке. Не используйте ручной резерв и `tryReserve()` для одной позиции.

Пример подходит для позиций, которые не зарезервированы автоматически или через `tryReserve()`. При условии `ON_CREATE` резерв обычно появляется уже при создании заказа, поэтому код сначала учитывает существующий резерв позиции.

```php
// $basketItem — позиция корзины
// $storeId — идентификатор склада
// $quantityToReserve — количество к резервированию

if ($quantityToReserve <= 0)
{
    throw new \RuntimeException('Количество к резервированию должно быть больше нуля');
}

$reserveCollection = $basketItem->getReserveQuantityCollection();
if (!$reserveCollection)
{
    throw new \RuntimeException('Позиция корзины не поддерживает резервирование');
}

// Уже созданный резерв и новое количество вместе не должны превышать количество позиции
if ($reserveCollection->getQuantity() + $quantityToReserve > $basketItem->getQuantity())
{
    throw new \RuntimeException('Резерв не может быть больше количества позиции корзины');
}

$reserve = $reserveCollection->create();
$result = $reserve->setStoreId($storeId);
if (!$result->isSuccess())
{
    throw new \RuntimeException(implode('; ', $result->getErrorMessages()));
}

$result = $reserve->setQuantity($quantityToReserve);
if (!$result->isSuccess())
{
    throw new \RuntimeException(implode('; ', $result->getErrorMessages()));
}

$saveResult = $order->save();
if (!$saveResult->isSuccess())
{
    throw new \RuntimeException(implode('; ', $saveResult->getErrorMessages()));
}
```

При изменении количества `ReserveQuantity::setQuantity()` проверяет, что суммарный резерв коллекции не превышает количество позиции корзины, и вызывает провайдер каталога для проверки резерва.

## Изменить резерв при изменении отгрузки

Когда количество в отгрузке меняется, резерв нужно привести к новому количеству.

Объектная модель может синхронизировать резерв при изменении количества, если автоматическое резервирование включено и условие резервирования уже выполнено. Чтобы вручную привести резерв к новому количеству отгрузки, вызовите метод `tryReserve()`.

При нехватке остатка `tryReserve()` добавит к резерву только доступное количество и вернет успех. Сверьте `getReservedQuantity()` с `getQuantity()` после вызова, как в примере из раздела [Зарезервировать товар](#reserve).

При складском учете приведите к новому количеству и склады списания в коллекции `ShipmentItemStore`:

-  при увеличении количества строки складов не меняются. После `ShipmentItem::setQuantity()` измените количество у существующей строки методом `ShipmentItemStore::setField('QUANTITY', ...)` или добавьте строку для другого склада,

-  при уменьшении количества объектная модель сама исправит единственную строку склада без штрихкода. Если строк несколько, сначала уменьшите количество в них, иначе `ShipmentItem::setQuantity()` вернет ошибку `BARCODE_MORE_ITEM_QUANTITY`.

```php
// $basketItem — позиция корзины
// $newShipmentQuantity — новое количество в отгрузке

$shipmentItem = $shipment
    ->getShipmentItemCollection()
    ->getItemByBasketCode($basketItem->getBasketCode())
;

if (!$shipmentItem)
{
    $shipmentItem = $shipment
        ->getShipmentItemCollection()
        ->createItem($basketItem)
    ;
}

if (!$shipmentItem)
{
    throw new \RuntimeException('Не удалось создать позицию отгрузки');
}

$result = $shipmentItem->setQuantity($newShipmentQuantity);
if (!$result->isSuccess())
{
    throw new \RuntimeException(implode('; ', $result->getErrorMessages()));
}

$result = $shipment->tryReserve();
if (!$result->isSuccess())
{
    throw new \RuntimeException(implode('; ', $result->getErrorMessages()));
}

foreach ($shipment->getShipmentItemCollection() as $shipmentItem)
{
    if (!$shipmentItem->getBasketItem()->isReservableItem())
    {
        continue;
    }

    if ($shipmentItem->getReservedQuantity() < $shipmentItem->getQuantity())
    {
        echo sprintf(
            'Позиция %d не зарезервирована полностью, нужно %F, в резерве %F',
            $shipmentItem->getBasketId(),
            $shipmentItem->getQuantity(),
            $shipmentItem->getReservedQuantity()
        );
    }
}

$saveResult = $order->save();
if (!$saveResult->isSuccess())
{
    throw new \RuntimeException(implode('; ', $saveResult->getErrorMessages()));
}
```

Нельзя менять состав отгрузки после списания. Метод `ShipmentItemCollection::createItem()` вернет `null`, а метод `ShipmentItem::setQuantity()` — результат с ошибкой.

## Списать товар при отгрузке

Списание выполняется на уровне отгрузки. Установите поле `DEDUCTED` в `Y` и сохраните заказ.

Метод `setField('DEDUCTED', 'Y')` сразу проверяет возможность списания и возвращает ошибки провайдера товара. Сохранение заказа меняет складские остатки и отправляет событие `OnShipmentDeducted`. Событие отправляется при сохранении отгрузки, а не в момент изменения поля. Подробнее о событии — в статье [Статусы и события](./statuses-events.md).

При условии резервирования `ON_SHIP` метод `isReserved()` перед списанием вернет `false`, и это не ошибка. В этом режиме `tryReserve()` не создает резерв, а списание сразу уменьшает `QUANTITY` товара и `AMOUNT` склада. Поля `QUANTITY_RESERVED` не меняются.

Если позиции зарезервированы вручную через `ReserveQuantityCollection`, уберите из примера блок с `tryReserve()`. Метод `isReserved()` после ручного резерва возвращает `false`, и повторное резервирование может задвоить резерв. Подробнее — в разделе [Зарезервировать товар](#reserve).

**Пример.**

```php
if ($shipment->isEmpty())
{
    throw new \RuntimeException('Нельзя списать пустую отгрузку');
}

// При условии резервирования ON_SHIP вызов tryReserve() ничего не меняет, товар спишется без резерва
if (!$shipment->isReserved())
{
    $reserveResult = $shipment->tryReserve();
    if (!$reserveResult->isSuccess())
    {
        throw new \RuntimeException(implode('; ', $reserveResult->getErrorMessages()));
    }
}

$result = $shipment->setField('DEDUCTED', 'Y');
if (!$result->isSuccess())
{
    throw new \RuntimeException(implode('; ', $result->getErrorMessages()));
}

if ($result->hasWarnings())
{
    throw new \RuntimeException(implode('; ', $result->getWarningMessages()));
}

$saveResult = $order->save();
if (!$saveResult->isSuccess())
{
    throw new \RuntimeException(implode('; ', $saveResult->getErrorMessages()));
}

if ($saveResult->hasWarnings())
{
    // Заказ записан, но часть данных могла не сохраниться
    echo implode('; ', $saveResult->getWarningMessages());
}
```

При изменении `DEDUCTED` отгрузка заполняет дату списания и пользователя списания, а также ставит в очередь событие изменения списания. Метод `setField()` проверяет количество, резерв, складские данные и настройки товара, а `Order::save()` применяет результат к остаткам.

Если включен складской учет, списание зависит от склада. Склады списания хранит коллекция `ShipmentItemStore` позиции отгрузки. Задайте ее до резервирования и списания. Метод `ShipmentItem::getShipmentItemStoreCollection()` возвращает коллекцию или `null`, если позиция не резервируется.

**Пример.**

```php
// $shipmentItem — позиция отгрузки
// $storeId — склад списания
// $quantity — количество позиции на этом складе

$storeCollection = $shipmentItem->getShipmentItemStoreCollection();
if (!$storeCollection)
{
    throw new \RuntimeException('Позиция отгрузки не поддерживает склады');
}

if ($storeCollection->count() === 0)
{
    $shipmentItemStore = $storeCollection->createItem($shipmentItem->getBasketItem());

    $result = $shipmentItemStore->setField('STORE_ID', $storeId);
    if (!$result->isSuccess())
    {
        throw new \RuntimeException(implode('; ', $result->getErrorMessages()));
    }

    $result = $shipmentItemStore->setField('QUANTITY', $quantity);
    if (!$result->isSuccess())
    {
        throw new \RuntimeException(implode('; ', $result->getErrorMessages()));
    }
}
```

Сумма количеств по складам должна быть равна количеству позиции отгрузки. Если сумма больше, `ShipmentItemStore::setField('QUANTITY', ...)` вернет ошибку `SALE_SHIPMENT_ITEM_STORE_QUANTITY_LARGER_ALLOWED`. Если сумма меньше, ошибки не будет, но спишется только количество, указанное по складам.

Если склады позиции отгрузки не заданы, провайдер выбирает склад сам. Автоматический выбор работает, только когда остаток `AMOUNT` больше нуля есть ровно на одном складе. Если остаток есть на нескольких складах, провайдер вернет ошибку с кодом `DEDUCTION_STORE_ERROR1`. Такая же ошибка будет, если в каталоге несколько активных складов и ни на одном нет остатка.

Склад самовывоза задает метод `Shipment::setStoreId()`. Значение хранится в дополнительных услугах доставки и на склад списания не влияет.

Списание меняет остатки через провайдер товара во время `Order::save()`, до записи самого заказа. При складском учете провайдер обновляет поля `AMOUNT` и `QUANTITY_RESERVED` через ORM-класс `StoreProductTable`.

## Снять резерв

Для снятия резерва в отгрузке используйте метод `Shipment::tryUnreserve()`. Метод снимает резерв по позициям отгрузки через провайдер товара.

Метод пропускает позиции, у которых резерв меньше единицы. У весового товара с резервом `0.5` снятие резерва не выполнится, поэтому снимайте такой резерв через строку `ReserveQuantity`. Поле `RESERVED_QUANTITY` позиции отгрузки при этом не изменится.

Снять резерв со списанной отгрузки нельзя. Сначала отмените списание методом `setField('DEDUCTED', 'N')` и сохраните заказ, затем вызывайте `tryUnreserve()`.

```php
if ($shipment->isShipped())
{
    throw new \RuntimeException('Нельзя снять резерв со списанной отгрузки');
}

$result = $shipment->tryUnreserve();
if (!$result->isSuccess())
{
    throw new \RuntimeException(implode('; ', $result->getErrorMessages()));
}

$saveResult = $order->save();
if (!$saveResult->isSuccess())
{
    throw new \RuntimeException(implode('; ', $saveResult->getErrorMessages()));
}
```

Для отдельной строки резерва используйте `ReserveQuantity::delete()`. Метод сначала устанавливает количество резерва `0`, затем удаляет строку.

Удаление строки не меняет `RESERVED_QUANTITY` позиции отгрузки, поэтому `isReserved()` может вернуть `true`, хотя резерва уже нет. Фактический резерв позиции корзины проверяйте методом `ReserveQuantityCollection::getQuantity()`.

```php
// $basketItem — позиция корзины
// $reserveId — идентификатор сохраненной строки резерва, его возвращает $reserve->getId()

$reserveCollection = $basketItem->getReserveQuantityCollection();
if (!$reserveCollection)
{
    throw new \RuntimeException('Позиция корзины не поддерживает резервирование');
}

$reserve = $reserveCollection->getItemById($reserveId);
if (!$reserve)
{
    throw new \RuntimeException('Резерв не найден');
}

$result = $reserve->delete();
if (!$result->isSuccess())
{
    throw new \RuntimeException(implode('; ', $result->getErrorMessages()));
}

$saveResult = $order->save();
if (!$saveResult->isSuccess())
{
    throw new \RuntimeException(implode('; ', $saveResult->getErrorMessages()));
}
```

## Проверить доступное количество и остатки

Метод `BasketReservationService::getAvailableCountForBasketItem($basketId, $storeId)` возвращает доступное к списанию количество для позиции корзины и склада с учетом истории резервов.

```php
// $basketItem — позиция корзины с сохраненным идентификатором
// $storeId — идентификатор склада

$availableQuantity = \Bitrix\Sale\Reservation\BasketReservationService::getInstance()
    ->getAvailableCountForBasketItem(
        $basketItem->getId(),
        $storeId
    )
;

echo 'Доступно к списанию: ' . $availableQuantity;
```

Для проверки нескольких позиций заказа используйте `getAvailableCountForOrder($orderId)`.

```php
$availableByOrder = \Bitrix\Sale\Reservation\BasketReservationService::getInstance()
    ->getAvailableCountForOrder($order->getId())
;

foreach ($availableByOrder as $basketId => $stores)
{
    foreach ($stores as $storeId => $quantity)
    {
        echo sprintf(
            'Позиция корзины %d, склад %d: %F',
            $basketId,
            $storeId,
            $quantity
        );
    }
}
```

Если нужно рассчитать доступное количество по собственному набору остатков и истории, используйте `AvailableQuantityCalculator`. Он не загружает данные сам, разработчик передает остатки и историю резервов.

Метод `setStoreQuantity(int $storeId, int $productId, float $quantity)` задает остаток товара на складе. Метод `addReservationHistory(int $storeId, int $productId, int $basketId, float $quantity)` добавляет запись истории резерва. Метод `getQuantityForBatch(array $basket2productId)` возвращает доступное количество в виде `[basketId => [storeId => количество]]`. Метод `getQuantityForItem(int $productId, int $basketId, int $storeId)` возвращает одно значение для склада.

Порядок вызовов `addReservationHistory()` важен. Передавайте записи от старых к новым, как их отдает выборка с сортировкой `DATE_RESERVE ASC`. Уменьшение резерва передавайте отрицательным количеством.

**Пример.**

```php
// $storeId — идентификатор склада
// $productId — идентификатор товара
// $storeAmount — остаток товара на складе
// $basketItem — позиция корзины, для которой учитывается история резерва
// $reservedQuantity — количество из истории резерва, которое нужно учесть в расчете

$calculator = new \Bitrix\Sale\Reservation\AvailableQuantityCalculator();

$calculator->setStoreQuantity($storeId, $productId, $storeAmount);
$calculator->addReservationHistory(
    $storeId,
    $productId,
    $basketItem->getId(),
    $reservedQuantity
);

$availableByBasket = $calculator->getQuantityForBatch([
    $basketItem->getId() => $productId,
]);

$availableForStore = $availableByBasket[$basketItem->getId()][$storeId] ?? 0.0;
```

В результате `getQuantityForBatch()` может не быть записи для склада. Читайте значение через `?? 0.0`, как в примере.

Проверить текущие складские остатки товаров можно методом `StoreProductTable::getList()` модуля `catalog`.

```php
// $productId — идентификатор товара
// $storeId — идентификатор склада

$storeProduct = \Bitrix\Catalog\StoreProductTable::getList([
    'select' => [
        'AMOUNT',
        'QUANTITY_RESERVED',
    ],
    'filter' => [
        '=PRODUCT_ID' => $productId,
        '=STORE_ID' => $storeId,
    ],
    'limit' => 1,
])
    ->fetch()
;

if ($storeProduct)
{
    echo 'Остаток на складе: ' . (float)$storeProduct['AMOUNT'];
    echo 'Резерв на складе: ' . (float)$storeProduct['QUANTITY_RESERVED'];
}
```

Если складской учет выключен, проверяйте общие данные товара через ORM-класс `ProductTable`.

```php
// $productId — идентификатор товара

$product = \Bitrix\Catalog\ProductTable::getList([
    'select' => [
        'QUANTITY',
        'QUANTITY_RESERVED',
        'QUANTITY_TRACE',
        'CAN_BUY_ZERO',
    ],
    'filter' => [
        '=ID' => $productId,
    ],
    'limit' => 1,
])
    ->fetch()
;

if ($product)
{
    echo 'Количество без резерва: ' . (float)$product['QUANTITY'];
    echo 'Резерв товара: ' . (float)$product['QUANTITY_RESERVED'];
}
```

Поле `QUANTITY` хранит количество товара без резерва, поле `QUANTITY_RESERVED` — зарезервированное количество. При включенном количественном учете резервирование переносит количество из `QUANTITY` в `QUANTITY_RESERVED`: первое поле уменьшается, второе увеличивается. Списание зарезервированного товара уменьшает `QUANTITY_RESERVED`. Поле `QUANTITY` уменьшается, только если резерва не хватило или его не было.

Поля `QUANTITY_TRACE` и `CAN_BUY_ZERO` влияют на проверку доступного количества. Если количественный учет включен и покупка при нулевом остатке запрещена, провайдер не должен списывать больше доступного количества.

## Очистить устаревшие резервы

Класс `Bitrix\Sale\Helpers\ReservedProductCleaner` снимает просроченные резервы порциями по 100 записей. Он выбирает строки резерва с положительным количеством и датой окончания `DATE_RESERVE_END` не позже текущей даты, но только для неоплаченных и неотмененных заказов.

При сохранении система заполняет дату окончания резерва у новой строки. Для расчета она берет период из `Configuration::getProductReserveClearPeriod()` и добавляет его к текущей дате.

Обычно очистку запускает механизм пошаговых задач продукта. Если нужно выполнить ее в своем служебном сценарии, используйте метод `execute()`.

Метод `execute()` работает, только если настройка `product_reserve_clear_period` больше нуля. При значении `0` метод ничего не делает. Установщик модуля записывает значение `3`, а запасное значение настройки равно `0`.

Метод возвращает `Bitrix\Main\Update\Stepper::CONTINUE_EXECUTION`, если обработал не меньше 100 записей, и `Bitrix\Main\Update\Stepper::FINISH_EXECUTION` в остальных случаях. Массив, переданный в `execute()`, метод не читает и не заполняет.

Метод не проверяет результат `ReserveQuantity::delete()` и считает запись обработанной, даже если удалить ее не удалось. Поэтому не вызывайте `execute()` в цикле до `FINISH_EXECUTION`: такой цикл может не завершиться. Делайте один вызов за запуск сценария, а при результате `CONTINUE_EXECUTION` планируйте следующий запуск.

**Пример.**

```php
$cleaner = new \Bitrix\Sale\Helpers\ReservedProductCleaner();
$state = [];

$result = $cleaner->execute($state);

if ($result === \Bitrix\Main\Update\Stepper::CONTINUE_EXECUTION)
{
    echo 'Обработана очередная порция резервов, нужен следующий запуск';
}
else
{
    echo 'Следующий запуск не нужен';
}
```

После удаления строк резерва класс сохраняет заказ. Поле `RESERVED_QUANTITY` позиций отгрузки при этом не меняется, поэтому `isReserved()` может вернуть `true` и после очистки. Фактический резерв проверяйте методом `ReserveQuantityCollection::getQuantity()`.

Если сохранение вернуло ошибки, класс устанавливает заказу `MARKED = 'Y'` и добавляет сообщения об ошибках в поле `REASON_MARKED`.

## Что учитывать при интеграции {#check-result}

Резерв и списание зависят от нескольких слоев данных. Перед запуском операции проверьте следующие условия:

-  заказ не отменен,

-  отгрузка не списана, если сценарий меняет состав или снимает резерв,

-  позиции отгрузки заполнены и их суммарное количество не превышает количество в корзине,

-  склады списания заданы у позиций отгрузки, если проект использует складской учет,

-  склад резерва существует. С версии `sale` 26.700.0 резерв на несуществующий склад не сохраняется. Метод `ReserveQuantity::setQuantity()` вернет ошибку `SALE_RESERVE_QUANTITY_STORE_NOT_EXISTS`, а `Order::save()` — предупреждение с этим кодом,

-  склад с резервами по заказам не удаляется. С версии `sale` 26.700.0 модуль `sale` отменяет удаление такого склада с ошибкой `SALE_STORE_HAS_ORDER_RESERVES`, подробнее — в разделе [Удалить склад](../catalog/inventory-management.md#delete-store),

-  товар поддерживает количественный учет, если сценарий должен контролировать остатки,

-  провайдер товара поддерживает резерв и списание,

-  код проверяет результат вызовов `tryReserve()`, `tryUnreserve()`, `setField('DEDUCTED', 'Y')` и `Order::save()` через `isSuccess()`, а также предупреждения через `hasWarnings()` и `getWarningMessages()`.

Ошибки сохранения вложенных объектов заказ возвращает предупреждениями. Ошибки корзины, отгрузок и оплат метод `Order::save()` добавляет в результат через `addWarnings()`, поэтому `isSuccess()` вернет `true`. Ошибкой `Order::save()` возвращает отказ обработчика `OnSaleOrderBeforeSaved`, ошибку провайдера товара и отказ записи самого заказа.

Пометку `MARKED = 'Y'` отгрузке ставят `setField('DEDUCTED', 'Y')` и автоматическое резервирование при изменении поля отгрузки. Они передают предупреждения провайдера в заказ и помечают отгрузку. Прямой вызов `tryReserve()` или `tryUnreserve()` только возвращает результат, пометку ставит код интеграции. Текст последнего предупреждения сохраняется в поле `REASON_MARKED` заказа. Добавьте этот текст в лог интеграции и покажите менеджеру причину проблемы.

## Проверить результат списания

Модуль `sale` хранит состояние заказа, отгрузки и резерва в контексте продажи. Модуль `catalog` хранит данные о товарах, складах и остатках.

Если интеграция должна сверить результат операции, сравните состояние заказа и складские остатки:

-  у отгрузки `DEDUCTED` равно `Y` после сохранения списания,

-  у позиции отгрузки `RESERVED_QUANTITY` соответствует ожидаемому резерву до списания,

-  в `StoreProductTable` уменьшился `AMOUNT`, если складской учет включен. Поле `QUANTITY_RESERVED` уменьшается, только если товар был зарезервирован,

-  в `ProductTable` изменился `QUANTITY_RESERVED` после списания зарезервированного товара. Поле `QUANTITY` уменьшается, только если резерва не хватило или его не было.

Для резервирования и списания изменяйте объекты заказа через методы объектной модели и сохраняйте весь заказ. После сохранения проверяйте результат операции, состояние отгрузки и остатки товара.
