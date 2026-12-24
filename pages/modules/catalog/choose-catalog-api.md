---
title: Как выбрать API торгового каталога
description: 'Как выбрать API торгового каталога. Модуль Торговый каталог Bitrix: ORM, D7-модели и классическое API для товарных сценариев.'
---

В торговом каталоге API выбирают по задаче. Чтение, запись данных, карточка товара и складские операции работают через разные классы. Если перепутать их, цена не попадет в расчет. Остаток изменится без складского движения, элемент инфоблока не станет товаром, а события модуля не сработают.

Сначала определите, что меняется: карточка товара, товарные параметры, цена, складской остаток, скидка, купон, комплект, подписка или профиль обмена. Затем выберите, чем работать: ORM-таблицей, D7-моделью или классическим API. После записи проверьте данные через ORM-таблицу, например `\Bitrix\Catalog\ProductTable` или `\Bitrix\Catalog\PriceTable`.

Поля, связи и роли объектов описаны в статье [Схема работы торгового каталога и основные объекты](./architecture.md). В таблицах ниже для типовых задач указаны задача, основной метод и пояснение, почему подходит именно он.

{% note warning "" %}

Перед операциями с товарами подключите модули `iblock` и `catalog` через `\Bitrix\Main\Loader::includeModule()`. Для купонов, корзины, заказа и расчета скидок может понадобиться модуль `sale`.

{% endnote %}

## Как выбрать между ORM, D7-моделями и классическим API

Разделите задачу по ответственности. Чтение, запись и операции с внутренними правилами каталога решают разные группы классов.

**Читайте через ORM-таблицы D7.** Если нужно получить товары, цены, остатки, склады, типы цен или справочники, используйте классы вида `\Bitrix\Catalog\*Table`. Например, `\Bitrix\Catalog\ProductTable::getList()` или `\Bitrix\Catalog\PriceTable::getList()`. Эти классы подходят для выборок, фильтров, сортировки и проверки результата после записи.

**Записывайте товарные данные через D7-модели.** Если нужно создать, обновить или удалить товарные параметры, цену или НДС, используйте классы `\Bitrix\Catalog\Model\Product`, `\Bitrix\Catalog\Model\Price`, `\Bitrix\Catalog\Model\Vat`. Модели проверяют данные и возвращают объект результата. Он содержит ошибки валидации, которые можно обработать сразу.

Правило распространяется на товарные параметры, цены и НДС. Справочники единиц измерения, коэффициентов продажи и купонов ведут прямой записью через ORM-таблицы `\Bitrix\Catalog\MeasureTable`, `\Bitrix\Catalog\MeasureRatioTable` и `\Bitrix\Catalog\DiscountCouponTable`.

**Классическое API запускает правила каталога.** С помощью классических методов регистрируют каталог, связывают торговые предложения, проводят складские документы, создают комплекты, скидки и профили обмена. В таких задачах нужно создать связи, пересчитать состояние или провести документ.

Например, карточку товара создают через API инфоблоков, товарные параметры и цену оформляют отдельными методами каталога, а складское движение проводят документом.

Не заменяйте API прямой записью в таблицы. Прямая запись может обойти проверки, события и пересчет доступности.

## Товары и торговые предложения

Товар в каталоге состоит из карточки инфоблока и товарной записи. Карточка хранит контент, а товарная запись включает элемент в логику продажи: тип товара, остаток, доступность и другие параметры.

Для простого товара цена и остаток относятся к самому товару. Для товара с торговыми предложениями цена и остаток относятся к конкретному предложению. Родительская карточка хранит общее описание: например, название модели, изображения и свойства, общие для всех вариантов.

#|
|| Задача | Метод | Пояснение ||
|| [Создать инфоблок товаров](./products-and-offers.md#create-product-iblock) | `\CIBlock::Add()` | Инфоблок хранит карточки товаров: названия, коды, свойства, разделы и изображения ||
|| [Зарегистрировать инфоблок как каталог](./products-and-offers.md#register-product-iblock-as-catalog) | `\CCatalog::Add()` | Регистрация подключает к инфоблоку цены, остатки, типы товаров и связь с торговыми предложениями ||
|| [Шаг 1: создать карточку товара](./products-and-offers.md#create-product) | `\CIBlockElement::Add()` | Карточка товара остается элементом инфоблока, поэтому контентные поля создают через API инфоблоков ||
|| [Шаг 2: добавить товарные параметры](./products-and-offers.md#create-product) | `\Bitrix\Catalog\Model\Product::add()` | Без товарной записи элемент останется карточкой и не станет товаром каталога ||
|| [Создать родительский товар](./products-and-offers.md#create-main-product) | `\Bitrix\Catalog\Model\Product::add()` с типом `\Bitrix\Catalog\ProductTable::TYPE_SKU` | Родительская карточка хранит общее описание товара, а цена и остаток относятся к торговым предложениям ||
|| [Создать торговое предложение](./products-and-offers.md#create-offer) | `\Bitrix\Catalog\Model\Product::add()` с типом `\Bitrix\Catalog\ProductTable::TYPE_OFFER` | Торговое предложение хранит конкретный вариант товара, его цену и остаток ||
|| [Создать услугу](./products-and-offers.md#create-service) | `\Bitrix\Catalog\Model\Product::add()` с типом `\Bitrix\Catalog\ProductTable::TYPE_SERVICE` | Услуга продается как позиция каталога без складского остатка. Передайте `AVAILABLE` со значением `Y`, иначе услугу нельзя будет купить ||
|| [Получить товарные параметры](./availability-prices-subscription.md#check-product-availability) | `\Bitrix\Catalog\ProductTable::getList()` | ORM-таблица подходит для чтения типа товара, остатка и флага доступности без изменения данных ||
|| [Обновить товарные параметры](./products-and-offers.md#update-product-parameters) | `\Bitrix\Catalog\Model\Product::update()` | D7-модель меняет товарную запись и возвращает ошибки, если данные не прошли проверку ||
|| [Получить торговые предложения товара](./products-and-offers.md#get-product-offers) | `\CCatalogSKU::getOffersList()` | Метод учитывает связь родительского товара с инфоблоком предложений и группирует варианты по товару ||
|| [Получить предложения перед удалением товара](./products-and-offers.md#delete-product-with-offers) | `\CCatalogSKU::getOffersList()` | Метод возвращает варианты товара, чтобы проверить их перед удалением родительской карточки ||
|| [Удалить карточку товара или предложения](./products-and-offers.md#delete-product-with-offers) | `\CIBlockElement::Delete()` | Предложения удаляются вместе с родительским товаром. Отдельное удаление нужно, чтобы контролировать, какое предложение не удалилось ||
|#

`\CIBlock::Add()` и `\CIBlockElement::Add()` — методы экземпляра. Создайте объект `new \CIBlock()` или `new \CIBlockElement()` и вызовите метод у объекта, статический вызов завершится ошибкой.

Правило для торговых предложений: если у товара есть варианты, передавайте в `PRODUCT_ID` идентификатор предложения `$offerId`. Не используйте идентификатор родительского товара `$productId` для цены и остатка продаваемого варианта.

## Базовые настройки: типы цен, НДС и единицы измерения

Подготовьте базовые настройки до массового создания товаров. Тип цены определяет, кто видит цену и может купить товар. НДС влияет на расчет налога. Единица измерения и коэффициент продажи задают, в каких количествах товар можно заказать.

#|
|| Задача | Метод | Пояснение ||
|| [Получить базовый тип цены](./catalog-settings.md#base-price-type) | `\Bitrix\Catalog\GroupTable::getBasePriceType()` | Базовый тип цены нужен перед созданием первой цены товара ||
|| [Создать тип цены](./catalog-settings.md#create-price-type) | `\CCatalogGroup::Add()` | Классический метод сразу задает тип цены, языковые названия и права групп ||
|| [Проверить права на тип цены](./catalog-settings.md#check-price-type-access) | `\Bitrix\Catalog\GroupAccessTable::getList()` | Цена может существовать, но пользователь не увидит ее без прав на просмотр или покупку ||
|| [Создать ставку НДС](./catalog-settings.md#create-vat-rate) | `\Bitrix\Catalog\Model\Vat::add()` | D7-модель создает ставку с проверкой полей и возвращает ошибки в объекте результата ||
|| [Назначить НДС товару](./catalog-settings.md#assign-vat-to-product) | `\Bitrix\Catalog\Model\Product::update()` | НДС относится к товарной записи, поэтому его назначают через модель товара ||
|| [Создать единицу измерения](./catalog-settings.md#create-measure) | `\Bitrix\Catalog\MeasureTable::add()` | Единицы измерения хранятся в справочнике каталога и затем назначаются товарам ||
|| [Назначить единицу измерения товару](./catalog-settings.md#assign-measure-to-product) | `\Bitrix\Catalog\Model\Product::update()` | Поле `MEASURE` находится в товарной записи, поэтому его меняют через модель товара ||
|| [Добавить коэффициент продажи](./catalog-settings.md#set-measure-ratio) | `\Bitrix\Catalog\MeasureRatioTable::add()` | Метод создает шаг продажи для товара: например, покупать по одной штуке или упаковками ||
|| [Обновить коэффициент продажи](./catalog-settings.md#set-measure-ratio) | `\Bitrix\Catalog\MeasureRatioTable::update()` | Метод меняет существующий шаг продажи, если коэффициент для товара уже задан ||
|#

Если пользователь видит товар, но не видит цену или не может купить по ней, проверьте не только товар и остаток. Часто причина в правах на тип цены.

## Цены

Цена хранится отдельно от карточки товара и товарных параметров. Для одного товара можно хранить несколько цен: базовую, оптовую, цены в разных валютах и диапазонные цены для количества.

Перед обновлением цены найдите существующую запись по паре `PRODUCT_ID` и `CATALOG_GROUP_ID`. Правило подходит для цен без диапазонов. Если у типа цены настроены диапазоны количества, одной паре соответствует несколько записей. Для диапазонных цен ищите запись дополнительно по `QUANTITY_FROM` и `QUANTITY_TO`, как в разделе [Создать диапазонные цены](./availability-prices-subscription.md#create-quantity-prices). Если запись есть, обновите ее. Если записи нет, создайте новую. Такой порядок защищает от дублей цен.

Для поиска записи перед изменением используйте `\Bitrix\Catalog\Model\Price::getList()`. Метод возвращает объект модели с кешем изменений и методом `fetch()`, метода `fetchAll()` у него нет. Для обычных выборок цен берите `\Bitrix\Catalog\PriceTable::getList()`.

#|
|| Задача | Метод | Пояснение ||
|| [Добавить цену товару](./products-and-offers.md#add-price) | `\Bitrix\Catalog\Model\Price::add()` | Цена хранится отдельно от карточки и товарных параметров, поэтому ее создают отдельной моделью ||
|| [Получить цены товара](./availability-prices-subscription.md#get-product-prices) | `\Bitrix\Catalog\PriceTable::getList()` | ORM-таблица подходит для чтения всех цен товара по типам цен и валютам ||
|| [Найти существующую цену перед изменением](./availability-prices-subscription.md#update-product-price) | `\Bitrix\Catalog\Model\Price::getList()` | Метод ищет цену перед изменением, для диапазонных цен дополните фильтр полями `QUANTITY_FROM` и `QUANTITY_TO` ||
|| [Обновить существующую цену](./availability-prices-subscription.md#update-product-price) | `\Bitrix\Catalog\Model\Price::update()` | Метод меняет найденную запись цены по идентификатору `ID` и не создает вторую запись ||
|| [Создать цену, если записи нет](./availability-prices-subscription.md#update-product-price) | `\Bitrix\Catalog\Model\Price::add()` | Метод создает новую цену, если для товара и типа цены еще нет записи ||
|| [Создать диапазонную цену](./availability-prices-subscription.md#create-quantity-prices) | `\Bitrix\Catalog\Model\Price::add()` с `QUANTITY_FROM` и `QUANTITY_TO` | Диапазонная цена нужна, когда стоимость зависит от количества товара ||
|| [Найти количество, для которого есть цена](./availability-prices-subscription.md#get-quantity-price) | `\CCatalogProduct::GetNearestQuantityPrice()` | Метод возвращает ближайшее количество, для которого у товара есть диапазонная цена. Саму цену рассчитайте через `GetOptimalPrice()` ||
|| [Рассчитать итоговую цену](./availability-prices-subscription.md#final-price) | `\CCatalogProduct::GetOptimalPrice()` | Метод учитывает права пользователя, скидки, купоны, диапазонные цены и сайт. Купоны правил корзины передавайте [явно](#pass-coupons) ||
|| [Округлить цену по правилам типа цены](./availability-prices-subscription.md#round-price-rules) | `\Bitrix\Catalog\Product\Price::roundPrice()` | Метод применяет правила округления, настроенные для типа цены ||
|#

Не храните рабочую цену только в свойстве инфоблока. Корзина, заказ, скидки и права на типы цен работают с ценами каталога.

## Склады и остатки

Остаток можно менять двумя способами. Если складской учет выключен, общий остаток хранится в товарной записи. Если складской учет включен и товар реально движется между складами, работайте через складские документы.

#|
|| Задача | Метод | Пояснение ||
|| [Обновить общий остаток и доступность](./availability-prices-subscription.md#update-stock-availability) | `\Bitrix\Catalog\Model\Product::update()` | Подходит для общего остатка, если складской учет выключен и движение по складам не нужно фиксировать документом ||
|| [Создать склад](./inventory-management.md#create-store) | `\CCatalogStore::Add()` | Склад нужен до записи складских остатков и оформления складских документов ||
|| [Получить список складов](./inventory-management.md#get-stores) | `\Bitrix\Catalog\StoreTable::getList()` | ORM-таблица помогает выбрать склад для остатка, документа или проверки данных ||
|| [Создать поставщика](./inventory-management.md#create-contractor) | `\CCatalogContractor::add()` | Поставщик нужен для приходных документов и истории поступления товаров ||
|| [Добавить начальный остаток при первичной загрузке](./inventory-management.md#initial-stock-direct) | `\CCatalogStoreProduct::Add()` | Метод создает запись остатка на складе для стартовой загрузки. Поля `QUANTITY` и `AVAILABLE` товарной записи он не меняет ||
|| [Обновить начальный остаток при первичной загрузке](./inventory-management.md#initial-stock-direct) | `\CCatalogStoreProduct::UpdateFromForm()` | Метод обновляет запись остатка по паре товар и склад, а если записи нет, создает ее. Общий остаток товара не меняет ||
|| [Проверить остатки по складам](./inventory-management.md#check-store-stock) | `\Bitrix\Catalog\StoreProductTable::getList()` | Таблица показывает остатки конкретного товара или предложения по складам ||
|| [Создать складской документ](./inventory-management.md#update-stock-document) | `\CCatalogDocs::add()` | Документ сохраняет причину движения товара: приход, списание, перемещение или возврат ||
|| [Провести документ](./inventory-management.md#conduct-document) | `\CCatalogDocs::conductDocument()` | Только проведенный документ меняет складские остатки. Метод вернет `false`, если складской учет выключен или включен режим 1С ||
|| [Отменить проведение](./inventory-management.md#cancel-document) | `\CCatalogDocs::cancellationDocument()` | Отмена снимает влияние документа без удаления истории операции. Метод вернет `false`, если складской учет выключен или включен режим 1С ||
|#

При рабочем складском учете не меняйте остатки прямой записью для сценариев с движением товара. Складской документ сохраняет саму операцию и меняет остатки после проведения. Запись через `\CCatalogStoreProduct` меняет остаток только на складе.

## Комплекты и наборы

Комплект продается как составной товар. Набор хранит рекомендации или связанные товары. Оба сценария работают через `\CCatalogProductSet`, но используют разные типы: `TYPE_SET` для комплекта и `TYPE_GROUP` для набора.

#|
|| Задача | Метод | Пояснение ||
|| [Создать товар-комплект](./bundles-sets-discounts.md#create-product-set) | `\Bitrix\Catalog\Model\Product::add()` с типом `\Bitrix\Catalog\ProductTable::TYPE_PRODUCT` | Комплект сначала создают как простой товар. Не задавайте ему тип `\Bitrix\Catalog\ProductTable::TYPE_SET` вручную: для такого товара `\CCatalogProductSet::add()` вернет `false` ||
|| [Добавить состав комплекта](./bundles-sets-discounts.md#add-set-items) | `\CCatalogProductSet::add()` с `\CCatalogProductSet::TYPE_SET` | Метод сохраняет состав отдельно от карточки товара и сам меняет тип товара на `\Bitrix\Catalog\ProductTable::TYPE_SET`. Остаток, вес, доступность, единицу измерения и коэффициент продажи он перезаписывает ||
|| [Получить состав комплекта](./bundles-sets-discounts.md#get-set-items) | `\CCatalogProductSet::getAllSetsByProduct()` | Метод возвращает товары, которые входят в комплект ||
|| [Изменить состав комплекта](./bundles-sets-discounts.md#update-set-items) | `\CCatalogProductSet::update()` | Обновление заменяет состав на массив `ITEMS`, поэтому передавайте старые элементы заново, если они должны остаться. Без `ITEMS` метод вернет `false` ||
|| [Создать набор рекомендаций](./bundles-sets-discounts.md#recommendations-set) | `\CCatalogProductSet::add()` с `\CCatalogProductSet::TYPE_GROUP` | Тип `TYPE_GROUP` описывает рекомендованные товары, а не состав продаваемого комплекта ||
|| [Удалить комплект или набор](./bundles-sets-discounts.md#delete-set-or-group) | `\CCatalogProductSet::delete()` | Удаление убирает связь товаров из комплекта или набора. После удаления комплекта товар снова получает тип `\Bitrix\Catalog\ProductTable::TYPE_PRODUCT` ||
|#

Не путайте комплект и набор. Комплект участвует в продаже как составной товар, а набор описывает рекомендации.

{% note warning "" %}

Константы `TYPE_SET` у двух классов означают разное. `\Bitrix\Catalog\ProductTable::TYPE_SET` равна 2 и задает тип товара. `\CCatalogProductSet::TYPE_SET` равна 1 и задает тип связи в составе, а значение 2 у этого класса — это `TYPE_GROUP`.

{% endnote %}

## Скидки, купоны и подписки

Цена хранит исходную стоимость. Скидка каталога хранит правило изменения цены. Купон включает условие для скидки, а подписка помогает оформить уведомление о поступлении товара.

Участие скидок каталога в расчете зависит от настройки модуля `sale` «Использовать только правила корзины» (`use_sale_discount_only`). При чистой установке модуль записывает значение `Y`. В этом режиме в расчете участвуют правила корзины `\CSaleDiscount` с купонами `\Bitrix\Sale\Internals\DiscountCouponTable`, а скидки и купоны каталога из таблицы ниже в расчет не попадают. Значение `N` возвращает в расчет скидки каталога. Как выбрать механизм, описано в разделе [Выбрать механизм скидок](./bundles-sets-discounts.md#choose-discount-mechanism).

#|
|| Задача | Метод | Пояснение ||
|| [Создать скидку на товар](./bundles-sets-discounts.md#create-product-discount) | `\CCatalogDiscount::Add()` | Скидка хранит правило изменения цены каталога и участвует в расчете, если настройка `use_sale_discount_only` равна `N` ||
|| [Создать купон](./bundles-sets-discounts.md#create-coupon) | `\Bitrix\Catalog\DiscountCouponTable::add()` | Купон создают отдельной записью и связывают со скидкой через `DISCOUNT_ID` ||
|| [Включить купоны для скидки](./bundles-sets-discounts.md#create-coupon) | `\Bitrix\Catalog\DiscountTable::setUseCoupons()` | Флаг включает расчет скидки только по купону ||
|| [Добавить купон в расчет](./bundles-sets-discounts.md#add-coupon-to-calculation) | `\Bitrix\Sale\DiscountCouponsManager::add()` | Менеджер хранит купоны покупателя для расчета корзины и заказа. Как учесть купон в `\CCatalogProduct::GetOptimalPrice()`, описано [ниже](#pass-coupons) ||
|| [Получить список активных скидок](./bundles-sets-discounts.md#active-discounts) | `\CCatalogDiscount::GetDiscountByProduct()` | Метод показывает, какие скидки подходят товару, группам пользователя, типу цены и сайту. В режиме `Y` он может вернуть правила корзины ||
|| [Подписать пользователя на наличие товара](./availability-prices-subscription.md#subscribe-product-availability) | `\Bitrix\Catalog\Product\SubscribeManager::addSubscribe()` | Подписка привязана к товару или предложению и хранит контакт для уведомления о поступлении. Это метод экземпляра: вызывайте его у объекта `new \Bitrix\Catalog\Product\SubscribeManager()` ||
|#

Не рассчитывайте скидку вручную. `\CCatalogProduct::GetOptimalPrice()` учитывает группы пользователя, купоны, диапазонные цены и сайт.

### Передать купоны в расчет цены {#pass-coupons}

Купоны для `\CCatalogProduct::GetOptimalPrice()` задает седьмой параметр. Если его не передать, метод возьмет из менеджера только купоны скидок каталога.

-  При `use_sale_discount_only` со значением `N` купон скидки каталога достаточно добавить через `\Bitrix\Sale\DiscountCouponsManager::add()`.

-  При значении `Y` купон правила корзины передайте явно. Иначе метод вернет цену без скидки по купону и не сообщит об ошибке.

В примере `$productId` — товар, `$userGroups` — группы пользователя, `$siteId` — код сайта, `$couponCode` — купон правила корзины.

Для неактивного или просроченного купона правила корзины `add()` тоже возвращает `true`, но дает ему статус `STATUS_FREEZE`. Поэтому пример проверяет статус отдельно.

```php
use Bitrix\Main\Loader;
use Bitrix\Sale\DiscountCouponsManager;

if (!Loader::includeModule('catalog') || !Loader::includeModule('sale'))
{
    throw new \RuntimeException('Не удалось подключить модули catalog и sale');
}

if (!DiscountCouponsManager::add($couponCode))
{
    throw new \RuntimeException('Купон не найден');
}

$coupons = DiscountCouponsManager::get(true, ['COUPON' => $couponCode], true);
$coupon = is_array($coupons) ? reset($coupons) : false;

if (!$coupon || $coupon['STATUS'] === DiscountCouponsManager::STATUS_FREEZE)
{
    throw new \RuntimeException('Купон нельзя применить');
}

$optimalPrice = \CCatalogProduct::GetOptimalPrice(
    $productId,
    1,
    $userGroups,
    'N',
    [], // метод сам выберет цены товара
    $siteId,
    DiscountCouponsManager::get(false) // коды действующих купонов
);

if ($optimalPrice === false)
{
    throw new \RuntimeException('Для товара нет подходящей цены');
}

$finalPrice = $optimalPrice['RESULT_PRICE']['DISCOUNT_PRICE'];
```

Остальные ключи результата описаны в разделе [Рассчитать итоговую цену со скидками](./availability-prices-subscription.md#final-price).

## Импорт и экспорт

Импорт и экспорт работают через профили и PHP-шаблоны. Профиль отвечает за запуск, а шаблон выполняет обработку данных проекта.

#|
|| Задача | Метод | Пояснение ||
|| [Подготовить шаблон экспорта](./export-import.md#prepare-export-template) | PHP-шаблон экспорта | Шаблон описывает, какие данные выгружать и в каком формате ||
|| [Создать профиль экспорта](./export-import.md#create-export-profile) | `\CCatalogExport::Add()` | Профиль хранит настройки запуска экспорта и связывает их с шаблоном ||
|| [Запустить экспорт по профилю](./export-import.md#run-export-profile) | `\CCatalogExport::PreGenerateExport()` | Метод запускает профиль и подключает рабочий шаблон экспорта ||
|| [Получить список профилей экспорта](./export-import.md#get-export-profiles) | `\CCatalogExport::GetList()` | Метод возвращает профили экспорта для программной проверки настроек ||
|| [Получить профиль экспорта по идентификатору](./export-import.md#get-export-profile) | `\CCatalogExport::GetByID()` | Метод возвращает настройки одного профиля экспорта ||
|| [Обновить профиль экспорта](./export-import.md#update-delete-export-profile) | `\CCatalogExport::Update()` | Метод меняет настройки существующего профиля без ручной настройки в интерфейсе ||
|| [Подготовить шаблон импорта](./export-import.md#prepare-import-template) | PHP-шаблон импорта | Шаблон описывает, как файл или внешний источник обновляет карточки, товарные параметры и цены ||
|| [Создать профиль импорта](./export-import.md#create-import-profile) | `\CCatalogImport::Add()` | Профиль хранит настройки запуска импорта и связывает их с шаблоном ||
|| [Запустить импорт по профилю](./export-import.md#run-import-profile) | `\CCatalogImport::PreGenerateImport()` | Метод запускает профиль и подключает рабочий шаблон импорта ||
|| [Получить список профилей импорта](./export-import.md#manage-import-profiles) | `\CCatalogImport::GetList()` | Метод возвращает профили импорта для программной проверки настроек ||
|| [Получить профиль импорта по идентификатору](./export-import.md#manage-import-profiles) | `\CCatalogImport::GetByID()` | Метод возвращает настройки одного профиля импорта ||
|| [Обновить профиль импорта](./export-import.md#update-import-profile) | `\CCatalogImport::Update()` | Метод меняет настройки существующего профиля импорта ||
|#

{% note warning "" %}

Шаблон импорта или экспорта — это PHP-код проекта. Не передавайте в имя шаблона значения из запроса пользователя.

{% endnote %}

## Типичные ошибки в коде каталога

Большинство ошибок в API каталога возникает не из-за синтаксиса, а из-за неверного уровня API. Метод может выполниться без явной ошибки, но данные окажутся не там, где их ждут корзина, складской учет или расчет скидок.

#|
|| Ошибка | Почему возникает проблема | Как делать ||
|| Создать элемент инфоблока и не добавить товарные параметры | Элемент останется карточкой, но не станет товаром каталога | После создания карточки вызывайте `\Bitrix\Catalog\Model\Product::add()` ||
|| Добавить цену родительскому товару с торговыми предложениями | Покупатель выбирает предложение, а цена должна относиться к продаваемому варианту | Передавайте идентификатор предложения в `PRODUCT_ID` ||
|| Создать новую цену без проверки существующей | Для одной пары товар и тип цены может появиться дубль | Сначала ищите цену через `\Bitrix\Catalog\Model\Price::getList()`, для диапазонных цен учитывайте `QUANTITY_FROM` и `QUANTITY_TO` ||
|| Хранить рабочую цену в свойстве инфоблока | Корзина, заказы, скидки и права на типы цен читают цены каталога | Работайте с ценой через модель `\Bitrix\Catalog\Model\Price` ||
|| Менять складские остатки напрямую при рабочем складском учете | Система не сохранит движение товара в документе | Проводите изменение остатка через складской документ ||
|| Читать цены или остатки в цикле по списку товаров | Возникают лишние запросы к базе. На большом каталоге страница начнет работать медленнее | Соберите идентификаторы товаров в массив и сделайте одну выборку с фильтром по списку ||
|| Рассчитывать скидку вручную | Ручной расчет может пропустить права пользователя, купоны, диапазонные цены и настройки сайта | Используйте `\CCatalogProduct::GetOptimalPrice()` ||
|#

## Сводная таблица устаревших методов

Старые методы могут встречаться в проектах, которые давно используют модуль `catalog`. При поддержке такого кода сначала проверьте текущий сценарий и риски замены. Для нового кода, новых примеров и автоматической генерации используйте классы из колонки Актуальная замена.

Перед заменой учтите отличия новых методов от классических.

- `\CCatalogProduct::Add()` проверяет, есть ли товарная запись, и для существующего товара вызывает обновление. У `\Bitrix\Catalog\Model\Product::add()` такой проверки нет. Для существующего товара вызывайте `update()`.
- Классические методы возвращают `bool`, идентификатор или `false`. Например, `\CPrice::Add()` возвращает идентификатор созданной цены или `false`. Методы моделей возвращают объект результата. Проверка `if (!$priceId)` после замены ошибку не заметит, проверяйте `isSuccess()`.
- `\CCatalog::GetByIDExt()` дополняет результат `\CCatalogSKU::GetInfoByIBlock()` ключами `OFFERS_IBLOCK_ID`, `OFFERS_PROPERTY_ID` и `OFFERS`. Ключи `ID`, `NAME`, `LID` и `IBLOCK_TYPE_ID` он добавляет для всех типов каталога, кроме `\CCatalogSKU::TYPE_PRODUCT`. В `GetInfoByIBlock()` этих ключей нет.
- `\CPrice::Add()` подставляет `0`, если не передан `PRICE`, а пустую строку, `false` и число `0` в `QUANTITY_FROM` и `QUANTITY_TO` заменяет на `null`. `\Bitrix\Catalog\Model\Price::add()` без `PRICE` или с `0` в `QUANTITY_FROM` вернет ошибку. Для границы, которой нет, передавайте `null`.
- Второй аргумент `$recount` метода `\CPrice::Add()` в модели заменяет ключ `actions`: `\Bitrix\Catalog\Model\Price::add(['fields' => $fields, 'actions' => ['OLD_RECOUNT' => true]])`.
- `\CCatalogVat` принимает сортировку в поле `C_SORT`. `\Bitrix\Catalog\Model\Vat` ожидает `SORT`, а `C_SORT` отбрасывает без ошибки.
- `\CCatalogMeasure` проверяет уникальность `CODE`, снимает `IS_DEFAULT` у прежней единицы измерения и принимает `SYMBOL_RUS` вместо `SYMBOL`. `\Bitrix\Catalog\MeasureTable` этого не делает.
- `\CCatalogGroup::GetBaseGroup()` возвращает `false`, если базового типа цены нет. `\Bitrix\Catalog\GroupTable::getBasePriceType()` в этом случае возвращает `null`.

#|
|| Задача | Устаревшие методы | Актуальная замена ||
|| Создать товарные параметры | `\CCatalogProduct::Add()` | `\Bitrix\Catalog\Model\Product::add()` ||
|| Обновить товарные параметры | `\CCatalogProduct::Update()` | `\Bitrix\Catalog\Model\Product::update()` ||
|| Удалить товарные параметры | `\CCatalogProduct::Delete()` | `\Bitrix\Catalog\Model\Product::delete()` ||
|| Создать цену | `\CPrice::Add()` | `\Bitrix\Catalog\Model\Price::add()` ||
|| Обновить цену | `\CPrice::Update()` | `\Bitrix\Catalog\Model\Price::update()` ||
|| Удалить цену | `\CPrice::Delete()` | `\Bitrix\Catalog\Model\Price::delete()` ||
|| Получить базовый тип цены | `\CCatalogGroup::GetBaseGroup()` | `\Bitrix\Catalog\GroupTable::getBasePriceType()` ||
|| Получить идентификатор базового типа цены | `\CCatalogGroup::GetBaseGroupId()` | `\Bitrix\Catalog\GroupTable::getBasePriceTypeId()` ||
|| Создать ставку НДС | `\CCatalogVat::Add()` | `\Bitrix\Catalog\Model\Vat::add()` ||
|| Обновить ставку НДС | `\CCatalogVat::Update()` | `\Bitrix\Catalog\Model\Vat::update()` ||
|| Удалить ставку НДС | `\CCatalogVat::Delete()` | `\Bitrix\Catalog\Model\Vat::delete()` ||
|| Создать единицу измерения | `\CCatalogMeasure::add()` | `\Bitrix\Catalog\MeasureTable::add()` ||
|| Обновить единицу измерения | `\CCatalogMeasure::update()` | `\Bitrix\Catalog\MeasureTable::update()` ||
|| Удалить единицу измерения | `\CCatalogMeasure::delete()` | `\Bitrix\Catalog\MeasureTable::delete()` ||
|| Передать купон в расчет скидки | `\CCatalogDiscount::SetCoupon()` | `\Bitrix\Sale\DiscountCouponsManager::add()` ||
|| Получить купоны для расчета | `\CCatalogDiscount::GetCoupons()` | `\Bitrix\Sale\DiscountCouponsManager::get(false, ['MODULE' => 'catalog'], true)` ||
|| Очистить купоны расчета | `\CCatalogDiscount::ClearCoupon()` | `\Bitrix\Sale\DiscountCouponsManager::clear(true)` ||
|| Определить инфоблок предложений по инфоблоку товаров | `\CCatalog::GetSkuInfoByProductID()` | `\CCatalogSKU::GetInfoByProductIBlock()`, аргумент — идентификатор инфоблока товаров ||
|| Определить связь предложений по свойству | `\CCatalog::GetSkuInfoByPropID()` | `\CCatalogSKU::GetInfoByLinkProperty()` ||
|| Получить расширенную информацию о каталоге | `\CCatalog::GetByIDExt()` | `\CCatalogSKU::GetInfoByIBlock()` ||
|#

Для менеджера купонов подключите модуль `sale`. Фильтр `MODULE` со значением `catalog` оставляет только купоны скидок каталога. Чтобы получить и купоны правил корзины, передайте пустой массив.

Первый аргумент `\Bitrix\Sale\DiscountCouponsManager::get()` задает формат данных. `false` возвращает только коды купонов, `true` — расширенные данные. Аргумент `true` у `\Bitrix\Sale\DiscountCouponsManager::clear()` очищает еще и сессию, без аргумента метод очищает только список купонов в памяти.
