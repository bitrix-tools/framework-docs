---
title: 'Формирование SQL-запросов: SqlHelper и SqlExpression'
description: 'Формирование SQL-запросов в Bitrix Framework: экранирование через SqlHelper, плейсхолдеры SqlExpression, запросы «добавить или обновить» для MySQL и PostgreSQL.'
---

В Bitrix Framework есть два инструмента для формирования SQL-запросов.

**SqlHelper.** Экранирует имена и значения и возвращает SQL-фрагменты в синтаксисе СУБД подключения — MySQL или PostgreSQL.

**SqlExpression.** Подставляет значения в шаблон запроса через плейсхолдеры и экранирует каждое значение по типу плейсхолдера. Так данные из пользовательского ввода не попадают в запрос как SQL-код. Подробнее об угрозе — в статье [SQL-инъекции](../security/sql-injection.md).

Оба инструмента только формируют SQL. Выполняйте запрос методами подключения `query()` и `queryExecute()` — подробнее в статье [Выполнение запросов](./query-execution.md). Как выбрать между SQL-запросом и ORM-классом для таблицы без ORM-описания, читайте в статье [Запросы к таблицам без ORM-класса](./query-builder.md).

Комментарии в примерах показывают результат для MySQL. Результат для PostgreSQL собран в разделе [Результат в MySQL и PostgreSQL](#mysql-vs-postgresql).

## SqlHelper. Экранирование и базовые операции

При работе через ORM-классы вызывать SqlHelper не нужно. Обращайтесь к SqlHelper напрямую, если нужно:

-  написать SQL-запрос к таблице без ORM-класса,

-  добавить или обновить несколько записей одним запросом.

Получите SqlHelper из подключения. Методы объекта возвращают SQL в синтаксисе СУБД этого подключения. Справочник методов — [SqlHelper](../api-reference/main/db/sql-helper/index.md).

```php
$helper = \Bitrix\Main\Application::getConnection()->getSqlHelper();
```

### Как экранировать данные

Экранируйте имена таблиц и столбцов методом `quote()`:

```php
$helper->quote('id'); // `id`
$helper->quote('table_name.id'); // `table_name`.`id`
$helper->quote('не ` безопасная " строка'); // `не  безопасная " строка`
```

В PostgreSQL метод `quote()` переводит имя в нижний регистр и не разделяет его по точке. Например, вызов `quote('table_name.id')` вернет `"table_name.id"`. Чтобы сослаться на столбец таблицы в обеих СУБД, экранируйте имена таблицы и столбца по отдельности.

**Пример.** Код возвращает `` `table_name`.`id` `` в MySQL и `"table_name"."id"` в PostgreSQL:

```php
$helper->quote('table_name') . '.' . $helper->quote('id');
```

Экранируйте значение методом `forSql()`. Метод не добавляет кавычки вокруг значения. Вторым аргументом можно передать максимальную длину строки в символах:

```php
$safeValue = $helper->forSql('не " безопасная \' строка'); // не \" безопасная \' строка
```

### Как конвертировать значение с учетом типа поля

Метод `convertToDb()` возвращает значение экранированной строкой, обрамленной кавычками. Значение `null` метод преобразует в `NULL`, объект `SqlExpression` — в собранный SQL-фрагмент:

```php
$helper->convertToDb('не " безопасная \' строка'); // 'не \" безопасная \' строка'
$helper->convertToDb(null); // NULL
$helper->convertToDb(123); // '123'
```

Передайте вторым аргументом объект поля ORM. Метод преобразует значение по типу этого поля:

```php
$helper->convertToDb('строка', new \Bitrix\Main\ORM\Fields\FloatField('column_name')); // '0'
$helper->convertToDb(123, new \Bitrix\Main\ORM\Fields\TextField('column_name')); // '123'
```

### Как конвертировать строки

Конвертируйте значение в строку методом `convertToDbString()`. Метод преобразует `null` в пустую строку, но в PHP 8.1 и выше такой вызов выдает предупреждение `Deprecated`:

```php
$helper->convertToDbString('строка'); // 'строка'
$helper->convertToDbString(null); // ''
$helper->convertToDbString(123); // '123'
```

Чтобы обрезать строку, передайте вторым аргументом максимальную длину в символах:

```php
$helper->convertToDbString('Длинная строка', 10); // 'Длинная ст'
```

Для текстовых полей используйте метод `convertToDbText()`. Он работает как `convertToDbString()`, но без указания длины:

```php
$helper->convertToDbText('строка'); // 'строка'
$helper->convertToDbText(null); // ''
$helper->convertToDbText(123); // '123'
```

### Как конвертировать бинарные данные и числа

Конвертируйте бинарные данные методом `convertToDbBinary()`:

```php
$binaryData = "header\r\n\0\x1a";
$helper->convertToDbBinary($binaryData); // 'header\r\n\0\Z'
```

Конвертируйте значение в целое число методом `convertToDbInteger()`:

```php
$helper->convertToDbInteger('строка'); // 0
$helper->convertToDbInteger(null); // 0
$helper->convertToDbInteger(123); // 123
$helper->convertToDbInteger(123.456); // 123
```

Чтобы ограничить значение диапазоном целого типа, передайте вторым аргументом размер типа в байтах — 2 или 4. При других размерах метод только приводит значение к целому:

```php
$helper->convertToDbInteger(10_000_000_000, 2); // 32767, максимум для 2 байт
$helper->convertToDbInteger(10_000_000_000, 4); // 2147483647, максимум для 4 байт
```

Конвертируйте значение в число с плавающей точкой методом `convertToDbFloat()`:

```php
$helper->convertToDbFloat('строка'); // '0'
$helper->convertToDbFloat(123.456); // '123.456'
```

Чтобы округлить значение, передайте вторым аргументом количество знаков после запятой:

```php
$helper->convertToDbFloat(123.456789, 1); // '123.5'
```

### Как выполнять операции с датами и временем

Конвертируйте дату методом `convertToDbDate()`:

```php
$helper->convertToDbDate(new \Bitrix\Main\Type\Date('01.01.2015')); // '2015-01-01'
```

Конвертируйте дату и время методом `convertToDbDateTime()`:

```php
$helper->convertToDbDateTime(new \Bitrix\Main\Type\DateTime('01.01.2015 01:23:45')); // '2015-01-01 01:23:45'
```

Методы `convertToDbDate()` и `convertToDbDateTime()` принимают `null` или объекты [`Date`](../api-reference/main/type/date/index.md)/[`DateTime`](../api-reference/main/type/date-time/index.md). Для `null` они возвращают `NULL`. При других типах данных выбрасывают исключение `Bitrix\Main\ArgumentTypeException`.

Получите формат даты для СУБД подключения методом `formatDate()`. Формат задавайте в нотации региональных настроек сайта. Токены `YYYY`, `MM`, `DD`, `HH`, `MI` и `SS` обозначают год, месяц, день, часы, минуты и секунды:

```php
$helper->formatDate('DD.MM.YYYY HH:MI'); // %d.%m.%Y %H:%i
```

Чтобы отформатировать столбец или значение, передайте его вторым аргументом:

```php
// Форматирование столбца
$helper->formatDate('DD.MM.YYYY HH:MI', $helper->quote('column_name'));
// DATE_FORMAT(`column_name`, '%d.%m.%Y %H:%i')

// Форматирование конкретного значения
$helper->formatDate('DD.MM.YYYY HH:MI', $helper->convertToDb('2024-01-01'));
// DATE_FORMAT('2024-01-01', '%d.%m.%Y %H:%i')
```

Добавьте секунды методом `addSecondsToDateTime()`:

```php
// К текущей дате
$helper->addSecondsToDateTime(60); // DATE_ADD(NOW(), INTERVAL 60 SECOND)

// К значению столбца
$helper->addSecondsToDateTime(60, $helper->quote('column'));
// DATE_ADD(`column`, INTERVAL 60 SECOND)

// К конкретной дате
$helper->addSecondsToDateTime(60, $helper->convertToDb('2024-01-01'));
// DATE_ADD('2024-01-01', INTERVAL 60 SECOND)
```

Добавьте дни методом `addDaysToDateTime()`:

```php
// К текущей дате
$helper->addDaysToDateTime(60); // DATE_ADD(NOW(), INTERVAL 60 DAY)

// К значению столбца
$helper->addDaysToDateTime(60, $helper->quote('column'));
// DATE_ADD(`column`, INTERVAL 60 DAY)

// К конкретной дате
$helper->addDaysToDateTime(60, $helper->convertToDb('2024-01-01'));
// DATE_ADD('2024-01-01', INTERVAL 60 DAY)
```

### Как работать с SQL-функциями

Получите текущую дату методом `getCurrentDateFunction()` или текущие дату и время методом `getCurrentDateTimeFunction()`:

```php
$helper->getCurrentDateFunction();      // CURDATE()
$helper->getCurrentDateTimeFunction(); // NOW()
```

Преобразуйте дату и время в дату методом `getDatetimeToDateFunction()`:

```php
$helper->getDatetimeToDateFunction($helper->quote('column_name'));  // DATE(`column_name`)
$helper->getDatetimeToDateFunction($helper->convertToDb('2024-01-01')); // DATE('2024-01-01')
```

Методы `getCharToDateFunction()` и `getDateToCharFunction()` нужны коду, который работает и с PostgreSQL. В PostgreSQL первый приводит строку с датой к типу `timestamp`, второй преобразует дату в строку. В MySQL первый только обрамляет значение кавычками, второй возвращает аргумент без изменений.

**Пример.** Результат методов в MySQL и PostgreSQL:

```php
// MySQL
$helper->getCharToDateFunction('2024-01-01 00:00:00'); // '2024-01-01 00:00:00'
$helper->getDateToCharFunction($helper->quote('column_name')); // `column_name`

// PostgreSQL
$helper->getCharToDateFunction('2024-01-01 00:00:00'); // timestamp '2024-01-01 00:00:00'
$helper->getDateToCharFunction($helper->quote('column_name')); // TO_CHAR("column_name", 'YYYY-MM-DD HH24:MI:SS')
```

Получите подстроку методом `getSubstrFunction()`:

```php
$helper->getSubstrFunction($helper->quote('column_name'), 1);     // SUBSTR(`column_name`, 1)
$helper->getSubstrFunction($helper->quote('column_name'), 1, 10); // SUBSTR(`column_name`, 1, 10)
```

Объедините строки методом `getConcatFunction()`. Без аргументов метод возвращает пустую строку:

```php
$helper->getConcatFunction(); // ''
$helper->getConcatFunction(1, 2, 3); // CONCAT(1, 2, 3)
$helper->getConcatFunction(
    $helper->quote('column_name'),
    $helper->convertToDb('delimiter'),
    $helper->quote('another_column')
); // CONCAT(`column_name`, 'delimiter', `another_column`)
```

Подставьте значение вместо `NULL` методом `getIsNullFunction()`:

```php
$helper->getIsNullFunction($helper->quote('column_name'), 1); // IFNULL(`column_name`, 1)
$helper->getIsNullFunction($helper->quote('column_name'), $helper->convertToDb('value')); // IFNULL(`column_name`, 'value')
```

Получите длину строки методом `getLengthFunction()`:

```php
$helper->getLengthFunction($helper->quote('column_name')); // LENGTH(`column_name`)
```

Сгенерируйте случайное число методом `getRandomFunction()`:

```php
$helper->getRandomFunction(); // rand()
```

Получите хеш SHA-1 строки методом `getSha1Function()`:

```php
$helper->getSha1Function($helper->quote('column_name')); // sha1(`column_name`)
```

Найдите совпадения в тексте методом `getMatchFunction()`:

```php
$helper->getMatchFunction($helper->quote('column_name'), $helper->convertToDb('value'));
// MATCH (`column_name`) AGAINST ('value' IN BOOLEAN MODE)
```

{% note warning "" %}

Методы `addSecondsToDateTime()`, `addDaysToDateTime()`, `getDatetimeToDateFunction()`, `getCharToDateFunction()`, `getDateToCharFunction()`, `getSubstrFunction()`, `getConcatFunction()`, `getIsNullFunction()`, `getLengthFunction()`, `getSha1Function()` и `getMatchFunction()` вставляют аргументы в SQL без экранирования. Метод `formatDate()` так же вставляет второй аргумент — столбец или значение. Так в аргумент можно передать SQL-конструкцию.

Значения из пользовательского ввода передавайте только после `quote()` или `convertToDb()`. Метод `getCharToDateFunction()` обрамляет значение кавычками, поэтому передавайте в него результат `forSql()`, а не `convertToDb()`. Формат для `formatDate()` задавайте в коде, а не берите из пользовательского ввода.

{% endnote %}

### Как добавить или обновить записи одним запросом {#upsert}

Методы `prepareMerge()`, `prepareMergeValues()`, `prepareMergeSelect()` и `prepareMergeMultiple()` формируют запрос «добавить или обновить» (upsert) и не выполняют его. Выполните полученный SQL методом подключения `queryExecute()`.

Методы принимают общие параметры. Параметра `updateFields` нет только у `prepareMergeMultiple()`.

-  `tableName` — имя таблицы, строка.

-  `primaryFields` — массив имен столбцов первичного ключа или уникального индекса.

   **MySQL.** Совпадение записей определяет ключ таблицы, а не этот параметр. Если у таблицы нет ключа, MySQL добавит запись-дубль.

   **PostgreSQL.** Столбцы попадают в часть `ON CONFLICT`, и для них в таблице нужен первичный ключ или уникальный индекс. Без него `queryExecute()` выбросит исключение `Bitrix\Main\DB\SqlQueryException`.

-  `updateFields` — массив «столбец => новое значение» для существующей записи. Значение — скаляр или объект `SqlExpression`.

Если передать столбец, которого нет в таблице, результат зависит от параметра:

-  в `updateFields`, в `insertFields` метода `prepareMerge()` и в `insertRows` метода `prepareMergeMultiple()` методы пропускают столбец и выдают предупреждение `E_USER_WARNING`,

-  в `insertRows` метода `prepareMergeValues()` метод выдает предупреждение, но оставляет столбец в списке столбцов запроса, и `queryExecute()` выбрасывает исключение `Bitrix\Main\DB\SqlQueryException`,

-  в `selectFields` метод `prepareMergeSelect()` столбцы не проверяет.

Чтобы изменить текущее значение столбца, например прибавить к счетчику, указывайте столбец вместе с таблицей через плейсхолдеры `?#.?#`. В PostgreSQL столбец без имени таблицы в части `DO UPDATE` неоднозначен, и запрос завершается ошибкой `column reference "cnt" is ambiguous`.

Примеры используют таблицу `my_counter` со столбцами `USER_ID`, `SITE_ID`, `CODE`, `CNT` и первичным ключом из `USER_ID`, `SITE_ID`, `CODE`.

#### prepareMerge() {#prepare-merge}

Метод `prepareMerge()` добавляет или обновляет одну запись. Принимает `tableName`, `primaryFields`, `updateFields` и `insertFields` — массив «столбец => значение» добавляемой записи. Возвращает массив из одной строки SQL. Если `insertFields` или `updateFields` пустой или в нем нет ни одного столбца таблицы, строка пустая. В PostgreSQL строка пустая и при пустом `primaryFields`. Подробнее — в справочнике [prepareMerge](../api-reference/main/db/sql-helper/prepare-merge.md).

**Пример.** Код создает запись со значением счетчика 10, а если запись уже есть — прибавляет к счетчику 10. После двух запусков `CNT` равен 20:

```php
use Bitrix\Main\Application;
use Bitrix\Main\DB\SqlExpression;

$connection = Application::getConnection();
$helper = $connection->getSqlHelper();

[$sql] = $helper->prepareMerge(
    tableName: 'my_counter',
    primaryFields: ['USER_ID', 'SITE_ID', 'CODE'],
    insertFields: [
        'USER_ID' => 1,
        'SITE_ID' => 's1',
        'CODE' => 'counter_name',
        'CNT' => 10,
    ],
    updateFields: [
        'CNT' => new SqlExpression('?#.?# + ?i', 'my_counter', 'CNT', 10),
    ],
);

if ($sql !== '')
{
    $connection->queryExecute($sql);
}
```

**Пример.** Запрос для MySQL:

```sql
INSERT INTO `my_counter` (`USER_ID`, `SITE_ID`, `CODE`, `CNT`)
VALUES (1, 's1', 'counter_name', 10)
ON DUPLICATE KEY UPDATE `CNT` = `my_counter`.`CNT` + 10
```

**Пример.** Запрос для PostgreSQL:

```sql
INSERT INTO "my_counter" ("user_id", "site_id", "code", "cnt")
VALUES (1, 's1', 'counter_name', 10)
ON CONFLICT ("user_id","site_id","code")
DO UPDATE SET "cnt" = "my_counter"."cnt" + 10
```

#### prepareMergeValues() {#prepare-merge-values}

Метод `prepareMergeValues()` добавляет или обновляет несколько записей одним запросом. Принимает `tableName`, `primaryFields`, `insertRows` и `updateFields`. В `insertRows` передайте массив записей с одинаковым набором столбцов. Возвращает строку SQL. Подробнее — в справочнике [prepareMergeValues](../api-reference/main/db/sql-helper/prepare-merge-values.md).

Параметр `updateFields` необязательный. Без него метод обновит все столбцы, кроме `primaryFields`, значениями из добавляемой записи. Чтобы обновить значениями из добавляемой записи только часть столбцов, передайте в `updateFields` список их имен, например `['CNT']`. Если в `insertRows` есть только столбцы из `primaryFields`, а `updateFields` не передан, метод выдает предупреждение `E_USER_WARNING`, и `queryExecute()` выбрасывает исключение `Bitrix\Main\DB\SqlQueryException`.

**Пример.** Код добавляет три записи или прибавляет 1 к счетчикам существующих:

```php
use Bitrix\Main\Application;
use Bitrix\Main\DB\SqlExpression;

$connection = Application::getConnection();
$helper = $connection->getSqlHelper();

$sql = $helper->prepareMergeValues(
    tableName: 'my_counter',
    primaryFields: ['USER_ID', 'SITE_ID', 'CODE'],
    insertRows: [
        ['USER_ID' => 1, 'SITE_ID' => 's1', 'CODE' => 'counter_name', 'CNT' => 1],
        ['USER_ID' => 2, 'SITE_ID' => 's1', 'CODE' => 'counter_name', 'CNT' => 1],
        ['USER_ID' => 2, 'SITE_ID' => 's1', 'CODE' => 'another_counter', 'CNT' => 1],
    ],
    updateFields: [
        'CNT' => new SqlExpression('?#.?# + ?i', 'my_counter', 'CNT', 1),
    ],
);

$connection->queryExecute($sql);
```

**Пример.** Запрос для MySQL:

```sql
INSERT INTO `my_counter` (`USER_ID`,`SITE_ID`,`CODE`,`CNT`)
values (1, 's1', 'counter_name', 1),(2, 's1', 'counter_name', 1),(2, 's1', 'another_counter', 1)
ON DUPLICATE KEY UPDATE `CNT` = `my_counter`.`CNT` + 1
```

#### prepareMergeSelect() {#prepare-merge-select}

Метод `prepareMergeSelect()` добавляет или обновляет записи из результата подзапроса. Принимает `tableName`, `primaryFields`, `selectFields`, `select` и `updateFields`. В `selectFields` перечислите столбцы таблицы в порядке столбцов подзапроса. В `select` передайте текст подзапроса — метод вставляет его в SQL без изменений и без экранирования. Возвращает строку SQL. Подробнее — в справочнике [prepareMergeSelect](../api-reference/main/db/sql-helper/prepare-merge-select.md).

В `updateFields` передайте хотя бы один столбец. С пустым массивом метод строит запрос без присваиваний, и `queryExecute()` выбрасывает исключение `Bitrix\Main\DB\SqlQueryException`.

**Пример.** Код переносит записи из таблицы `my_counter_import` и прибавляет 10 к счетчикам существующих записей:

```php
use Bitrix\Main\Application;
use Bitrix\Main\DB\SqlExpression;

$connection = Application::getConnection();
$helper = $connection->getSqlHelper();

$sql = $helper->prepareMergeSelect(
    tableName: 'my_counter',
    primaryFields: ['USER_ID', 'SITE_ID', 'CODE'],
    selectFields: ['USER_ID', 'SITE_ID', 'CODE', 'CNT'],
    select: '(SELECT USER_ID, SITE_ID, CODE, CNT FROM my_counter_import)',
    updateFields: [
        'CNT' => new SqlExpression('?#.?# + ?i', 'my_counter', 'CNT', 10),
    ],
);

$connection->queryExecute($sql);
```

**Пример.** Запрос для MySQL:

```sql
INSERT INTO `my_counter` (`USER_ID`,`SITE_ID`,`CODE`,`CNT`)
(SELECT USER_ID, SITE_ID, CODE, CNT FROM my_counter_import)
ON DUPLICATE KEY UPDATE `CNT` = `my_counter`.`CNT` + 10
```

#### prepareMergeMultiple() {#prepare-merge-multiple}

Метод `prepareMergeMultiple()` добавляет записи, а существующие записи перезаписывает значениями из `insertRows`. Принимает `tableName`, `primaryFields` и `insertRows`, параметра `updateFields` у метода нет.

В MySQL метод строит запрос `REPLACE INTO` — существующая запись заменяется целиком, столбцы не из `insertRows` получают значения по умолчанию. В PostgreSQL метод строит `INSERT ... ON CONFLICT DO UPDATE` — обновляются только столбцы из `insertRows`, остальные столбцы записи не меняются.

Метод возвращает массив строк SQL. При большом объеме данных метод делит записи на несколько запросов, поэтому выполните каждый элемент массива. Подробнее — в справочнике [prepareMergeMultiple](../api-reference/main/db/sql-helper/prepare-merge-multiple.md).

**Пример.** Код записывает три счетчика с новыми значениями:

```php
use Bitrix\Main\Application;

$connection = Application::getConnection();
$helper = $connection->getSqlHelper();

$sqlQueries = $helper->prepareMergeMultiple(
    tableName: 'my_counter',
    primaryFields: ['USER_ID', 'SITE_ID', 'CODE'],
    insertRows: [
        ['USER_ID' => 1, 'SITE_ID' => 's1', 'CODE' => 'counter_name', 'CNT' => 5],
        ['USER_ID' => 2, 'SITE_ID' => 's1', 'CODE' => 'counter_name', 'CNT' => 10],
        ['USER_ID' => 2, 'SITE_ID' => 's1', 'CODE' => 'another_counter', 'CNT' => 15],
    ],
);

foreach ($sqlQueries as $sql)
{
    $connection->queryExecute($sql);
}
```

**Пример.** Запрос для MySQL:

```sql
REPLACE INTO `my_counter` (`USER_ID`, `SITE_ID`, `CODE`, `CNT`)
VALUES (1, 's1', 'counter_name', 5), (2, 's1', 'counter_name', 10), (2, 's1', 'another_counter', 15)
```

**Пример.** Запрос для PostgreSQL:

```sql
INSERT INTO "my_counter" ("user_id", "site_id", "code", "cnt")
VALUES (1, 's1', 'counter_name', 5), (2, 's1', 'counter_name', 10), (2, 's1', 'another_counter', 15)
ON CONFLICT ("user_id","site_id","code")
DO UPDATE SET ("user_id", "site_id", "code", "cnt") = (EXCLUDED."user_id", EXCLUDED."site_id", EXCLUDED."code", EXCLUDED."cnt")
```

## SqlExpression. Безопасное построение запросов

SqlExpression использует специальные метки — плейсхолдеры. Метод `compile()` заменяет плейсхолдеры экранированными значениями.

Передайте шаблон первым аргументом конструктора, а значения — следующими аргументами в порядке плейсхолдеров. Если значений меньше, чем плейсхолдеров, лишние плейсхолдеры остаются в запросе без замены.

Типы плейсхолдеров:

-  `?` — значение по его типу. Объект `Date` или `DateTime` — дата в формате СУБД подключения, другое значение — экранированная строка в кавычках.

-  `?s` — экранированная строка в кавычках. Объект `Date` или `DateTime` — строка в формате региональных настроек сайта.

-  `?i` — значение, приведенное к целому числу.

-  `?f` — значение, приведенное к числу с плавающей точкой.

-  `?#` — имя таблицы или столбца, экранированное методом `quote()`.

-  `?v` — значение столбца из добавляемой строки при обновлении существующей записи.

-  `?@` — значения непустого массива или объекта `Traversable` через запятую, например для `IN (?@)`. Строки и числа метод подставляет экранированными строками в кавычках, `null` — как `NULL`, объект `SqlExpression` — собранным SQL-фрагментом. Скобки пишите в шаблоне. Для пустого массива и для значения другого типа метод `compile()` выбрасывает исключение `Bitrix\Main\ArgumentException`. Доступен с версии `main` 26.400.0.

**Пример.** Плейсхолдер `?@` подставляет каждое значение массива экранированной строкой в кавычках:

```php
use Bitrix\Main\DB\SqlExpression;

$sql = new SqlExpression('SELECT * FROM ?# WHERE ID IN (?@)', 'my_counter', [1, 2, 3]);
echo $sql->compile(); // SELECT * FROM `my_counter` WHERE ID IN ('1','2','3')
```

Чтобы вставить в шаблон символ `?` без подстановки, поставьте перед ним обратный слеш — `\?`.

Подробное описание плейсхолдеров — в справочнике [SqlExpression](../api-reference/main/db/sql-expression/construct.md#placeholders).

Создайте объект SqlExpression и передайте его в метод подключения `query()`:

```php
use Bitrix\Main\Application;
use Bitrix\Main\DB\SqlExpression;

$sql = new SqlExpression('SELECT * FROM b_user');
$result = Application::getConnection()->query($sql);
```

Получите готовый SQL-запрос из объекта `$sql` методом `compile()` или приведением объекта к строке:

```php
echo $sql->compile(); // Явный вызов компиляции
echo (string)$sql;    // Неявное преобразование в строку
```

SqlExpression экранирует значения по правилам основного подключения `Application::getConnection()`. Если запрос выполняется через другое подключение, передайте его методом `setConnection()` до компиляции.

**Пример.** Выражение для подключения с именем `my_connection` из настроек `.settings.php`:

```php
use Bitrix\Main\Application;
use Bitrix\Main\DB\SqlExpression;

$connection = Application::getConnection('my_connection');

$sql = new SqlExpression('SELECT * FROM ?# WHERE ID = ?i', 'my_counter', 1);
$sql->setConnection($connection);

$result = $connection->query($sql);
```

**Пример.** Запрос с плейсхолдерами разных типов:

```php
use Bitrix\Main\DB\SqlExpression;
use Bitrix\Main\Type\Date;

$sql = new SqlExpression(
    // Шаблон SQL-запроса с плейсхолдерами для безопасной подстановки параметров
    'SELECT * FROM ?# WHERE (ID = ?i OR ID > ?f) AND ?# = ?s AND DATE_REGISTER > ?',

    // Значения плейсхолдеров в порядке их следования
    'b_user',       // ?# — имя таблицы (экранируется как идентификатор)
    1,              // ?i — целочисленное значение (ID = 1)
    1.23,           // ?f — число с плавающей точкой (ID > 1.23)
    'NAME',         // ?# — имя столбца (экранируется как идентификатор)
    'admin',        // ?s — строковое значение (NAME = 'admin', с экранированием)
    new Date('01.01.2024') // ? — объект даты (DATE_REGISTER > '2024-01-01')
);
```

**Пример.** Результат для MySQL:

```sql
SELECT * FROM `b_user` WHERE (ID = 1 OR ID > 1.23) AND `NAME` = 'admin' AND DATE_REGISTER > '2024-01-01'
```

Чтобы при вставке обновить существующую запись значением из добавляемой строки, передайте в `?v` имя столбца. Используйте такой SQL-фрагмент в части `ON DUPLICATE KEY UPDATE` запроса `INSERT` в MySQL или в части `ON CONFLICT ... DO UPDATE SET` в PostgreSQL.

**Пример.** Выражение присваивает столбцу `CNT` значение из добавляемой строки:

```php
use Bitrix\Main\DB\SqlExpression;

$sql = new SqlExpression('?# = ?v', 'CNT', 'CNT');
echo $sql->compile();
```

**Пример.** Результат компиляции для MySQL:

```sql
`CNT` = VALUES(`CNT`)
```

**Пример.** Результат компиляции для PostgreSQL:

```sql
"cnt" = EXCLUDED."cnt"
```

Вместо `null` метод `compile()` подставляет `NULL` во всех плейсхолдерах, кроме `?#` и `?@`. Для `?#` он подставляет пустое имя и в PHP 8.1 и выше выдает предупреждение `Deprecated`. Для `?@` метод выбрасывает исключение `Bitrix\Main\ArgumentException`.

**Пример.** Код передает `null` в три плейсхолдера:

```php
use Bitrix\Main\DB\SqlExpression;

$sql = new SqlExpression(
    'SELECT * FROM ?# WHERE ID = ?i OR NAME = ?',
    null,
    null,
    null
);
```

**Пример.** Результат для MySQL:

```sql
SELECT * FROM `` WHERE ID = NULL OR NAME = NULL
```

Условие `ID = NULL` не находит записей, даже если значение столбца равно `NULL`. Чтобы найти такие записи, пишите в шаблоне `IS NULL`.

Чтобы подставить дату в формате СУБД, используйте плейсхолдер `?`. Плейсхолдер `?s` подставляет дату строкой в формате региональных настроек сайта.

**Пример.** Код подставляет одни и те же даты через `?` и `?s`:

```php
use Bitrix\Main\DB\SqlExpression;
use Bitrix\Main\Type\Date;
use Bitrix\Main\Type\DateTime;

$sql = new SqlExpression(
    'WHERE (DATE = ? OR DATE_TIME = ?)
     AND (DATE = ?s OR DATE_TIME = ?s)',
    new Date('01.01.2024'),
    new DateTime('01.01.2024'),
    new Date('01.01.2024'),
    new DateTime('01.01.2024')
);
```

**Пример.** Результат для MySQL:

```sql
WHERE (DATE = '2024-01-01' OR DATE_TIME = '2024-01-01 00:00:00')
AND (DATE = '01.01.2024' OR DATE_TIME = '01.01.2024 00:00:00')
```

В PostgreSQL плейсхолдер `?` подставляет дату с приведением типа, например `timestamp '2024-01-01'`.

## Результат в MySQL и PostgreSQL {#mysql-vs-postgresql}

Методы SqlHelper возвращают SQL в синтаксисе СУБД подключения. Если код формирует запрос через SqlHelper, а не пишет функции конкретной СУБД вручную, один и тот же код формирует запрос и для MySQL, и для PostgreSQL. Различия в результате собраны в таблице. Подробнее о переносе кода — в статье [Как писать код, совместимый с PostgreSQL](./postgresql/compatible-code.md).

В таблице `$column` — результат `$helper->quote('column_name')`, `$value` — результат `$helper->convertToDb('value')`.

| Вызов | MySQL | PostgreSQL |
|---|---|---|
| `quote('column_name')` | `` `column_name` `` | `"column_name"` |
| `quote('table_name.id')` | `` `table_name`.`id` `` | `"table_name.id"` |
| `forSql("it's")` | `it\'s` | `it''s` |
| `convertToDbDate(new Date('01.01.2015'))` | `'2015-01-01'` | `timestamp '2015-01-01'` |
| `formatDate('DD.MM.YYYY HH:MI', $column)` | `` DATE_FORMAT(`column_name`, '%d.%m.%Y %H:%i') `` | `to_char("column_name", 'DD.MM.YYYY HH24:MI')` |
| `getCurrentDateFunction()` | `CURDATE()` | `current_date` |
| `getCurrentDateTimeFunction()` | `NOW()` | `now()` |
| `getDatetimeToDateFunction($column)` | `` DATE(`column_name`) `` | `cast("column_name" as date)` |
| `getIsNullFunction($column, 1)` | `` IFNULL(`column_name`, 1) `` | `COALESCE("column_name", 1)` |
| `getLengthFunction($column)` | `` LENGTH(`column_name`) `` | `OCTET_LENGTH("column_name")` |
| `getRandomFunction()` | `rand()` | `random()` |
| `getMatchFunction($column, $value)` | `` MATCH (`column_name`) AGAINST ('value' IN BOOLEAN MODE) `` | `to_tsvector('english'::regconfig, "column_name") @@ to_tsquery('english'::regconfig, 'value')` |
| `prepareMerge()`, `prepareMergeValues()`, `prepareMergeSelect()` | `INSERT ... ON DUPLICATE KEY UPDATE` | `INSERT ... ON CONFLICT (...) DO UPDATE SET` |
| `prepareMergeMultiple()` | `REPLACE INTO` | `INSERT ... ON CONFLICT (...) DO UPDATE SET` |
| Плейсхолдер `?v` в SqlExpression | `` VALUES(`CNT`) `` | `EXCLUDED."cnt"` |

Методы `addSecondsToDateTime()`, `addDaysToDateTime()` и `getConcatFunction()` в PostgreSQL строят выражения с оператором `||`.

**Пример.** Результат методов в PostgreSQL:

```php
$helper->addSecondsToDateTime(60); // now() + cast(60||' second' as interval)
$helper->addDaysToDateTime(60, $helper->quote('column')); // ("column"::timestamp + cast(60||' day' as interval))
$helper->getConcatFunction(
    $helper->quote('column_name'),
    $helper->convertToDb('delimiter'),
    $helper->quote('another_column')
); // "column_name" || 'delimiter' || "another_column"
```

## Связанные материалы

-  [Выполнение запросов](./query-execution.md)
-  [Запросы к таблицам без ORM-класса](./query-builder.md)
-  [Как писать код, совместимый с PostgreSQL](./postgresql/compatible-code.md)
-  [SQL-инъекции](../security/sql-injection.md)
-  [SqlHelper](../api-reference/main/db/sql-helper/index.md)
-  [SqlExpression](../api-reference/main/db/sql-expression/index.md)
