---
title: Идентификатор UUID
description: 'Как создать UUID версии 4 классом Bitrix\Main\UuidGenerator, хранить его в поле ORM с уникальным индексом и проверять формат UUID из запроса.'
---

UUID (Universally Unique Identifier) — уникальный идентификатор из 32 шестнадцатеричных символов в формате `xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx`. Общая длина строки с дефисами — 36 символов.

В Bitrix Framework UUID создает класс `Bitrix\Main\UuidGenerator` модуля `main`. Модуль подключать отдельно не нужно.

Идентификатор UUID используют в ситуациях, где числовой автоинкрементный ID не подходит.

-  **Создание идентификаторов без общей базы.** Несколько независимых сервисов могут генерировать уникальные значения без обращения к центральному хранилищу.

-  **Публичные идентификаторы.** UUID можно использовать в API и URL. Такой идентификатор не показывает количество записей и внутреннюю структуру базы данных.

-  **Защита от перебора.** UUID версии 4 сложнее подобрать, чем последовательный числовой ID. Это полезно для публичных ссылок, например на файлы или формы. Проверку прав доступа UUID не заменяет.

## Создать UUID {#create}

Чтобы создать UUID, вызовите статический метод `UuidGenerator::generateV4()`. Метод не принимает параметров и возвращает строку типа `string` — UUID версии 4, сформированный из случайных данных. Строка всегда состоит из 36 символов, буквы в ней в нижнем регистре.

Алгоритм работы метода:

1. Берет 16 случайных байт методом [Random::getBytes](../api-reference/main/security/random/get-bytes.md). Источник случайности описан в статье о классе [Random](../api-reference/main/security/random/index.md).

2. Записывает в байты номер версии `4` и вариант UUID по стандарту.

3. Преобразует байты в шестнадцатеричную строку и добавляет дефисы.

Других методов у класса `UuidGenerator` нет. Создать UUID другой версии или проверить формат строки средствами класса нельзя.

Метод `generateV4()` не выбрасывает исключений, оборачивать его в `try` не нужно. Если криптографический источник на сервере недоступен, `Random::getBytes()` берет байты из запасного некриптографического источника. Тогда UUID остается уникальным на практике, но его легче предсказать. Порядок источников описан на странице [Random::getBytes](../api-reference/main/security/random/get-bytes.md).

**Пример.** Создать UUID и вывести его.

```php
use Bitrix\Main\UuidGenerator;

$uuid = UuidGenerator::generateV4();

echo $uuid; // f4dd98e2-5bc4-4fce-b04a-95d37e6554dc
```

## Хранить UUID в базе данных {#storage}

Храните UUID в строковой колонке длиной 36 символов с уникальным индексом. Индекс ускоряет поиск записи по UUID и не дает сохранить два одинаковых значения.

Вероятность, что метод `generateV4()` повторит уже выданное значение, ничтожно мала — в UUID версии 4 случайны 122 бита из 128. Уникальный индекс все равно нужен. Он страхует от совпадения и от ошибок в коде, например от записи одного UUID в две строки.

При нарушении уникального индекса метод `add()` или `update()` не возвращает ошибку в результате, а выбрасывает исключение `Bitrix\Main\DB\DuplicateEntryException`. Это наследник `Bitrix\Main\DB\SqlQueryException`, его выбрасывают подключения к MySQL и PostgreSQL. Порядок перехвата описан в статье [Выполнение запросов](../database/query-execution.md#query-errors). Чтобы обработать совпадение, перехватите исключение и запишите новый UUID. Пример есть в разделе [Создать публичную ссылку](#public-link).

В классе таблицы ORM опишите UUID полем `StringField` и настройте поле методами.

-  `configureRequired()` — делает поле обязательным.

-  `configureUnique()` — помечает поле уникальным. Метод [createDbTable()](../orm/orm-concepts.md#create-table) создает для такого поля уникальный индекс. На проверку данных при `add()` и `update()` метка не влияет.

-  `addValidator(new LengthValidator(36, 36))` — подключает [валидатор длины](../api-reference/main/orm/fields/validators/length-validator/index.md), который отклоняет строки другой длины. По максимуму валидатора метод `createDbTable()` задает тип колонки `varchar(36)`. Без валидатора колонка получит тип `varchar(255)`.

-  `configureFormat()` — задает регулярное выражение, которому должно соответствовать значение при `add()` и `update()`. Несоответствие приходит ошибкой в результате, как и ошибка `LengthValidator`, исключения нет. Шаблон удобно хранить в константе класса, чтобы проверять по нему и код из запроса.

Метод `configureSize()` для UUID не подходит. На длину колонки он не влияет, а слишком длинное значение обрезает без ошибки. Условия, при которых он обрезает значение, описаны в статье [Концепция ORM](../orm/orm-concepts.md).

**Пример.** Класс `DocumentTable` хранит публичный код документа в поле `PUBLIC_CODE` и проверяет его по шаблону из константы `PUBLIC_CODE_PATTERN`.

```php
namespace SomePartner\MyDocs;

use Bitrix\Main\ORM\Data\DataManager;
use Bitrix\Main\ORM\Fields\IntegerField;
use Bitrix\Main\ORM\Fields\StringField;
use Bitrix\Main\ORM\Fields\Validators\LengthValidator;

class DocumentTable extends DataManager
{
    // UUID версии 4 в нижнем регистре
    public const PUBLIC_CODE_PATTERN = '/^[0-9a-f]{8}-[0-9a-f]{4}-4[0-9a-f]{3}-[89ab][0-9a-f]{3}-[0-9a-f]{12}$/';

    public static function getTableName(): string
    {
        return 'somepartner_mydocs_document';
    }

    public static function getMap(): array
    {
        return [
            (new IntegerField('ID'))
                ->configurePrimary()
                ->configureAutocomplete(),

            (new StringField('TITLE'))
                ->configureRequired(),

            (new StringField('PUBLIC_CODE'))
                ->configureRequired()
                ->configureUnique() // Уникальный индекс при createDbTable()
                ->configureFormat(self::PUBLIC_CODE_PATTERN)
                ->addValidator(new LengthValidator(36, 36)), // Колонка varchar(36)
        ];
    }
}
```

Если таблицу создает не `createDbTable()`, а SQL-запрос при установке модуля, добавьте уникальный индекс в этот запрос. Модули продукта хранят такие запросы отдельно для каждой СУБД в файлах `install/db/mysql/install.sql` и `install/db/pgsql/install.sql`.

**Пример.** Таблица для класса `DocumentTable` в MySQL.

```sql
CREATE TABLE somepartner_mydocs_document (
    ID int NOT NULL AUTO_INCREMENT,
    TITLE varchar(255) NOT NULL,
    PUBLIC_CODE varchar(36) NOT NULL,
    PRIMARY KEY (ID),
    UNIQUE KEY UX_SOMEPARTNER_MYDOCS_DOCUMENT_PUBLIC_CODE (PUBLIC_CODE)
);
```

**Пример.** Таблица для класса `DocumentTable` в PostgreSQL. Автоинкремент задает `GENERATED BY DEFAULT AS IDENTITY`, уникальный индекс создает отдельный запрос.

```sql
CREATE TABLE somepartner_mydocs_document (
    ID int GENERATED BY DEFAULT AS IDENTITY NOT NULL,
    TITLE varchar(255) NOT NULL,
    PUBLIC_CODE varchar(36) NOT NULL,
    PRIMARY KEY (ID)
);

CREATE UNIQUE INDEX ux_somepartner_mydocs_document_public_code ON somepartner_mydocs_document (PUBLIC_CODE);
```

## Создать публичную ссылку {#public-link}

UUID подходит для публичных ссылок на ресурсы — файлы, черновики, формы. Внешние пользователи и системы работают только с UUID, а внутренний числовой ID и структура базы данных остаются скрытыми.

1. Сгенерируйте UUID при создании ресурса.

2. Сохраните значение в базе данных, например в поле `PUBLIC_CODE`.

3. Используйте этот код в публичной ссылке.

4. При обращении по ссылке проверьте формат кода и найдите запись по полю `PUBLIC_CODE`. Как это сделать, описано в разделе [Найти запись по UUID из ссылки](#find-by-uuid).

Перед обращением к классу `DocumentTable` подключите его модуль методом [Loader::includeModule()](../api-reference/main/loader/include-module.md).

Метод `add()` возвращает результат. Его метод `isSuccess()` сообщает, сохранена ли запись, а `getErrorMessages()` возвращает ошибки валидации. Совпадение UUID обрабатывайте отдельно, как описано в разделе [Хранить UUID в базе данных](#storage).

**Пример.** Создать документ с публичным кодом и сформировать ссылку на него. При совпадении UUID код создает новый и повторяет запись, всего не больше трех попыток. Если все три UUID совпали с сохраненными, запись не создается.

```php
use Bitrix\Main\DB\DuplicateEntryException;
use Bitrix\Main\Loader;
use Bitrix\Main\UuidGenerator;
use SomePartner\MyDocs\DocumentTable;

if (Loader::includeModule('somepartner.mydocs'))
{
    $result = null;

    for ($attempt = 0; $attempt < 3 && $result === null; $attempt++)
    {
        $publicCode = UuidGenerator::generateV4();

        try
        {
            $result = DocumentTable::add([
                'TITLE' => 'Договор поставки',
                'PUBLIC_CODE' => $publicCode,
            ]);
        }
        catch (DuplicateEntryException $e)
        {
            // Такой UUID уже есть в таблице, пробуем новый
        }
    }

    if ($result !== null && $result->isSuccess())
    {
        // Замените mysite.ru на адрес своего сайта
        $publicLink = 'https://mysite.ru/share/?code=' . $publicCode;

        echo $publicLink; // https://mysite.ru/share/?code=f4dd98e2-5bc4-4fce-b04a-95d37e6554dc
    }
    elseif ($result !== null)
    {
        echo implode('<br>', $result->getErrorMessages());
    }
    else
    {
        // Все три UUID совпали с сохраненными, запись не создана
        echo 'Не удалось сохранить документ';
    }
}
```

Чтобы отозвать ссылку, запишите в поле `PUBLIC_CODE` новый UUID методом `update()`. Старая ссылка перестанет находить документ.

Если документа с таким `ID` нет, `update()` не возвращает ошибку. Метод `isSuccess()` вернет `true`, а метод результата `getAffectedRowsCount()` — `0`. Новый UUID практически всегда отличается от старого, поэтому `0` означает, что документ не найден.

**Пример.** Заменить публичный код документа с `ID` 15, обработать совпадение UUID и отсутствие документа.

```php
use Bitrix\Main\DB\DuplicateEntryException;
use Bitrix\Main\Loader;
use Bitrix\Main\UuidGenerator;
use SomePartner\MyDocs\DocumentTable;

if (Loader::includeModule('somepartner.mydocs'))
{
    try
    {
        $result = DocumentTable::update(15, [
            'PUBLIC_CODE' => UuidGenerator::generateV4(),
        ]);

        if (!$result->isSuccess())
        {
            echo implode('<br>', $result->getErrorMessages());
        }
        elseif ($result->getAffectedRowsCount() === 0)
        {
            echo 'Документ не найден';
        }
    }
    catch (DuplicateEntryException $e)
    {
        echo 'Код совпал с существующим, повторите замену';
    }
}
```

## Найти запись по UUID из ссылки {#find-by-uuid}

UUID из адреса страницы, формы или запроса к API приходит от пользователя. Проверьте формат строки до запроса к базе данных. Так строка неизвестного формата не попадет в фильтр, а запрос с явно неверным кодом не нагрузит базу.

В ядре нет публичного метода для проверки UUID. Проверяйте формат регулярным выражением для UUID версии 4 `/^[0-9a-f]{8}-[0-9a-f]{4}-4[0-9a-f]{3}-[89ab][0-9a-f]{3}-[0-9a-f]{12}$/`. В примере из раздела [Хранить UUID в базе данных](#storage) этот шаблон хранится в константе `DocumentTable::PUBLIC_CODE_PATTERN`, пример ниже проверяет код по ней.

Шаблон принимает только UUID версии 4, такие создает метод `generateV4()`. UUID других версий из внешних систем он отклонит, для них уберите из шаблона проверку версии `4` и варианта `[89ab]`.

Метод `generateV4()` возвращает буквы в нижнем регистре, а клиент может прислать UUID в верхнем. Перед проверкой уберите пробелы по краям функцией `trim()` и приведите строку к нижнему регистру функцией `mb_strtolower()`. Тогда поиск не зависит от правил сравнения строк в конкретной базе данных.

UUID в ссылке работает как ключ — кто знает ссылку, тот откроет ресурс. Если ресурс доступен не всем, после поиска записи проверьте права текущего пользователя. Как это сделать, описано в статье [Права доступа](../security/access-control.md).

Объект запроса возвращает `Context::getCurrent()->getRequest()`, код из параметра читайте его методом `get()`. Подробнее об объекте запроса — в статье [Request и Response](../framework/request-response.md).

Запись ищите методом [getList()](../orm/querying-data.md#getlist) с точным фильтром `=PUBLIC_CODE` и ограничением `'limit' => 1` — код уникален, вторая запись не нужна. Если записи нет, метод `fetch()` вернет `false`. Данные найденной записи выводите через `htmlspecialcharsbx()`, чтобы экранировать HTML.

Константа `DocumentTable::PUBLIC_CODE_PATTERN` доступна только после подключения модуля, поэтому сначала вызовите `Loader::includeModule()`. Если модуль не подключился, это ошибка настройки сайта, а не неверная ссылка. Обработайте этот случай отдельно, иначе при отладке его не отличить от несуществующего кода.

**Пример.** Страница `/share/` получает код из параметра `code`, проверяет формат и ищет документ.

```php
use Bitrix\Main\Context;
use Bitrix\Main\Loader;
use SomePartner\MyDocs\DocumentTable;

$request = Context::getCurrent()->getRequest();
$code = mb_strtolower(trim((string)$request->get('code')));

if (!Loader::includeModule('somepartner.mydocs'))
{
    // Модуль не установлен — ошибка настройки сайта, а не неверная ссылка
    echo 'Сервис временно недоступен';
}
else
{
    $document = false;

    if (preg_match(DocumentTable::PUBLIC_CODE_PATTERN, $code) === 1)
    {
        $document = DocumentTable::getList([
            'select' => ['ID', 'TITLE'],
            'filter' => ['=PUBLIC_CODE' => $code],
            'limit' => 1,
        ])->fetch();
    }

    if ($document === false)
    {
        // Одинаковый ответ для неверного формата и отсутствующей записи
        echo 'Документ не найден';
    }
    else
    {
        // Если документ доступен не всем, здесь проверьте права текущего пользователя
        echo htmlspecialcharsbx($document['TITLE']);
    }
}
```

Для неверного формата и для несуществующего кода пример выводит одинаковый ответ. Так ответ не подсказывает, какой из кодов похож на настоящий.

## Продолжить изучение

-  [Random — случайные числа и строки](../api-reference/main/security/random/index.md)

-  [Концепция ORM](../orm/orm-concepts.md)

-  [Выборка данных](../orm/querying-data.md)

-  [Выполнение запросов](../database/query-execution.md)

-  [Request и Response](../framework/request-response.md)

-  [Права доступа](../security/access-control.md)

-  [JWT](../security/jwt.md) — подписанный токен со сроком действия, если ссылка должна истекать

-  [Шифрование данных](../security/cipher.md) — если вместе с кодом нужно передать данные, которые нельзя раскрывать