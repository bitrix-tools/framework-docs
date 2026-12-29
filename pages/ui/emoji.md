---
title: Работа с эмодзи
description: 'Работа с эмодзи. UI Bitrix Framework: класс Bitrix\Main\Text\Emoji, сохранение эмодзи в базу данных с кодировкой utf8, обработка в ORM и без нее, восстановление при выборке и CTextParser.'
---

В MySQL кодировка `utf8` (`utf8mb3`) хранит не больше трех байтов на символ. Эмодзи в UTF-8 занимают четыре байта, поэтому колонка в кодировке `utf8` их не принимает. При записи эмодзи в такую колонку возможен один из результатов:

-  запрос завершается ошибкой `Incorrect string value`,

-  текст обрезается на первом эмодзи,

-  эмодзи заменяется знаком `?`.

Колонка в кодировке `utf8mb4` хранит эмодзи без преобразования. Если колонка таблицы использует кодировку `utf8`, преобразуйте текст классом [`\Bitrix\Main\Text\Emoji`](../api-reference/main/text/emoji/index.md). Класс заменяет эмодзи текстовыми кодами перед сохранением и восстанавливает символы при чтении. Кодировку таблицы менять не нужно.

Класс входит в модуль `main`. Подключать модуль отдельно не нужно.

## Как работает преобразование {#how-it-works}

Класс [`\Bitrix\Main\Text\Emoji`](../api-reference/main/text/emoji/index.md) заменяет каждый четырехбайтный символ кодом вида `:код:` из восьми шестнадцатеричных цифр. Вместе с двоеточиями один символ занимает в колонке 10 символов. Так класс преобразует символ 😊:

-  при сохранении 😊 превращается в `:f09f988a:`,

-  при чтении `:f09f988a:` превращается в 😊.

Класс обрабатывает все четырехбайтные символы UTF-8 — эмодзи, редкие иероглифы и другие символы за пределами основной плоскости Unicode. Символы короче четырех байтов, в том числе кириллицу, класс не меняет.

Если в исходном тексте уже был код вида `:f09f988a:`, при чтении на его месте появится символ. Метод `decode` распознает коды в любом регистре, например `:F09F988A:`, и заменяет только коды четырехбайтных символов. Остальные последовательности вида `:код:` оставляет без изменений.

## Методы класса {#methods}

Все вызовы статические, объект `Emoji` создавать не нужно. Типы аргументов и результатов приведены в таблице.

| Метод | Аргумент | Результат |
| --- | --- | --- |
| [`Emoji::encode($text)`](../api-reference/main/text/emoji/encode.md) | `string` — исходный текст | `string` — текст, в котором четырехбайтные символы заменены кодами `:код:` |
| [`Emoji::decode($text)`](../api-reference/main/text/emoji/decode.md) | `string` — текст с кодами `:код:` | `string` или `null`. Строка — текст, в котором коды заменены исходными символами. `null` — если текст содержит некорректную последовательность байтов UTF-8 |
| [`Emoji::getSaveModificator()`](../api-reference/main/text/emoji/get-save-modificator.md) | Нет | `array` — `[[Emoji::class, 'encode']]`, список модификаторов сохранения. В параметр `save_data_modification` поля ORM передайте сам метод `[Emoji::class, 'getSaveModificator']`, а не его результат, как в разделе [Описать поле массивом параметров](#array-params) |
| [`Emoji::getFetchModificator()`](../api-reference/main/text/emoji/get-fetch-modificator.md) | Нет | `array` — `[[Emoji::class, 'decode']]`, список модификаторов чтения. В параметр `fetch_data_modification` поля ORM передайте сам метод `[Emoji::class, 'getFetchModificator']`, а не его результат |

Если передать `null`, методы `encode` и `decode` возвращают пустую строку `''`. В PHP 8.1 и новее при этом появляется предупреждение уровня `Deprecated`. Как сохранить `NULL` в поле ORM, показано в разделе [Сохранить NULL в поле с эмодзи](#nullable).

## Настроить обработку эмодзи в ORM {#orm}

Модификаторы поля ORM преобразуют значение при каждой записи и чтении. Подробнее о модификаторах — в статье [Операции с сущностями и события](../orm/entity-operations.md#value-modifiers). Добавьте текстовому полю в методе `getMap()` два модификатора:

-  `addSaveDataModifier([Emoji::class, 'encode'])` — ORM заменяет эмодзи кодами перед записью в базу данных,

-  `addFetchDataModifier([Emoji::class, 'decode'])` — ORM восстанавливает эмодзи после выборки.

**Пример.** Поле `COMMENT` ORM-класса `CommentTable` хранит текст с эмодзи в колонке с кодировкой `utf8`:

```php
namespace MyModule;

use Bitrix\Main\ORM\Data\DataManager;
use Bitrix\Main\ORM\Fields\IntegerField;
use Bitrix\Main\ORM\Fields\TextField;
use Bitrix\Main\Text\Emoji;

class CommentTable extends DataManager
{
    public static function getTableName(): string
    {
        return 'my_module_comment';
    }

    public static function getMap(): array
    {
        return [
            (new IntegerField('ID'))
                ->configurePrimary()
                ->configureAutocomplete(),
            (new TextField('COMMENT'))
                ->addSaveDataModifier([Emoji::class, 'encode'])
                ->addFetchDataModifier([Emoji::class, 'decode']),
        ];
    }
}
```

**Пример.** Код добавляет запись и читает ее через ORM-класс `CommentTable`:

```php
use MyModule\CommentTable;

$result = CommentTable::add([
    'COMMENT' => 'Задача выполнена 😊',
]);

$row = CommentTable::getById($result->getId())->fetch();

echo htmlspecialcharsbx($row['COMMENT']);
// Задача выполнена 😊
```

Комментарий приходит из базы, поэтому перед выводом в HTML его экранируют: в тексте может быть разметка, и без `htmlspecialcharsbx()` она выполнится на странице.

В колонке `COMMENT` запись хранится как `Задача выполнена :f09f988a:`. Методы `fetch()`, `fetchAll()` и `fetchObject()` возвращают значение с восстановленными эмодзи. Вызывать `Emoji::encode` и `Emoji::decode` для этого поля вручную не нужно, ORM вызывает их при каждой записи и выборке.

Фильтр `getList()` значение не кодирует. Передавайте в фильтр по такому полю `Emoji::encode($text)`. Если передать текст с эмодзи без кодирования при соединении в кодировке `utf8mb4`, запрос завершится исключением `Bitrix\Main\DB\SqlQueryException`.

**Пример.** Код находит запись по тексту с эмодзи:

```php
use Bitrix\Main\Text\Emoji;
use MyModule\CommentTable;

$rows = CommentTable::getList([
    'filter' => ['=COMMENT' => Emoji::encode('Задача выполнена 😊')],
])->fetchAll();
```

Длину колонки рассчитывайте с учетом кодов. Каждый эмодзи занимает в колонке 10 символов. Валидаторы поля, например [`LengthValidator`](../api-reference/main/orm/fields/validators/length-validator/index.md), проверяют исходный текст до модификатора сохранения.

Текст из 15 символов, в том числе двух эмодзи, пройдет проверку `new LengthValidator(null, 20)`, но после кодирования займет 33 символа. Колонка `VARCHAR(20)` такую запись не вместит. Без строгого режима `sql_mode` MySQL обрежет текст. В строгом режиме, например `STRICT_TRANS_TABLES`, метод `add()` выбросит исключение `Bitrix\Main\DB\SqlQueryException`.

SQL-запрос в обход ORM-класса возвращает значение с кодами. Как восстановить эмодзи в таком результате, показано в разделе [Восстановить эмодзи при выборке](#decode).

### Описать поле массивом параметров {#array-params}

Если конструктор поля получает вторым аргументом массив настроек, модификаторы задают ключами `save_data_modification` и `fetch_data_modification`. Каждый ключ принимает функцию, которая возвращает массив модификаторов. Методы `Emoji::getSaveModificator()` и `Emoji::getFetchModificator()` возвращают такие массивы.

**Пример.** Поле `TITLE` описано массивом параметров и обрабатывает эмодзи так же, как поле `COMMENT` из предыдущего примера:

```php
use Bitrix\Main\ORM\Fields\StringField;
use Bitrix\Main\Text\Emoji;

// Элемент массива, который возвращает getMap()
new StringField('TITLE', [
    'save_data_modification' => [Emoji::class, 'getSaveModificator'],
    'fetch_data_modification' => [Emoji::class, 'getFetchModificator'],
]),
```

{% note warning "" %}

Массив параметров конструктора поля устарел, но продолжает работать. В новом коде используйте методы `addSaveDataModifier()` и `addFetchDataModifier()`.

{% endnote %}

### Сохранить NULL в поле с эмодзи {#nullable}

Модификаторы `Emoji::encode` и `Emoji::decode` превращают `null` в пустую строку. Значение `null` поля с модификаторами из примеров выше запишется в базу данных как `''`. Значение `NULL` из базы данных вернется как `''`.

Если поле допускает `NULL` и пустая строка отличается от отсутствия значения, передайте модификаторы-обертки, которые пропускают `null`.

**Пример.** Поле `STATUS_NOTE` сохраняет и возвращает `null` без изменений, а эмодзи в строке кодирует:

```php
use Bitrix\Main\ORM\Fields\StringField;
use Bitrix\Main\Text\Emoji;

// Элемент массива, который возвращает getMap()
(new StringField('STATUS_NOTE'))
    ->configureNullable()
    ->addSaveDataModifier(static fn($value) => $value === null ? null : Emoji::encode($value))
    ->addFetchDataModifier(static fn($value) => $value === null ? null : Emoji::decode($value)),
```

## Сохранить эмодзи без ORM {#encode}

Если код записывает данные SQL-запросом или методами соединения [`Connection`](../api-reference/main/db/connection/index.md), преобразуйте текст методом [`Emoji::encode`](../api-reference/main/text/emoji/encode.md) перед записью.

Метод соединения [`isUtf8mb4($table, $column)`](../api-reference/main/db/connection/is-utf8mb4.md) проверяет ключ `utf8mb4` в параметрах соединения в `.settings.php`, для основного соединения — `connections` > `value` > `default`. Метод возвращает `true` при одном из значений ключа:

-  `['global' => true]` — кодировка включена для всего соединения,

-  `['tables' => ['имя_таблицы' => true]]` — для всей таблицы,

-  `['tables' => ['имя_таблицы' => ['КОЛОНКА' => true]]]` — для одной колонки.

Метод сравнивает значения строго, строка `'Y'` настройку не включает. Фактическую кодировку таблицы метод не проверяет. Если метод возвращает `false`, закодируйте текст.

**Пример.** Код добавляет комментарий в таблицу `my_module_comment` и кодирует эмодзи, если для колонки `COMMENT` не включена кодировка `utf8mb4`:

```php
use Bitrix\Main\Application;
use Bitrix\Main\Text\Emoji;

$connection = Application::getConnection();
$tableName = 'my_module_comment';
$text = 'Задача выполнена 😊';

if (!$connection->isUtf8mb4($tableName, 'COMMENT'))
{
    $text = Emoji::encode($text);
}

$id = $connection->add($tableName, ['COMMENT' => $text]);
```

Метод [`add()`](../api-reference/main/db/connection/add.md) соединения добавляет запись и возвращает ее идентификатор. Подробнее о методах соединения — в статье [Выполнение запросов](../database/query-execution.md).

## Восстановить эмодзи при выборке {#decode}

Текст, прочитанный из базы данных без ORM-модификаторов, содержит коды `:код:`. Перед выводом восстановите эмодзи методом [`Emoji::decode`](../api-reference/main/text/emoji/decode.md).

**Пример.** Код читает комментарий из таблицы `my_module_comment` и восстанавливает эмодзи:

```php
use Bitrix\Main\Application;
use Bitrix\Main\Text\Emoji;

$id = 1; // идентификатор комментария
$connection = Application::getConnection();
$helper = $connection->getSqlHelper();

$row = $connection->query(
    'SELECT COMMENT FROM ' . $helper->quote('my_module_comment') . ' WHERE ID = ' . (int)$id
)->fetch();

$comment = Emoji::decode((string)($row['COMMENT'] ?? '')) ?? '';

echo htmlspecialcharsbx($comment);
// Задача выполнена 😊
```

## Вывести текст через CTextParser {#text-parser}

Класс `CTextParser` преобразует строку с BB-кодами и смайлами в HTML для страницы сайта. Метод `convertText()` по умолчанию восстанавливает эмодзи из кодов `:код:`. Отдельный вызов `Emoji::decode` не нужен.

За восстановление эмодзи отвечает ключ `EMOJI` в массиве `allow` объекта парсера:

-  `'Y'` — значение по умолчанию, парсер восстанавливает эмодзи,

-  `'N'` — парсер оставляет коды `:код:` в тексте.

Если присвоить свойству `allow` новый массив без ключа `EMOJI`, парсер тоже восстанавливает эмодзи.

**Пример.** Код преобразует текст с кодом эмодзи методом `convertText()` перед выводом в шаблон:

```php
$parser = new \CTextParser();

$html = $parser->convertText('Задача выполнена :f09f988a:');
// Задача выполнена 😊
```

**Пример.** Парсер с ключом `EMOJI`, равным `'N'`, оставляет коды без изменений:

```php
$parser = new \CTextParser();
$parser->allow['EMOJI'] = 'N';

$html = $parser->convertText('Задача выполнена :f09f988a:');
// Задача выполнена :f09f988a:
```

## Проверить работу решения {#check}

1. Сохраните текст с эмодзи через ORM-класс с модификаторами или после вызова `Emoji::encode`.

2. Прочитайте запись SQL-запросом в обход ORM и убедитесь, что вместо эмодзи в колонке хранятся коды вида `:f09f988a:`.

3. Выведите текст на страницу сайта через ORM-класс, `Emoji::decode` или `CTextParser`.

4. Проверьте, что эмодзи отображаются и текст после них не обрезан.

## Связанные материалы

-  [Класс Emoji](../api-reference/main/text/emoji/index.md)
-  [Концепция ORM](../orm/orm-concepts.md)
-  [Операции с сущностями и события](../orm/entity-operations.md)
-  [Выборка данных ORM](../orm/querying-data.md)
-  [Выполнение запросов](../database/query-execution.md)
-  [Кодировка](../advanced/encoding.md)
-  [Метод Connection::isUtf8mb4](../api-reference/main/db/connection/is-utf8mb4.md)
