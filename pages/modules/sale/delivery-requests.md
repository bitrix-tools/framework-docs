---
title: Транспортные заявки
description: "Заявки в службы доставки. API-сценарии для отправки отгрузок в транспортные службы и контроля состояния заявки."
---

Если сохраненную отгрузку заказа должна выполнить внешняя транспортная служба, создайте транспортную заявку. Заявка передает в службу одну или несколько отгрузок. До создания заявки укажите в отгрузке службу доставки, состав товаров, стоимость и нужные свойства.

Отгрузка и транспортная заявка хранят разные данные.

-  Отгрузка хранит данные о доставке внутри заказа: товары, службу доставки, стоимость, статус, трек-номер и документы доставки.

-  Транспортная заявка хранит результат внешней операции: идентификатор транспортной заявки во внешней системе, внешний статус, связь с отгрузками и ошибки по отдельным отгрузкам.

Создание отгрузки, выбор службы доставки и расчет стоимости описаны в статье [Доставка и отгрузки](./delivery-shipments.md).

## Объекты для работы с транспортными заявками

#|
|| **Объект** | **Роль в сценарии** ||
|| `Bitrix\Sale\Shipment` | Хранит отгрузку заказа, которую нужно передать во внешнюю транспортную службу. Через отгрузку обработчик получает заказ, состав товаров, вес, стоимость, адресные свойства и выбранную службу доставки ||
|| `Bitrix\Sale\Delivery\Services\Manager` | Возвращает объект службы доставки по идентификатору. Через службу доставки `Requests\Manager` получает обработчик транспортной заявки ||
|| `Bitrix\Sale\Delivery\Requests\Manager` | Создает транспортную заявку, добавляет и удаляет отгрузки, обновляет данные отгрузок из внешней службы, выполняет действия обработчика и сохраняет связь транспортной заявки с отгрузками ||
|| `Bitrix\Sale\Delivery\Requests\HandlerBase` | Базовый класс обработчика транспортных заявок. Конкретная служба доставки переопределяет методы для операций, которые поддерживает внешний сервис ||
|| `Bitrix\Sale\Delivery\Requests\Result` | Общий результат операции транспортной заявки. Содержит ошибки, сообщения и вложенные результаты транспортных заявок или отгрузок ||
|| `Bitrix\Sale\Delivery\Requests\RequestResult` | Результат одной транспортной заявки. Хранит внешний идентификатор транспортной заявки и после успешного сохранения — внутренний идентификатор записи ||
|| `Bitrix\Sale\Delivery\Requests\ShipmentResult` | Результат обработки одной отгрузки внутри транспортной заявки. Хранит идентификатор отгрузки, внешний идентификатор отправления, трек-номер, номер и дату документа доставки ||
|| `Bitrix\Sale\Delivery\Requests\RequestTable` | ORM-таблица транспортных заявок. Используйте для чтения сохраненных транспортных заявок, статуса и внешних свойств ||
|| `Bitrix\Sale\Delivery\Requests\ShipmentTable` | ORM-таблица связи транспортной заявки с отгрузками, внешним идентификатором отправления и текстом ошибки по отгрузке ||
|#

### Методы менеджера заявок

Все методы `Requests\Manager` статические. Параметр `$requestId` — идентификатор заявки из `RequestTable`, `$shipmentIds` — массив идентификаторов отгрузок, `$additional` — массив значений для обработчика.

| Вызов | Результат | Назначение |
|---|---|---|
| `createDeliveryRequest(int $deliveryId, array $shipmentIds, array $additional = [])` | `Requests\Result` | Создает заявку |
| `addShipmentsToDeliveryRequest(int $requestId, array $shipmentIds, array $additional = [])` | `Requests\Result` | Добавляет отгрузки в заявку |
| `deleteShipmentsFromDeliveryRequest(int $requestId, array $shipmentIds)` | `Requests\Result` | Удаляет отгрузки из заявки |
| `updateShipmentsFromDeliveryRequest(int $requestId, array $shipmentIds)` | `Requests\Result` | Обновляет отгрузки по данным внешней службы. Для пустого `$shipmentIds` возвращает ошибку |
| `updateDeliveryRequest(int $requestId, array $fields, bool $overwriteProperties = false)` | `Requests\Result` | Обновляет статусы и внешние свойства заявки |
| `deleteDeliveryRequest(int $requestId)` | `Requests\Result` | Удаляет заявку |
| `getDeliveryRequestFormFields(int $deliveryId, int $formFieldsType, array $shipmentIds, array $additional = [])` | Массив описаний полей | Возвращает поля, которые нужны обработчику |
| `getDeliveryRequestActions(int $requestId)` | Массив, где ключ — код действия, значение — название | Возвращает действия над заявкой |
| `getDeliveryRequestShipmentActions(Shipment $shipment)` | Массив, где ключ — код действия, значение — название | Возвращает действия над отгрузкой. Принимает объект `Bitrix\Sale\Shipment`, а не идентификатор |
| `executeDeliveryRequestAction(int $requestId, string $actionType, array $additional = [])` | `Requests\Result` | Выполняет действие над заявкой |
| `executeDeliveryRequestShipmentAction(int $requestId, int $shipmentId, string $actionType, array $additional = [])` | `Requests\Result` | Выполняет действие над отгрузкой |
| `getRequestIdByShipmentId(int $shipmentId)` | Идентификатор заявки, `0` или `null` | Находит заявку по отгрузке |

Если у службы доставки нет обработчика, методы `getDeliveryRequestFormFields()`, `getDeliveryRequestActions()` и `getDeliveryRequestShipmentActions()` возвращают пустой массив.

## Как работает транспортная заявка

Транспортную заявку создает менеджер заявок `Bitrix\Sale\Delivery\Requests\Manager`. Он получает службу доставки по идентификатору, запрашивает у нее обработчик заявок и передает обработчику список отгрузок.

Обработчик заявок — это объект класса-наследника `Bitrix\Sale\Delivery\Requests\HandlerBase`. Он знает правила конкретной транспортной службы: какие данные отправить во внешний сервис, можно ли объединять несколько отгрузок и какие документы или трек-номера вернуть после отправки.

Ответ обработчика возвращается через объекты результата.

-  `Requests\Result` хранит общий результат вызова: ошибки верхнего уровня, сообщения и вложенные результаты.

-  `RequestResult` описывает одну созданную заявку. Обработчик передает в результате внешний идентификатор заявки, а `Requests\Manager` после сохранения записывает внутренний идентификатор.

-  `ShipmentResult` описывает результат по одной отгрузке. Обработчик передает в нем идентификатор отгрузки, внешний идентификатор отправления, трек-номер, номер и дату документа доставки.

`RequestResult` и `ShipmentResult` наследуют методы `Requests\Result` и добавляют свои.

| Метод | Класс | Что возвращает |
|---|---|---|
| `isSuccess()` | Все классы результата | `bool`. Значение `false`, если ошибка есть в самом объекте. Ошибки вложенных результатов не учитывает |
| `getErrorMessages()` | Все классы результата | Массив строк с текстами ошибок самого объекта |
| `getMessagesMessages()` | Все классы результата | Массив строк с информационными сообщениями |
| `getResults()` | Все классы результата | Массив всех вложенных результатов |
| `getRequestResults()` | Все классы результата | Массив вложенных `RequestResult` |
| `getShipmentResults()` | Все классы результата | Массив вложенных `ShipmentResult` только первого уровня. Отгрузки внутри заявки получайте из ее `RequestResult` |
| `getInternalId()` | `RequestResult` | Идентификатор записи в `RequestTable` или `0`, если заявка не сохранена |
| `getInternalId()` | `ShipmentResult` | Идентификатор отгрузки |
| `getExternalId()` | `RequestResult`, `ShipmentResult` | Строка с внешним идентификатором заявки или отправления |
| `getTrackingNumber()` | `ShipmentResult` | Строка с трек-номером |
| `getDeliveryDocNum()` | `ShipmentResult` | Строка с номером документа доставки |
| `getDeliveryDocDate()` | `ShipmentResult` | Дата документа доставки в том виде, в котором ее передал обработчик: строка или объект `Bitrix\Main\Type\Date`. Пустая строка, если даты нет. Перед выводом приведите к строке: `htmlspecialcharsbx((string)$shipmentResult->getDeliveryDocDate())` |

### Как менеджер создает заявку

Метод `Requests\Manager::createDeliveryRequest()` выполняет такой сценарий:

1. Получает обработчик заявок у службы доставки. Если служба доставки не поддерживает заявки, метод возвращает `Requests\Result` с ошибкой.

2. Проверяет идентификаторы отгрузок. Каждый идентификатор должен быть положительным числом, а отгрузка не должна входить в другую заявку. Существование отгрузки на этом шаге менеджер не проверяет.

3. Передает обработчику идентификаторы отгрузок, прошедших проверку, и дополнительные данные через `HandlerBase::create($shipmentIds, $additional)`. На этом шаге обработчик обращается во внешнюю транспортную службу.

4. Читает ответ обработчика из `Requests\Result`. Если обработчик создал общую заявку, он возвращает `RequestResult`. Если результат относится к отдельной отгрузке, обработчик возвращает `ShipmentResult`.

5. Сохраняет успешную заявку в `RequestTable`. Запись получает внутренний идентификатор, идентификатор службы доставки, внешний идентификатор и статус `STATUS_SENT`.

6. Сохраняет связь успешных отгрузок с заявкой в `ShipmentTable`. Если по отгрузке пришла ошибка, менеджер сохраняет текст ошибки в этой же таблице.

7. Записывает в отгрузку трек-номер, номер и дату документа доставки из успешного `ShipmentResult`, затем сохраняет заказ. Пустые значения тоже записываются и заменяют прежние данные отгрузки.

Одна заявка может содержать одну отгрузку или несколько отгрузок. Несколько отгрузок объединяют, когда обработчик службы доставки поддерживает групповую передачу отправлений в одну внешнюю транспортную заявку. Например, менеджер выбирает несколько отгрузок одной службы доставки и отправляет их одной операцией.

Нельзя добавить отгрузку в новую заявку, если она уже связана с другой транспортной заявкой. Для такой отгрузки `Requests\Manager` вернет `ShipmentResult` с ошибкой.

## Что зависит от обработчика службы доставки

Менеджер `Requests\Manager` задает общий жизненный цикл транспортной заявки, но не формирует HTTP-запрос во внешнюю службу. Конкретный обработчик определяет:

-  какие отгрузки можно объединить в одну заявку,

-  какие поля нужны в `$additional`,

-  какие действия доступны для заявки и отгрузки,

-  как создается, обновляется, отменяется или удаляется заявка во внешней системе,

-  какие внешние статусы и свойства возвращает транспортная служба,

-  какие документы, файлы, трек-номера и внешние идентификаторы можно получить,

-  поддерживается ли callback-трекинг через `hasCallbackTrackingSupport()`.

Если обработчик не переопределяет нужный метод базового класса `HandlerBase`, базовая реализация возвращает результат с ошибкой о неподдерживаемой операции. Проверяйте поддержку действия перед вызовом: службы доставки могут поддерживать разный набор операций, например создание групповых заявок, обновление отправлений или печать документов.

## Что подготовить для работы с транспортными заявками

До обращения к классам модуля подключите его вызовом `\Bitrix\Main\Loader::includeModule('sale')`. Подключение показано в первом примере, остальные его не повторяют.

Для выполнения сценариев заранее подготовьте данные магазина и объекты заказа:

-  объект `$order` — загруженный заказ с сохраненной пользовательской отгрузкой,

-  идентификатор отгрузки `$shipmentId` или массив идентификаторов `$shipmentIds`, если заявка создается по нескольким отгрузкам,

-  идентификатор службы доставки `$deliveryId`, если он не берется из отгрузки,

-  свойства заказа, адрес, контактные данные, вес, стоимость, дополнительные услуги и склад, если их требует обработчик службы доставки,

-  дополнительные данные `$additional`, если обработчик возвращает поля через `Requests\Manager::getDeliveryRequestFormFields()`.

Отгрузка должна быть сохранена в заказе, иметь положительный идентификатор и службу доставки. Системную отгрузку без доставки не передавайте в транспортные заявки.

Конкретный набор данных зависит от обработчика. `Requests\Manager` проверяет только общие условия: положительные идентификаторы отгрузок, связь с заявкой и наличие обработчика у службы доставки. Проверяйте до вызова, что отгрузка существует и относится к нужной службе доставки, иначе запрос может уйти во внешнюю службу с неверными данными.

`Requests\Manager` не проверяет сессию и права пользователя. Если операцию запускает запрос из браузера, сначала вызовите `check_bitrix_sessid()` и проверьте право изменять заказ методом `\CSaleOrder::CanUserUpdateOrder($orderId, $userGroups)`. Пример приведен в разделе «Проверить изменение заказа» статьи [Права доступа и ограничения](./permissions.md).

В заявку могут входить отгрузки разных заказов. Если известен только идентификатор заявки, получите все ее заказы и проверьте права на каждый:

```php
$shipmentIds = array_column(
    \Bitrix\Sale\Delivery\Requests\ShipmentTable::getList([
        'select' => ['SHIPMENT_ID'],
        'filter' => ['=REQUEST_ID' => $requestId],
    ])->fetchAll(),
    'SHIPMENT_ID'
);

$orderIds = [];
if ($shipmentIds)
{
    // Таблица отгрузок заказа, а не связей с заявкой
    $orderIds = array_unique(array_column(
        \Bitrix\Sale\Internals\ShipmentTable::getList([
            'select' => ['ORDER_ID'],
            'filter' => ['=ID' => $shipmentIds],
        ])->fetchAll(),
        'ORDER_ID'
    ));
}
```

Если известны идентификаторы отгрузок, выполните только второй запрос. Добавьте в `select` поля `ID` и `DELIVERY_ID`, чтобы проверить, что отгрузки существуют и относятся к нужной службе доставки.

Примеры выводят результат в HTML, поэтому данные внешней службы и тексты ошибок экранирует функция `htmlspecialcharsbx()`. Тексты исключений из примеров экранируйте так же, если показываете их на странице. Некоторые ошибки `Requests\Manager` содержат готовую HTML-ссылку на службу доставки или заявку, после экранирования ее разметка выводится как текст.

## Создать транспортную заявку

Заявку можно создать для одной или нескольких отгрузок. Если обработчику нужны дополнительные данные, получите описание полей и передайте их значения в `$additional`.

### По одной отгрузке

Получите отгрузку, проверьте службу доставки и передайте идентификатор отгрузки в метод создания заявки `createDeliveryRequest()`.

```php
if (!\Bitrix\Main\Loader::includeModule('sale'))
{
    throw new \RuntimeException('Не удалось подключить модуль sale');
}

// $order — загруженный заказ
// $shipmentId — идентификатор сохраненной отгрузки
$shipment = $order->getShipmentCollection()->getItemById($shipmentId);
if (!$shipment)
{
    throw new \RuntimeException('Отгрузка не найдена');
}

$deliveryId = (int)$shipment->getDeliveryId();
$delivery = \Bitrix\Sale\Delivery\Services\Manager::getObjectById($deliveryId);
if (!$delivery)
{
    throw new \RuntimeException('Служба доставки не найдена');
}

if (!$delivery->getDeliveryRequestHandler())
{
    throw new \RuntimeException('Служба доставки не поддерживает транспортные заявки');
}

$result = \Bitrix\Sale\Delivery\Requests\Manager::createDeliveryRequest(
    $deliveryId,
    [$shipment->getId()]
);

// Ошибки отгрузок, которые не попали в заявку
foreach ($result->getShipmentResults() as $shipmentResult)
{
    if (!$shipmentResult->isSuccess())
    {
        echo htmlspecialcharsbx(implode('; ', $shipmentResult->getErrorMessages()));
    }
}

if (!$result->isSuccess())
{
    throw new \RuntimeException(implode('; ', $result->getErrorMessages()));
}

foreach ($result->getRequestResults() as $requestResult)
{
    if (!$requestResult->isSuccess())
    {
        echo htmlspecialcharsbx(implode('; ', $requestResult->getErrorMessages()));
        continue;
    }

    echo 'Транспортная заявка: ' . (int)$requestResult->getInternalId();
    echo 'Внешний номер: ' . htmlspecialcharsbx($requestResult->getExternalId());

    foreach ($requestResult->getShipmentResults() as $shipmentResult)
    {
        if (!$shipmentResult->isSuccess())
        {
            echo htmlspecialcharsbx(implode('; ', $shipmentResult->getErrorMessages()));
        }
    }
}
```

После успешного вызова модуль создаст запись заявки и связь с отгрузкой. `Requests\Manager` запишет в отгрузку трек-номер и данные документа доставки из `ShipmentResult` и сохранит заказ. Менеджер загружает и сохраняет свой экземпляр заказа, поэтому перед дальнейшими изменениями загрузите `$order` заново.

### По нескольким отгрузкам

В одну заявку передавайте только отгрузки одной службы доставки. Обработчик определяет, можно ли передать несколько отправлений в одной транспортной заявке.

```php
// $shipmentIds — идентификаторы сохраненных отгрузок одной службы доставки
$shipmentIds = [1024, 1025, 1026];
$deliveryId = 7;

$delivery = \Bitrix\Sale\Delivery\Services\Manager::getObjectById($deliveryId);
if (!$delivery || !$delivery->getDeliveryRequestHandler())
{
    throw new \RuntimeException('Служба доставки не поддерживает транспортные заявки');
}

$result = \Bitrix\Sale\Delivery\Requests\Manager::createDeliveryRequest(
    $deliveryId,
    $shipmentIds
);

foreach ($result->getShipmentResults() as $shipmentResult)
{
    if (!$shipmentResult->isSuccess())
    {
        echo 'Отгрузка ' . (int)$shipmentResult->getInternalId() . ': ';
        echo htmlspecialcharsbx(implode('; ', $shipmentResult->getErrorMessages()));
    }
}

foreach ($result->getRequestResults() as $requestResult)
{
    if (!$requestResult->isSuccess())
    {
        echo htmlspecialcharsbx(implode('; ', $requestResult->getErrorMessages()));
        continue;
    }

    foreach ($requestResult->getShipmentResults() as $shipmentResult)
    {
        echo 'Отгрузка ' . (int)$shipmentResult->getInternalId();

        if ($shipmentResult->isSuccess())
        {
            echo ' добавлена в заявку ' . (int)$requestResult->getInternalId();
        }
        else
        {
            echo ': ' . htmlspecialcharsbx(implode('; ', $shipmentResult->getErrorMessages()));
        }
    }
}

if (!$result->isSuccess())
{
    throw new \RuntimeException(implode('; ', $result->getErrorMessages()));
}
```

`Requests\Manager` может вернуть ошибки верхнего уровня и ошибки по отдельным отгрузкам. Если часть отгрузок не прошла проверку, а остальные попали в заявку, метод `isSuccess()` общего результата возвращает `true`. Сначала разберите вложенные результаты, чтобы не потерять ошибки и частично успешные операции.

### Передать дополнительные данные обработчику

Некоторые службы доставки требуют передать дополнительные поля перед созданием заявки: дату забора, интервал, комментарий, тип упаковки или внутренние параметры интеграции. Набор полей определяет обработчик.

Чтобы получить описание полей, вызовите `getDeliveryRequestFormFields()`. Тип операции передайте вторым параметром:

-  `FORM_FIELDS_TYPE_CREATE` — создание заявки,

-  `FORM_FIELDS_TYPE_ADD` — добавление отгрузок в заявку,

-  `FORM_FIELDS_TYPE_ACTION` — действие над заявкой или отгрузкой.

**Пример.** Получить поля для создания заявки:

```php
$fields = \Bitrix\Sale\Delivery\Requests\Manager::getDeliveryRequestFormFields(
    $deliveryId,
    \Bitrix\Sale\Delivery\Requests\Manager::FORM_FIELDS_TYPE_CREATE,
    $shipmentIds
);

foreach ($fields as $name => $field)
{
    echo htmlspecialcharsbx($name . ': ' . ($field['TITLE'] ?? ''));
}
```

Ключ `$name` — код поля. С этим же ключом передайте значение в `$additional`. Элемент `$field` описывает поле ввода:

-  `TYPE` — тип поля, например `STRING`, `DATE` или `ENUM`,

-  `TITLE` — название поля для формы,

-  `REQUIRED` — обязательность, `Y` или `N`,

-  `VALUE` — значение по умолчанию,

-  `OPTIONS` — варианты для типа `ENUM`, где ключ — значение, а элемент — название.

Обработчик заполняет только нужные ключи, поэтому проверяйте их наличие. Если дополнительных данных не требуется, метод возвращает пустой массив.

Значения этих полей передайте третьим параметром в `createDeliveryRequest()`.

В рабочем сценарии значения `$additional` получают из формы. Приложение или административный интерфейс строит ее по результату `getDeliveryRequestFormFields()`. HTML поля любого типа возвращает метод `\Bitrix\Sale\Internals\Input\Manager::getEditHtml($inputName, $field, $value)`. Передайте в него имя поля формы, описание `$field` и текущее значение или `null`. Список типов приведен в статье [Доставка и отгрузки](./delivery-shipments.md).

**Пример.** Собранный массив значений:

```php
$additional = [
    $pickupDateFieldCode => '2026-07-10',
    $pickupIntervalFieldCode => '10:00-14:00',
    $commentFieldCode => 'Позвонить за час до приезда курьера',
];

$result = \Bitrix\Sale\Delivery\Requests\Manager::createDeliveryRequest(
    $deliveryId,
    $shipmentIds,
    $additional
);

// Ошибки отгрузок, которые не попали в заявку
foreach ($result->getShipmentResults() as $shipmentResult)
{
    if (!$shipmentResult->isSuccess())
    {
        echo htmlspecialcharsbx(implode('; ', $shipmentResult->getErrorMessages()));
    }
}

if (!$result->isSuccess())
{
    throw new \RuntimeException(implode('; ', $result->getErrorMessages()));
}
```

Результаты внутри созданных заявок разберите так же, как в примере раздела [Обработать ошибку внешней службы](#handle-service-error).

Модуль не задает единый формат массива `$additional`. В примере переменные `$pickupDateFieldCode`, `$pickupIntervalFieldCode` и `$commentFieldCode` содержат коды полей, которые вернул обработчик этой службы доставки.

## Изменить состав транспортной заявки

Для изменения состава передайте в `$requestId` идентификатор уже созданной заявки. Обработчик службы доставки должен поддерживать добавление и удаление отгрузок.

### Добавить отгрузку

Если служба доставки поддерживает добавление отправлений в существующую заявку, используйте метод `addShipmentsToDeliveryRequest()`. Поля, полученные с типом `FORM_FIELDS_TYPE_ADD`, передайте третьим параметром `$additional`.

```php
$result = \Bitrix\Sale\Delivery\Requests\Manager::addShipmentsToDeliveryRequest(
    $requestId,
    [$shipmentId]
);

foreach ($result->getShipmentResults() as $shipmentResult)
{
    if (!$shipmentResult->isSuccess())
    {
        echo 'Отгрузка ' . (int)$shipmentResult->getInternalId() . ': ';
        echo htmlspecialcharsbx(implode('; ', $shipmentResult->getErrorMessages()));
    }
}

foreach ($result->getRequestResults() as $requestResult)
{
    if (!$requestResult->isSuccess())
    {
        echo htmlspecialcharsbx(implode('; ', $requestResult->getErrorMessages()));
        continue;
    }

    foreach ($requestResult->getShipmentResults() as $shipmentResult)
    {
        echo 'Отгрузка ' . (int)$shipmentResult->getInternalId();

        if ($shipmentResult->isSuccess())
        {
            echo ' добавлена';
        }
        else
        {
            echo ': ' . htmlspecialcharsbx(implode('; ', $shipmentResult->getErrorMessages()));
        }
    }
}

if (!$result->isSuccess())
{
    throw new \RuntimeException(implode('; ', $result->getErrorMessages()));
}
```

Метод проверяет, что заявка существует, у ее службы доставки есть обработчик, а отгрузка еще не входит в транспортную заявку. Существование отгрузки и ее службу доставки проверьте до вызова.

`Requests\Manager` может вернуть ошибки верхнего уровня и ошибки по отдельным отгрузкам. Сначала разберите вложенные результаты. Если обработчик не переопределил `HandlerBase::addShipments()`, метод вернет результат с ошибкой.

### Удалить отгрузку

Чтобы убрать одну или несколько отгрузок из заявки, вызовите метод `deleteShipmentsFromDeliveryRequest()`.

```php
$result = \Bitrix\Sale\Delivery\Requests\Manager::deleteShipmentsFromDeliveryRequest(
    $requestId,
    [$shipmentId]
);

foreach ($result->getShipmentResults() as $shipmentResult)
{
    if (!$shipmentResult->isSuccess())
    {
        echo 'Отгрузка ' . (int)$shipmentResult->getInternalId() . ': ';
        echo htmlspecialcharsbx(implode('; ', $shipmentResult->getErrorMessages()));
    }
}

if (!$result->isSuccess())
{
    throw new \RuntimeException(implode('; ', $result->getErrorMessages()));
}
```

После вызова метод последовательно выполняет четыре шага.

1. Вызывает обработчик службы доставки.

2. Удаляет локальную связь и снимает маркер изменения только для отгрузки, по которой обработчик вернул успешный `ShipmentResult`.

3. Возвращает ошибку, если обработчик вернул успешный результат без вложенных результатов отгрузок: `Requests\Manager` не сможет определить, какие связи нужно удалить.

4. Удаляет запись заявки, если в ней не осталось отгрузок.

## Получить транспортную заявку и связанные отгрузки

Для чтения сохраненной транспортной заявки используйте `RequestTable`.

| Поле | Тип | Описание |
|---|---|---|
| `ID` | `int` | Внутренний идентификатор заявки, его передают в параметр `$requestId` |
| `DATE` | `Bitrix\Main\Type\DateTime` | Дата создания записи |
| `DELIVERY_ID` | `int` | Идентификатор службы доставки, которая обрабатывает заявку |
| `STATUS` | `int` | Внутренний статус, одна из констант `STATUS_*` класса `Requests\Manager` |
| `CREATED_BY` | `int` или `null` | Идентификатор пользователя, который создал заявку |
| `EXTERNAL_ID` | `string` | Идентификатор заявки во внешней системе |
| `EXTERNAL_STATUS` | `string` или `null` | Статус внешней системы |
| `EXTERNAL_STATUS_SEMANTIC` | `string` или `null` | Семантика внешнего статуса, `success` или `process` |
| `EXTERNAL_PROPERTIES` | `array` | Внешние свойства, каждый элемент — массив с ключами `NAME` и `VALUE` |

Метод `fetch()` может вернуть числовые поля строками, поэтому перед строгим сравнением приводите их к `int`.

**Пример.** Прочитать заявку по идентификатору:

```php
$request = \Bitrix\Sale\Delivery\Requests\RequestTable::getList([
    'select' => [
        'ID',
        'DATE',
        'DELIVERY_ID',
        'STATUS',
        'EXTERNAL_ID',
        'EXTERNAL_STATUS',
        'EXTERNAL_STATUS_SEMANTIC',
        'EXTERNAL_PROPERTIES',
    ],
    'filter' => [
        '=ID' => $requestId,
    ],
    'limit' => 1,
])->fetch();

if (!$request)
{
    throw new \RuntimeException('Транспортная заявка не найдена');
}
```

Связанные отгрузки хранит `ShipmentTable`.

| Поле | Тип | Описание |
|---|---|---|
| `ID` | `int` | Идентификатор записи о связи |
| `SHIPMENT_ID` | `int` | Идентификатор отгрузки заказа |
| `REQUEST_ID` | `int` или `null` | Идентификатор заявки. Значение `null`, если по отгрузке сохранена только ошибка |
| `EXTERNAL_ID` | `string` или `null` | Идентификатор отправления во внешней системе |
| `ERROR_DESCRIPTION` | `string` или `null` | Текст ошибки по отгрузке |

**Пример.** Получить отгрузки заявки:

```php
$requestShipments = \Bitrix\Sale\Delivery\Requests\ShipmentTable::getList([
    'select' => [
        'SHIPMENT_ID',
        'REQUEST_ID',
        'EXTERNAL_ID',
        'ERROR_DESCRIPTION',
    ],
    'filter' => [
        '=REQUEST_ID' => $requestId,
    ],
])->fetchAll();
```

Чтобы быстро узнать заявку по отгрузке, используйте `Requests\Manager::getRequestIdByShipmentId()`.

```php
$requestId = (int)\Bitrix\Sale\Delivery\Requests\Manager::getRequestIdByShipmentId($shipmentId);

if ($requestId > 0)
{
    echo 'Отгрузка уже входит в заявку ' . $requestId;
}
```

Если отгрузка не связана с заявкой, метод возвращает `0`. Если для отгрузки сохранена только ошибка отправки, метод возвращает `null`, поэтому приводите результат к `int`.

## Обновить данные отгрузки из транспортной заявки

Если данные отправления изменились во внешней службе, вызовите метод `updateShipmentsFromDeliveryRequest()`.

Обработчик службы доставки получает актуальные данные и возвращает `ShipmentResult`. После успешного обновления `Requests\Manager` сохраняет данные в отгрузку. Список результатов отгрузок доступен через `getResults()`.

```php
$result = \Bitrix\Sale\Delivery\Requests\Manager::updateShipmentsFromDeliveryRequest(
    $requestId,
    [$shipmentId]
);

if (!$result->isSuccess())
{
    throw new \RuntimeException(implode('; ', $result->getErrorMessages()));
}

foreach ($result->getResults() as $shipmentResult)
{
    if (!$shipmentResult->isSuccess())
    {
        echo htmlspecialcharsbx(implode('; ', $shipmentResult->getErrorMessages()));
        continue;
    }

    echo 'Трек-номер: ' . htmlspecialcharsbx($shipmentResult->getTrackingNumber());
    echo 'Документ доставки: ' . htmlspecialcharsbx($shipmentResult->getDeliveryDocNum());
}
```

Передавайте только отгрузки, связанные с заявкой. Если в списке есть и другие отгрузки, общий результат останется успешным, а в `getResults()` попадут только обновленные. Если связанных отгрузок нет, метод вернет ошибку.

При успешном результате `Requests\Manager` сохраняет в отгрузку поля:

-  `TRACKING_NUMBER` — трек-номер,

-  `DELIVERY_DOC_NUM` — номер документа доставки,

-  `DELIVERY_DOC_DATE` — дата документа доставки.

Менеджер перезаписывает все три поля. Если обработчик не вернул трек-номер или данные документа, прежние значения в отгрузке станут пустыми.

Если отгрузка уже входит в заявку и разработчик меняет ее вручную, модуль добавляет маркер `DELIVERY_REQUEST_NOT_UPDATED`. Он показывает, что локальная отгрузка изменилась и данные заявки могут требовать обновления во внешней службе.

## Выполнить действие обработчика

Действия зависят от конкретной службы доставки. Обработчик может поддерживать отмену заявки, печать документов, повторную отправку, получение статуса или другие операции.

Сначала получите список действий.

```php
$actions = \Bitrix\Sale\Delivery\Requests\Manager::getDeliveryRequestActions($requestId);

foreach ($actions as $actionCode => $actionName)
{
    echo htmlspecialcharsbx($actionCode . ': ' . $actionName);
}
```

Затем проверьте, что нужное действие есть в списке, и выполните его. Если передать код, которого нет в списке, обработчик может завершить работу с ошибкой PHP вместо `Result`.

**Пример.** Отменить заявку:

```php
$actionCode = \Bitrix\Sale\Delivery\Requests\HandlerBase::CANCEL_ACTION_CODE;

if (!isset($actions[$actionCode]))
{
    throw new \RuntimeException('Обработчик не поддерживает отмену заявки');
}

$result = \Bitrix\Sale\Delivery\Requests\Manager::executeDeliveryRequestAction(
    $requestId,
    $actionCode
);

if (!$result->isSuccess())
{
    throw new \RuntimeException(implode('; ', $result->getErrorMessages()));
}
```

Действию могут понадобиться дополнительные поля. Чтобы их узнать, до выполнения действия вызовите `getDeliveryRequestFormFields()` с типом `FORM_FIELDS_TYPE_ACTION`. Код действия передайте четвертым параметром в ключе `ACTION_TYPE`. Для действия над заявкой список отгрузок оставьте пустым, для действия над отгрузкой передайте ее идентификатор.

```php
// $deliveryId — значение DELIVERY_ID заявки из RequestTable
$fields = \Bitrix\Sale\Delivery\Requests\Manager::getDeliveryRequestFormFields(
    $deliveryId,
    \Bitrix\Sale\Delivery\Requests\Manager::FORM_FIELDS_TYPE_ACTION,
    [],
    ['ACTION_TYPE' => $actionCode]
);
```

Если массив `$fields` не пустой, запросите значения у пользователя и передайте их третьим параметром в `executeDeliveryRequestAction()`. Состав ключей зависит от обработчика и действия.

```php
// $fieldValues — проверенные значения из формы, ключи совпадают с ключами $fields
$additional = array_intersect_key($fieldValues, $fields);

$result = \Bitrix\Sale\Delivery\Requests\Manager::executeDeliveryRequestAction(
    $requestId,
    $actionCode,
    $additional
);

if (!$result->isSuccess())
{
    throw new \RuntimeException(implode('; ', $result->getErrorMessages()));
}
```

Для действия над конкретной отгрузкой используйте `executeDeliveryRequestShipmentAction()`. Коды действий возвращает `getDeliveryRequestShipmentActions()`, в него передайте объект отгрузки.

Действие печати может вернуть файл. В этом случае результат — объект `Requests\ResultFile`, наследник `Requests\Result`. Метод `getFileName()` возвращает имя файла, `getFileContent()` — его содержимое.

**Пример.** Вызов действия над отгрузкой с условным кодом `PRINT_LABEL`:

```php
// $shipment — объект отгрузки, которая входит в заявку $requestId
$shipmentActionCode = 'PRINT_LABEL';
$shipmentActions = \Bitrix\Sale\Delivery\Requests\Manager::getDeliveryRequestShipmentActions($shipment);

if (!isset($shipmentActions[$shipmentActionCode]))
{
    throw new \RuntimeException('Обработчик не поддерживает это действие над отгрузкой');
}

$result = \Bitrix\Sale\Delivery\Requests\Manager::executeDeliveryRequestShipmentAction(
    $requestId,
    $shipment->getId(),
    $shipmentActionCode
);

if (!$result->isSuccess())
{
    throw new \RuntimeException(implode('; ', $result->getErrorMessages()));
}

if ($result instanceof \Bitrix\Sale\Delivery\Requests\ResultFile)
{
    $fileName = $result->getFileName();
    $fileContent = $result->getFileContent();
}
```

## Обработать ошибку внешней службы {#handle-service-error}

Ошибки могут быть общими для заявки или относиться к конкретной отгрузке. Общие ошибки возвращает сам `Requests\Result`, ошибки сохранения заявки — вложенный `RequestResult`, а ошибки отгрузок — вложенные `ShipmentResult`.

```php
$result = \Bitrix\Sale\Delivery\Requests\Manager::createDeliveryRequest(
    $deliveryId,
    $shipmentIds,
    $additional
);

if (!$result->isSuccess())
{
    foreach ($result->getErrorMessages() as $message)
    {
        echo 'Ошибка заявки: ' . htmlspecialcharsbx($message);
    }
}

foreach ($result->getShipmentResults() as $shipmentResult)
{
    if ($shipmentResult->isSuccess())
    {
        continue;
    }

    echo 'Отгрузка ' . (int)$shipmentResult->getInternalId() . ': ';
    echo htmlspecialcharsbx(implode('; ', $shipmentResult->getErrorMessages()));
}

foreach ($result->getRequestResults() as $requestResult)
{
    if (!$requestResult->isSuccess())
    {
        echo 'Ошибка заявки: ' . htmlspecialcharsbx(implode('; ', $requestResult->getErrorMessages()));
    }

    foreach ($requestResult->getShipmentResults() as $shipmentResult)
    {
        if (!$shipmentResult->isSuccess())
        {
            echo 'Отгрузка ' . (int)$shipmentResult->getInternalId() . ': ';
            echo htmlspecialcharsbx(implode('; ', $shipmentResult->getErrorMessages()));
        }
    }
}
```

Если `ShipmentResult` содержит ошибку, `Requests\Manager` сохраняет ее текст в `ShipmentTable::ERROR_DESCRIPTION` для этой отгрузки. Это помогает показать причину отказа рядом с отгрузкой и не терять ответ внешней службы.

## Удалить транспортную заявку

Чтобы удалить заявку целиком, используйте метод `deleteDeliveryRequest()`.

```php
$result = \Bitrix\Sale\Delivery\Requests\Manager::deleteDeliveryRequest($requestId);

if (!$result->isSuccess())
{
    throw new \RuntimeException(implode('; ', $result->getErrorMessages()));
}
```

Удаление зависит от обработчика. Метод `deleteDeliveryRequest()` вызывает обработчик, только если нашел транспортную заявку и ее служба доставки поддерживает транспортные заявки.

Если обработчик не найден, метод удаляет локальные связи и запись заявки без внешнего запроса.

## Статусы и внешние свойства транспортной заявки

У заявки есть внутренний статус `STATUS`. Допустимые значения статуса заданы константами класса `Requests\Manager`.

#|
|| **Константа** | **Значение** | **Когда используется** ||
|| `STATUS_PREPARED` | `0` | Этап до отправки заявки во внешнюю службу. Используйте, если такой этап поддерживает обработчик или проектная интеграция ||
|| `STATUS_SENT` | `10` | Отправленная заявка. Этот статус `Requests\Manager` ставит при успешном создании транспортной заявки ||
|| `STATUS_PROCESSED` | `20` | Этап после обработки заявки внешней службой. Используйте, если такой этап поддерживает обработчик или проектная интеграция ||
|#

При создании заявки `Requests\Manager` сам устанавливает только `STATUS_SENT`. Другие статусы устанавливает обработчик или код интеграции через `updateDeliveryRequest()`.

Внешняя служба может вернуть собственный статус. Для него в `RequestTable` есть поля:

-  `EXTERNAL_STATUS` — строковый статус внешней системы,

-  `EXTERNAL_STATUS_SEMANTIC` — семантика внешнего статуса: `success` или `process`,

-  `EXTERNAL_PROPERTIES` — массив дополнительных внешних свойств заявки.

Чтобы обновить эти поля через код, используйте метод `updateDeliveryRequest()`. Он сохраняет только `STATUS`, `EXTERNAL_STATUS`, `EXTERNAL_STATUS_SEMANTIC` и `EXTERNAL_PROPERTIES`, остальные ключи массива пропускает.

```php
$result = \Bitrix\Sale\Delivery\Requests\Manager::updateDeliveryRequest(
    $requestId,
    [
        'STATUS' => \Bitrix\Sale\Delivery\Requests\Manager::STATUS_PROCESSED,
        'EXTERNAL_STATUS' => 'accepted',
        'EXTERNAL_STATUS_SEMANTIC' => \Bitrix\Sale\Delivery\Requests\Manager::EXTERNAL_STATUS_SEMANTIC_SUCCESS,
        'EXTERNAL_PROPERTIES' => [
            [
                'NAME' => 'COURIER',
                'VALUE' => 'Курьер 12',
            ],
        ],
    ]
);

if (!$result->isSuccess())
{
    throw new \RuntimeException(implode('; ', $result->getErrorMessages()));
}
```

По умолчанию `updateDeliveryRequest()` объединяет новые `EXTERNAL_PROPERTIES` с существующими по ключу `NAME`. Чтобы заменить массив свойств полностью, передайте третьим параметром `true`.

## События транспортных заявок

Для отдельных операций `Requests\Manager` отправляет события модуля `sale`. Используйте их, если нужно синхронизировать заявку с внешней системой, записать данные в журнал или уведомить менеджера.

#|
|| **Событие** | **Условие** | **Основные данные** ||
|| `OnDeliveryRequestCreated` | При попытке создать заявку | `DELIVERY_ID`, `SHIPMENT_IDS`, `ADDITIONAL`, `RESULT` ||
|| `OnDeliveryRequestDeleted` | При удалении заявки | `REQUEST_ID`, `SHIPMENT_IDS`, `RESULT` ||
|| `OnDeliveryRequestUpdated` | При обновлении полей заявки | `REQUEST_ID`, `FIELDS`, `RESULT` ||
|| `OnDeliveryRequestActionExecuted` | При выполнении действия над заявкой | `REQUEST_ID`, `ACTION_TYPE`, `ADDITIONAL`, `RESULT`, `DELIVERY_REQUEST_HANDLER` ||
|| `OnDeliveryRequestMessageReceived` | При отправке сообщения через `Requests\Manager::sendMessage()` | `ADDRESSEE`, `REQUEST_ID`, `SHIPMENT_ID`, `MESSAGE` ||
|#

В колонке «Основные данные» перечислены параметры, доступные обработчику события:

-  `REQUEST_ID` — идентификатор заявки,

-  `SHIPMENT_ID` — идентификатор отгрузки,

-  `SHIPMENT_IDS` — массив идентификаторов отгрузок,

-  `DELIVERY_ID` — идентификатор службы доставки,

-  `ACTION_TYPE` — код действия,

-  `ADDITIONAL` — переданные методу дополнительные данные,

-  `FIELDS` — обновленные поля заявки,

-  `RESULT` — результат операции,

-  `DELIVERY_REQUEST_HANDLER` — объект обработчика заявок службы доставки,

-  `ADDRESSEE` — получатель сообщения, `MANAGER` или `RECIPIENT`,

-  `MESSAGE` — объект `Requests\Message\Message`. Метод `getSubject()` возвращает тему, `getBody()` — текст, `getBodyForHtml()` — экранированный текст для вывода в HTML.

События передают результат операции, но не заменяют проверку возвращаемого `Result` в вызывающем коде.

В `OnDeliveryRequestUpdated` параметр `FIELDS` содержит поля, подготовленные к сохранению. Например, если `updateDeliveryRequest()` объединяет новые `EXTERNAL_PROPERTIES` с существующими свойствами, в событие попадет объединенный массив.

Обработчик службы доставки вызывает метод `Requests\Manager::sendMessage()`, чтобы передать сообщение о доставке. Метод принимает получателя, объект сообщения, идентификатор заявки и идентификатор отгрузки. Он только отправляет событие `OnDeliveryRequestMessageReceived` и не сохраняет сообщение в заявке или заказе. Чтобы записать сообщение в журнал, уведомить менеджера или изменить заказ, добавьте обработчик события.

**Пример.** Обработчик события создания заявки проверяет общий результат и записывает его ошибки в журнал. Ошибки отдельных отгрузок получайте из вложенных результатов. Функция `AddMessage2Log()` сохраняет сообщение, только если в проекте задана константа `LOG_FILENAME` с путем к файлу. Другие способы записи описаны в статье [Логгеры](../../advanced/logger.md).

```php
\Bitrix\Main\EventManager::getInstance()->addEventHandler(
    'sale',
    \Bitrix\Sale\Delivery\Requests\Manager::REQUEST_CREATED_EVENT_CODE,
    static function (\Bitrix\Main\Event $event)
    {
        /** @var \Bitrix\Sale\Delivery\Requests\Result $result */
        $result = $event->getParameter('RESULT');

        if (!$result->isSuccess())
        {
            AddMessage2Log(
                implode('; ', $result->getErrorMessages()),
                'sale_delivery_request'
            );
        }
    }
);
```

Подписывайтесь только на события, которые нужны интеграции, и проверяйте `Result` после прямого вызова метода.
