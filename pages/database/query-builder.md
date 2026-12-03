---
title: Запросы к таблицам без ORM-класса
description: 'Как строить запросы к таблицам без ORM-класса в Bitrix Framework: собственный DataManager, ORM-класс во время выполнения через compileEntity или SQL-запрос через подключение, SqlHelper и SqlExpression.'
---

В Bitrix Framework нет отдельного построителя запросов к произвольной таблице. Построитель запросов [`Query`](../orm/query-builder.md) работает только с таблицами, у которых есть ORM-класс. Для таблицы без ORM-класса выберите способ:

- [описать таблицу собственным ORM-классом](#data-manager) — если таблица постоянная, например таблица собственного модуля, и нужно выбирать, добавлять, изменять и удалять записи или связывать таблицу с другими ORM-классами,
- [создать ORM-класс во время выполнения](#compile-entity) через `Entity::compileEntity()` — если структура таблицы известна только во время работы, например имя таблицы или состав колонок приходят из настроек,
- [выполнить SQL-запрос](#sql-query) через подключение к базе данных — если нужен разовый запрос или конструкция, которой нет в ORM, например `INSERT ... SELECT` или изменение записей по условию.

## Описать таблицу ORM-классом {#data-manager}

Чтобы строить запросы к таблице через `getList()` и `query()`, создайте класс-наследник [`Bitrix\Main\ORM\Data\DataManager`](../api-reference/main/orm/data/data-manager/index.md). В методе `getTableName()` укажите имя таблицы, в методе `getMap()` — поля.

Поля в `getMap()` должны совпадать с колонками таблицы. ORM-класс не создает таблицу. Типы полей и их настройки описывает статья [Концепция ORM](../orm/orm-concepts.md). Как сопоставить поле с колонкой другого имени и создать таблицу по описанию класса, читайте в ее разделах [Маппинг имени колонки](../orm/orm-concepts.md#column-name-mapping) и [Создать таблицу](../orm/orm-concepts.md#create-table).

{% note warning "" %}

Хотя бы одно поле должно быть первичным ключом. Отметьте его методом поля `configurePrimary()`, как в примере ниже. Без первичного ключа методы класса, например `query()`, `getList()` и `getEntity()`, выбрасывают исключение `Bitrix\Main\SystemException`. Текст исключения — `Primary not found for <имя класса без суффикса Table> Entity`, для класса `DocumentTable` — `Primary not found for Document Entity`.

{% endnote %}

Класс модуля `vendor.example` сохраните в файле `/local/modules/vendor.example/lib/documenttable.php`. Модуль должен быть установлен. Как создать модуль, читайте в статье [Создание модуля](../get-started/create-module.md).

**Пример.** Класс описывает таблицу `vendor_example_document` с колонками `ID` и `STATUS`:

```php
namespace Vendor\Example;

use Bitrix\Main\ORM\Data\DataManager;
use Bitrix\Main\ORM\Fields\IntegerField;
use Bitrix\Main\ORM\Fields\StringField;

class DocumentTable extends DataManager
{
    public static function getTableName(): string
    {
        return 'vendor_example_document';
    }

    public static function getMap(): array
    {
        return [
            (new IntegerField('ID'))
                ->configurePrimary()
                ->configureAutocomplete(),
            new StringField('STATUS'),
        ];
    }
}
```

Перед обращением к классу подключите модуль методом [`Loader::includeModule()`](../api-reference/main/loader/include-module.md). Без этого автозагрузчик не найдет класс. Подробнее — в разделе [Подключить модуль сущности](../orm/orm-concepts.md#include-module).

После подключения модуля выбирайте записи через `DocumentTable::query()` или `DocumentTable::getList()`, как описано в статье [Построитель запросов](../orm/query-builder.md). Как добавлять, изменять и удалять записи, читайте в статье [Операции с сущностями и события](../orm/entity-operations.md).

**Пример.** Код подключает модуль `vendor.example` и выбирает документы со статусом `draft`:

```php
use Bitrix\Main\Loader;
use Vendor\Example\DocumentTable;

if (Loader::includeModule('vendor.example'))
{
    $documents = DocumentTable::query()
        ->setSelect(['ID', 'STATUS'])
        ->where('STATUS', 'draft')
        ->fetchAll()
    ;
    // $documents — массив записей с ключами ID и STATUS
}
```

## Создать ORM-класс во время выполнения {#compile-entity}

Если структура таблицы известна только во время работы, вызовите метод [`Entity::compileEntity()`](../api-reference/main/orm/entity/compile-entity.md). Метод принимает аргументы:

- `$entityName` — имя класса, строка, обязательный аргумент,
- `$fields` — поля класса, массив, необязательный аргумент, по умолчанию `null`,
- `$parameters` — [параметры класса](#compile-entity-params), массив, необязательный аргумент, по умолчанию `[]`.

Если имя не заканчивается на `Table` в любом регистре, метод добавляет суффикс `Table`, например из имени `Document` получится класс `DocumentTable`.

Имя класса с суффиксом может содержать только латинские буквы, цифры и знак подчеркивания. Если в имени есть другие символы, метод выбрасывает исключение `Bitrix\Main\ArgumentException` с текстом, который начинается с `Invalid entity className`.

Поля передайте объектами полей ORM, например `IntegerField` и `StringField`. Метод принимает и описания полей массивами, их формат — в справочнике метода. Первичный ключ и автоинкремент задайте методами поля `configurePrimary()` и `configureAutocomplete()`, как в ORM-классе с методом `getMap()`.

В отличие от класса с методом `getMap()`, метод `compileEntity()` создает класс и без первичного ключа. В таком классе выборка через `query()` и `getList()` и добавление через `add()` работают, а методы `update()` и `delete()` выбрасывают исключение `Bitrix\Main\ArgumentException` с текстом, который начинается с `Unknown primary`.

Метод `compileEntity()` не создает таблицу. Чтобы создать таблицу по описанию полей, вызовите [`createDbTable()`](../api-reference/main/orm/entity/create-db-table.md) у объекта `Entity`. Временную таблицу создайте SQL-запросом через метод подключения [`queryExecute()`](../api-reference/main/db/connection/query-execute.md).

### Параметры класса {#compile-entity-params}

В параметрах класса передайте:

- `namespace` — пространство имен класса без обратного слеша в начале, например `Vendor\Runtime`. С обратным слешем в начале метод выбрасывает ошибку `ParseError`. Ключ необязателен, без него метод создает класс в глобальном пространстве имен.
- `table_name` — имя таблицы. Для существующей таблицы передайте его всегда. Без ключа метод подставляет имя по умолчанию с префиксом `b_`, например для `\Vendor\Runtime\DocumentTable` — `b_vendor_runtime_document`. С существующей таблицей такое имя обычно не совпадает.

Имя пространства имен может содержать только латинские буквы, цифры, знак подчеркивания и обратный слеш. Если в имени есть другие символы, метод выбрасывает исключение `Bitrix\Main\ArgumentException` с текстом, который начинается с `Invalid namespace name`.

Остальные параметры — в справочнике метода [`Entity::compileEntity()`](../api-reference/main/orm/entity/compile-entity.md).

### Получить имя класса и выполнить запрос {#compile-entity-data-class}

Метод `compileEntity()` возвращает объект [`Bitrix\Main\ORM\Entity`](../api-reference/main/orm/entity/index.md). Метод [`getDataClass()`](../api-reference/main/orm/entity/get-data-class.md) этого объекта возвращает полное имя созданного класса с обратным слешем в начале:

- с ключом `namespace` — в формате `\<пространство имен>\<имя>Table`, например `\Vendor\Runtime\DocumentTable`,
- без ключа `namespace` — в формате `\<имя>Table`, например `\DocumentTable`.

Через этот класс доступны `getList()`, `query()` и другие методы [`DataManager`](../api-reference/main/orm/data/data-manager/index.md).

Перед вызовом `compileEntity()` проверьте функцией `class_exists()`, что класс с полным именем в этом формате, например `\Vendor\Runtime\DocumentTable`, еще не создан. Если класс с тем же именем уже создан, PHP завершит скрипт фатальной ошибкой `Cannot declare class <имя класса>, because the name is already in use`. Перехватить ее в блоке `try`/`catch` нельзя.

Созданный класс существует до конца выполнения скрипта. В каждом новом запросе к сайту вызывайте `compileEntity()` заново.

**Пример.** Код создает ORM-класс для существующей таблицы `vendor_example_document` и выбирает документы со статусом `draft`:

```php
use Bitrix\Main\ORM\Entity;
use Bitrix\Main\ORM\Fields\IntegerField;
use Bitrix\Main\ORM\Fields\StringField;

$dataClass = '\Vendor\Runtime\DocumentTable';

if (!class_exists($dataClass))
{
    $entity = Entity::compileEntity(
        'Document',
        [
            (new IntegerField('ID'))
                ->configurePrimary()
                ->configureAutocomplete(),
            new StringField('STATUS'),
        ],
        [
            'namespace' => 'Vendor\Runtime',
            'table_name' => 'vendor_example_document',
        ]
    );
    $dataClass = $entity->getDataClass();
}

$documents = $dataClass::query()
    ->setSelect(['ID', 'STATUS'])
    ->where('STATUS', 'draft')
    ->fetchAll()
;
// $documents — массив записей с ключами ID и STATUS
```

## Выполнить SQL-запрос {#sql-query}

Если ORM-класс не нужен, отправьте SQL-запрос через подключение к базе данных. Метод [`Application::getConnection()`](../api-reference/main/application/get-connection.md) возвращает объект подключения. Для выборки и для изменения данных нужны разные методы:

- [`query()`](../api-reference/main/db/connection/query.md) — для `SELECT`. Метод принимает строку SQL или объект [`SqlExpression`](../api-reference/main/db/sql-expression/construct.md) и возвращает объект [`Bitrix\Main\DB\Result`](../api-reference/main/db/result/index.md). Метод `fetch()` результата возвращает следующую строку как ассоциативный массив или `false`, когда строки закончились.
- [`queryExecute()`](../api-reference/main/db/connection/query-execute.md) — для `INSERT`, `UPDATE`, `DELETE` и других запросов без выборки. Метод ничего не возвращает. Чтобы узнать число измененных строк, после `queryExecute()` вызовите метод подключения [`getAffectedRowsCount()`](../api-reference/main/db/connection/get-affected-rows-count.md).
- [`add()`](../api-reference/main/db/connection/add.md) — для `INSERT` без SQL-строки. Метод принимает имя таблицы и массив значений вида `колонка => значение` и возвращает идентификатор добавленной записи. Метод приводит значения к типу колонки и экранирует их, поэтому экранировать значения заранее не нужно.

Аргументы методов и работа с результатом — в статье [Выполнение запросов](./query-execution.md), обработка ошибок `Bitrix\Main\DB\SqlQueryException` — в ее разделе [Как обработать ошибку запроса](./query-execution.md#query-errors).

Значения из внешних источников передавайте в запрос через объект `SqlExpression`. Если подставить их в строку запроса напрямую, через них в запрос может попасть SQL-инъекция.

Первым аргументом конструктора передайте шаблон, следующими — значения для плейсхолдеров в том порядке, в котором плейсхолдеры стоят в шаблоне. Основные плейсхолдеры:

- `?#` — имя таблицы или колонки,
- `?s` — строка,
- `?i` — целое число.

Полный список плейсхолдеров и экранирование через `SqlHelper` описаны в статье [Формирование SQL-запросов: SqlHelper и SqlExpression](./sql-helper-and-expression.md).

**Пример.** Код выбирает документы со статусом из переменной `$status`, например `draft`, и передает в `query()` объект `SqlExpression` вместо строки:

```php
use Bitrix\Main\Application;
use Bitrix\Main\DB\SqlExpression;

$sql = new SqlExpression(
    'SELECT ?#, ?# FROM ?# WHERE ?# = ?s',
    'ID',
    'STATUS',
    'vendor_example_document',
    'STATUS',
    $status
);

$result = Application::getConnection()->query($sql);
while ($row = $result->fetch())
{
    // $row — ассоциативный массив с ключами ID и STATUS
}
```

Запрос на изменение передавайте тем же объектом `SqlExpression`, но в метод `queryExecute()`.

**Пример.** Код переводит документы из статуса `draft` в статус `archived` и получает число измененных строк:

```php
use Bitrix\Main\Application;
use Bitrix\Main\DB\SqlExpression;

$connection = Application::getConnection();
$connection->queryExecute(new SqlExpression(
    'UPDATE ?# SET ?# = ?s WHERE ?# = ?s',
    'vendor_example_document',
    'STATUS',
    'archived',
    'STATUS',
    'draft'
));
$count = $connection->getAffectedRowsCount();
// $count — число документов, у которых изменился статус
```

### Если у таблицы есть ORM-класс {#orm-class-side-effects}

Если у таблицы есть ORM-класс, SQL-запросы и метод подключения `add()` не вызывают обработчики событий этого класса и не очищают кеш его выборок. Выберите вариант:

- чтобы сбросить кеш выборок, после изменения вызовите метод [`cleanCache()`](../api-reference/main/orm/data/data-manager/clean-cache.md) ORM-класса, например `DocumentTable::cleanCache()`,
- чтобы сработали обработчики событий, вместо SQL-запроса измените записи методом [`updateMulti()`](../api-reference/main/orm/data/data-manager/update-multi.md) ORM-класса. Метод принимает массив первичных ключей и массив новых значений полей, вызывает обработчики событий изменения, сбрасывает кеш выборок и возвращает объект `Bitrix\Main\ORM\Data\UpdateResult`. Успешность проверяйте методом `isSuccess()`. Чтобы изменить записи по условию, сначала выберите их первичные ключи через `query()`.

Чтобы удалить записи по условию без SQL-запроса, подключите к ORM-классу трейт `Bitrix\Main\ORM\Data\Internal\DeleteByFilterTrait` и вызовите метод `deleteByFilter()`. Без трейта у класса этого метода нет. Метод принимает фильтр в том же формате, что ключ `filter` метода `getList()`, например `['=STATUS' => 'archived']`, и ничего не возвращает. Метод сбрасывает кеш выборок, но обработчики событий удаления не вызывает. С пустым фильтром метод записи не удаляет и выбрасывает исключение `Bitrix\Main\ArgumentException`. Подробнее — в разделе [Основные операции](../orm/entity-operations.md#basic-operations).

## Связанные материалы

-  [Выполнение запросов](./query-execution.md)
-  [Формирование SQL-запросов: SqlHelper и SqlExpression](./sql-helper-and-expression.md)
-  [Концепция ORM](../orm/orm-concepts.md)
-  [Построитель запросов](../orm/query-builder.md)
-  [Операции с сущностями и события](../orm/entity-operations.md)
-  [Entity::compileEntity](../api-reference/main/orm/entity/compile-entity.md)
