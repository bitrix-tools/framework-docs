---
title: Доступность, цены и подписка
description: 'Доступность, цены и подписка. Модуль Торговый каталог Bitrix: остатки, цены, доступность товаров и подписки на появление.'
---

Модуль Торговый каталог управляет товарными параметрами: остатками, доступностью, ценами и подписками.

Система рассчитывает доступность товара по остатку и настройкам учета. При добавлении товара в корзину провайдер модуля Торговый каталог дополнительно проверяет активность элемента, даты публикации и права пользователя на типы цен.

В примерах кода статьи используются три типа идентификаторов:

-  `$productId` — идентификатор простого товара или родительской карточки,

-  `$offerId` — идентификатор торгового предложения. Как получить предложения товара, описано в разделе [Получить торговые предложения товара](./products-and-offers.md#get-product-offers),

-  `$basePriceTypeId` — идентификатор базового типа цены. Как его получить, описано в разделе [Получить базовый тип цены](./catalog-settings.md#base-price-type).

Каждое торговое предложение хранит остаток, доступность, правила покупки и цены в своей записи. Чтобы изменить один вариант товара, передавайте его `$offerId`. Изменение родительской карточки через `$productId` не меняет остатки и цены предложений: обновляйте каждое предложение отдельно.

Перед вызовом методов из статьи подключите модуль `catalog`:

```php
if (!\Bitrix\Main\Loader::includeModule('catalog'))
{
    throw new \RuntimeException('Модуль catalog не установлен');
}
```

## Доступность и остатки

Остатки определяют количество единиц товара для заказа. Доступность влияет на отображение кнопки В корзину на сайте.

### Обновить остаток и доступность {#update-stock-availability}

Если в настройках магазина отключен складской учет, обновляйте остатки товаров с помощью `\Bitrix\Catalog\Model\Product::update`. Проверить режим в коде можно методом `\Bitrix\Catalog\Config\State::isUsedInventoryManagement()`: он возвращает `true`, если складской учет включен. Метод `update()` принимает идентификатор товара или предложения и массив с полями:

-  `QUANTITY` — общий остаток товара, число,

-  `QUANTITY_TRACE` — вести количественный учет: `Y`, `N` или `D`,

-  `CAN_BUY_ZERO` — разрешить покупку при нулевом остатке: `Y`, `N` или `D`.

У элемента инфоблока уже должна быть товарная запись. Если ее нет, `update()` вернет успешный результат, но ничего не сохранит. Как создать запись методом `Product::add()`, описано в разделе [Создать товар](./products-and-offers.md#create-product).

Значение `D` берет правило из настроек модуля `catalog`: для `QUANTITY_TRACE` — из опции `default_quantity_trace`, для `CAN_BUY_ZERO` — из `default_can_buy_zero`. Подробнее — в разделе [Разрешить отрицательный остаток](#negative-amount).

{% note warning "" %}

Если складской учет включен, остатки меняют проведенными складскими документами: приходом, списанием, перемещением. Сценарии описаны в статье [Складской учет](./inventory-management.md#update-stock-document). `Product::update()` не проверяет режим складского учета: метод запишет `QUANTITY`, но остатки на складах не изменит, и общий остаток разойдется со складскими. Не используйте его для движения товара по складам.

{% endnote %}

```php
use Bitrix\Catalog\Config\State;

if (State::isUsedInventoryManagement())
{
    throw new \RuntimeException('Складской учет включен: меняйте остаток складским документом');
}

$result = \Bitrix\Catalog\Model\Product::update($productId, [
    'QUANTITY'       => 20,
    'QUANTITY_TRACE' => 'Y',
    'CAN_BUY_ZERO'   => 'N',
]);

if (!$result->isSuccess())
{
    throw new \RuntimeException(implode('; ', $result->getErrorMessages()));
}
```

Метод возвращает объект [`\Bitrix\Main\Result`](../../api-reference/main/result/index.md). Если в массиве есть `TYPE`, `QUANTITY`, `QUANTITY_TRACE` или `CAN_BUY_ZERO`, метод сам пересчитывает флаг доступности `AVAILABLE`.

Правила расчета доступности:

-  простой товар становится недоступным, если включен учет остатка, запрещена покупка при нуле и количество меньше или равно нулю. Значение `D` в `QUANTITY_TRACE` и `CAN_BUY_ZERO` метод заменяет значением из настроек модуля,

-  предложение становится недоступным по тем же условиям, но по своим полям `QUANTITY`, `QUANTITY_TRACE` и `CAN_BUY_ZERO`,

-  товар с предложениями доступен, если у него есть хотя бы одно активное доступное предложение. Неактивные предложения не учитываются. Исключение описано в разделе [Работать с торговыми предложениями](#offers-stock),

-  [услуга](./products-and-offers.md#create-service) при передаче `QUANTITY` становится доступной, если количество больше нуля, и недоступной в остальных случаях. Поля `QUANTITY_TRACE` и `CAN_BUY_ZERO` на нее не влияют.

{% note warning "" %}

Флаг доступности не гарантирует покупку. Родительский товар с торговыми предложениями нельзя добавить в корзину напрямую, даже если `AVAILABLE = 'Y'`: покупатель выбирает предложение. Исключение — режим с опцией `show_catalog_tab_with_offers`, подробнее — в разделе [Работать с торговыми предложениями](#offers-stock). Провайдер корзины модуля Торговый каталог проверяет активность элемента, даты публикации, права пользователя и доступность цен для текущей группы.

{% endnote %}

#### Работать с торговыми предложениями {#offers-stock}

Товары с торговыми предложениями хранят остаток и доступность на уровне каждого варианта. Используйте `$offerId` вместо `$productId`. Перед обновлением проверьте режим складского учета, как в разделе [Обновить остаток и доступность](#update-stock-availability).

```php
$result = \Bitrix\Catalog\Model\Product::update($offerId, [
    'QUANTITY'       => 7,
    'QUANTITY_TRACE' => 'Y',
    'CAN_BUY_ZERO'   => 'N',
]);

if (!$result->isSuccess())
{
    throw new \RuntimeException(implode('; ', $result->getErrorMessages()));
}
```

Метод возвращает объект результата. После успешного вызова обновляются поля предложения и пересчитывается доступность родительского товара. Исключение — режим, в котором включена опция `show_catalog_tab_with_offers` модуля `catalog`: в нем доступность родительского товара считается по его собственным полям, а не по предложениям.

### Разрешить отрицательный остаток {#negative-amount}

Отрицательный остаток нужен, когда товар можно продать до фактического поступления на склад. Например, для предзаказа или продажи под будущую поставку. В этом сценарии остаток товара может стать меньше нуля. Если правило из настроек модуля не подходит, задайте правила покупки для товара явно.

За продажу при недостатке остатка отвечают три поля товарной записи:

-  `QUANTITY_TRACE` — учитывать количество товара при продаже: `Y`, `N` или `D`,

-  `CAN_BUY_ZERO` — разрешить покупку при нулевом остатке: `Y`, `N` или `D`,

-  `NEGATIVE_AMOUNT_TRACE` — разрешить отрицательный остаток: `Y`, `N` или `D`.

Значение `D` означает, что товар берет правило из настроек модуля Торговый каталог. Для `NEGATIVE_AMOUNT_TRACE` это опция `allow_negative_amount`. Если нужно зафиксировать поведение для конкретного товара, задайте в `QUANTITY_TRACE` и `CAN_BUY_ZERO` значение `Y` или `N` явно.

Полем `NEGATIVE_AMOUNT_TRACE` управляет `CAN_BUY_ZERO`. Методы `Product::add()` и `Product::update()` всегда отбрасывают переданное значение `NEGATIVE_AMOUNT_TRACE` без ошибки и записывают в это поле значение `CAN_BUY_ZERO`. Если передать в `update()` только `NEGATIVE_AMOUNT_TRACE`, метод вернет успешный результат, но поле не изменится.

Чтобы товар можно было купить при нуле и увести остаток в минус, включите учет количества и разрешите покупку при нулевом остатке: `CAN_BUY_ZERO = 'Y'` разрешит и отрицательный остаток.

```php
$result = \Bitrix\Catalog\Model\Product::update($productId, [
    'QUANTITY_TRACE' => 'Y',
    'CAN_BUY_ZERO'   => 'Y', // метод запишет 'Y' и в NEGATIVE_AMOUNT_TRACE
]);

if (!$result->isSuccess())
{
    throw new \RuntimeException(implode('; ', $result->getErrorMessages()));
}
```

Для товара с торговыми предложениями передавайте в метод идентификатор предложения `$offerId`. Настройки родительской карточки на предложения не переносятся: покупку варианта определяют поля самого предложения.

### Проверить доступность товара {#check-product-availability}

Чтобы получить актуальное состояние товара перед выводом на странице или перед расчетами, используйте `\Bitrix\Catalog\ProductTable::getList()`. В метод передайте:

-  `select` — какие поля вернуть, например, `ID`, `AVAILABLE`, `QUANTITY`, `SUBSCRIBE`,

-  `filter` — фильтр по товару: `=ID => $productId`,

-  `limit` — значение `1` для ограничения выборки одной записью.

```php
$productRow = \Bitrix\Catalog\ProductTable::getList([
    'select' => ['ID', 'AVAILABLE', 'QUANTITY', 'SUBSCRIBE'],
    'filter' => ['=ID' => $productId],
    'limit' => 1,
])->fetch();

if (!$productRow)
{
    throw new \RuntimeException('Товар не найден');
}
```

Метод возвращает массив с полями товара:

-  `AVAILABLE` — показывает текущую доступность: `Y` или `N`,

-  `QUANTITY` — хранит актуальный остаток,

-  `SUBSCRIBE` — разрешена ли подписка на поступление: `Y` или `N`. Если у товара сохранено значение `D`, метод вернет вместо него значение из настройки модуля. Исходное значение хранит поле `SUBSCRIBE_ORIG`. Подробнее — в разделе [Когда подписка разрешена](#subscribe-permission).

## Цены

Цены товаров хранятся в отдельной таблице и привязаны к типу цены. Один товар может содержать розничную, оптовую и валютную цены одновременно.

Если у товара есть торговые предложения, цены хранятся у предложений. В примерах раздела передавайте `$offerId` вместо `$productId`.

{% note warning "" %}

Не используйте `PRICE_SCALE` как исходную цену товара. При добавлении и изменении цены передавайте `PRICE` и `CURRENCY` через API каталога. Система пересчитает `PRICE_SCALE` по валюте и текущему курсу. При изменении базового курса валюты `PRICE_SCALE` обновляет обработчик модуля, подробнее — в статье [Схема работы торгового каталога и основные объекты](./architecture.md).

{% endnote %}

### Получить цены товара {#get-product-prices}

Чтобы получить все цены товара, вызовите `\Bitrix\Catalog\PriceTable::getList()`. В метод передайте:

-  `select` — список полей цены,

-  `filter` — фильтр по товару: `=PRODUCT_ID => $productId`,

-  `order` — сортировка, например, по `CATALOG_GROUP_ID`.

```php
$prices = \Bitrix\Catalog\PriceTable::getList([
    'select' => [
        'ID',
        'PRODUCT_ID',
        'CATALOG_GROUP_ID',
        'PRICE',
        'CURRENCY',
    ],
    'filter' => [
        '=PRODUCT_ID' => $productId,
    ],
    'order' => [
        'CATALOG_GROUP_ID' => 'ASC',
    ],
])->fetchAll();
```

Метод `fetchAll()` возвращает массив строк. Каждая строка — цена одного типа для одного диапазона количества: тип, сумма и валюта. Если у товара [диапазонные цены](#create-quantity-prices), на один тип цены приходится несколько строк. Чтобы отличать их, добавьте в `select` поля `QUANTITY_FROM` и `QUANTITY_TO`.

### Изменить цену товара {#update-product-price}

Чтобы не создать дубли цены, сделайте проверку существующей записи. Найдите цену по паре `PRODUCT_ID` и `CATALOG_GROUP_ID` через `\Bitrix\Catalog\Model\Price::getList()`. Если запись существует, вызовите `\Bitrix\Catalog\Model\Price::update()`. Если нет — создайте новую через `\Bitrix\Catalog\Model\Price::add()`.

Схема подходит для цен без диапазонов. Если у типа цены есть [диапазоны количества](#create-quantity-prices), паре `PRODUCT_ID` и `CATALOG_GROUP_ID` соответствует несколько записей, и `fetch()` вернет только одну из них. В этом случае добавьте в фильтр `QUANTITY_FROM` и `QUANTITY_TO` нужного диапазона или обновите каждую найденную запись.

Параметры для методов:

-  `update()` — идентификатор записи цены `$price['ID']` и массив полей: `PRICE`, `CURRENCY`,

-  `add()` — массив полей: `PRODUCT_ID`, `CATALOG_GROUP_ID`, `PRICE`, `CURRENCY`.

```php
$price = \Bitrix\Catalog\Model\Price::getList([
    'select' => ['ID'],
    'filter' => [
        '=PRODUCT_ID' => $productId,
        '=CATALOG_GROUP_ID' => $basePriceTypeId,
    ],
])->fetch();

if ($price)
{
    $result = \Bitrix\Catalog\Model\Price::update((int)$price['ID'], [
        'PRICE'    => 1350.00,
        'CURRENCY' => 'RUB',
    ]);
}
else
{
    $result = \Bitrix\Catalog\Model\Price::add([
        'PRODUCT_ID'       => $productId,
        'CATALOG_GROUP_ID' => $basePriceTypeId,
        'PRICE'            => 1350.00,
        'CURRENCY'         => 'RUB',
    ]);
}

if (!$result->isSuccess())
{
    throw new \RuntimeException(implode('; ', $result->getErrorMessages()));
}
```

Метод `add()` или `update()` возвращает объект `Result`. Операция создает или обновляет цену для выбранной пары товара и типа цены. Идентификатор записи цены возвращает `$result->getId()`.

### Создать диапазонные цены {#create-quantity-prices}

Используйте диапазонные цены для оптовых продаж и акций, когда сумма зависит от количества. Каждый диапазон — отдельная запись в таблице цен.

Для каждого диапазона найдите существующую запись с теми же границами. Если она есть, обновите ее методом `\Bitrix\Catalog\Model\Price::update()`. Если нет, вызовите метод `\Bitrix\Catalog\Model\Price::add()` с параметрами:

-  `PRODUCT_ID` — идентификатор товара,

-  `CATALOG_GROUP_ID` — тип цены,

-  `PRICE` и `CURRENCY` — сумма и валюта цены,

-  `QUANTITY_FROM` и `QUANTITY_TO` — границы диапазона, целые числа больше нуля. `QUANTITY_FROM` не может быть больше `QUANTITY_TO`. `null` в `QUANTITY_FROM` означает диапазон без ограничения снизу, `null` в `QUANTITY_TO` — без ограничения сверху. Передавайте оба поля вместе. Если передать только одно, `Price::update()` вернет ошибку, а `Price::add()` создаст цену без второй границы.

```php
use Bitrix\Catalog\Model\Price;

$ranges = [
    ['QUANTITY_FROM' => 1, 'QUANTITY_TO' => 9, 'PRICE' => 1350.00],
    ['QUANTITY_FROM' => 10, 'QUANTITY_TO' => null, 'PRICE' => 1200.00],
];

// Собрать существующие цены этого типа. Ключ — границы диапазона, пустая граница превращается в 0
$existing = [];
$iterator = Price::getList([
    'select' => ['ID', 'QUANTITY_FROM', 'QUANTITY_TO'],
    'filter' => [
        '=PRODUCT_ID' => $productId,
        '=CATALOG_GROUP_ID' => $basePriceTypeId,
    ],
]);
while ($row = $iterator->fetch())
{
    $key = (int)$row['QUANTITY_FROM'] . '-' . (int)$row['QUANTITY_TO'];
    $existing[$key] = (int)$row['ID'];
}

foreach ($ranges as $range)
{
    $key = (int)$range['QUANTITY_FROM'] . '-' . (int)$range['QUANTITY_TO'];

    if (isset($existing[$key]))
    {
        $result = Price::update($existing[$key], [
            'PRICE'    => $range['PRICE'],
            'CURRENCY' => 'RUB',
        ]);
        unset($existing[$key]);
    }
    else
    {
        $result = Price::add([
            'PRODUCT_ID'       => $productId,
            'CATALOG_GROUP_ID' => $basePriceTypeId,
            'PRICE'            => $range['PRICE'],
            'CURRENCY'         => 'RUB',
            'QUANTITY_FROM'    => $range['QUANTITY_FROM'],
            'QUANTITY_TO'      => $range['QUANTITY_TO'],
        ]);
    }

    if (!$result->isSuccess())
    {
        throw new \RuntimeException(implode('; ', $result->getErrorMessages()));
    }
}
```

`Price::add()` не проверяет пересечение диапазонов одного типа цены: при пересечении для одного количества подойдет несколько записей. Цена без границ пересекается с любым диапазоном.

После выполнения примера в `$existing` остаются ID прежних цен этого типа, которых нет в `$ranges`, в том числе обычной цены без диапазона. Если их границы пересекаются с новыми диапазонами, удалите такие записи методом `\Bitrix\Catalog\Model\Price::delete()`, который принимает ID цены.

### Найти количество, для которого есть цена {#get-quantity-price}

Если у товара диапазонные цены, не для каждого количества найдется подходящий диапазон. Чтобы подобрать ближайшее количество, для которого цена есть, вызовите `CCatalogProduct::GetNearestQuantityPrice()`. Метод возвращает количество, а не цену. Цену для этого количества рассчитайте методом `GetOptimalPrice()`, см. раздел [Рассчитать итоговую цену со скидками](#final-price).

Параметры метода по порядку:

#|
|| Параметр | Тип | По умолчанию | Описание ||
|| `$productId` | `int` | — | ID товара. Обязательный параметр ||
|| `$quantity` | `int` или `float` | `1` | Количество, для которого нужен диапазон ||
|| `$userGroups` | `array` | `[]` | ID групп пользователя. Метод учитывает только цены типов, доступных этим группам. Группу `2` «Все пользователи» метод добавляет сам ||
|#

Метод возвращает число:

-  переданное количество, если оно попадает в один из диапазонов. Диапазон без `QUANTITY_TO` не ограничен сверху,

-  ближайшую границу диапазона, если не попадает: `QUANTITY_FROM` диапазона выше или `QUANTITY_TO` диапазона ниже — та, что ближе к переданному количеству. При равном расстоянии порядок выбора не определен.

Метод возвращает `false`, если ID товара или количество не больше нуля — ошибка с кодом `NO_PRODUCT_ID` или `NO_QUANTITY` доступна через `$APPLICATION->GetException()`, — а также если группам недоступен ни один тип цены, у товара нет цен доступных типов или `false` вернул обработчик события `OnGetNearestQuantityPrice` либо `OnGetNearestQuantityPriceResult`. Обработчик `OnGetNearestQuantityPrice` срабатывает до расчета: если он вернет не `true`, метод отдаст его значение как результат.

Пример подбирает количество для заказа 12 штук и рассчитывает цену для него на сайте `s1`:

```php
global $USER;

$userGroups = $USER->GetUserGroupArray();

$quantity = \CCatalogProduct::GetNearestQuantityPrice(
    $productId,
    12,
    $userGroups
);

if ($quantity !== false)
{
    $optimalPrice = \CCatalogProduct::GetOptimalPrice(
        $productId,
        $quantity,
        $userGroups,
        'N',
        [],
        's1'
    );
    // $optimalPrice может быть false, обработку см. в разделе «Рассчитать итоговую цену со скидками»
}
```

### Рассчитать итоговую цену со скидками {#final-price}

Чтобы получить финальную стоимость с учетом прав, персональных скидок и купонов, используйте `CCatalogProduct::GetOptimalPrice()`. Метод выбирает минимальную итоговую цену среди типов цен, доступных группам пользователя.

{% note info "" %}

Метод `CCatalogProduct::GetOptimalPrice()` относится к классическому API, но остается стандартным способом получить итоговую цену. Для создания и обновления цен используйте `\Bitrix\Catalog\Model\Price`. Для списка товаров вызывайте `GetOptimalPriceList()`, если скидки каталога включены. Ограничения и пример — в разделе [Неверная передача параметров в GetOptimalPriceList](./performance.md#optimal-price-list).

{% endnote %}

Параметры метода по порядку:

#|
|| Параметр | Тип | По умолчанию | Описание ||
|| `$productId` | `int` | — | ID товара. Обязательный параметр ||
|| `$quantity` | `int` или `float` | `1` | Количество товара. Метод выбирает цены, диапазон количества которых включает это значение ||
|| `$userGroups` | `array` | `[]` | ID групп пользователя. Группу `2` «Все пользователи» метод добавляет сам. Для текущего пользователя передайте `$USER->GetUserGroupArray()` ||
|| `$renewal` | `string` | `'N'` | `'Y'` — расчет продления подписки, `'N'` — обычная покупка ||
|| `$priceList` | `array` | `[]` | Строки цен для расчета с ключами `ID`, `CATALOG_GROUP_ID`, `PRICE`, `CURRENCY`, `PRICE_SCALE`, как в выборке из `PriceTable`. Метод считает только по переданным строкам и не проверяет в них диапазоны количества. Пустой массив — метод сам выбирает цены товара доступных типов для указанного количества ||
|| `$siteId` | `string` или `false` | `false` | Код сайта для выбора скидок. `false` — `SITE_ID` текущего запроса. В многосайтовом проекте и в агентах передавайте код сайта явно ||
|| `$discountCoupons` | `array` или `false` | `false` | Купоны для расчета. `false` — только купоны скидок каталога, которые добавил текущий пользователь. Массив — указанные купоны, пустой массив — расчет без купонов. Купоны правил корзины [передавайте массивом](./choose-catalog-api.md#pass-coupons) ||
|#

Пример рассчитывает цену одной единицы товара для текущего пользователя на сайте `s1`. Замените `s1` кодом своего сайта:

```php
global $USER, $APPLICATION;

$optimalPrice = \CCatalogProduct::GetOptimalPrice(
    $productId,
    1,
    $USER->GetUserGroupArray(),
    'N',
    [], // метод сам выберет цены товара
    's1'
);

if ($optimalPrice === false)
{
    $exception = $APPLICATION->GetException();
    // $exception равен null, если нет доступных цен или скидки не применились
}
else
{
    $finalPrice = $optimalPrice['RESULT_PRICE']['DISCOUNT_PRICE'];
    $currency = $optimalPrice['RESULT_PRICE']['CURRENCY'];
}
```

Метод возвращает массив. Итоговый расчет находится в ключе `RESULT_PRICE`:

#|
|| Ключ | Значение ||
|| `BASE_PRICE` | Цена до скидок, число ||
|| `DISCOUNT_PRICE` | Цена со скидками, число ||
|| `DISCOUNT` | Размер скидки, число ||
|| `PERCENT` | Скидка в процентах, число ||
|| `CURRENCY` | Валюта результата, строка с кодом, например `RUB` ||
|| `PRICE_TYPE_ID` | ID типа цены, который дал минимальную цену ||
|#

По умолчанию метод возвращает цены в базовой валюте, даже если цена товара записана в другой, и включает в них НДС. Цены в `RESULT_PRICE` уже округлены по [правилам типа цены](#round-price-rules). Вызывать `roundPrice()` еще раз не нужно.

Метод возвращает `false`, если:

-  входные данные неверны. Ошибка доступна через `$APPLICATION->GetException()` с кодом `NO_PRODUCT_ID`, если ID товара не больше нуля, `NO_QUANTITY`, если количество не больше нуля, и `NO_ELEMENT`, если элемент инфоблока не найден,

-  не определена валюта результата расчета. Ошибка в `GetException()` без кода,

-  группам пользователя недоступен ни один тип цены или у товара нет цен доступных типов. Ошибки в `GetException()` нет,

-  скидки к цене применить не удалось. Ошибки в `GetException()` нет,

-  `false` вернул обработчик события `OnGetOptimalPrice` или `OnGetOptimalPriceResult`. Обработчик `OnGetOptimalPrice` срабатывает до расчета и может заменить результат метода: значения `true` и `null` продолжают стандартный расчет.

### Округлить цену по правилам {#round-price-rules}

Типы цен содержат правила округления, например, до целых или до десятков. Используйте эти правила программно через `\Bitrix\Catalog\Product\Price::roundPrice`. В метод передайте:

-  `$priceType` — идентификатор типа цены, `int`,

-  `$price` — исходное значение цены, `float` или `int`,

-  `$currency` — код валюты, `string`. Метод принимает параметр, но правило округления выбирает только по типу цены и сумме.

Метод выбирает правило с наибольшей границей `PRICE`, которая меньше исходной цены, и округляет цену по его шагу и режиму. Если подходящего правила нет, цена меньше или равна нулю или ID типа цены не больше нуля, метод вернет исходное значение.

```php
$roundedPrice = \Bitrix\Catalog\Product\Price::roundPrice(
    $basePriceTypeId,
    1250.37,
    'RUB'
);
```

Для технического округления без привязки к настройкам типа цены используйте метод `roundValue()` с параметрами:

-  `$value` — значение для округления, `float` или `int`,

-  `$precision` — шаг округления, `float` или `int`. Значение меньше `1` округляет до дробной части, например `0.01` — до копеек. Значение `1` и больше округляет до целых с этим шагом, например `10` — до десятков. Если шаг меньше или равен нулю, метод вернет `0`,

-  `$type` — режим округления, константа `\Bitrix\Catalog\RoundingTable`: `ROUND_MATH` — по математическим правилам, `ROUND_UP` — вверх, `ROUND_DOWN` — вниз. С другим значением метод вернет исходное число без округления.

```php
$roundedValue = \Bitrix\Catalog\Product\Price::roundValue(
    555.9,
    1,
    \Bitrix\Catalog\RoundingTable::ROUND_DOWN
);
```

Чтобы получить текущие правила округления, вызовите `getRoundRules()` с идентификатором типа цены.

```php
$rules = \Bitrix\Catalog\Product\Price::getRoundRules($basePriceTypeId);
```

Методы `roundPrice()` и `roundValue()` возвращают число — `float` или `int`. Метод `getRoundRules()` возвращает список правил типа цены, отсортированный по убыванию `PRICE`. Если правил нет, вернется пустой массив. Каждое правило — массив с ключами:

-  `PRICE` — нижняя граница: правило применяется к ценам больше этого значения,

-  `ROUND_PRECISION` — шаг округления, как параметр `$precision` метода `roundValue()`,

-  `ROUND_TYPE` — режим округления, константа `RoundingTable::ROUND_*`,

-  `CATALOG_GROUP_ID` — ID типа цены.

## Подписка на поступление

С помощью подписок покупатели получают уведомления, когда отсутствующий товар снова появляется на складе.

### Когда подписка разрешена {#subscribe-permission}

Подписку разрешает поле `SUBSCRIBE` товара или предложения. Правило действует при создании подписки и когда `Product::update()` ставит уведомления в очередь:

-  `Y` — подписка разрешена,

-  `N` — подписка запрещена,

-  `D` — решает опция `default_subscribe` модуля `catalog`: `Y` разрешает подписку, `N` запрещает. Для значений `Y` и `N` в самом товаре опция не учитывается.

Как изменить поле, описано в разделе [Изменить товарные параметры](./products-and-offers.md#update-product-parameters).

### Подписать пользователя на наличие товара {#subscribe-product-availability}

Чтобы оформить подписку, создайте экземпляр `\Bitrix\Catalog\Product\SubscribeManager` и вызовите метод `addSubscribe()`. Поля `USER_CONTACT`, `ITEM_ID`, `SITE_ID` и `CONTACT_TYPE` обязательны, `USER_ID` — нет. Передайте массив с параметрами:

-  `USER_CONTACT` — контакт пользователя в формате типа контакта, для `CONTACT_TYPE_EMAIL` — email,

-  `ITEM_ID` — идентификатор товара или предложения,

-  `SITE_ID` — код сайта,

-  `CONTACT_TYPE` — тип контакта. Штатно модуль поддерживает только `\Bitrix\Catalog\SubscribeTable::CONTACT_TYPE_EMAIL`. Другие типы, например телефон, добавляют обработчиком события `onAddContactType` модуля `catalog`. Обработчик получает массив типов по ссылке и добавляет элемент с ключами `ID`, `NAME`, `RULE` — регулярное выражение для проверки контакта — и `HANDLER` — функция отправки. Тип без любого из ключей система отбросит,

-  `USER_ID` — идентификатор авторизованного пользователя. Для гостей поле не передавайте.

{% note warning "" %}

Метод не проверяет, существует ли товар: для несуществующего `ITEM_ID` он создаст подписку и вернет ее идентификатор. Если идентификатор пришел из запроса, сначала найдите товар, как в разделе [Проверить доступность товара](#check-product-availability). Идентификатор пользователя берите из текущей сессии, а не из запроса: иначе подписку можно оформить на чужую учетную запись.

{% endnote %}

```php
global $USER;

$fields = [
    'USER_CONTACT' => 'client@example.ru',
    'ITEM_ID'      => $productId,
    'SITE_ID'      => 's1',
    'CONTACT_TYPE' => \Bitrix\Catalog\SubscribeTable::CONTACT_TYPE_EMAIL,
];

if ($USER->IsAuthorized())
{
    $fields['USER_ID'] = (int)$USER->GetID();
}

$subscribeManager = new \Bitrix\Catalog\Product\SubscribeManager;

$subscribeId = $subscribeManager->addSubscribe($fields);

if (!$subscribeId)
{
    $error = current($subscribeManager->getErrors());
    $message = $error ? $error->getMessage() : 'Не удалось добавить подписку';

    throw new \RuntimeException($message);
}
```

Метод возвращает идентификатор созданной подписки или `false`. Метод вернет `false`, если:

-  не передано обязательное поле,

-  подписка для товара [запрещена](#subscribe-permission),

-  тип контакта не зарегистрирован или `USER_CONTACT` не соответствует его формату,

-  у товара уже есть подписка с тем же `USER_CONTACT` и пустой `DATE_TO`.

### Проверить существующую подписку {#check-subscription}

Перед созданием подписки можно проверить, есть ли у пользователя активная подписка на этот товар. Активной считается запись, у которой `DATE_TO` не заполнена или дата окончания еще не наступила.

```php
$subscribeRow = \Bitrix\Catalog\SubscribeTable::getList([
    'select' => ['ID', 'ITEM_ID', 'USER_CONTACT', 'DATE_TO', 'NEED_SENDING'],
    'filter' => [
        '=ITEM_ID' => $productId,
        '=USER_CONTACT' => 'client@example.ru',
        '=CONTACT_TYPE' => \Bitrix\Catalog\SubscribeTable::CONTACT_TYPE_EMAIL,
        [
            'LOGIC' => 'OR',
            '=DATE_TO' => false,
            '>DATE_TO' => new \Bitrix\Main\Type\DateTime(),
        ],
    ],
    'limit' => 1,
])->fetch();

if ($subscribeRow)
{
    $subscribeId = (int)$subscribeRow['ID'];
}
```

Условие `'=DATE_TO' => false` выбирает записи с пустой `DATE_TO`.

Метод `addSubscribe()` тоже проверяет дубли, но уже: только подписки с тем же `USER_CONTACT` и пустой `DATE_TO`. Подписку с датой окончания в будущем он дублем не считает, поэтому для полной проверки используйте запрос выше. Текст ошибки можно получить через `$subscribeManager->getErrors()`.

### Отключить или удалить подписку {#deactivate-delete-subscription}

Если подписку нужно временно остановить, используйте `deactivateSubscription()`. Метод принимает массив ID подписок, записывает в `DATE_TO` текущую дату, и подписка перестает считаться активной. В отличие от `deleteManySubscriptions()`, метод не проверяет доступ к подписке: проверьте права сами, если ID приходят от посетителя. Метод возвращает `true` или `false`, если обновить запись не удалось. Текст ошибки — в `$subscribeManager->getErrors()`.

```php
$subscribeManager = new \Bitrix\Catalog\Product\SubscribeManager;

if (!$subscribeManager->deactivateSubscription([$subscribeId]))
{
    $error = current($subscribeManager->getErrors());
    $message = $error ? $error->getMessage() : 'Не удалось отключить подписку';

    throw new \RuntimeException($message);
}
```

Чтобы возобновить подписку, вызовите `activateSubscription()` с массивом ID подписок. Метод очищает `DATE_TO`. Во втором параметре можно передать срок действия подписки в секундах. Доступ к подписке метод тоже не проверяет.

Если подписку нужно удалить, используйте `deleteManySubscriptions()`. Метод проверяет доступ к подписке: администратор может удалить любую запись, авторизованный пользователь — свою, а гость — запись, доступную по токену в сессии. Как получить токен, описано в разделе [Подтвердить контакт гостя](#guest-token). Параметры метода:

-  `$listSubscribeId` — массив ID подписок. Обязательный параметр,

-  `$itemId` — ID товара, по умолчанию `0`. Если передать, метод уберет товар из списка подписанных товаров текущего посетителя в сессии.

Метод возвращает `true` или `false`, если к одной из подписок нет доступа или удаление не удалось. Записи удаляются по одной до первой ошибки, поэтому при `false` часть подписок уже может быть удалена. Текст ошибки — в `$subscribeManager->getErrors()`.

```php
$subscribeManager = new \Bitrix\Catalog\Product\SubscribeManager;

if (!$subscribeManager->deleteManySubscriptions([$subscribeId], $productId))
{
    $error = current($subscribeManager->getErrors());
    $message = $error ? $error->getMessage() : 'Не удалось удалить подписку';

    throw new \RuntimeException($message);
}
```

#### Подтвердить контакт гостя {#guest-token}

Метод `addSubscribe()` не создает токен, поэтому сразу после подписки гость не сможет удалить ее методом `deleteManySubscriptions()`. Сначала гость подтверждает контакт.

1. Вызовите `runSubscriberIdentification()`. Метод создаст токен и отправит его на контакт гостя почтовым событием `CATALOG_PRODUCT_SUBSCRIBE_LIST_CONFIRM`.

   ```php
   $subscribeManager = new \Bitrix\Catalog\Product\SubscribeManager;

   $isSent = $subscribeManager->runSubscriberIdentification([
       'contactType' => \Bitrix\Catalog\SubscribeTable::CONTACT_TYPE_EMAIL,
       'userContact' => 'client@example.ru',
       'siteId'      => 's1',
   ]);
   ```

2. Когда гость введет токен из письма или перейдет по ссылке, вызовите `authorizeSubscriber()`. Метод проверит токен и запишет его в сессию. `$token` — значение, которое прислал гость.

   ```php
   $isAuthorized = $subscribeManager->authorizeSubscriber([
       'userContact'    => 'client@example.ru',
       'subscribeToken' => $token,
   ]);
   ```

Оба метода возвращают `true` или `false`, текст ошибки — в `$subscribeManager->getErrors()`. После успешной проверки гость может удалить подписки, оформленные на этот контакт.

#### Отписать по ссылке из письма {#unsubscribe-link}

Для ссылки отписки из письма используйте `unSubscribe()`. Токен этому методу не нужен. Передайте массив, все ключи обязательны:

-  `unSubscribe` — признак отписки, `'Y'`,

-  `userContact` — контакт подписчика,

-  `subscribeId` — ID подписки,

-  `productId` — ID товара.

Значения `subscribeId` и `productId` метод приводит к целому числу, поэтому их можно передать строками из параметров ссылки. Метод ищет подписку с этими `subscribeId`, `productId` и `userContact` и удаляет ее. Возвращает `true` или `false`, если не передан обязательный ключ или подписка не найдена. Текст ошибки — в `$subscribeManager->getErrors()`.

```php
$subscribeManager = new \Bitrix\Catalog\Product\SubscribeManager;

$unsubscribed = $subscribeManager->unSubscribe([
    'unSubscribe' => 'Y',
    'userContact' => 'client@example.ru',
    'subscribeId' => $subscribeId,
    'productId' => $productId,
]);

if (!$unsubscribed)
{
    $error = current($subscribeManager->getErrors());
    $message = $error ? $error->getMessage() : 'Не удалось отписать пользователя';

    throw new \RuntimeException($message);
}
```

### Отправить уведомления о поступлении {#send-notifications}

Когда `Product::update()` меняет доступность товара с `N` на `Y`, метод сам вызывает `runAgentToSendNotice()`: помечает активные подписки флагом `NEED_SENDING = 'Y'` и запускает агент отправки. Это происходит, только если подписка для товара [разрешена](#subscribe-permission). При смене доступности с `Y` на `N` метод так же вызывает `runAgentToSendRepeatedNotice()`.

Агент отправляет уведомление по подписке, если:

-  у товара сохранено значение `SUBSCRIBE`, отличное от `N`. Опцию `default_subscribe` агент не проверяет: при значении `D` он отправит уведомление, которое уже стоит в очереди, даже если опция равна `N`,

-  подписка активна: `DATE_TO` не заполнена или дата окончания больше текущей даты,

-  у подписки установлен `NEED_SENDING = 'Y'`,

-  для сайта подписки не отключена отправка товарных подписок в настройках модуля Интернет-магазин — опция `subscribe_prod` модуля `sale`.

Если нужно вручную поставить активные подписки товара в очередь отправки, вызовите `\Bitrix\Catalog\SubscribeTable::runAgentToSendNotice()` с ID товара. Метод возвращает `false`, если ID товара не больше нуля, иначе `true`.

```php
if (!\Bitrix\Catalog\SubscribeTable::runAgentToSendNotice($productId))
{
    throw new \RuntimeException('Не удалось поставить уведомления в очередь');
}
```

Метод устанавливает `NEED_SENDING = 'Y'` для активных подписок товара и добавляет агент `\Bitrix\Catalog\SubscribeTable::sendNotice()`. Агент отправляет письма пакетами, использует почтовое событие `CATALOG_PRODUCT_SUBSCRIBE_NOTIFY` и после обработки сбрасывает `NEED_SENDING` обратно в `N`.

Повторные уведомления ставит в очередь метод `\Bitrix\Catalog\SubscribeTable::runAgentToSendRepeatedNotice($productId)`. `Product::update()` вызывает его сам, когда товар становится недоступным; вручную вызывайте метод, если записываете доступность в таблицу напрямую. Для комплектов система вызывает его сама. Метод так же ставит `NEED_SENDING = 'Y'` активным подпискам товара, но добавляет агент `sendRepeatedNotice()`, который использует почтовое событие `CATALOG_PRODUCT_SUBSCRIBE_NOTIFY_REPEATED`. Метод возвращает `false`, если ID товара не больше нуля или опция `subscribe_repeated_notify` модуля `catalog` не равна `Y`, иначе `true`.

## Продолжить изучение

-  [Работа с товарами и торговыми предложениями](./products-and-offers.md)

-  [Базовые настройки каталога](./catalog-settings.md)

-  [Складской учет](./inventory-management.md)

-  [Комплекты, наборы и скидки](./bundles-sets-discounts.md)

-  [Как выбрать API торгового каталога](./choose-catalog-api.md)

-  [Производительность и частые ошибки](./performance.md)
