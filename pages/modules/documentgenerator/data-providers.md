---
title: Провайдеры данных
description: "Получение данных для шаблона через DataProvider и DataProviderManager, вложенные поля, множественные значения и собственные провайдеры."
---

Провайдер данных связывает объект приложения с полями шаблона. Он принимает исходное значение, загружает данные объекта, описывает доступные поля и проверяет, может ли пользователь читать эти данные.

Используйте `Bitrix\DocumentGenerator\DataProvider` для нового типа исходного объекта, а `Bitrix\DocumentGenerator\DataProviderManager` — чтобы создать провайдер, получить значение поля или построить список доступных плейсхолдеров. Формат плейсхолдеров и правила представления значений описаны в статье [Шаблоны, поля и форматирование](./templates-and-fields.md).

## Как работает дерево провайдеров

Документ начинает чтение данных с корневого провайдера `SOURCE`. Поля корневого провайдера возвращают:

-  простое поле — строку, число, логическое значение или объект `Value`,

-  вложенное поле — другой провайдер,

-  множественное поле — `ArrayDataProvider` с набором дочерних провайдеров.

```text
SOURCE: OrderDataProvider
├── NUMBER: string
├── DATE: Value\DateTime
├── CLIENT: ClientDataProvider
│   ├── NAME: string
│   └── EMAIL: string
└── ITEMS: ArrayDataProvider
    └── ITEM: LineDataProvider[]
        ├── NAME: string
        ├── QUANTITY: float
        └── PRICE: float
```

Для пути `SOURCE.CLIENT.NAME` менеджер сначала получает поле `CLIENT`, создает `ClientDataProvider` и затем запрашивает у него `NAME`. Для поля `SOURCE.ITEMS.ITEM.NAME` тело документа обходит элементы `ArrayDataProvider` и получает `NAME` у каждого `LineDataProvider`.

### Класс DataProvider

Класс `Bitrix\DocumentGenerator\DataProvider` описывает и возвращает данные одного объекта.

В примерах ниже переменная `$provider` содержит загруженный экземпляр `OrderDataProvider`.

#### Описать поля

Метод `getFields(): array` возвращает массив описаний полей. Параметров нет.

```php
$fields = $provider->getFields();
```

#### Получить значение поля

Метод `getValue($name)` возвращает подготовленное значение поля: строку, число, объект `Value`, вложенный провайдер, список, `null` или `false`.

-  `$name` — внутренний код поля.

```php
$number = $provider->getValue('NUMBER');
```

Метод кеширует в объекте провайдера рассчитанный результат, если он отличается от `null`. Поэтому обработчик поля не должен зависеть от количества вызовов.

#### Проверить загрузку объекта

Метод `isLoaded(): bool` возвращает `true`, если провайдер загрузил исходный объект. Параметров нет. Базовая реализация проверяет, что свойство `$data` не равно `null`, поэтому не заполняйте его, если объект не найден. Если признак загрузки другой, переопределите метод.

```php
if (!$provider->isLoaded())
{
    throw new \RuntimeException('Исходный объект не найден');
}
```

#### Проверить доступ

Метод `hasAccess($userId): bool` проверяет, может ли пользователь читать исходный объект.

-  `$userId` — идентификатор пользователя.

```php
if (!$provider->hasAccess(7))
{
    throw new \RuntimeException('Нет доступа к исходному объекту');
}
```

### Класс DataProviderManager

Класс `Bitrix\DocumentGenerator\DataProviderManager` создает провайдеры, переходит по составным путям, формирует список плейсхолдеров и проверяет доступ.

В примерах ниже переменная `$manager` содержит экземпляр `DataProviderManager`. Переменная `$provider` содержит загруженный провайдер заказа, а класс `OrderDataProvider` импортирован через `use`.

#### Проверить класс провайдера

Метод `checkProviderName($providerClassName, $moduleId = null): bool` проверяет, что класс наследует `DataProvider`. Если указан модуль, метод также ищет класс среди провайдеров этого модуля. Встроенные классы `ArrayDataProvider` и `DataProvider\User` не требуют поиска в реестре модуля.

-  `$providerClassName` — полное имя класса провайдера,

-  `$moduleId` — идентификатор модуля. По умолчанию `null`.

```php
$isProvider = $manager->checkProviderName(
    OrderDataProvider::class,
    'mycompany.orders'
);
```

#### Создать провайдер

Метод `getDataProvider($providerClassName, $value, array $options = [], DataProvider $parentDataProvider = null): ?DataProvider` создает провайдер и может применить зарегистрированную подмену класса. Возвращает объект провайдера или `null`, если класс не прошел проверку.

-  `$providerClassName` — полное имя класса провайдера,

-  `$value` — исходное значение для конструктора провайдера,

-  `$options` — опции провайдера. По умолчанию пустой массив,

-  `$parentDataProvider` — родительский провайдер для вложенного объекта. По умолчанию `null`.

```php
$sourceId = 25;
$provider = $manager->getDataProvider(
    OrderDataProvider::class,
    $sourceId
);
```

Менеджер повторно использует провайдер для одинакового класса, исходного значения и опций. Кеш действует до конца PHP-скрипта, поэтому после изменения исходного объекта не читайте его через уже созданный провайдер.

Для наследников `ArrayDataProvider` и `HashDataProvider` менеджер учитывает в кеше и родительский провайдер. Для остальных классов два родителя с одинаковым исходным значением получат один дочерний провайдер, связанный с первым родителем. Поэтому данные в виде массива передавайте в наследник `HashDataProvider`, иначе проверка доступа может обратиться к чужому родителю.

#### Получить значение по пути

Метод `getDataProviderValue(DataProvider $dataProvider, $placeholder)` возвращает значение простого или составного поля либо `false`, если путь нельзя разрешить.

-  `$dataProvider` — провайдер, с которого начинается путь,

-  `$placeholder` — код поля или составной путь к нему.

```php
$clientName = $manager->getDataProviderValue(
    $provider,
    'CLIENT.NAME'
);
```

#### Получить список плейсхолдеров

Метод `getProviderPlaceholders($providerClassName, array $placeholders = [], array $options = [], $isCopyFields = false): array` возвращает список доступных плейсхолдеров.

-  `$providerClassName` — полное имя класса провайдера,

-  `$placeholders` — коды плейсхолдеров, которые нужно оставить в результате, например `['ClientName']`. По умолчанию пустой массив, метод возвращает все поля,

-  `$options` — опции, которые метод передаст в конструктор провайдера. По умолчанию пустой массив,

-  `$isCopyFields` — `true`, чтобы включить в результат поля-копии. У такого поля в `OPTIONS` задан ключ `COPY` с кодом исходного поля. По умолчанию `false`.

```php
$placeholders = $manager->getProviderPlaceholders(
    OrderDataProvider::class
);
```

Ключ результата — код плейсхолдера без точек и подчеркиваний, например `ClientName`. Значение — описание поля с ключами из `getFields()`, в котором метод заменяет и добавляет два ключа:

-  `VALUE` — путь к полю от провайдера, например `CLIENT.NAME`. Этот путь принимает `getDataProviderValue()`, если в нем нет элемента списка,

-  `GROUP` — массив названий полей от корня до текущего поля.

#### Проверить доступ к данным

Метод `checkDataProviderAccess(DataProvider $dataProvider, $userId = null): bool` проверяет доступ и кеширует результат для пары «провайдер — пользователь».

-  `$dataProvider` — проверяемый провайдер,

-  `$userId` — идентификатор пользователя. По умолчанию `null`.

```php
$hasAccess = $manager->checkDataProviderAccess($provider, 7);
```

## Описать поля провайдера {#describe-fields}

Метод `getFields()` возвращает массив, где ключ — внутренний код поля, а значение — его описание. Используйте коды без точек. Точка разделяет уровни дерева провайдеров.

#|
|| **Ключ** | **Когда нужен** | **Назначение** ||
|| `TITLE` | Для поля, которое показывается в списке | Понятное название поля ||
|| `VALUE` | Для вычисляемого значения или связи | Имя другого поля либо вызываемый обработчик ||
|| `TYPE` | Для специального представления | Тип `IMAGE`, `STAMP`, `DATE`, `TEXT`, `NAME`, `PHONE` или [класс-наследник `Value`](#create-value-class). Для `IMAGE` и `STAMP` верните строку с путем к файлу в папке `/upload/`, например результат `CFile::GetPath($fileId)`, или URL с протоколом `http` либо `https`. Файлы из других папок модуль не вставит ||
|| `FORMAT` | Если формат по умолчанию не подходит | Массив настроек класса значения:

-  `format` — формат для типов `DATE`, `NAME` и `PHONE`. Для даты используйте формат PHP, например `d.m.Y`,
-  `case` — падеж для типа `NAME`,
-  `mseparator` и `mfirst` — разделитель и вывод только первого элемента для списка простых значений.

Допустимые значения приведены в разделе [Форматировать значения](./templates-and-fields.md#formatirovat-znacheniya). Логические настройки передавайте как `true` или `false` ||
|| `PROVIDER` | Для связанного объекта | Класс вложенного провайдера ||
|| `OPTIONS` | Для настройки вложенного провайдера | Массив опций, который получит конструктор вложенного провайдера. Ключи для `ArrayDataProvider` перечислены в разделе [Добавить множественный провайдер](#add-array-provider) ||
|| `REQUIRED` | Для обязательного поля | Значение `Y` включает проверку заполнения, если поле указано в шаблоне коротким кодом, например `{Number}` ||
|| `HIDE_ROW` | Для изображения, печати или множественного поля в DOCX | Значение `Y` разрешает удалить строку или абзац при пустом результате поля поддерживаемого типа ||
|#

Базовый класс `DataProvider` объявляет защищенное свойство `$data`. Наследник заполняет его данными исходного объекта, например в конструкторе. Если в `$data` есть значение с кодом запрошенного поля, метод `getValue()` возвращает его. Если значения нет или оно равно `null`, менеджер вычисляет его по `VALUE`, а для поля без `VALUE` возвращает `false`. В качестве обработчика используйте метод текущего провайдера, объект с методом или замыкание. Обработчик получает код поля.

Сохраняйте описание полей в защищенном свойстве `$fields`. Метод `getValue()` берет из него `TYPE` и `FORMAT`. Если вернуть массив из `getFields()` и не заполнить свойство, настройки формата не применятся.

```php
public function getFields(): array
{
    if ($this->fields === null)
    {
        $this->fields = [
            'NUMBER' => [
                'TITLE' => 'Номер заказа',
                'VALUE' => [$this, 'getNumber'],
                'REQUIRED' => 'Y',
            ],
            'DATE' => [
                'TITLE' => 'Дата заказа',
                'VALUE' => [$this, 'getDate'],
                'TYPE' => static::FIELD_TYPE_DATE,
            ],
        ];
    }

    return $this->fields;
}
```

Возвращайте из провайдера предметные данные. Представление даты, имени, телефона, изображения или другого специального значения задавайте через `TYPE`, чтобы формат зависел от шаблона и контекста генерации, а не от способа загрузки объекта.

### Создать свой тип значения {#create-value-class}

Если встроенных типов не хватает, создайте наследник абстрактного класса `Bitrix\DocumentGenerator\Value` и укажите его имя в `TYPE`. Менеджер создает объект и передает в конструктор значение поля и массив `FORMAT`. Для пустого значения, кроме числа `0`, объект не создается.

Методы класса:

-  `toString($modifier = '')` — обязательный. Возвращает строку, которая попадет в документ. В `$modifier` приходит модификатор из плейсхолдера,

-  `getOptions($modifier)` — объединяет настройки по умолчанию, `FORMAT` и модификатор. Вызывайте его в `toString()`,

-  `getDefaultOptions()` — возвращает настройки по умолчанию. Переопределите его, если у типа есть настройки.

Исходное значение хранится в защищенном свойстве `$value`.

Если формат зависит от региона, получите настройки внутри методов класса через `DataProviderManager::getInstance()`:

-  `getCulture()` — объект [`Bitrix\Main\Context\Culture`](../../api-reference/main/context/culture/index.md) с форматами даты, имени и числа для региона шаблона,

-  `getContext()` — контекст генерации. Методы `getRegion()`, `getTimezone()` и `getUserId()` возвращают регион, часовой пояс и пользователя.

**Пример.** Класс переводит граммы в килограммы:

```php
namespace MyCompany\Orders\Document;

use Bitrix\DocumentGenerator\Value;

final class Weight extends Value
{
    public function toString($modifier = ''): string
    {
        $options = $this->getOptions($modifier);
        $precision = (int)$options['precision'];

        return number_format((float)$this->value / 1000, $precision, ',', ' ') . ' ' . $options['unit'];
    }

    protected static function getDefaultOptions(): array
    {
        return ['precision' => 1, 'unit' => 'кг'];
    }
}
```

Укажите класс в описании поля: `'TYPE' => Weight::class`. Для значения `1550` в документ попадет `1,6 кг`, а с модификатором `precision=2,unit=kg` — `1,55 kg`.

## Создать и проверить провайдер

Чтобы создать провайдер и получить значения его полей, получите менеджер через `DataProviderManager::getInstance()`. Метод `getDataProvider()` проверяет имя класса, применяет зарегистрированную подмену провайдера и вызывает конструктор с исходным значением и опциями.

В примере используется класс `OrderDataProvider` из раздела [Создать собственный провайдер](#create-own-provider). Он размещен в модуле `mycompany.orders`. Если модуля еще нет, вместо `Loader::requireModule()` подключите файл с классами через `require_once`.

```php
<?php

use MyCompany\Orders\Document\OrderDataProvider;
use Bitrix\DocumentGenerator\DataProviderManager;
use Bitrix\Main\Loader;

if (!Loader::includeModule('documentgenerator'))
{
    throw new \RuntimeException('Модуль documentgenerator не установлен');
}

// Модуль с классом OrderDataProvider
Loader::requireModule('mycompany.orders');

$sourceId = 25;
$manager = DataProviderManager::getInstance();
$provider = $manager->getDataProvider(OrderDataProvider::class, $sourceId);

if ($provider === null || !$provider->isLoaded())
{
    throw new \RuntimeException('Исходный объект не найден');
}

$userId = 7;
if (!$manager->checkDataProviderAccess($provider, $userId))
{
    throw new \RuntimeException('Нет доступа к исходному объекту');
}

$number = $provider->getValue('NUMBER');
$clientName = $manager->getDataProviderValue($provider, 'CLIENT.NAME');

if ($number === false || $clientName === false)
{
    throw new \RuntimeException('Поле провайдера не найдено или недоступно');
}
```

Поскольку `false` может быть как признаком ошибки при разрешении пути, так и значением самого поля, проверяйте результат с учетом типа поля. Пустая строка, `0` и `null` также могут быть корректными данными.

Чтобы проверить, какие поля доступны, получите список плейсхолдеров. Каждое поле представлено в нем отдельным элементом с кодом плейсхолдера в ключе и путем в `VALUE`. Загружать реальный исходный объект для этого не нужно.

```php
$fields = $manager->getProviderPlaceholders(OrderDataProvider::class);

foreach ($fields as $placeholder => $field)
{
    $title = $field['TITLE'] ?? $placeholder;
    // Например, ClientName (CLIENT.NAME): Имя клиента
    echo $placeholder . ' (' . $field['VALUE'] . '): ' . $title . PHP_EOL;
}
```

Менеджер создает провайдер с техническим исходным значением, чтобы обойти его поля. Поэтому `getFields()` должен описывать структуру и при незагруженном объекте. Не загружайте связанные объекты в этом методе. Получайте их в обработчиках `VALUE` только при чтении соответствующего поля.

### Добавить вложенный провайдер

Для связи с одним объектом укажите класс в `PROVIDER`, а в `VALUE` верните исходное значение, которое принимает его конструктор. Менеджер свяжет дочерний провайдер с родительским.

```php
'CLIENT' => [
    'TITLE' => 'Клиент',
    'VALUE' => [$this, 'getClientId'],
    'PROVIDER' => ClientDataProvider::class,
],
```

Если `VALUE` вернул массив вариантов с ключами `VALUE`, `TITLE` и `SELECTED`, выбранным считается вариант, у которого `SELECTED` равен `true`. Если такого варианта нет, менеджер отмечает первый. Такой список подходит, когда связанный объект выбирают из нескольких.

```php
// Обработчик VALUE поля CLIENT
return [
    ['VALUE' => 7, 'TITLE' => 'Покупатель', 'SELECTED' => true],
    ['VALUE' => 12, 'TITLE' => 'Плательщик', 'SELECTED' => false],
];
```

Чтобы выбрать другой вариант для документа, передайте в [`Document::setValues()`](./document-generation.md#peredat-dopolnitelnye-znacheniya) код поля и `VALUE` варианта. Код укажите без `SOURCE`:

```php
$document->setValues(['CLIENT' => 12]);
```

При генерации документ создает вложенный провайдер по выбранному варианту. При прямом чтении менеджер возвращает весь список, поэтому `getDataProviderValue($provider, 'CLIENT.NAME')` для такого поля вернет `false`.

Если исходное значение — массив, а вложенный класс не наследует `ArrayDataProvider` или `HashDataProvider`, менеджер не создает дочерний провайдер автоматически и возвращает массив. Сначала выберите один элемент или используйте класс, который принимает массив.

Класс `HashDataProvider` подходит для одного объекта, который уже представлен ассоциативным массивом. Метод `setData()` оставляет только ключи из `getFields()`. Наследник описывает поля, а данные не нужно загружать отдельным запросом. В отличие от `ArrayDataProvider`, этот класс не обходит набор однотипных объектов и не создает повторяемый блок.

**Пример.** Опишите поля контакта в наследнике `HashDataProvider`:

```php
use Bitrix\DocumentGenerator\DataProvider\HashDataProvider;

final class ContactDataProvider extends HashDataProvider
{
    public function getFields(): array
    {
        return $this->fields ??= [
            'NAME' => ['TITLE' => 'Имя'],
            'EMAIL' => ['TITLE' => 'Электронная почта'],
        ];
    }
}
```

Передайте конструктору ассоциативный массив с ключами `NAME` и `EMAIL`. Метод `setData()` использует `isset()`, поэтому не сохраняет ключ со значением `null`. Если нужно различать отсутствующий ключ и значение `null`, не используйте базовый `setData()`. Реализуйте загрузку данных в собственном провайдере.

### Добавить множественный провайдер {#add-array-provider}

Для повторяемого набора используйте `ArrayDataProvider`. Обработчик `VALUE` должен вернуть массив объектов дочернего провайдера, а в `OPTIONS` опишите один элемент:

-  `ITEM_PROVIDER` — класс провайдера элемента, строка. Обязательный ключ. Если класс не наследует `DataProvider`, конструктор выбросит исключение `Bitrix\Main\ArgumentTypeException`,

-  `ITEM_NAME` — код элемента в пути к полю, строка. Обязательный ключ. Со значением `ITEM` путь к названию позиции будет `ITEMS.ITEM.NAME`,

-  `ITEM_TITLE` — название элемента для списка полей, строка. Передавайте ключ вместе с `ITEM_PROVIDER` и `ITEM_NAME`, иначе PHP выдаст предупреждение. Пустая строка допустима,

-  `ITEM_OPTIONS` — массив опций, с которыми менеджер создает провайдер элемента при построении списка полей. Необязательный ключ. При создании элементов в обработчике `VALUE` передайте те же опции в `getDataProvider()`.

```php
'ITEMS' => [
    'TITLE' => 'Позиции заказа',
    'VALUE' => [$this, 'getItems'],
    'PROVIDER' => ArrayDataProvider::class,
    'OPTIONS' => [
        'ITEM_PROVIDER' => LineDataProvider::class,
        'ITEM_NAME' => 'ITEM',
        'ITEM_TITLE' => 'Позиция заказа',
    ],
],
```

Класс `ArrayDataProvider` реализует `Iterator` и `Countable`. Он также предоставляет поле `NUMBER` с количеством элементов и поле `INDEX` с номером текущего элемента. Номер в поле `INDEX` начинается с единицы. Для каждого элемента списка создавайте дочерний провайдер через менеджер и передавайте текущий объект как родительский:

```php
public function getItems(): array
{
    $items = [];
    foreach ($this->loadItemData() as $itemData)
    {
        $item = DataProviderManager::getInstance()->getDataProvider(
            LineDataProvider::class,
            $itemData,
            [],
            $this
        );

        if ($item !== null)
        {
            $items[] = $item;
        }
    }

    return $items;
}
```

Если поле без `PROVIDER` возвращает массив простых значений, менеджер обрабатывает его по количеству и типу элементов:

-  несколько непустых значений оборачивает в `Value\Multiple`,

-  одно значение, кроме даты, оставляет одиночным,

-  пустой список преобразует в `null`,

-  массив поля типа `NAME` обрабатывает как состав имени.

Тело выводит подготовленные значения в одном плейсхолдере. Используйте `ArrayDataProvider`, когда у каждого элемента есть собственные поля и фрагмент шаблона должен повторяться.

В шаблоне DOCX поставьте маркеры начала и конца блока с кодом списка без `SOURCE`. В плейсхолдерах полей укажите полный путь с кодом элемента из `ITEM_NAME`:

```text
{ITEMS.BLOCK_START}
{SOURCE.ITEMS.ITEM.NAME} — {SOURCE.ITEMS.ITEM.PRICE}
{ITEMS.BLOCK_END}
```

Вместо полного пути подходит код плейсхолдера, например `{ItemsItemName}`. Ограничения повторяемого блока описаны в статье [Шаблоны, поля и форматирование](./templates-and-fields.md#repeat-block-for-object-list).

Получайте данные элементов одним запросом и передавайте подготовленные массивы дочерним провайдерам. В примере метод `getItems()` передает подготовленный массив `$itemData` в `LineDataProvider`. Не загружайте каждую строку списка отдельным запросом, если исходный модуль поддерживает пакетное чтение.

### Изменить элементы множественного провайдера

Измените содержимое `ArrayDataProvider`, если перед обработкой документа нужно отфильтровать, добавить или заменить элементы. Например, получите множественное поле в обработчике события `onBeforeProcessDocument` и измените созданный объект провайдера.

Методы изменения списка принимают индекс, который начинается с нуля:

-  `getItemByIndex(int $index)` возвращает элемент с указанным индексом или `null`, если элемента нет,

-  `replaceItem(int $index, $item)` заменяет существующий элемент и возвращает текущий `ArrayDataProvider`. Если элемента нет, метод выбрасывает исключение PHP `\OutOfRangeException`,

-  `addItem($item)` добавляет элемент в конец и возвращает новое количество элементов. Возвращенное число не является индексом добавленного элемента,

-  `deleteItemByIndex(int $index)` удаляет элемент, заново нумерует оставшиеся индексы и возвращает текущий `ArrayDataProvider`.

Обработчик получает документ в параметре события `document`. Для доступа к данным используйте методы:

-  `Document::getProvider()` возвращает корневой провайдер документа или `null`,

-  `HashDataProvider::getData()` возвращает массив данных элемента,

-  `HashDataProvider::setData(array $data)` заменяет данные элемента и оставляет только ключи из `getFields()`.

**Пример.** Обработчик оставляет только первый элемент поля `ITEMS` и изменяет его название. Событие срабатывает для всех документов портала, поэтому обработчик сначала проверяет класс корневого провайдера. Классы `OrderDataProvider` и `LineDataProvider`, наследник `HashDataProvider`, приведены в разделе [Создать собственный провайдер](#create-own-provider).

```php
namespace MyCompany\Orders;

use Bitrix\DocumentGenerator\DataProvider\ArrayDataProvider;
use Bitrix\DocumentGenerator\DataProvider\HashDataProvider;
use Bitrix\DocumentGenerator\Document;
use Bitrix\Main\Event;
use MyCompany\Orders\Document\OrderDataProvider;

final class DocumentItemsHandler
{
    public static function prepareItems(Event $event): void
    {
        $document = $event->getParameter('document');

        if (!$document instanceof Document)
        {
            return;
        }

        $provider = $document->getProvider();

        if (!$provider instanceof OrderDataProvider)
        {
            return;
        }

        $items = $provider->getValue('ITEMS');

        if (!$items instanceof ArrayDataProvider)
        {
            return;
        }

        $firstItem = $items->getItemByIndex(0);

        if ($firstItem instanceof HashDataProvider)
        {
            $data = $firstItem->getData();
            $data['NAME'] = 'Основная позиция';
            $firstItem->setData($data);
        }

        while (count($items) > 1)
        {
            $items->deleteItemByIndex(count($items) - 1);
        }
    }
}
```

Зарегистрируйте обработчик при установке своего модуля:

```php
use Bitrix\Main\EventManager;
use MyCompany\Orders\DocumentItemsHandler;

EventManager::getInstance()->registerEventHandler(
    'documentgenerator',
    'onBeforeProcessDocument',
    'mycompany.orders',
    DocumentItemsHandler::class,
    'prepareItems'
);
```

При удалении модуля снимите обработчик с теми же аргументами, как показано в разделе [Зарегистрировать корневой провайдер](#register-root-provider). Порядок вызова события и ограничение на повторную обработку документа описаны в разделе «Перед обработкой тела» статьи [События и расширение модуля](./events-and-extension.md#before-body-processing).

## Проверить доступ к данным

Базовый `DataProvider::hasAccess()` не разрешает чтение корневого объекта. Собственный корневой провайдер должен переопределить этот метод и проверить права на исходный объект для переданного идентификатора пользователя.

```php
public function hasAccess($userId): bool
{
    return $this->isLoaded()
        && (int)$userId > 0
        && $this->order->getUserId() === (int)$userId;
}
```

В этом примере доступ разрешен только покупателю заказа. Свойство `$order` и загрузка заказа показаны в разделе [Создать собственный провайдер](#create-own-provider). Если документы должны читать сотрудники, реализуйте проверку их прав отдельно.

Для вложенного провайдера базовая реализация делегирует проверку родительскому, если дочерний объект загружен. Переопределите ее, когда у связанного объекта есть собственная модель доступа.

Метод `DataProviderManager::checkDataProviderAccess()` кеширует результат для пары «провайдер — пользователь». Если переданный идентификатор пользователя не задан или равен `0`, менеджер сначала берет идентификатор пользователя из `Driver`. Проверка пропускается только тогда, когда итоговый идентификатор равен `0`. В пользовательском сценарии передавайте положительный идентификатор и проверяйте результат до ручного чтения данных:

```php
$userId = 7;
if (!$manager->checkDataProviderAccess($provider, $userId))
{
    throw new \RuntimeException('Нет доступа к исходному объекту');
}

$number = $provider->getValue('NUMBER');
```

Во время генерации менеджер проверяет вложенный провайдер, только если проверка доступа включена методом `Document::setIsCheckAccess(true)` или вызовом `Document::hasAccess()`. Порядок вызовов описан в разделе [Включить проверку данных при генерации](./permissions.md#enable-data-check).

Элементы `ArrayDataProvider` по отдельности не проверяются. Если пользователю доступен хотя бы один элемент или родительский провайдер, в документ попадет весь список. Поэтому отбирайте доступные элементы в обработчике `VALUE`, который возвращает список.

Вызов `checkProviderName()` без идентификатора модуля подтверждает наследование, но не регистрацию и не права на конкретный исходный объект.

## Создать собственный провайдер {#create-own-provider}

Собственный провайдер объединяет загрузку исходного объекта, описание полей и проверку доступа. В примере ниже заказ загружается через `Bitrix\Sale\Order`, данные клиента — через [`Bitrix\Main\UserTable`](../../api-reference/main/user-table/index.md), а позиции — из корзины заказа. Провайдер разрешает чтение только пользователю, чей идентификатор записан в заказе как `USER_ID`.

Для запуска нужны установленные модули `documentgenerator` и `sale`, существующий заказ и авторизация под его покупателем. Поля клиента берутся из учетной записи пользователя, а не из свойств заказа.

Для проверки сохраните оба блока с классами в одном файле `/local/php_interface/include/order-data-provider.php`: сначала `OrderDataProvider`, затем `ClientDataProvider` и `LineDataProvider`. Во втором блоке не добавляйте новый открывающий тег PHP. Чтобы использовать провайдер в шаблонах, перенесите классы в свой модуль, как описано в разделе [Зарегистрировать корневой провайдер](#register-root-provider).

**Пример.** Провайдер принимает идентификатор заказа, загружает номер и дату, а данные клиента и позиции получает при чтении соответствующих полей.

```php
<?php

namespace MyCompany\Orders\Document;

use Bitrix\DocumentGenerator\DataProvider;
use Bitrix\DocumentGenerator\DataProvider\ArrayDataProvider;
use Bitrix\DocumentGenerator\DataProvider\HashDataProvider;
use Bitrix\DocumentGenerator\DataProviderManager;
use Bitrix\DocumentGenerator\Nameable;
use Bitrix\Main\Loader;
use Bitrix\Main\UserTable;
use Bitrix\Sale\Order;
use RuntimeException;

class OrderDataProvider extends DataProvider implements Nameable
{
    protected ?Order $order = null;

    public function __construct($source, array $options = [])
    {
        parent::__construct($source, $options);

        if (!Loader::includeModule('sale'))
        {
            throw new RuntimeException('Модуль sale не установлен');
        }

        $orderId = (int)$source;
        $this->order = $orderId > 0 ? Order::load($orderId) : null;
        $this->data = $this->order !== null
            ? [
                'NUMBER' => $this->order->getField('ACCOUNT_NUMBER'),
                'DATE' => $this->order->getField('DATE_INSERT'),
                'CLIENT_ID' => $this->order->getUserId(),
            ]
            : null;
    }

    public function isLoaded(): bool
    {
        return $this->order !== null;
    }

    public static function getLangName(): string
    {
        return 'Заказ';
    }

    public function isRootProvider(): bool
    {
        return true;
    }

    public function hasAccess($userId): bool
    {
        return $this->isLoaded()
            && (int)$userId > 0
            && $this->order->getUserId() === (int)$userId;
    }

    public function getFields(): array
    {
        if ($this->fields === null)
        {
            // Описать простые, вложенные и множественные поля
            $this->fields = [
                'NUMBER' => [
                    'TITLE' => 'Номер заказа',
                    'REQUIRED' => 'Y',
                ],
                'DATE' => [
                    'TITLE' => 'Дата заказа',
                    'TYPE' => static::FIELD_TYPE_DATE,
                ],
                'CLIENT' => [
                    'TITLE' => 'Клиент',
                    'VALUE' => [$this, 'getClientId'],
                    'PROVIDER' => ClientDataProvider::class,
                ],
                'ITEMS' => [
                    'TITLE' => 'Позиции заказа',
                    'VALUE' => [$this, 'getItems'],
                    'PROVIDER' => ArrayDataProvider::class,
                    'OPTIONS' => [
                        'ITEM_PROVIDER' => LineDataProvider::class,
                        'ITEM_NAME' => 'ITEM',
                        'ITEM_TITLE' => 'Позиция заказа',
                    ],
                ],
            ];
        }

        return $this->fields;
    }

    public function getClientId(): ?int
    {
        $clientId = (int)($this->data['CLIENT_ID'] ?? 0);

        return $clientId > 0 ? $clientId : null;
    }

    public function getItems(): array
    {
        // Создать провайдер для каждой позиции заказа
        $items = [];
        if (!$this->isLoaded())
        {
            return $items;
        }

        foreach ($this->order->getBasket() as $basketItem)
        {
            $itemData = [
                'NAME' => $basketItem->getField('NAME'),
                'QUANTITY' => $basketItem->getQuantity(),
                'PRICE' => $basketItem->getPrice(),
            ];
            $provider = DataProviderManager::getInstance()->getDataProvider(
                LineDataProvider::class,
                $itemData,
                [],
                $this
            );

            if ($provider !== null)
            {
                $items[] = $provider;
            }
        }

        return $items;
    }
}
```

Поля `NUMBER` и `DATE` читаются из `$data` по одноименным ключам. Для `CLIENT` обработчик возвращает идентификатор покупателя из `CLIENT_ID`, а для `ITEMS` — провайдеры позиций корзины. Не сохраняйте исходный массив позиций в `$data['ITEMS']`: иначе базовый `getValue()` вернет его напрямую вместо вызова обработчика.

Метод `isRootProvider()` возвращает `true` для провайдера, с которого документ начинает чтение данных. По этому признаку менеджер ограничивает глубину обхода, когда корневые провайдеры ссылаются друг на друга. В базовом классе метод возвращает `false`. На регистрацию провайдера и проверку прав он не влияет.

**Пример.** Вложенный провайдер клиента загружает имя и электронную почту пользователя. Провайдер строки наследует `HashDataProvider`, поэтому принимает подготовленный массив без отдельного запроса:

```php
final class ClientDataProvider extends DataProvider
{
    public function __construct($source, array $options = [])
    {
        parent::__construct($source, $options);
        if ((int)$source > 0)
        {
            $user = UserTable::getList([
                'select' => ['NAME', 'EMAIL'],
                'filter' => ['=ID' => (int)$source],
                'limit' => 1,
            ])->fetch();
            $this->data = $user ?: null;
        }
    }

    public function getFields(): array
    {
        return $this->fields ??= [
            'NAME' => ['TITLE' => 'Имя клиента'],
            'EMAIL' => ['TITLE' => 'Электронная почта'],
        ];
    }
}

final class LineDataProvider extends HashDataProvider
{
    public function getFields(): array
    {
        return $this->fields ??= [
            'NAME' => ['TITLE' => 'Название'],
            'QUANTITY' => ['TITLE' => 'Количество'],
            'PRICE' => ['TITLE' => 'Цена'],
        ];
    }
}
```

Вложенные провайдеры наследуют проверку доступа к заказу. В примере она допускает только покупателя заказа. Если вложенный объект защищен отдельными правами, добавьте собственный `hasAccess()` и для него.

**Пример.** Сохраните следующий код в `/local/check-order-provider.php` и откройте файл на сайте под учетной записью покупателя. Замените `25` идентификатором его заказа. Скрипт проверяет загрузку и доступ, затем выводит номер заказа и имя клиента.

```php
<?php

use MyCompany\Orders\Document\OrderDataProvider;
use Bitrix\DocumentGenerator\DataProviderManager;
use Bitrix\Main\Loader;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

if (!Loader::includeModule('documentgenerator'))
{
    throw new RuntimeException('Модуль documentgenerator не установлен');
}

require_once $_SERVER['DOCUMENT_ROOT'] . '/local/php_interface/include/order-data-provider.php';

$orderId = 25;
$userId = (int)$USER->GetID();
$manager = DataProviderManager::getInstance();
$provider = $manager->getDataProvider(OrderDataProvider::class, $orderId);

if ($provider === null || !$provider->isLoaded())
{
    throw new RuntimeException('Заказ не найден');
}

if ($userId <= 0 || !$manager->checkDataProviderAccess($provider, $userId))
{
    throw new RuntimeException('Нет доступа к заказу');
}

var_dump(
    $provider->getValue('NUMBER'),
    $manager->getDataProviderValue($provider, 'CLIENT.NAME')
);
```

Для этой проверки регистрация провайдера в реестре модуля не требуется. Перед использованием класса в шаблонах перенесите его в модуль и зарегистрируйте корневой провайдер.

### Зарегистрировать корневой провайдер {#register-root-provider}

Чтобы провайдер появился в списке доступных классов, разместите его в своем модуле и зарегистрируйте обработчик события `documentgenerator:onGetDataProviderList`.

Перенесите каждый класс в отдельный файл модуля `mycompany.orders`. Повторите в файле открывающий тег PHP, пространство имен и нужные `use`:

```text
/local/modules/mycompany.orders/lib/
├── document/
│   ├── orderdataprovider.php
│   ├── clientdataprovider.php
│   └── linedataprovider.php
├── documentgeneratorhandlers.php
└── documentitemshandler.php
```

Называйте папки и файлы в нижнем регистре. Генератор документов хранит имя класса провайдера в нижнем регистре, и на файловой системе с учетом регистра загрузчик не найдет по нему файл `OrderDataProvider.php`. Отдельно подключать файлы не нужно. Метод `Loader::includeModule()` связывает пространство имен `MyCompany\Orders` с папкой `lib/`, как описано в статье [Автозагрузка классов](../../framework/autoloading.md#lib-folder).

Обработчик возвращает массив описаний. Ключ — полное имя класса. Реестр приводит его к нижнему регистру, поэтому в результате `getList()` ищите класс по имени в нижнем регистре. Описание содержит обязательные ключи:

-  `NAME` — название провайдера для списка, строка,

-  `CLASS` — полное имя класса провайдера, строка,

-  `MODULE` — идентификатор модуля, строка. Он должен совпадать с `MODULE_ID` шаблона, иначе `Template::setSourceType()` не примет провайдер.

```php
namespace MyCompany\Orders;

use MyCompany\Orders\Document\OrderDataProvider;

final class DocumentGeneratorHandlers
{
    public static function getDataProviders(): array
    {
        return [
            mb_strtolower(OrderDataProvider::class) => [
                'NAME' => OrderDataProvider::getLangName(),
                'CLASS' => OrderDataProvider::class,
                'MODULE' => 'mycompany.orders',
            ],
        ];
    }
}
```

Реестр принимает только существующий класс, который наследует `DataProvider` и реализует `Bitrix\DocumentGenerator\Nameable`. Зарегистрируйте обработчик через [`EventManager`](../../api-reference/main/event-manager/index.md). Вызов поместите в метод `DoInstall()` класса модуля после регистрации модуля. Порядок установки описан в статье [Архитектура модулей](../architecture.md#ustanovit-modul).

```php
use Bitrix\Main\EventManager;
use MyCompany\Orders\DocumentGeneratorHandlers;

$eventManager = EventManager::getInstance();
$eventManager->registerEventHandler(
    'documentgenerator',
    'onGetDataProviderList',
    'mycompany.orders',
    DocumentGeneratorHandlers::class,
    'getDataProviders'
);
```

После регистрации проверьте результат через менеджер:

```php
use Bitrix\DocumentGenerator\DataProviderManager;
use Bitrix\Main\Loader;
use MyCompany\Orders\Document\OrderDataProvider;

Loader::requireModule('documentgenerator');
Loader::requireModule('mycompany.orders');

$providers = DataProviderManager::getInstance()->getList([
    'filter' => ['MODULE' => 'mycompany.orders'],
]);

if (!isset($providers[mb_strtolower(OrderDataProvider::class)]))
{
    throw new \RuntimeException('Провайдер не зарегистрирован');
}
```

При удалении модуля снимите тот же обработчик. Получите объект `EventManager` внутри метода удаления, потому что установка и удаление обычно выполняются раздельно:

```php
use Bitrix\Main\EventManager;
use MyCompany\Orders\DocumentGeneratorHandlers;

$eventManager = EventManager::getInstance();
$eventManager->unRegisterEventHandler(
    'documentgenerator',
    'onGetDataProviderList',
    'mycompany.orders',
    DocumentGeneratorHandlers::class,
    'getDataProviders'
);
```

При регистрации и удалении обработчика передавайте одинаковые идентификаторы модулей, имя события, класс и метод обработчика. Другие точки расширения смотрите в статье [События и расширение модуля](./events-and-extension.md).

## Подменить зарегистрированный провайдер

При создании объекта менеджер может заменить зарегистрированный класс совместимым наследником. Для этого используется событие `documentgenerator:onDataProviderManagerFillSubstitutionProviders`.

Формат обработчика, требования к классу замены, момент регистрации и способ отключить подмену для одного вызова описаны в разделе «Подменить провайдер наследником» статьи [События и расширение модуля](./events-and-extension.md#replace-provider-with-subclass).

## Добавить региональные фразы

Провайдер может возвращать текст, который зависит от региона шаблона. Для этого переопределите `getLangPhrasesPath()` и верните каталог с файлами `phrase_<регион>.php`.

В имени файла укажите код стандартного региона: `ru`, `by`, `kz`, `ua`, `de`, `uk`, `br`, `sp`, `mx`, `pl` или `fr`. Полный список вместе с регионами, которые добавил пользователь, возвращает `Driver::getInstance()->getRegionsList()`. Если регион шаблона не задан, менеджер использует код текущего языка, например `phrase_en.php`.

**Пример.** Файл `phrases/phrase_ru.php` возвращает массив, где ключ — код фразы, а значение — текст:

```php
<?php

return [
    'MYCOMPANY_ORDERS_PAID' => 'Оплачен',
    'MYCOMPANY_ORDERS_NOT_PAID' => 'Не оплачен',
];
```

Фразы всех провайдеров одного региона попадают в общий список. Начинайте код с имени своего модуля, чтобы не заменить чужую фразу.

Добавьте в класс `OrderDataProvider` путь к каталогу и обработчик, который возвращает фразу. В конструкторе запишите в `$data` ключ `IS_PAID` со значением `$this->order->isPaid()`, а в `getFields()` добавьте поле `PAYMENT_STATUS` с обработчиком `[$this, 'getPaymentStatus']` в `VALUE`.

```php
public function getLangPhrasesPath(): string
{
    return __DIR__ . '/phrases';
}

public function getPaymentStatus(): ?string
{
    $code = !empty($this->data['IS_PAID'])
        ? 'MYCOMPANY_ORDERS_PAID'
        : 'MYCOMPANY_ORDERS_NOT_PAID';

    return DataProviderManager::getInstance()->getLangPhraseValue($this, $code);
}
```

Если регион — числовой идентификатор, менеджер читает фразы из настроек региона модуля. Если регион строковый, он загружает соответствующий PHP-файл из каталога провайдера.

Метод `getLangPhraseValue($dataProvider, $code)` возвращает текст фразы. Если файла региона или кода в нем нет, результат — `null`. Если провайдер не переопределил `getLangPhrasesPath()`, результат — пустая строка.

Региональные фразы предназначены для предметного текста, например статуса оплаты. Форматы дат, имен и телефонов задавайте типом поля и региональными настройками контекста.

## Обработать ошибки и рекурсивные связи

Ошибки провайдера возникают на разных уровнях: при проверке класса, загрузке исходного объекта, чтении поля, переходе к связи и проверке доступа. Проверяйте уровни по порядку, чтобы отличить неверную структуру провайдера от отсутствия данных или прав. Отдельно контролируйте рекурсивные связи. Менеджер ограничивает диагностический обход, но не исправляет структуру дерева.

#|
|| **Ситуация** | **Результат API** | **Что проверить** ||
|| Класс не наследует `DataProvider` | `getDataProvider()` возвращает `null` | Пространство имен, автозагрузку и базовый класс ||
|| Исходный объект не найден | `isLoaded()` возвращает `false` | Тип и значение `$source`, результат загрузки ||
|| Поле не описано | `getDataProviderValue()` возвращает `false` | Код поля и результат `getFields()` ||
|| Связь вернула пустое значение | Вложенный провайдер не создается | Обработчик `VALUE` и данные связи ||
|| Пользователь не имеет доступа | При включенной проверке составное значение становится `false` | `hasAccess()`, идентификатор пользователя и контекст документа ||
|| Множественное поле пусто | Если обработчик вернул пустой массив, `ArrayDataProvider` не создается. Если вернул `new ArrayDataProvider([])`, список создается без элементов | Запрос списка, создание дочерних провайдеров и [вывод пустого списка](./templates-and-fields.md#empty-list) ||
|| Путь образует цикл | Построение списка плейсхолдеров может не завершиться | Направление связей и границы дерева ||
|#

При построении списка плейсхолдеров менеджер ограничивает глубину цепочки только для провайдеров, у которых `isRootProvider()` возвращает `true`. Цикл из остальных провайдеров он не останавливает. Поэтому проверьте связи по коду: пройдите от корневого провайдера по ключам `PROVIDER` и `ITEM_PROVIDER` и убедитесь, что ни одна ветвь не возвращается к уже пройденному классу.

Если провайдеры ссылаются друг на друга, разорвите цикл. На обратной стороне связи оставьте только идентификатор и простые поля.

Не запускайте загрузку всех связанных объектов в `getFields()`. Описывайте структуру заранее, а данные получайте обработчиками `VALUE`. Такой подход уменьшает число запросов при построении списка полей и позволяет менеджеру запрашивать только нужные ветви дерева.

## Проверить провайдер перед генерацией

Перед привязкой класса к шаблону выполните проверки.

1. Убедитесь, что модуль `documentgenerator` и модуль провайдера подключаются.

2. Проверьте, что класс наследует `DataProvider`, а корневой класс реализует `Nameable`.

3. Убедитесь, что метод `getFields()` возвращает одинаковую структуру для загруженного и технического исходного значения.

4. Проверьте, что метод `isLoaded()` отличает найденный объект от отсутствующего.

5. Убедитесь, что метод `hasAccess()` использует права исходного модуля.

6. Проверьте, что обработчики `VALUE` возвращают тип, который ожидают `TYPE` и `PROVIDER`.

7. Убедитесь, что элементы `ArrayDataProvider` являются объектами дочернего провайдера.

8. Проверьте, что неизвестное поле, пустая связь и пустой список обрабатываются без необработанного исключения.

9. Убедитесь, что связи провайдеров не создают бесконечный цикл. Пройдите по ключам `PROVIDER` и `ITEM_PROVIDER`: ни одна ветвь не должна возвращаться к уже пройденному классу.

10. Проверьте, что зарегистрированный класс присутствует в результате `DataProviderManager::getList()`.

После проверки структуры выполните пробную генерацию от имени пользователя с доступом к исходному объекту. Обработайте ошибки из результата `Document::getFile()`. Получение значения провайдера подтверждает только доступность данных, но не успешную обработку тела и сохранение файла.

## Связанные материалы

-  [Шаблоны, поля и форматирование](./templates-and-fields.md) — использование полей провайдера в плейсхолдерах.

-  [Документы](./document-generation.md) — передача исходного объекта при генерации.

-  [Права доступа](./permissions.md) — сочетание разрешений модуля и проверки данных провайдера.

-  [События и расширение модуля](./events-and-extension.md) — регистрация и подмена классов провайдеров.
