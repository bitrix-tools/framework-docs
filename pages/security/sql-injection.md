---
title: SQL-инъекции
description: 'Как защитить SQL-запросы через CDatabase, соединение D7 и ORM: приведение типов, экранирование, плейсхолдеры SqlExpression и приватные поля.'
---

SQL-инъекция — уязвимость, при которой значение из запроса пользователя попадает в SQL-запрос как часть кода и меняет условие или действие запроса. Например, строка `1 OR 1=1` вместо числа превращает условие по одной записи в условие для всех записей. В Bitrix Framework есть два способа работы с базой данных, и защищать их нужно по-разному:

-  **Прямые запросы.** Разработчик выполняет SQL-запрос методами класса `CDatabase` или объекта соединения, который возвращает метод [`Application::getConnection`](../api-reference/main/application/get-connection.md). Текст запроса собирает разработчик, он же экранирует каждое значение из запроса пользователя.

-  **ORM.** ORM экранирует значения фильтра и полей. Исключение — выражения `SqlExpression` и `ExpressionField`, их текст попадает в SQL как есть. В ORM нужно проверять права доступа, список полей из запроса пользователя и данные, которые попадают в базу.

## Прямые запросы

SQL-запрос без ORM выполняет метод `Query()` глобального объекта `$DB` класса `CDatabase` или метод `query()` объекта соединения D7. В обоих случаях экранируйте каждое значение из запроса пользователя до подстановки в SQL. Методы соединения D7 описаны в статье [Выполнение запросов](../database/query-execution.md), экранирование и плейсхолдеры — в статье [Формирование SQL-запросов: SqlHelper и SqlExpression](../database/sql-helper-and-expression.md).

### Класс CDatabase

Глобальный объект `$DB` доступен в коде страниц и компонентов. Внутри функции объявите его строкой `global $DB;`.

Чтобы SQL-запросы были безопасными, используйте:

-  **Приведение типов для чисел.** Преобразуйте ввод в число, если ожидается числовое значение.

   ```php
   // Опасный запрос
   $id = $_REQUEST['id'];
   $res = $DB->Query("SELECT * FROM b_user WHERE ID={$id}");

   // Безопасный запрос
   $id = intval($_REQUEST['id']);
   $res = $DB->Query("SELECT * FROM b_user WHERE ID={$id}");
   ```

-  **Экранирование строк.** Метод `ForSql()` экранирует кавычки и служебные символы в строке. Результат заключите в одинарные кавычки внутри SQL.

   ```php
   // Опасный запрос
   $login = $_REQUEST['login'];
   $res = $DB->Query("SELECT * FROM b_user WHERE LOGIN='$login'");

   // Безопасный запрос
   $login = $DB->ForSql($_REQUEST['login']);
   $res = $DB->Query("SELECT * FROM b_user WHERE LOGIN='$login'");
   ```

-  **Сборка полей для INSERT и UPDATE.** Чтобы собрать списки полей и значений, используйте методы `CDatabase`. Методы принимают имя таблицы и массив вида «столбец ⇒ значение»:

   -  `PrepareInsert` — для вставки данных, возвращает массив из двух строк, списка столбцов и списка значений,

   -  `PrepareUpdate` — для обновления данных, возвращает строку для части `SET` с парами «столбец = значение» через запятую.

   Методы берут из массива только ключи, совпадающие со столбцами таблицы, и такие же ключи с префиксом `~`. Числа приводят к int или float, даты преобразуют, строки экранируют и заключают в кавычки. Значение `false` превращается в `NULL`.

   ```php
   // Код безопасно вставляет в таблицу пользовательский ввод
   $arInsert = $DB->PrepareInsert('b_user', ['LOGIN' => $_REQUEST['login']]);
   $sql = 'INSERT INTO b_user (' . $arInsert[0] . ') VALUES (' . $arInsert[1] . ')';
   $res = $DB->Query($sql);
   ```

   {% note warning "" %}

   Значение ключа с префиксом `~`, например `~LOGIN`, методы `PrepareInsert` и `PrepareUpdate` подставляют в SQL без экранирования. Не передавайте в них массив из запроса целиком, например `$_REQUEST`. Пользователь добавит в него ключ с `~` и внедрит SQL. Собирайте массив полей сами из нужных ключей запроса.

   {% endnote %}

### Соединение D7 {#d7-connection}

В D7 запрос выполняет объект соединения из метода [`Application::getConnection`](../api-reference/main/application/get-connection.md), а значения экранирует хелпер этого соединения. Чтобы подставить строку из запроса пользователя, экранируйте ее методом [`forSql()`](../api-reference/main/db/sql-helper/for-sql.md) хелпера:

```php
$connection = \Bitrix\Main\Application::getConnection();
$helper = $connection->getSqlHelper(); // хелпер экранирования для текущей базы данных

$login = $helper->forSql($_REQUEST['login']); // экранируем строку
$res = $connection->query("SELECT * FROM b_user WHERE LOGIN='$login'");
```

1. Метод `Application::getConnection` возвращает объект соединения для выполнения запросов к базе данных.

2. Метод [`getSqlHelper()`](../api-reference/main/db/connection/get-sql-helper.md) возвращает хелпер для экранирования значений.

3. Метод `forSql()` экранирует строку. Результат заключите в одинарные кавычки внутри SQL.

4. Метод `query()` выполняет готовый SQL-запрос. Текст запроса метод не экранирует, поэтому каждое значение из запроса пользователя подставляйте только после `forSql()` или приведения к числу.

Хелпер тоже собирает списки полей для вставки и обновления:

-  [`prepareInsert()`](../api-reference/main/db/sql-helper/prepare-insert.md) возвращает массив из строки столбцов, строки значений и массива привязок,

-  [`prepareUpdate()`](../api-reference/main/db/sql-helper/prepare-update.md) возвращает массив из строки для части `SET` и массива привязок.

Методы преобразуют значение по типу столбца таблицы. Ключи с префиксом `~` эти методы не поддерживают, а столбец, которого нет в таблице, пропускают с предупреждением. Как передать массив привязок в запрос — в разделе [Параметр binds](../database/query-execution.md#binds).

Чтобы добавить запись без ручной сборки SQL, вызовите метод `add()` соединения. Метод преобразует значения по типу столбца так же, как `prepareInsert()`, выполняет `INSERT` и возвращает ID добавленной записи. Подробнее — в статье [Выполнение запросов](../database/query-execution.md).

## ORM

Методы ORM-классов экранируют значения в `filter` и при записи полей. Остаются другие риски:

-  **XSS.** В базу данных может попасть HTML- или JS-код. Как экранировать вывод — в статье [XSS](xss.md).

-  **IDOR.** Пользователь получает чужие данные, если код не проверяет права. Как проверить право — в разделе [Проверить права в своем коде](access-control.md#check-in-code).

-  **Имена полей из запроса.** Если имена полей в `select` и `filter` метода [`getList()`](../api-reference/main/orm/data/data-manager/get-list.md) приходят из запроса, пользователь получит доступ к неприватным полям основной таблицы и связанных таблиц. Параметры выборки описаны в статье [Выборка данных](../orm/querying-data.md#getlist).

### Параметр select

Список выбираемых полей передают в ключе `select` метода [`getList()`](../api-reference/main/orm/data/data-manager/get-list.md) или в метод [`setSelect()`](../api-reference/main/orm/query/query/set-select.md) объекта запроса:

```php
// В методе getList
$result = \Bitrix\Landing\Internals\LandingTable::getList([
    'select' => $select
]);

// С помощью setSelect
$query = \Bitrix\Main\UserTable::query();
$query->setSelect($select);
```

Непроверенный ввод в `select` открывает данные:

-  из любых неприватных столбцов текущей таблицы,

-  из связанных таблиц через поля-связи [`Reference`](../api-reference/main/orm/fields/relations/reference/index.md).

**Пример.** Код передает в `select` массив из запроса без проверки, и выборка возвращает поле связанной таблицы:

```php
// $_REQUEST['select'] = ['ID' => 'ID', 'TITLE' => 'TITLE', 'LAST_NAME' => 'RESPONSIBLE.LAST_NAME']
$select = $_REQUEST['select'];

$result = \Bitrix\Tasks\Internals\TaskTable::getList([
    'select' => $select // доступ к любым полям и связям
]);
var_dump($result->fetchAll());

// Результат может включать данные из связанных таблиц
/*  ...
    array(3) {
    ["ID"]=>
    string(1) "1"
    ["TITLE"]=>
    string(10) "Task Title"
    ["LAST_NAME"]=>
    string(8) "Lastname"
    ...
  }
*/
```

Принимайте из запроса только имена полей из заранее заданного списка. Функция `array_intersect()` отбрасывает имена, которых нет в списке `$allowed`:

```php
$allowed = ['ID', 'TITLE'];
$select = array_values(array_intersect((array)$_REQUEST['select'], $allowed));
```

### Параметр filter

Условие в `filter` проверяет значение поля, даже если поле не выбрано. Так подбирают значения полей самой таблицы и полей, доступных по связи [`Reference`](../api-reference/main/orm/fields/relations/reference/index.md). Запрос не возвращает само поле, но по наличию результата видно, подошло ли условие.

**Пример.** Условие `%=EMAIL` с шаблоном `A%` проверяет первый символ email пользователя с ID 1. Если ключи фильтра приходят из запроса, пользователь перебирает символы и восстанавливает значение:

```php
// Пример подбора email через фильтр
$result = \Bitrix\Main\UserTable::getList([
    // есть результат, значит email начинается с символа A, иначе проверяем другой символ
    'filter' => ['ID' => 1, '%=EMAIL' => 'A%']
]);
```

Задавайте ключи фильтра с операторами в коде, а из запроса берите только значения. ORM экранирует строку и приводит число к типу поля, поэтому значение `1 OR 1=1` для целочисленного `ID` превратится в `1`.

**Пример.** Ключи `=ID` и `=EMAIL` заданы в коде, значения приходят из запроса:

```php
$result = \Bitrix\Main\UserTable::getList([
    'select' => ['ID'],
    'filter' => [
        '=ID' => $_REQUEST['id'],
        '=EMAIL' => $_REQUEST['email'],
    ],
]);
```

Если поле для фильтра выбирает пользователь, сопоставьте его выбор с белым списком в коде. Ключ списка — значение из запроса, значение списка — имя поля с оператором. Префиксы операторов из запроса, например `*` или `?`, в ключ фильтра не попадут. Список операторов — в разделе [Операторы сравнения](../orm/querying-data.md#operators).

**Пример.** Пользователь выбирает поле `ACTIVE` или `LOGIN`, оператор для каждого поля задан в коде. Имя вне списка код пропускает:

```php
$allowedFilter = [
    'ACTIVE' => '=ACTIVE',
    'LOGIN' => '%LOGIN',
];

$filter = [];
$field = (string)$_REQUEST['field'];
if (isset($allowedFilter[$field]))
{
    $filter[$allowedFilter[$field]] = $_REQUEST['value'];
}

$result = \Bitrix\Main\UserTable::getList([
    'select' => ['ID'],
    'filter' => $filter,
]);
```

{% note info "" %}

Объявляйте конфиденциальные поля приватными методом `configurePrivate()` в `getMap()`, как поле `PASSWORD` в `UserTable`. Приватное поле в `filter` вызывает исключение `Bitrix\Main\SystemException`. В `select` — тоже, пока запрос не разрешил приватные поля методом [`enablePrivateFields()`](../api-reference/main/orm/query/query/enable-private-fields.md) или ключом `'private_fields' => true` в `getList()`. Выборка `*` приватные поля пропускает.

{% endnote %}

### Выражения SqlExpression и ExpressionField

Класс [`\Bitrix\Main\DB\SqlExpression`](../api-reference/main/db/sql-expression/index.md) передает в запрос SQL-выражение. Текст выражения попадает в SQL без экранирования, поэтому одно значение из запроса пользователя внутри текста приводит к инъекции.

**Пример.** Значение из `$_REQUEST` попадает в текст выражения через `implode()`:

```php
// $_REQUEST['id'] = '2) OR (1=1'
$filterIds = [1, 2, 3, $_REQUEST['id']];

$filterList = \Bitrix\Main\UserTable::getList([
    'filter' => [
        // текст выражения попадает в SQL без экранирования
        '@ID' => new \Bitrix\Main\DB\SqlExpression(implode(', ', $filterIds)),
    ],
]);
```

Для условия `@ID` выражение не нужно. Передайте массив значений, и ORM приведет каждое значение к типу поля. Для целочисленного `ID` строка `2) OR (1=1` превратится в `2`:

```php
$filterList = \Bitrix\Main\UserTable::getList([
    'filter' => [
        '@ID' => $filterIds,
    ],
]);
```

Если список нужен внутри `SqlExpression`, передайте его плейсхолдером `?@`. Класс `SqlExpression` экранирует каждое значение и заключает его в кавычки, а для пустого списка выбрасывает исключение `Bitrix\Main\ArgumentException`. Плейсхолдер доступен с версии `main` 26.400.0:

```php
$filterList = \Bitrix\Main\UserTable::getList([
    'filter' => [
        '@ID' => new \Bitrix\Main\DB\SqlExpression('?@', $filterIds),
    ],
]);
```

Если целое число нужно внутри `SqlExpression`, передайте его отдельным аргументом в `SqlExpression('?i', $id)`. Плейсхолдер `?i` преобразует значение в целое число:

```php
use Bitrix\Main\DB\SqlExpression;
use Bitrix\Main\UserTable;

$id = $_REQUEST['id'];
$result = UserTable::getList([
    'select' => ['ID'],
    'filter' => [
        '=ID' => new SqlExpression('?i', $id),
    ],
]);
```

Все типы плейсхолдеров описаны в статье [Формирование SQL-запросов: SqlHelper и SqlExpression](../database/sql-helper-and-expression.md).

Класс [`\Bitrix\Main\ORM\Fields\ExpressionField`](../api-reference/main/orm/fields/expression-field/index.md) создает вычисляемые поля. Второй аргумент конструктора — текст SQL-выражения, он попадает в запрос без экранирования, как текст `SqlExpression`.

**Пример.** Текст выражения приходит из `$_REQUEST`:

```php
$filterList = \Bitrix\Main\UserTable::getList([
    'runtime' => [
        // текст выражения из запроса попадает в SQL без экранирования
        new \Bitrix\Main\ORM\Fields\ExpressionField('CNT', $_REQUEST['count']),
    ],
]);
```

Не подставляйте данные из запроса в текст выражения. В `SqlExpression` передавайте значения отдельными аргументами для плейсхолдеров. В `ExpressionField` задайте текст выражения в коде, а поля передайте списком имен в третьем аргументе. ORM подставит вместо `%s` имя столбца поля.

**Пример.** Поле `CNT` считает записи по полю `ID`, текст выражения задан в коде:

```php
use Bitrix\Main\ORM\Fields\ExpressionField;
use Bitrix\Main\UserTable;

$row =
    UserTable::query()
        ->setSelect(['ID', 'CNT'])
        ->registerRuntimeField(new ExpressionField('CNT', 'COUNT(%s)', ['ID']))
        ->setGroup(['ID'])
        ->setLimit(1)
        ->fetch()
;
// $row = ['ID' => '1', 'CNT' => '1']
```

Если вид выражения выбирает пользователь, сопоставьте его значение со списком готовых выражений в коде и не передавайте в конструктор текст из запроса.

**Пример.** Пользователь выбирает `count` или `max`, текст выражения берется из списка в коде. Для значения вне списка код использует `count`:

```php
use Bitrix\Main\ORM\Fields\ExpressionField;
use Bitrix\Main\UserTable;

$expressions = [
    'count' => 'COUNT(%s)',
    'max' => 'MAX(%s)',
];
$expression = $expressions[$_REQUEST['aggregate']] ?? $expressions['count'];

$row =
    UserTable::query()
        ->setSelect(['VALUE'])
        ->registerRuntimeField(new ExpressionField('VALUE', $expression, ['ID']))
        ->fetch()
;
// для значения max в $row['VALUE'] будет наибольший ID пользователя
```
