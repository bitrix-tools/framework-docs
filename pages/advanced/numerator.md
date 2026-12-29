---
title: Нумератор
description: 'Нумератор Bitrix Framework: класс Bitrix\Main\Numerator\Numerator генерирует номера документов и заказов по шаблону со служебными словами {NUMBER}, {YEAR}, {RANDOM}. Создание, загрузка, изменение и удаление нумератора, независимые счетчики, собственный генератор.'
---

Нумератор генерирует номера по шаблону — например, номера документов, счетов или заказов. В шаблоне используются служебные слова `{NUMBER}`, `{YEAR}`, `{RANDOM}` и другие. Нумератор хранит настройки и счетчики в базе данных, поэтому номера продолжаются между запросами. Одновременные вызовы `getNext` для одного счетчика получают разные номера.

Все методы нумератора — в классе [`\Bitrix\Main\Numerator\Numerator`](../api-reference/main/numerator/numerator/index.md) модуля `main`. Подключать модуль не нужно.

Нумератор [создают и сохраняют](#create) один раз. При выдаче номера нумератор [загружают](#load) по идентификатору или [символьному коду](#load-by-code) и [получают номер](#issue-number) методом `getNext`.

## Логика работы

Нумератор состоит из генераторов — классов, которые подставляют значения вместо служебных слов.

Тип нумератора — строка, которую задают ключом `type` при [создании](#create). Тип определяет, какие генераторы доступны нумератору. Базовые генераторы работают с любым типом, дополнительные — только со своим.

Метод `getTemplateWordsForType` возвращает служебные слова, доступные для типа. Ключ массива — тип генератора, то есть значение метода `getType()` его класса, значение — список его слов. С тем же ключом настройки генератора передают в [конфигурации](#config). Метод принимает один параметр — тип нумератора. Варианты значения:

-  тип нумератора — метод вернет слова генераторов этого типа и генераторов, доступных всем типам,

-  `'ALL'` или константа `Numerator::NUMERATOR_ALL_GENERATORS_TYPE` — метод вернет слова всех генераторов,

-  без параметра — метод вернет слова генераторов, доступных всем типам.

**Пример.** Получение слов генераторов, доступных всем типам:

```php
use Bitrix\Main\Numerator\Numerator;

$templateWords = Numerator::getTemplateWordsForType();
```

**Пример.** Результат вызова `Numerator::getTemplateWordsForType()` без параметра:

```php
[
    'Bitrix_Main_Numerator_Generator_SequentNumberGenerator' => [
        '{NUMBER}',
    ],
    'Bitrix_Main_Numerator_Generator_DateNumberGenerator' => [
        '{DAY}',
        '{MONTH}',
        '{YEAR}',
    ],
    'Bitrix_Main_Numerator_Generator_RandomNumberGenerator' => [
        '{RANDOM}',
    ],
    'Bitrix_Main_Numerator_Generator_PrefixNumberGenerator' => [
        '{PREFIX}',
    ],
];
```

Вызов `Numerator::getTemplateWordsForType('DOCUMENT')` вернет тот же массив и слова генератора модуля `documentgenerator`, если модуль установлен.

### Базовые генераторы

Четыре базовых генератора доступны нумераторам любого типа. Классы генераторов находятся в пространстве имен `\Bitrix\Main\Numerator\Generator`.

#|
|| **Генератор** | **Служебные слова** ||
|| [`RandomNumberGenerator`](../api-reference/main/numerator/generator/random-number-generator/index.md) |`{RANDOM}` — случайная строка из заглавных латинских букв и цифр, по умолчанию из пяти символов ||
|| [`DateNumberGenerator`](../api-reference/main/numerator/generator/date-number-generator/index.md) |`{DAY}` — день месяца в момент генерации номера. Генератор берет день по краткому формату даты из региональных настроек и оставляет только цифры. Для формата `DD.MM.YYYY` — две цифры с ведущим нулем, например `01` или `23`
`{MONTH}` — месяц в момент генерации номера. Генератор берет месяц по краткому формату даты из региональных настроек и оставляет только цифры. Для формата `DD.MM.YYYY` — две цифры с ведущим нулем, например `03` или `11`
`{YEAR}` — год в момент генерации номера из четырех цифр ||
|| [`SequentNumberGenerator`](../api-reference/main/numerator/generator/sequent-number-generator/index.md) | `{NUMBER}` — последовательный номер из счетчика нумератора ||
|| [`PrefixNumberGenerator`](../api-reference/main/numerator/generator/prefix-number-generator/index.md) | `{PREFIX}` — фиксированный текст, который задан в настройках ||
|#

**Пример.** Нумератор из раздела [Создать нумератор](#create) с шаблоном `{PREFIX}__{YEAR}/{NUMBER}--{RANDOM}` и параметрами `prefix = 'DOC'`, `length = 6` для `{RANDOM}`, `start = 3` и `step = 2`. Последовательные номера — `3`, `5`, `7`. Для первого номера в 2025 году преобразование выглядит так:

```text
Шаблон:      {PREFIX}__{YEAR}/{NUMBER}--{RANDOM}
               ↓          ↓       ↓         ↓
Генераторы:  Prefix     Date   Sequent   Random
               ↓          ↓       ↓         ↓
Значения:    'DOC'     '2025'    '3'    'A3F9K2'

Готовый номер:  DOC__2025/3--A3F9K2
```

### Дополнительные генераторы

Дополнительные генераторы регистрируют модули продукта. Слова такого генератора доступны только нумератору его типа. Если указать в шаблоне слово генератора другого типа, нумератор оставит это слово в номере без замены. Например, нумератор типа `VENDOR_MODULE_DOC` с шаблоном `{ORDER_ID}-{NUMBER}` выдаст номер `{ORDER_ID}-1`.

Тип `DOCUMENT` добавляет модуль [`documentgenerator`](../modules/documentgenerator/document-generation.md), типы `CRM_QUOTE` и `CRM_INVOICE` — модуль [`crm`](../modules/crm/overview.md), тип `ORDER` — модуль [`sale`](../modules/sale/overview.md).

#|
|| **Тип нумератора** | **Служебные слова** ||
|| `DOCUMENT` | `{CLIENT_ID}` — идентификатор клиента
`{SELF_ID}` — идентификатор объекта с данными
`{SELF_COMPANY_ID}` — идентификатор компании ||
|| `CRM_QUOTE` |`{QUOTE_ID}` — номер предложения
`{USER_ID_QUOTES_COUNT}` — идентификатор пользователя и число его предложений ||
|| `CRM_INVOICE` |`{INVOICE_ID}` — номер счета
`{USER_ID_INVOICES_COUNT}` — идентификатор пользователя и число его счетов ||
|| `ORDER` | `{USER_ID_ORDERS_COUNT}` — идентификатор пользователя и число его заказов
`{ORDER_ID}` — номер заказа ||
|#

## Получить описание полей настроек {#settings-fields}

Метод `getSettingsFields` возвращает описание полей настроек для типа нумератора — типы полей, подписи и значения по умолчанию. По нему строят форму настроек. Метод `getConfig` возвращает текущую конфигурацию загруженного нумератора. Он описан в разделе [Изменить настройки нумератора](#update).

**Пример.** Описание полей для типа `DOCUMENT`:

```php
use Bitrix\Main\Numerator\Numerator;

$settings = Numerator::getSettingsFields('DOCUMENT');
```

Метод возвращает массив с двумя ключами:

-  `settingsFields` — поля настроек нумератора и генераторов с типами, заголовками и значениями по умолчанию,

-  `settingsWords` — названия служебных слов для интерфейса.

**Пример.** Результат для типа `DOCUMENT`, часть полей пропущена:

```php
[
    'settingsFields' => [
        'Bitrix_Main_Numerator_Numerator' => [
            ['settingName' => 'name', 'type' => 'string', 'default' => 'Нумератор 1', 'title' => 'Название нумератора'],
            ['settingName' => 'template', 'type' => 'string', 'title' => 'Шаблон номера'],
        ],
        'Bitrix_Main_Numerator_Generator_SequentNumberGenerator' => [
            ['settingName' => 'start', 'type' => 'int', 'default' => 1, 'title' => 'Начинать последовательный номер с'],
            ['settingName' => 'step', 'type' => 'int', 'default' => 1, 'title' => 'Увеличивать последовательный номер на'],
            ['settingName' => 'periodicBy', 'type' => 'array', 'title' => 'Период работы нумератора', 'values' => [
                ['settingName' => 'default', 'value' => '', 'title' => 'Постоянно'],
                ['settingName' => 'day', 'value' => 'day', 'title' => 'В пределах дня'],
                ['settingName' => 'month', 'value' => 'month', 'title' => 'В пределах месяца'],
                ['settingName' => 'year', 'value' => 'year', 'title' => 'В пределах года'],
            ]],
            ['settingName' => 'timezone', 'type' => 'array', 'values' => [...]],
            // ...
        ],
        // ...
    ],
    'settingsWords' => [
        'Bitrix_Main_Numerator_Generator_SequentNumberGenerator' => ['{NUMBER}' => 'Последовательный номер'],
        'Bitrix_Main_Numerator_Generator_DateNumberGenerator' => ['{DAY}' => 'Текущий день', '{MONTH}' => 'Текущий месяц', '{YEAR}' => 'Текущий год'],
        'Bitrix_Main_Numerator_Generator_RandomNumberGenerator' => ['{RANDOM}' => 'Случайный номер'],
        'Bitrix_Main_Numerator_Generator_PrefixNumberGenerator' => ['{PREFIX}' => 'Префикс'],
    ],
];
```

## Создать нумератор {#create}

Нумератор создают в три шага. Сначала получают пустой объект, затем передают ему конфигурацию и сохраняют в базу данных.

### Получить экземпляр

Вызовите метод `create`. Он возвращает пустой объект нумератора без имени и шаблона. Конструктор класса закрыт, поэтому `new Numerator()` не сработает.

```php
use Bitrix\Main\Numerator\Numerator;

$numerator = Numerator::create();
```

### Передать конфигурацию {#config}

Конфигурация нумератора — ассоциативный массив. Значение — массив параметров, ключ — строка, которую возвращает метод `getType()` класса:

-  `Numerator::getType()` — ключ настроек самого нумератора,

-  `Generator\SequentNumberGenerator::getType()` и аналогичные методы классов генераторов — ключи настроек генераторов.

Генератор получает настройки, только если его слово есть в шаблоне. Параметры генератора необязательны, без них действуют значения по умолчанию.

#|
|| **Ключ конфигурации** | **Параметры** ||
|| `Numerator` |`name` — название нумератора, обязательный параметр
`template` — шаблон номера, обязательный параметр
`type` — тип нумератора, строка. Задает генераторы, доступные нумератору, и тип для поиска методами `getOneByType` и `getListByType`. Передавайте тип всегда. Без него нумератор сохраняется с типом `DEFAULT`
`code` — символьный код нумератора, непустая строка. Код уникален, по нему нумератор загружает метод `loadByCode` ||
|| [`SequentNumberGenerator`](../api-reference/main/numerator/generator/sequent-number-generator/index.md) | `start` — с какого числа начинать, по умолчанию `1`
`step` — шаг для увеличения номера, по умолчанию `1`
`length` — минимальная длина номера, по умолчанию `0`. Короткий номер дополняется слева строкой из `padString`
`padString` — строка для дополнения номера до длины `length`, по умолчанию `'0'`
`periodicBy` — сбрасывать счетчик в `start` при наступлении нового периода. Значения `'day'`, `'month'`, `'year'`. По умолчанию счетчик не сбрасывается
`timezone` — идентификатор часового пояса PHP, по которому определяется наступление нового периода. Если пояс не задан, период определяется по UTC
`isDirectNumeration` — сквозная нумерация, по умолчанию `false`. При `true` у нумератора один счетчик, [хеш](#hash) не учитывается ||
|| [`RandomNumberGenerator`](../api-reference/main/numerator/generator/random-number-generator/index.md) | `length` — длина случайной строки, по умолчанию `5` ||
|| [`PrefixNumberGenerator`](../api-reference/main/numerator/generator/prefix-number-generator/index.md) | `prefix` — строка, которая подставляется вместо `{PREFIX}`, по умолчанию пустая ||
|| [`DateNumberGenerator`](../api-reference/main/numerator/generator/date-number-generator/index.md) | Без параметров ||
|#

Слова `{YEAR}`, `{MONTH}` и `{DAY}` берут дату по часовому поясу PHP на сервере. Если они есть в шаблоне вместе со сбросом счетчика `periodicBy`, задайте в `timezone` тот же пояс. Иначе смена даты в номере и сброс счетчика произойдут в разное время.

Для нумератора своего модуля задайте собственный тип. Типы `DOCUMENT`, `CRM_QUOTE`, `CRM_INVOICE` и `ORDER` используйте, если нужны слова дополнительных генераторов этих модулей.

Метод `setConfig` проверяет конфигурацию и возвращает объект [`\Bitrix\Main\Result`](../api-reference/main/result/index.md). Проверьте результат перед сохранением. Результат содержит ошибку, если:

-  в конфигурации нет ключа `Numerator::getType()`,

-  не заполнены `name` или `template`,

-  `code` передан, но это не строка, пустая строка или код другого нумератора. Значение `null` допустимо и означает нумератор без кода,

-  метод `validateConfig` генератора с настройками вернул ошибку.

**Пример.** Нумератор типа `VENDOR_MODULE_DOC` выдает номера вида `DOC__2025/3--A3F9K2`:

```php
use Bitrix\Main\Numerator\Generator;
use Bitrix\Main\Numerator\Numerator;

$config = [
    Numerator::getType() => [
        'name' => 'Нумератор документов',
        'template' => '{PREFIX}__{YEAR}/{NUMBER}--{RANDOM}',
        'type' => 'VENDOR_MODULE_DOC',
        'code' => 'vendor_module_doc',
    ],
    Generator\RandomNumberGenerator::getType() => [
        'length' => 6,
    ],
    Generator\SequentNumberGenerator::getType() => [
        'start' => 3,
        'step' => 2,
    ],
    Generator\PrefixNumberGenerator::getType() => [
        'prefix' => 'DOC',
    ],
];

$numerator = Numerator::create();
$configResult = $numerator->setConfig($config);
if (!$configResult->isSuccess())
{
    // Конфигурация не прошла проверку
    $errors = $configResult->getErrorMessages();
}
```

### Сохранить нумератор

Метод `save` записывает новый нумератор в базу данных и возвращает объект `\Bitrix\Main\ORM\Data\AddResult`. При успехе метод `getId()` результата возвращает идентификатор нового нумератора. Сохраните идентификатор, например, в настройках модуля — по нему нумератор загружают при выдаче номера. Другой вариант — задайте `code` в конфигурации и загружайте нумератор методом [`loadByCode`](#load-by-code), тогда хранить идентификатор не нужно.

Не вызывайте `save`, если `setConfig` вернул ошибку.

Что произойдет при вызове `save` после ошибки, зависит от ее источника:

-  ошибка касается `name`, `template` или `code` — `save` тоже вернет ошибку,

-  ошибку вернул метод `validateConfig` генератора — `save` все равно сохранит нумератор. При загрузке нумератор снова проверяет сохраненные настройки. Если проверка снова не пройдет, `load` вернет `null`, а `update` — ошибку. Такой нумератор остается только удалить методом `delete`.

**Пример.** Сохранение нумератора и получение его идентификатора:

```php
$saveResult = $numerator->save();
if ($saveResult->isSuccess())
{
    $numeratorId = $saveResult->getId();
}
else
{
    $errors = $saveResult->getErrorMessages();
}
```

## Получить нумератор {#load}

Объект нумератора загружают по идентификатору или по символьному коду. Методы поиска по типу возвращают не объект, а массив полей — из него берут идентификатор для загрузки. После загрузки вызовите метод `getNext`, чтобы получить следующий номер.

### Получить по идентификатору

Метод `load($numeratorId, $source = null)` возвращает объект нумератора или `null`, если нумератора с таким идентификатором нет или его сохраненные настройки не прошли проверку генераторов. Проверьте результат перед вызовом `getNext`.

**Пример.** Загрузка нумератора по идентификатору с проверкой результата:

```php
use Bitrix\Main\Numerator\Numerator;

$numerator = Numerator::load($numeratorId);
if ($numerator === null)
{
    // Нумератор не найден или его настройки не прошли проверку
}
```

### Получить по символьному коду {#load-by-code}

Метод `loadByCode($code, $source = null)` загружает нумератор по значению `code` из конфигурации. Если нумератора с таким кодом нет, метод возвращает `null`. Второй параметр метода такой же, как у `load`, — [контекст](#context) или [хеш](#hash).

**Пример.** Загрузка нумератора с кодом `vendor_module_doc` и получение номера:

```php
use Bitrix\Main\Numerator\Numerator;

$numerator = Numerator::loadByCode('vendor_module_doc');
if ($numerator !== null)
{
    $number = $numerator->getNext();
}
```

### Найти по типу

Метод `getOneByType($type = null)` возвращает массив полей одного нумератора указанного типа или `null`, если нумераторов этого типа нет. Без параметра метод ищет нумераторы типа `DEFAULT`. Идентификатор находится в ключе `id`.

Метод подходит, когда у типа один нумератор. Порядок выборки в методе не задан, поэтому если нумераторов типа несколько, выбирайте нужный из результата `getListByType` с сортировкой.

**Пример.** Поиск нумератора по типу и загрузка объекта:

```php
use Bitrix\Main\Numerator\Numerator;

$fields = Numerator::getOneByType('VENDOR_MODULE_DOC');
if ($fields !== null)
{
    $numerator = Numerator::load($fields['id']);
}
```

Метод `getListByType($type = null, $sort = null)` возвращает массив всех нумераторов указанного типа, каждый элемент — массив полей. Без параметра метод возвращает нумераторы типа `DEFAULT`. Чтобы получить нумераторы всех типов, передайте `'ALL'` или константу `Numerator::NUMERATOR_ALL_GENERATORS_TYPE`.

Вторым параметром передайте сортировку, например `['ID' => 'DESC']`. Сортировать можно, например, по полям `ID`, `NAME`, `TEMPLATE`, `TYPE`, `CODE`, `CREATED_AT`, `UPDATED_AT`.

**Пример.** Список нумераторов типа `VENDOR_MODULE_DOC`, новые первыми:

```php
use Bitrix\Main\Numerator\Numerator;

$numerators = Numerator::getListByType('VENDOR_MODULE_DOC', ['ID' => 'DESC']);
```

Поля в массиве нумератора, которые нужны для работы с ним:

-  `id` — идентификатор нумератора,

-  `name` — название,

-  `template` — шаблон номера,

-  `type` — тип нумератора,

-  `code` — символьный код или `null`.

## Выдать номер {#issue-number}

Номер выдает загруженный нумератор. Как загрузить нумератор, описано в разделе [Получить нумератор](#load).

### Получить следующий номер

Метод `getNext($hash = null)` возвращает строку с номером по шаблону. Если в шаблоне есть `{NUMBER}`, метод увеличивает счетчик в базе данных.

**Пример.** Получение номера у загруженного нумератора:

```php
$number = $numerator->getNext();
```

Чтобы получить номер для предпросмотра без увеличения счетчика, используйте метод `previewNextNumber($hash = null)`. Как и `getNext`, метод принимает [хеш](#hash) параметром. Значение `{RANDOM}` в предпросмотре не совпадет с номером, который потом выдаст `getNext`.

**Пример.** Получение номера для предпросмотра:

```php
$preview = $numerator->previewNextNumber();
```

### Изменить следующий номер {#set-next-number}

Следующее значение `{NUMBER}` меняют, например, чтобы продолжить нумерацию из другой системы. Для этого используйте методы:

-  `hasSequentialNumber()` — возвращает `true`, если в шаблоне есть `{NUMBER}`. Проверьте его, если шаблон может быть без последовательного номера,

-  `previewNextSequentialNumber($hash = null)` — возвращает число, которое нумератор подставит вместо `{NUMBER}` при следующем вызове `getNext`. Счетчик не меняется. Если номер еще ни разу не выдавался, метод возвращает значение `start`. Если в шаблоне нет `{NUMBER}`, метод возвращает `null`. Если задан `periodicBy` и наступил новый период, `getNext` выдаст значение `start`, а не число из этого метода,

-  `setNextSequentialNumber($nextNumber, $whereNumber = null, $hash = null)` — задает следующий номер и возвращает объект [`\Bitrix\Main\Result`](../api-reference/main/result/index.md).

Параметры метода `setNextSequentialNumber`:

-  `$nextNumber` — число, которое выдаст следующий вызов `getNext`,

-  `$whereNumber` — число, которое перед изменением вернул `previewNextSequentialNumber`. Счетчик изменится, только если его значение совпадает с переданным. Так изменение не перезапишет номер, который успел выдать другой запрос. Если передать `null` или `0`, счетчик изменится без сравнения,

-  `$hash` — хеш счетчика, если у нумератора [несколько счетчиков](#hash). Объект нумератора выбирает счетчик один раз, поэтому передайте одинаковый хеш в `previewNextSequentialNumber` и `setNextSequentialNumber`.

Метод `setNextSequentialNumber` возвращает ошибку, если:

-  в шаблоне нет `{NUMBER}`,

-  нумератор еще ни разу не выдавал номер для этого счетчика,

-  значение счетчика не совпало с `$whereNumber`,

-  в MySQL — новое значение совпадает с текущим.

**Пример.** Нумератор с шаблоном `N-{NUMBER}` уже выдавал номера. После изменения следующий номер станет `N-100`:

```php
use Bitrix\Main\Numerator\Numerator;

$numerator = Numerator::load($numeratorId);
if ($numerator !== null)
{
    $current = $numerator->previewNextSequentialNumber();
    $result = $numerator->setNextSequentialNumber(100, $current);
    if ($result->isSuccess())
    {
        $number = $numerator->getNext(); // N-100
    }
    else
    {
        $errors = $result->getErrorMessages();
    }
}
```

## Изменить настройки нумератора {#update}

Метод `update($numId, $config)` принимает идентификатор нумератора и полную конфигурацию в том же формате, что и `setConfig`. Метод заменяет сохраненные настройки переданными.

Параметры, которых нет в конфигурации, получают значения по умолчанию. Без `type` нумератор получит тип `DEFAULT`, без `code` потеряет символьный код, без параметров генераторов — получит для них значения по умолчанию. Поэтому возьмите текущую конфигурацию методом `getConfig` и измените нужные значения.

Счетчики нумератора сохраняются, если в новом шаблоне есть `{NUMBER}`. Если `{NUMBER}` в шаблоне нет, метод удаляет счетчики.

При успехе метод возвращает объект `\Bitrix\Main\ORM\Data\UpdateResult`. Ошибка возникает в двух случаях:

-  конфигурация не прошла проверку, например не заполнены `name` или `template`. Тогда метод возвращает объект `\Bitrix\Main\Result` с ошибкой,

-  нумератора с таким идентификатором нет. Тогда метод возвращает объект `\Bitrix\Main\ORM\Data\UpdateResult` с ошибкой.

**Пример.** Переименование нумератора с проверкой результата:

```php
use Bitrix\Main\Numerator\Numerator;

$numerator = Numerator::load($numeratorId);
if ($numerator !== null)
{
    $config = $numerator->getConfig();
    $config[Numerator::getType()]['name'] = 'Нумератор актов';

    $result = Numerator::update($numeratorId, $config);
    if (!$result->isSuccess())
    {
        $errors = $result->getErrorMessages();
    }
}
```

{% note warning "" %}

Чтобы изменить существующий нумератор, вызывайте `update` с его идентификатором. Если передать конфигурацию в `setConfig` объекта из `Numerator::create()` и вызвать `save`, появится новый нумератор с отдельным счетчиком. Вызов `save` у объекта из `load` новый нумератор не создает — он обновляет загруженный и возвращает `\Bitrix\Main\ORM\Data\UpdateResult`.

{% endnote %}

## Передать контекст {#context}

Контекст — данные объекта, для которого выдают номер. Его передают, если в шаблоне есть слово генератора, которому нужны данные объекта. Базовые генераторы контекст не используют. Формат контекста определяет генератор. Например, генератор слова `{ORDER_ID}` модуля `sale` принимает массив с ключом `ORDER_ID`.

Контекст передают двумя способами:

-  вторым параметром метода `load`,

   ```php
   use Bitrix\Main\Numerator\Numerator;

   $numerator = Numerator::load($numeratorId, ['ORDER_ID' => $orderId]);
   ```

-  методом `setDynamicConfig` загруженного нумератора.

   ```php
   $numerator->setDynamicConfig(['ORDER_ID' => $orderId]);
   ```

Второй параметр `load` принимает и контекст, и [хеш](#hash). Хеш нумератор берет из этого параметра, только если это объект `Hashable`. Если контекст — массив, а нужен еще и хеш, передайте хеш отдельно методом `setHash` или параметром `getNext`.

**Пример.** Контекст передан в `load`, хеш — в `getNext`:

```php
use Bitrix\Main\Numerator\Numerator;

$numerator = Numerator::load($numeratorId, ['ORDER_ID' => $orderId]);
if ($numerator !== null)
{
    $number = $numerator->getNext('COMPANY_64');
}
```

## Использовать хеш {#hash}

Нумератор с `{NUMBER}` может вести несколько независимых счетчиков. Счетчик выбирает хеш — строка или целое число, например идентификатор компании или менеджера. Без хеша у нумератора один счетчик.

**Пример.** Без хеша каждый вызов `getNext` возвращает следующее число одного счетчика:

```php
use Bitrix\Main\Numerator\Numerator;

$numerator = Numerator::create();
$numerator->setConfig([
    Numerator::getType() => [
        'name' => 'Нумератор без хеша',
        'template' => '{NUMBER}',
        'type' => 'VENDOR_MODULE_DOC',
    ],
]);
// Проверки результатов setConfig, save и load опущены для краткости
$result = $numerator->save();
$numerator = Numerator::load($result->getId());
echo $numerator->getNext() . PHP_EOL;
echo $numerator->getNext() . PHP_EOL;
echo $numerator->getNext() . PHP_EOL;

// Получим
// 1
// 2
// 3
```

**Пример.** С разными хешами у каждого хеша свой счетчик:

```php
use Bitrix\Main\Numerator\Numerator;

$numerator = Numerator::create();
$numerator->setConfig([
    Numerator::getType() => [
        'name' => 'Нумератор с хешем',
        'template' => '{NUMBER}',
        'type' => 'VENDOR_MODULE_DOC',
    ],
]);
// Проверки результатов setConfig, save и load опущены для краткости
$result = $numerator->save();
$numerator = Numerator::load($result->getId());
echo $numerator->getNext('A') . PHP_EOL;
$numerator = Numerator::load($result->getId());
echo $numerator->getNext('B') . PHP_EOL;
$numerator = Numerator::load($result->getId());
echo $numerator->getNext('A') . PHP_EOL;

// Получим
// 1
// 1
// 2
```

Объект нумератора выбирает счетчик один раз — по первому переданному хешу или при первом вызове одного из методов:

-  `getNext`,

-  `previewNextNumber`,

-  `previewNextSequentialNumber`,

-  `setNextSequentialNumber`.

Следующие хеши этот объект не учитывает. Чтобы выдать номер для другого хеша, загрузите нумератор заново методом `load`, как в примере выше. Если в конфигурации задан `isDirectNumeration = true`, хеш не учитывается совсем.

Хеш передают тремя способами:

-  вторым параметром метода `load` — объект, который реализует интерфейс [`\Bitrix\Main\Numerator\Hashable`](../api-reference/main/numerator/hashable/index.md). Метод `getHash` объекта возвращает строку хеша,

   ```php
   use Bitrix\Main\Numerator\Numerator;

   $numerator = Numerator::load($numeratorId, $hashable);
   ```

-  методом `setHash` — объект `Hashable`. Значения другого типа метод пропускает,

   ```php
   $numerator->setHash($hashable);
   ```

-  параметром метода `getNext` — строка или целое число.

   ```php
   $numerator->getNext('MANAGER_42');
   ```

**Пример.** Класс компании с хешем по ее идентификатору:

```php
use Bitrix\Main\Numerator\Hashable;
use Bitrix\Main\Numerator\Numerator;

class CompanyHash implements Hashable
{
    public function __construct(private int $companyId)
    {
    }

    public function getHash()
    {
        return 'COMPANY_' . $this->companyId;
    }
}

$numerator = Numerator::load($numeratorId, new CompanyHash(64));
if ($numerator !== null)
{
    $number = $numerator->getNext();
}
```

## Удалить нумератор

Метод `delete($id)` удаляет нумератор и все его счетчики. Метод возвращает объект `\Bitrix\Main\ORM\Data\DeleteResult`. Если идентификатор не передан, метод возвращает объект `\Bitrix\Main\Result` с ошибкой. Для несуществующего идентификатора метод возвращает успешный результат.

**Пример.** Удаление нумератора с проверкой результата:

```php
use Bitrix\Main\Numerator\Numerator;

$result = Numerator::delete($numeratorId);
if (!$result->isSuccess())
{
    $errors = $result->getErrorMessages();
}
```

## Добавить генератор {#add-generator}

Нумератор получает список генераторов из обработчиков события `onNumberGeneratorsClassesCollect`. Чтобы добавить свой генератор, создайте класс генератора и зарегистрируйте его в этом событии.

Например, добавьте в модуль `vendor.module` генератор `TimeNumberGenerator` и служебное слово `{TIME}`. Генератор подставляет текущее время.

### Зарегистрировать класс в событии

Зарегистрируйте класс генератора в событии `onNumberGeneratorsClassesCollect` при [установке модуля](../get-started/create-module.md#install-index) методом [`EventManager::registerEventHandler()`](../api-reference/main/event-manager/register-event-handler.md). Обработчик — метод `onGeneratorClassesCollect`, он уже реализован в базовом классе [`\Bitrix\Main\Numerator\Generator\NumberGenerator`](../api-reference/main/numerator/generator/number-generator/index.md).

Передайте полное имя класса с пространством имен. Нумератор не подключит генератор, если класс не найден или не унаследован от `NumberGenerator`.

**Пример.** Регистрация обработчика в установщике модуля `vendor.module`:

```php
use Bitrix\Main\EventManager;

EventManager::getInstance()->registerEventHandler(
    'main',
    'onNumberGeneratorsClassesCollect',
    'vendor.module',
    '\Vendor\Module\Numerator\TimeNumberGenerator',
    'onGeneratorClassesCollect'
);
```

Регистрация хранится в базе данных. При удалении модуля снимите ее методом [`EventManager::unRegisterEventHandler()`](../api-reference/main/event-manager/un-register-event-handler.md) с теми же аргументами. Подробнее о регистрации — в статье [События](../framework/events.md#register-handlers).

### Создать класс генератора {#generator-class}

Разместите класс в папке `lib/` модуля, чтобы его нашел [автозагрузчик](../framework/autoloading.md#lib-folder). Класс `\Vendor\Module\Numerator\TimeNumberGenerator` модуля `vendor.module` — файл `/local/modules/vendor.module/lib/Numerator/TimeNumberGenerator.php`.

1. Унаследуйте класс `TimeNumberGenerator` от `NumberGenerator`.

2. Реализуйте обязательные методы. Методы `getTemplateWordsForParse`, `getTemplateWordsSettings` и `getAvailableForType` объявите статическими, `parseTemplate` — методом объекта:

   -  `getTemplateWordsForParse` — возвращает массив служебных слов, которые обрабатывает генератор. В примере — `{TIME}`,

   -  `getTemplateWordsSettings` — возвращает массив, где ключ — служебное слово, значение — подпись кнопки в интерфейсе. В примере — кнопка `time`,

   -  `getAvailableForType` — возвращает строку с типом нумератора, с которым работает генератор. Константа `Numerator::NUMERATOR_DEFAULT_TYPE` делает генератор доступным нумераторам любого типа,

   -  `parseTemplate` — получает шаблон и возвращает его с подставленным значением. Остальные слова оставьте без изменений, их обработают другие генераторы.

3. Если у генератора есть настройки, реализуйте интерфейс [`\Bitrix\Main\Numerator\Generator\Contract\UserConfigurable`](../api-reference/main/numerator/generator/contract/user-configurable/index.md) и его методы:

   -  `getConfig` — возвращает текущие настройки генератора. Нумератор сохраняет их и при загрузке передает обратно в `setConfig`,

   -  `setConfig` — получает массив настроек генератора из конфигурации нумератора и записывает значения в свойства. Если настройки нет, задайте значение по умолчанию,

   -  `getSettingsFields` — статический метод, возвращает описание полей настроек для формы в интерфейсе,

   -  `validateConfig` — получает всю конфигурацию нумератора и возвращает объект [`\Bitrix\Main\Result`](../api-reference/main/result/index.md). Ошибки из него вернет метод `setConfig` нумератора.

4. Если генератору нужны данные объекта, для которого выдают номер, реализуйте интерфейс [`\Bitrix\Main\Numerator\Generator\Contract\DynamicConfigurable`](../api-reference/main/numerator/generator/contract/dynamic-configurable/index.md) и его метод `setDynamicConfig`. Метод получает [контекст](#context), переданный в нумератор, и записывает нужные значения в свойства генератора.

Базовый класс `NumberGenerator` содержит вспомогательные методы для генератора:

-  `getPatternFor($word)` — возвращает служебное слово в фигурных скобках. Например, для `'TIME'` вернет `'{TIME}'`. Используйте его в `getTemplateWordsForParse`, `getTemplateWordsSettings` и `parseTemplate`,

-  `setFromArrayOrDefault($property, $config, $default, $type)` — записывает в свойство `$property` значение ключа с тем же именем из массива `$config`. Если ключа нет или `$config` равен `null`, записывает `$default`. Параметр `$type` приводит значение к типу `'int'`, `'string'` или `'bool'`. Свойство с таким именем должно быть объявлено в классе генератора, иначе метод ничего не записывает. Используйте его в `setConfig`.

**Пример.** Файл `/local/modules/vendor.module/lib/Numerator/TimeNumberGenerator.php` с генератором, который подставляет время в формате из настройки `format`:

```php
<?php

namespace Vendor\Module\Numerator;

use Bitrix\Main\Numerator\Generator\Contract\UserConfigurable;
use Bitrix\Main\Numerator\Generator\NumberGenerator;
use Bitrix\Main\Numerator\Numerator;
use Bitrix\Main\Result;

class TimeNumberGenerator extends NumberGenerator implements UserConfigurable
{
    const TEMPLATE_WORD_TIME = 'TIME';
    protected $format;

    /** @inheritdoc */
    public function getConfig()
    {
        return ['format' => $this->format];
    }

    /** @inheritdoc */
    public function setConfig($config)
    {
        $this->setFromArrayOrDefault('format', $config, 'H:i:s', 'string');
    }

    /** @inheritdoc */
    public static function getSettingsFields()
    {
        return [
            [
                'settingName' => 'format',
                'type' => 'string',
                'default' => 'H:i:s',
                'title' => 'Формат времени',
            ],
        ];
    }

    /** @inheritdoc */
    public static function getTemplateWordsForParse()
    {
        return [static::getPatternFor(static::TEMPLATE_WORD_TIME)];
    }

    /** @inheritdoc */
    public static function getTemplateWordsSettings()
    {
        return [static::getPatternFor(static::TEMPLATE_WORD_TIME) => 'time'];
    }

    /** @inheritdoc */
    public static function getAvailableForType()
    {
        return Numerator::NUMERATOR_DEFAULT_TYPE;
    }

    /** @inheritdoc */
    public function parseTemplate($template)
    {
        return str_replace(
            static::getPatternFor(static::TEMPLATE_WORD_TIME),
            date($this->format, time()),
            $template
        );
    }

    /** @inheritdoc */
    public function validateConfig($config)
    {
        return new Result();
    }
}
```

После регистрации генератора слово `{TIME}` можно использовать в шаблоне любого нумератора. Настройку `format` передайте в [конфигурации](#config) под ключом `TimeNumberGenerator::getType()`. Если настройку не передать, генератор подставит время в формате `H:i:s`. Перед обращением к классу генератора подключите модуль методом [`Loader::includeModule('vendor.module')`](../api-reference/main/loader/include-module.md), иначе автозагрузчик не найдет класс.

**Пример.** Нумератор выдает номера вида `T-15-52`:

```php
use Bitrix\Main\Loader;
use Bitrix\Main\Numerator\Numerator;
use Vendor\Module\Numerator\TimeNumberGenerator;

Loader::includeModule('vendor.module'); // без подключения модуля класс генератора не найдется

$numerator = Numerator::create();
$configResult = $numerator->setConfig([
    Numerator::getType() => [
        'name' => 'Нумератор со временем',
        'template' => 'T-{TIME}',
        'type' => 'VENDOR_MODULE_DOC',
    ],
    TimeNumberGenerator::getType() => [
        'format' => 'H-i',
    ],
]);
if ($configResult->isSuccess())
{
    $saveResult = $numerator->save();
    if ($saveResult->isSuccess())
    {
        $numerator = Numerator::load($saveResult->getId());
        if ($numerator !== null)
        {
            $number = $numerator->getNext(); // T-15-52
        }
    }
}
```

В форме настроек нумератора появляется кнопка `time`, она вставляет слово `{TIME}` в шаблон.

![Кнопка time в форме настроек нумератора](./_images/numerator-2.png){width=451px height=473px}

## Настроить доступ к форме нумератора {#access}

С версии 26.1300.100 главного модуля открыть форму настроек нумератора и сохранить ее может только администратор. Остальные пользователи вместо формы видят сообщение о запрете доступа, а запрос на сохранение возвращает ошибку с кодом `ACCESS_DENIED`. Если нумераторы вашего модуля настраивают не только администраторы, задайте для типа нумератора свое правило доступа.

Правило действует в форме настроек нумератора и в форме изменения счетчиков. Методы класса `Numerator`, например `save`, `update` и `getNext`, права не проверяют. Если вызываете их по запросу пользователя, проверьте права в своем коде.

### Создать класс правила {#access-class}

Унаследуйте класс от `\Bitrix\Main\Numerator\Access\NumeratorAccess` и переопределите методы:

-  `canAdd` — может ли текущий пользователь создать нумератор,

-  `canUpdate` — может ли текущий пользователь открыть и изменить существующий нумератор и его счетчики.

Методы возвращают `true` или `false`. Метод, который не переопределен, разрешает действие только администратору.

**Пример.** Файл `/local/modules/vendor.module/lib/Numerator/DocNumeratorAccess.php`. Правило разрешает создавать и менять нумераторы пользователям с правом `W` на модуль `vendor.module`:

```php
<?php

namespace Vendor\Module\Numerator;

use Bitrix\Main\Numerator\Access\NumeratorAccess;

class DocNumeratorAccess extends NumeratorAccess
{
    public function canAdd(): bool
    {
        return $this->canManage();
    }

    public function canUpdate(): bool
    {
        return $this->canManage();
    }

    private function canManage(): bool
    {
        return \CMain::GetGroupRight('vendor.module') >= 'W';
    }
}
```

### Подключить правило {#access-settings}

Укажите класс в [файле конфигурации модуля](../framework/settings.md#module-settings) `.settings.php`, в секции `numerator`. В массиве `access` ключ — тип нумератора, значение — полное имя класса с пространством имен.

**Пример.** Файл `/local/modules/vendor.module/.settings.php` с правилом для типа `VENDOR_MODULE_DOC`:

```php
<?php
return [
    'numerator' => [
        'value' => [
            'access' => [
                'VENDOR_MODULE_DOC' => '\\Vendor\\Module\\Numerator\\DocNumeratorAccess',
            ],
        ],
        'readonly' => true,
    ],
];
```

Подключать модуль перед проверкой не нужно, ядро подключит его само.

Ядро применит правило по умолчанию и оставит доступ только администратору, если:

-  класс не найден или не унаследован от `NumeratorAccess`,

-  правило для одного типа задали несколько модулей.
