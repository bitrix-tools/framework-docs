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
|| `Bitrix\Sale\ReserveQuantity` | Хранит одну строку резерва позиции корзины: количество, склад, дату резерва, дату окончания резерва и пользователя. Пользователя `RESERVED_BY` задает код, который создает резерв ||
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

### Модуль Торговый каталог {#catalog-settings}

Настройки модуля `catalog` влияют на остатки, складской учет и доступность товара. При работе с заказами их можно читать через методы `Bitrix\Sale\Configuration`.

-  `useStoreControl()` — показывает, используется ли складской учет модуля `catalog`.

-  `isEnabledReservation()` — проверяет настройку `catalog` `enable_reservation` и возвращает `true`, если она равна `Y`.

-  `getDefaultStoreId()` — возвращает идентификатор склада по умолчанию из настроек складов модуля `catalog`. Если складской учет не используется, возвращает `0`.

Резервирование считается выключенным, только когда одновременно выполнены три условия. Настройка `enable_reservation` равна `N`, условие резервирования `sale` не равно `ON_SHIP` и складской учет выключен. В этом случае при резерве уменьшается поле `QUANTITY` товара, а `QUANTITY_RESERVED` не растет. Складов в таком режиме нет, поэтому строки резерва относятся к товару целиком.

В этом режиме резервируйте товар только через `Shipment::tryReserve()`. После ручного резерва через `ReserveQuantity` списание уменьшит `QUANTITY` второй раз. Ручной резерв сразу уменьшает `QUANTITY`, а списание вычитает количество еще раз, потому что `RESERVED_QUANTITY` позиции отгрузки после ручного резерва равен `0`.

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

Промежуточное сохранение после резервирования не обязательно. Остатки товара и склада, резерв позиции отгрузки и `QUANTITY_RESERVED` после одного сохранения совпадают с результатом двух сохранений, отдельно для резерва и для списания.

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

Идентификаторы передавайте целыми числами `int` больше нуля. Для значения `0` и меньше метод `getItemById()` выбросит исключение `Bitrix\Main\ArgumentNullException`.

Примеры используют классы модулей `sale` и `catalog`, поэтому подключите оба модуля и проверьте, что отгрузка несистемная.

Если идентификаторы приходят из запроса, до изменения отгрузки проверьте права на заказ. Метод `Order::load()` права пользователя не проверяет. Правила доступа описаны в статье [Права доступа и ограничения](./permissions.md).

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
foreach ($shipment->getShipmentItemCollection() as $itemInShipment)
{
    echo sprintf(
        'Позиция корзины %d: в отгрузке %F, зарезервировано %F',
        $itemInShipment->getBasketId(),
        $itemInShipment->getQuantity(),
        $itemInShipment->getReservedQuantity()
    );
}
```

Чтобы проверить резерв всей отгрузки, используйте метод `Shipment::isReserved()`. Он вернет `true`, если у каждой позиции отгрузки зарезервированное количество `RESERVED_QUANTITY` равно количеству в отгрузке `QUANTITY`. Для отгрузки без позиций метод тоже вернет `true`, поэтому сначала проверьте `Shipment::isEmpty()`.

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

Так метод работает, если у позиции еще нет резерва. Если часть количества уже в резерве, `tryReserve()` может показать полный резерв, хотя остатка не хватает. Провайдер каталога вычитает имеющийся резерв из остатка повторно, поэтому урезание срабатывает, только когда свободный остаток меньше разности «недостающее количество минус уже зарезервированное». Проверку остатка для такого случая рассмотрим в разделе [Изменить резерв при изменении отгрузки](#change-reserve).

Метод `tryReserve()` сверяет потребность с общим остатком товара `QUANTITY`, а не с остатком конкретного склада. Поэтому полный резерв не гарантирует, что товар есть на нужном складе: нехватка на складе проявится ошибкой при списании. При складском учете заранее проверьте остаток склада через `StoreProductTable`. Если склады позиции отгрузки не заданы, резерв создается на складе по умолчанию.

Метод `tryReserve()` пропускает услуги и позиции без резерва, метод `isReserved()` их учитывает. Для смешанной отгрузки проверяйте только резервируемые позиции, как в примере.

**Пример.**

```php
$result = $shipment->tryReserve();
if (!$result->isSuccess())
{
    throw new \RuntimeException(implode('; ', $result->getErrorMessages()));
}

foreach ($shipment->getShipmentItemCollection() as $itemToReserve)
{
    if (!$itemToReserve->getBasketItem()->isReservableItem())
    {
        continue;
    }

    if ($itemToReserve->getReservedQuantity() < $itemToReserve->getQuantity())
    {
        echo sprintf(
            'Позиция корзины %d зарезервирована частично: %F из %F',
            $itemToReserve->getBasketId(),
            $itemToReserve->getReservedQuantity(),
            $itemToReserve->getQuantity()
        );
    }
}

$saveResult = $order->save();
if (!$saveResult->isSuccess())
{
    throw new \RuntimeException(implode('; ', $saveResult->getErrorMessages()));
}
```

Успешное сохранение может содержать предупреждения, поэтому кроме ошибок проверяйте и их. Правила проверки результата собраны в разделе [Что учитывать при интеграции](#check-result).

При условии резервирования `ON_SHIP` метод `tryReserve()` ничего не резервирует и возвращает успех, поэтому товар списывается без резерва. Поле `RESERVED_QUANTITY` позиции отгрузки остается прежним.

Если нужно зарезервировать конкретную позицию корзины вручную, работайте через `ReserveQuantityCollection`. Сначала задайте склад, затем количество. Менять склад у строки с положительным количеством нельзя: метод `setStoreId()` выбросит исключение `Bitrix\Main\SystemException`.

Ручной резерв не обновляет позиции отгрузки. Метод `isReserved()` после такого резерва вернет `false`, а последующий `tryReserve()` посчитает потребность заново. Если ручной резерв создан на другом складе, резерв задвоится. На том же складе строка резерва не превысит количество позиции корзины, но `RESERVED_QUANTITY` останется меньше количества в отгрузке. Не используйте ручной резерв и `tryReserve()` для одной позиции.

Метод `ReserveQuantityCollection::create()` всегда добавляет новую строку. Повторный вызов на том же складе оставит в коллекции две строки этого склада, а `getQuantityByStoreId()` вернет их сумму. Чтобы изменить резерв на складе, который уже есть в коллекции, найдите строку перебором по `getStoreId()` и вызовите у нее `setQuantity()`. Метод `create()` используйте только для нового склада.

Пример подходит для позиций, которые не зарезервированы автоматически или через `tryReserve()`. При условии `ON_CREATE` резерв обычно появляется уже при создании заказа, поэтому код сначала учитывает существующий резерв позиции.

```php
use Bitrix\Catalog\ProductTable;

// $basketItem — позиция корзины
// $storeId — идентификатор склада, целое число int, при выключенном складском учете 0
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

// Если в строке уже есть резерв, setQuantity() может не заметить нехватку остатка
$product = ProductTable::getList([
    'select' => [
        'QUANTITY',
        'QUANTITY_TRACE',
        'CAN_BUY_ZERO',
    ],
    'filter' => [
        '=ID' => $basketItem->getProductId(),
    ],
    'limit' => 1,
])
    ->fetch()
;

if (
    $product
    && $product['QUANTITY_TRACE'] === 'Y'
    && $product['CAN_BUY_ZERO'] === 'N'
    && $quantityToReserve > (float)$product['QUANTITY']
)
{
    throw new \RuntimeException('Свободного остатка не хватает для резерва');
}

// Строка резерва на этом складе могла быть создана раньше
$reserve = null;
foreach ($reserveCollection as $collectionItem)
{
    if ($collectionItem->getStoreId() === $storeId)
    {
        $reserve = $collectionItem;
        break;
    }
}

if ($reserve)
{
    $result = $reserve->setQuantity($reserve->getQuantity() + $quantityToReserve);
}
else
{
    $reserve = $reserveCollection->create();
    $result = $reserve->setStoreId($storeId);
    if ($result->isSuccess())
    {
        $result = $reserve->setQuantity($quantityToReserve);
    }
}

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

При изменении количества `ReserveQuantity::setQuantity()` проверяет, что суммарный резерв коллекции не превышает количество позиции корзины, и вызывает провайдер каталога для проверки резерва. Если в строке еще нет сохраненного резерва и остатка не хватает, `setQuantity()` вернет ошибку `SALE_PROVIDER_RESERVE_WRONG_AVAILABLE_QUANTITY` и не изменит количество.

Если в строке уже есть сохраненный резерв, метод может принять количество больше остатка без ошибки. Например, при резерве 3 и остатке `0` можно добавить еще 2. Поэтому пример до вызова `setQuantity()` сравнивает добавляемое количество с полем `QUANTITY` из `ProductTable`.

## Изменить резерв при изменении отгрузки {#change-reserve}

Когда количество в отгрузке меняется, резерв нужно привести к новому количеству.

Объектная модель может синхронизировать резерв при изменении количества, если автоматическое резервирование включено и условие резервирования уже выполнено. Чтобы вручную привести резерв к новому количеству, вызовите метод `ShipmentItem::tryReserve()`. Он резервирует только одну позицию. Метод `Shipment::tryReserve()` резервирует все позиции отгрузки. Если соседняя позиция зарезервирована частично, он может записать ей резерв больше остатка.

Если у позиции уже есть резерв, сравнения `getReservedQuantity()` с `getQuantity()` недостаточно. До изменения отгрузки найдите недостающее количество и сравните его с полем `QUANTITY` из `ProductTable`. Недостающее количество — это новое количество минус `getReservedQuantity()` позиции и минус резерв, который перейдет из системной отгрузки. Из нее переходит не больше количества, на которое увеличивается отгрузка. Проверка нужна товарам с `QUANTITY_TRACE = 'Y'` и `CAN_BUY_ZERO = 'N'`. Если поле `QUANTITY` меньше недостающего количества, остатка не хватает. В этом случае задайте отгрузке меньшее количество. После вызова `tryReserve()` сверьте `getReservedQuantity()` с `getQuantity()`, как в примере из раздела [Зарезервировать товар](#reserve).

Увеличить отгрузку можно только на товар, который не распределен по другим отгрузкам. Иначе `setQuantity()` вернет ошибку `SALE_SHIPMENT_ITEM_LESS_AVAILABLE_QUANTITY`. Сначала увеличьте количество в корзине или уменьшите другую отгрузку. Повторный вызов в том же запросе ошибку для этой позиции уже не вернет, поэтому пример заранее сравнивает увеличение с количеством в системной отгрузке.

При складском учете приведите к новому количеству и склады списания в коллекции `ShipmentItemStore`. Не меняйте количество в отгрузке и в строке склада одним сохранением. Изменение строки склада само переносит резерв между складом по умолчанию и складом строки, и при одном сохранении резерв может посчитаться дважды. Разделите операцию на три сохранения и после первых двух загружайте заказ заново:

1. Удалите строки складов позиции. Резерв вернется на склад по умолчанию.

2. Измените количество в отгрузке и вызовите `tryReserve()`.

3. Создайте строку склада с новым количеством. Резерв перейдет на этот склад.

Если у товара `QUANTITY_TRACE = 'Y'` и `CAN_BUY_ZERO = 'N'`, для переноса резерва нужен свободный остаток `QUANTITY` не меньше переносимого количества. Пример сравнивает резерв до и после переноса и останавливается, если перенос не выполнился. В этом случае задайте склад и установите `DEDUCTED = 'Y'` в одном сохранении, когда отгрузка готова к списанию.

Пример рассчитан на один склад списания и товар без маркировки и штрихкодов в строках складов: при удалении строк эти данные теряются. Если у позиции есть строки складов, а резерв создан частично, пример останавливается: при удалении строки переносится все ее количество, и на складе по умолчанию может появиться лишний резерв. В этом случае снимите резерв методом `Shipment::tryUnreserve()`, сохраните заказ и запустите пример снова. Если выключен складской учет, выполняется только второй шаг.

```php
use Bitrix\Catalog\ProductTable;
use Bitrix\Sale\Configuration;
use Bitrix\Sale\Order;
use Bitrix\Sale\Result;

// $orderId — идентификатор заказа
// $shipmentId — идентификатор несистемной отгрузки
// $basketId — идентификатор позиции корзины
// $newShipmentQuantity — новое количество в отгрузке, больше нуля
// $storeId — склад списания, целое число int

$assertSuccess = static function (Result $result): void
{
    $messages = array_merge($result->getErrorMessages(), $result->getWarningMessages());
    if ($messages)
    {
        throw new \RuntimeException(implode('; ', $messages));
    }
};

$loadItems = static function () use ($orderId, $shipmentId, $basketId): array
{
    $order = Order::load($orderId);
    $shipment = $order?->getShipmentCollection()->getItemById($shipmentId);
    $basketItem = $order?->getBasket()->getItemById($basketId);

    if (!$shipment || !$basketItem)
    {
        throw new \RuntimeException('Заказ, отгрузка или позиция корзины не найдены');
    }

    $shipmentItem = $shipment
        ->getShipmentItemCollection()
        ->getItemByBasketCode($basketItem->getBasketCode())
    ;

    return [$order, $shipment, $basketItem, $shipmentItem];
};

[$order, $shipment, $basketItem, $shipmentItem] = $loadItems();

if ($shipment->isSystem() || $shipment->isShipped())
{
    throw new \RuntimeException('Состав системной или списанной отгрузки менять нельзя');
}

if (!$basketItem->isReservableItem())
{
    throw new \RuntimeException('Позиция корзины не поддерживает резервирование');
}

// Системная отгрузка хранит нераспределенный товар и его резерв
$systemItem = $shipment
    ->getCollection()
    ->getSystemShipment()
    ->getShipmentItemCollection()
    ->getItemByBasketCode($basketItem->getBasketCode())
;
$addedQuantity = max(0.0, $newShipmentQuantity - ($shipmentItem?->getQuantity() ?? 0.0));

if ($addedQuantity > ($systemItem?->getQuantity() ?? 0.0))
{
    throw new \RuntimeException('Нераспределенного товара не хватает для увеличения отгрузки');
}

// Проверьте остаток до изменения количества: setQuantity() может сам изменить резерв
$transferredReserve = min($systemItem?->getReservedQuantity() ?? 0.0, $addedQuantity);
$missingQuantity = $newShipmentQuantity
    - ($shipmentItem?->getReservedQuantity() ?? 0.0)
    - $transferredReserve
;
$product = ProductTable::getList([
    'select' => [
        'QUANTITY',
        'QUANTITY_TRACE',
        'CAN_BUY_ZERO',
    ],
    'filter' => [
        '=ID' => $basketItem->getProductId(),
    ],
    'limit' => 1,
])
    ->fetch()
;

if (
    $missingQuantity > 0
    && $product
    && $product['QUANTITY_TRACE'] === 'Y'
    && $product['CAN_BUY_ZERO'] === 'N'
    && $missingQuantity > (float)$product['QUANTITY']
)
{
    // Без этой остановки tryReserve() может записать резерв больше остатка
    throw new \RuntimeException(sprintf(
        'Свободного остатка не хватает: нужно %F, доступно %F',
        $missingQuantity,
        (float)$product['QUANTITY']
    ));
}

$useStores = Configuration::useStoreControl();

// Шаг 1. Удалите строки складов, резерв вернется на склад по умолчанию
$storeCollection = $useStores ? $shipmentItem?->getShipmentItemStoreCollection() : null;
if ($storeCollection && $storeCollection->count() > 0)
{
    $itemReserve = $shipmentItem->getReservedQuantity();
    if ($itemReserve > 0 && $itemReserve < $shipmentItem->getQuantity())
    {
        // Удаление строки перенесет больше, чем зарезервировано
        throw new \RuntimeException('Позиция зарезервирована частично, сначала снимите резерв');
    }

    $reservedBefore = $basketItem->getReserveQuantityCollection()->getQuantity();

    foreach ($storeCollection as $shipmentItemStore)
    {
        $assertSuccess($shipmentItemStore->delete());
    }

    if ($basketItem->getReserveQuantityCollection()->getQuantity() < $reservedBefore)
    {
        throw new \RuntimeException('Не хватает свободного остатка для переноса резерва');
    }

    $assertSuccess($order->save());
    [$order, $shipment, $basketItem, $shipmentItem] = $loadItems();
}

// Шаг 2. Измените количество и зарезервируйте недостающее
$shipmentItem ??= $shipment->getShipmentItemCollection()->createItem($basketItem);
if (!$shipmentItem)
{
    throw new \RuntimeException('Не удалось создать позицию отгрузки');
}

$assertSuccess($shipmentItem->setQuantity($newShipmentQuantity));
$assertSuccess($shipmentItem->tryReserve());

if ($shipmentItem->getReservedQuantity() < $shipmentItem->getQuantity())
{
    echo sprintf(
        'Позиция %d не зарезервирована полностью, нужно %F, в резерве %F',
        $shipmentItem->getBasketId(),
        $shipmentItem->getQuantity(),
        $shipmentItem->getReservedQuantity()
    );
}

$assertSuccess($order->save());

// Шаг 3. Создайте строку склада, резерв перейдет на этот склад
if ($useStores)
{
    [$order, $shipment, $basketItem, $shipmentItem] = $loadItems();

    $shipmentItemStore = $shipmentItem
        ->getShipmentItemStoreCollection()
        ->createItem($basketItem)
    ;
    $assertSuccess($shipmentItemStore->setField('STORE_ID', $storeId));
    $assertSuccess($shipmentItemStore->setField('QUANTITY', $newShipmentQuantity));

    $reservedOnStore = $basketItem->getReserveQuantityCollection()->getQuantityByStoreId($storeId);
    if ($reservedOnStore < $shipmentItem->getReservedQuantity())
    {
        throw new \RuntimeException('Не хватает свободного остатка для переноса резерва на склад списания');
    }

    $assertSuccess($order->save());
}
```

Если пример остановился на третьем шаге, отгрузка уже сохранена с новым количеством, а резерв лежит на складе по умолчанию. Строки склада у позиции нет, поэтому задайте ее при списании.

Нельзя менять состав отгрузки после списания. Метод `ShipmentItemCollection::createItem()` вернет `null`, а метод `ShipmentItem::setQuantity()` — результат с ошибкой.

## Списать товар при отгрузке

Списание выполняется на уровне отгрузки. Установите поле `DEDUCTED` в `Y` и сохраните заказ.

Метод `setField('DEDUCTED', 'Y')` сразу проверяет возможность списания и возвращает ошибки провайдера товара. Сохранение заказа меняет складские остатки и отправляет событие `OnShipmentDeducted`. Событие отправляется при сохранении отгрузки, а не в момент изменения поля. Подробнее о событии — в статье [Статусы и события](./statuses-events.md).

При условии резервирования `ON_SHIP` метод `isReserved()` перед списанием вернет `false`, и это не ошибка. В этом режиме `tryReserve()` не создает резерв, а списание сразу уменьшает `QUANTITY` товара и `AMOUNT` склада. Поля `QUANTITY_RESERVED` не меняются.

Если позиции зарезервированы вручную через `ReserveQuantityCollection`, уберите из примера блок с `tryReserve()`. Метод `isReserved()` после ручного резерва возвращает `false`, и повторное резервирование может задвоить резерв. Подробнее — в разделе [Зарезервировать товар](#reserve).

При складском учете до списания создайте для такой позиции строки `ShipmentItemStore` на тех же складах и с тем же количеством, что в строках `ReserveQuantity`. Как заполнить склад, показано ниже в этом разделе. Если склад списания отличается от склада резерва, списание пройдет без ошибки, но строка резерва останется в заказе, а `QUANTITY_RESERVED` склада не уменьшится. То же может произойти, если склад не задан и провайдер выбрал его сам.

Если резервирование выключено по настройкам модулей, ручной резерв сразу уменьшает `QUANTITY` товара, а списание вычитает количество второй раз. В таком режиме резервируйте только через `Shipment::tryReserve()`, как описано в разделе [Модуль Торговый каталог](#catalog-settings).

**Пример.**

```php
if ($shipment->isEmpty())
{
    throw new \RuntimeException('Нельзя списать пустую отгрузку');
}

// При условии резервирования ON_SHIP вызов tryReserve() ничего не меняет, товар спишется без резерва
if (!$shipment->isReserved())
{
    // При частичном резерве до вызова tryReserve() сравните недостающее количество со свободным остатком,
    // как в разделе «Изменить резерв при изменении отгрузки»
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

Если включен складской учет, списание зависит от склада. Склады списания хранит коллекция `ShipmentItemStore` позиции отгрузки. Когда ее заполнять, зависит от резерва:

-  позиция еще не зарезервирована — задайте склады до резервирования и списания,

-  позиция уже зарезервирована, например при условии `ON_CREATE` — задайте склады и установите `DEDUCTED = 'Y'` в одном сохранении заказа. Если заказ новый и еще не сохранен, сначала сохраните его и загрузите заново. Иначе резерв на складе посчитается дважды.

Заполнение склада у зарезервированной позиции переносит резерв со склада по умолчанию на указанный. Для товаров с `QUANTITY_TRACE = 'Y'` и `CAN_BUY_ZERO = 'N'` нужен свободный остаток `QUANTITY` не меньше переносимого количества. Если его не хватает, резерв снимется со старого склада и не появится на новом, но `setField()` ошибку не вернет, а `isReserved()` вернет `true`. При списании в том же сохранении остатки сходятся. Если списание будет позже, до сохранения сверьте `ReserveQuantityCollection::getQuantityByStoreId($storeId)` с количеством в строке. При расхождении не сохраняйте заказ.

Метод `ShipmentItem::getShipmentItemStoreCollection()` возвращает коллекцию или `null`, если позиция не резервируется.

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

Пример заполняет склад, только если строк еще нет. Существующие строки он не меняет, для них используйте раздел [Изменить резерв при изменении отгрузки](#change-reserve).

После изменения строк склада сохраните заказ методом `Order::save()`. Коллекцию складов отдельно не сохраняйте.

Сумма количеств по складам должна быть равна количеству позиции отгрузки. Если сумма больше, `ShipmentItemStore::setField('QUANTITY', ...)` вернет ошибку `SALE_SHIPMENT_ITEM_STORE_QUANTITY_LARGER_ALLOWED`. Если сумма меньше, ошибки не будет, но спишется только количество, указанное по складам.

Если метод `BasketItem::isSupportedMarkingCode()` вернул `true`, создайте отдельную строку `ShipmentItemStore` на каждую единицу товара. В строке `QUANTITY` равно `1`, код маркировки хранится в поле `MARKING_CODE`. Это нужно и при выключенном складском учете. В этом случае передайте в `STORE_ID` значение `0`, его возвращает `Configuration::getDefaultStoreId()`. С другим складом резерв для списания не найдется, и `QUANTITY` товара уменьшится второй раз. Если строк меньше, чем единиц товара, или код пустой, `setField('DEDUCTED', 'Y')` вернет ошибку. Строки складов и поле `DEDUCTED` сохраняйте вместе, одним вызовом `Order::save()`.

При включенном складском учете сначала снимите резерв отгрузки. Если у зарезервированной позиции несколько строк одного склада, списание уменьшит резерв не полностью: часть останется в заказе и в поле `QUANTITY_RESERVED` склада. Ошибки при этом не будет. Разделите операцию на два сохранения:

1. Снимите резерв методом `Shipment::tryUnreserve()`, сохраните заказ и загрузите его заново. Без сохранения снятый резерв не вернется в поле `QUANTITY` товара, и списание может завершиться ошибкой `SALE_PROVIDER_SHIPMENT_QUANTITY_NOT_ENOUGH`.

2. Создайте строки складов и установите `DEDUCTED = 'Y'`. Не вызывайте перед этим `tryReserve()`: товар спишется без резерва.

Между двумя сохранениями товар может занять другой заказ. Если списание вернуло ошибку, резерв уже снят. Загрузите заказ заново и зарезервируйте товар методом `tryReserve()`.

Пример рассчитан на отгрузку с одной позицией, у которой еще нет строк складов. Если позиций несколько, до списания задайте склады и для остальных.

**Пример.**

```php
use Bitrix\Sale\Configuration;
use Bitrix\Sale\Order;
use Bitrix\Sale\Result;

// $orderId — идентификатор заказа
// $shipmentId — идентификатор несистемной отгрузки
// $basketId — идентификатор позиции корзины с маркируемым товаром
// $storeId — склад списания, при выключенном складском учете 0
// $markingCodes — коды маркировки по числу единиц товара

$assertSuccess = static function (Result $result): void
{
    $messages = array_merge($result->getErrorMessages(), $result->getWarningMessages());
    if ($messages)
    {
        throw new \RuntimeException(implode('; ', $messages));
    }
};

$loadItems = static function () use ($orderId, $shipmentId, $basketId): array
{
    $order = Order::load($orderId);
    $shipment = $order?->getShipmentCollection()->getItemById($shipmentId);
    $basketItem = $order?->getBasket()->getItemById($basketId);

    if (!$shipment || !$basketItem)
    {
        throw new \RuntimeException('Заказ, отгрузка или позиция корзины не найдены');
    }

    $shipmentItem = $shipment
        ->getShipmentItemCollection()
        ->getItemByBasketCode($basketItem->getBasketCode())
    ;
    if (!$shipmentItem)
    {
        throw new \RuntimeException('Позиции нет в отгрузке');
    }

    return [$order, $shipment, $shipmentItem];
};

[$order, $shipment, $shipmentItem] = $loadItems();

if ($shipment->isSystem() || $shipment->isShipped())
{
    throw new \RuntimeException('Системную или уже списанную отгрузку списать нельзя');
}

// Проверьте данные до снятия резерва
$storeCollection = $shipmentItem->getShipmentItemStoreCollection();
if (!$storeCollection || $storeCollection->count() > 0)
{
    throw new \RuntimeException('Позиция не поддерживает склады, или строки складов уже созданы');
}

if (count($markingCodes) !== (int)$shipmentItem->getQuantity())
{
    throw new \RuntimeException('Число кодов маркировки не равно количеству в отгрузке');
}

// Шаг 1. Снимите резерв и сохраните заказ, чтобы резерв вернулся в остаток
if (Configuration::useStoreControl())
{
    $assertSuccess($shipment->tryUnreserve());
    $assertSuccess($order->save());
    [$order, $shipment, $shipmentItem] = $loadItems();
}

// Шаг 2. Создайте строку на каждую единицу товара и спишите отгрузку
$storeCollection = $shipmentItem->getShipmentItemStoreCollection();
foreach ($markingCodes as $markingCode)
{
    $shipmentItemStore = $storeCollection->createItem($shipmentItem->getBasketItem());

    $assertSuccess($shipmentItemStore->setField('STORE_ID', $storeId));
    $assertSuccess($shipmentItemStore->setField('QUANTITY', 1));
    $assertSuccess($shipmentItemStore->setField('MARKING_CODE', $markingCode));
}

$assertSuccess($shipment->setField('DEDUCTED', 'Y'));
$assertSuccess($order->save());
```

Если склады позиции отгрузки не заданы, провайдер выбирает склад сам. Автоматический выбор работает, только когда остаток `AMOUNT` больше нуля есть ровно на одном складе. Если остаток есть на нескольких складах, провайдер вернет ошибку с кодом `DEDUCTION_STORE_ERROR1`. Такая же ошибка будет, если в каталоге несколько активных складов и ни на одном нет остатка.

Склад самовывоза задает метод `Shipment::setStoreId()`. Значение хранится в дополнительных услугах доставки и на склад списания не влияет.

Списание меняет остатки через провайдер товара во время `Order::save()`, до записи самого заказа. При складском учете провайдер обновляет поля `AMOUNT` и `QUANTITY_RESERVED` через ORM-класс `StoreProductTable`.

## Снять резерв {#unreserve}

Для снятия резерва в отгрузке используйте метод `Shipment::tryUnreserve()`. Метод снимает резерв по позициям отгрузки через провайдер товара.

Метод пропускает позиции, у которых резерв меньше единицы. У весового товара с резервом `0.5` снятие резерва на уровне отгрузки не выполнится. Такой резерв снимайте через позицию отгрузки, метод `ShipmentItem::tryUnreserve()`. Он снимает резерв строки и обновляет `RESERVED_QUANTITY` позиции отгрузки.

При складском учете `ShipmentItem::tryUnreserve()` уменьшает `QUANTITY_RESERVED` склада по умолчанию, даже если резерв лежит на другом складе. Строка резерва удалится, а товар на своем складе останется зарезервированным. Используйте метод, только если складской учет выключен или весь резерв позиции находится на складе по умолчанию. Резерв на другом складе снимайте через строку `ReserveQuantity`, метод `delete()`.

```php
// $shipmentItem — позиция отгрузки с резервом 0.5.
// Складской учет выключен, или весь резерв лежит на складе по умолчанию

$result = $shipmentItem->tryUnreserve();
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

Метод `BasketReservationService::getAvailableCountForBasketItem($basketId, $storeId)` возвращает доступное к списанию количество для позиции корзины и склада с учетом истории резервов. Возвращаемое значение — число с плавающей точкой `float`. Если позиции корзины с таким идентификатором нет или на складе нет записи остатка товара, метод возвращает `0.0`.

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

Для проверки нескольких позиций заказа используйте `getAvailableCountForOrder($orderId)`. Метод возвращает массив вида `[basketId => [storeId => количество]]`, где `basketId` — идентификатор позиции корзины, `storeId` — идентификатор склада.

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

Поля `QUANTITY_TRACE` и `CAN_BUY_ZERO` влияют на проверку доступного количества. Если количественный учет включен и покупка при нулевом остатке запрещена, провайдер не должен списывать больше доступного количества. Значение `D` в этих полях означает, что используется настройка модуля `catalog`. При чтении через `ProductTable` значение `D` уже заменено значением настройки, поэтому сравнение с `'Y'` верно. Подробнее о значении `D` — в разделе [Разрешить отрицательный остаток](../catalog/availability-prices-subscription.md#negative-amount).

## Очистить устаревшие резервы

Класс `Bitrix\Sale\Helpers\ReservedProductCleaner` снимает просроченные резервы порциями по 100 записей. Он выбирает строки резерва с положительным количеством и датой окончания `DATE_RESERVE_END` не позже текущей даты, но только для неоплаченных и неотмененных заказов.

При сохранении система заполняет дату окончания резерва у новой строки. Для расчета она берет период из `Configuration::getProductReserveClearPeriod()` и добавляет его к текущей дате.

Обычно очистку запускает механизм пошаговых задач продукта. Если нужно выполнить ее в своем служебном сценарии, используйте метод `execute()`. Метод снимает резервы всех подходящих заказов, а не только вашего, поэтому на рабочих данных запускайте его только в том случае, когда очистка нужна всем заказам.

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

Нехватку остатка при записи резерва `Order::save()` может не вернуть ни ошибкой, ни предупреждением. Например, товар занял другой заказ между вызовами `tryReserve()` и `save()`. После сохранения сверьте резерв с остатками.

Пометку `MARKED = 'Y'` отгрузке ставят `setField('DEDUCTED', 'Y')` и автоматическое резервирование при изменении поля отгрузки. Они передают предупреждения провайдера в заказ и помечают отгрузку. Прямой вызов `tryReserve()` или `tryUnreserve()` только возвращает результат, пометку ставит код интеграции. Текст последнего предупреждения сохраняется в поле `REASON_MARKED` заказа. Добавьте этот текст в лог интеграции и покажите менеджеру причину проблемы.

## Проверить результат списания

Модуль `sale` хранит состояние заказа, отгрузки и резерва в контексте продажи. Модуль `catalog` хранит данные о товарах, складах и остатках.

Если интеграция должна сверить результат операции, сравните состояние заказа и складские остатки:

-  у отгрузки `DEDUCTED` равно `Y` после сохранения списания,

-  у позиции отгрузки `RESERVED_QUANTITY` соответствует ожидаемому резерву до списания,

-  в `StoreProductTable` уменьшился `AMOUNT`, если складской учет включен. Поле `QUANTITY_RESERVED` уменьшается, только если товар был зарезервирован,

-  в `ProductTable` изменился `QUANTITY_RESERVED` после списания зарезервированного товара. Поле `QUANTITY` уменьшается, только если резерва не хватило или его не было.

Для резервирования и списания изменяйте объекты заказа через методы объектной модели и сохраняйте весь заказ. После сохранения проверяйте результат операции, состояние отгрузки и остатки товара.
