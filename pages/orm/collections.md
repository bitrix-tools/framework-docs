---
title: Коллекции
description: 'Коллекции ORM в Bitrix Framework: получение, перебор и отбор объектов, изменение состава, загрузка полей и сохранение изменений.'
---

Коллекция ORM — типизированный набор ORM-объектов одного класса. Коллекцию получают из результата запроса через `fetchCollection()`, создают вручную через `createCollection()` или восстанавливают из готовых данных через `wakeUpCollection()`.

Коллекция нужна, когда с результатом запроса нужно работать как с набором ORM-объектов, а не как с массивом строк. В отличие от массива, у коллекции есть API для доступа к объектам, отбора элементов, заполнения полей и сохранения изменений.

Примеры статьи используют сущности модуля `somepartner.mybookscatalog` — их описание смотрите в статье [Концепция ORM](./orm-concepts.md#book-model). Перед обращением к классам подключите модуль вызовом `Loader::includeModule('somepartner.mybookscatalog')` — подробнее в разделе [Подключить модуль сущности](./orm-concepts.md#include-module).

{% note info "" %}

Примеры с выборкой и изменением существующих записей предполагают, что в таблицах модуля уже есть записи с указанными в коде ID. Результаты выборки зависят от этих данных.

{% endnote %}

## Получить коллекцию

Метод `fetchCollection()` возвращает коллекцию объектов, которые соответствуют запросу. Если в запросе не указан `select`, ORM выбирает все скалярные поля. Вычисляемые поля, пользовательские поля и отношения укажите в `select` явно. О построении запроса читайте в статье [Выборка данных](./querying-data.md).

**Пример.** Код подключает модуль и получает коллекцию книг с идентификаторами 1 и 2.

```php
use Bitrix\Main\Loader;
use SomePartner\MyBooksCatalog\BookTable;

if (Loader::includeModule('somepartner.mybookscatalog'))
{
    $books = BookTable::query()
        ->whereIn('ID', [1, 2])
        ->fetchCollection()
    ;
}
```

В следующих примерах модуль уже подключен.

После `fetchCollection()` ORM возвращает объект класса коллекции. Если свой класс коллекции не задан, ORM использует сгенерированный класс вида `EO_Book_Collection`. Такой класс наследует [`Bitrix\Main\ORM\Objectify\Collection`](../api-reference/main/orm/objectify/collection/index.md), поэтому у него есть базовые методы коллекции: `add()`, `getByPrimary()`, `fill()`, `save()`.

Чтобы создать пустую коллекцию, вызовите метод `createCollection()` класса таблицы. Метод `createObject()` создает новый объект. Оба метода возвращают объекты своих классов, если они заданы, а иначе — сгенерированных. Поэтому примеры статьи работают и без своих классов.

```php
use SomePartner\MyBooksCatalog\BookTable;

$books = BookTable::createCollection();
$book = BookTable::createObject();
```

### Задать свой класс коллекции {#custom-class}

Если для коллекции нужна своя логика, создайте наследника сгенерированного класса. Как задать свой класс объекта, читайте в статье [Объекты](./objects.md#kak-sozdat-svoj-klass).

```php
// Файл /local/modules/somepartner.mybookscatalog/lib/books.php
namespace SomePartner\MyBooksCatalog;

class Books extends EO_Book_Collection
{
}
```

Затем добавьте в существующий класс таблицы метод `getCollectionClass()`. Остальные методы класса оставьте без изменений.

```php
// Файл /local/modules/somepartner.mybookscatalog/lib/booktable.php
namespace SomePartner\MyBooksCatalog;

use Bitrix\Main\ORM\Data\DataManager;

class BookTable extends DataManager
{
    public static function getCollectionClass()
    {
        return Books::class;
    }
    // ...
}
```

После этого `fetchCollection()`, `createCollection()` и `wakeUpCollection()` возвращают объекты класса `Books`.

## Перебрать объекты коллекции

Коллекция реализует `Iterator`, поэтому ее можно передать в `foreach`.

```php
use SomePartner\MyBooksCatalog\BookTable;

$books = BookTable::query()
    ->whereIn('ID', [1, 2])
    ->fetchCollection()
;

foreach ($books as $book)
{
    echo htmlspecialcharsbx($book->getTitle());
}
```

{% note warning "" %}

У коллекции один внутренний указатель. Не перебирайте коллекцию через `foreach` и не вызывайте ее методы `find()`, `filter()`, `walk()` и `collectValues()` внутри цикла по ней же: внешний цикл завершится раньше времени или станет бесконечным. Для внешнего цикла используйте массив из метода `getAll()`.

{% endnote %}

Метод `walk()` выполняет callback для каждого объекта и возвращает текущую коллекцию. Используйте его в цепочке, чтобы получить объекты, изменить их и сразу сохранить. Метод `save()` описан в разделе [Сохранить объекты](#save).

```php
use SomePartner\MyBooksCatalog\BookTable;

$processedKeys = [];

$result = BookTable::query()
    ->where('PUBLISHER_ID', 253)
    ->fetchCollection()
    ->walk(static function ($book, $key) use (&$processedKeys)
    {
        $processedKeys[] = $key;
        $book->setIsArchived(true);
    })
    ->save()
;

if (!$result->isSuccess())
{
    var_dump($result->getErrorMessages());
}
```

Первый аргумент callback — объект, второй — ключ элемента коллекции. Ключ — значение первичного ключа в JSON: `1` для числа, `"en"` в кавычках для строки, `{"STORE_ID":33,"BOOK_ID":1}` для составного ключа. Для нового объекта без первичного ключа это хеш объекта. Подробнее — в разделе справочника [Ключи элементов](../api-reference/main/orm/objectify/collection/index.md#element-keys).

## Получить объекты из коллекции

Метод `getAll()` возвращает все объекты коллекции в виде массива с ключами 0, 1, 2 и далее. Для пустой коллекции массив пустой.

```php
use SomePartner\MyBooksCatalog\BookTable;

$books = BookTable::query()
    ->whereIn('ID', [1, 2])
    ->fetchCollection()
;

$bookList = $books->getAll();

if ($bookList !== [])
{
    echo htmlspecialcharsbx($bookList[0]->getTitle());
}
```

Метод `getByPrimary()` возвращает объект по первичному ключу или `null`, если объекта нет в коллекции.

```php
use SomePartner\MyBooksCatalog\BookTable;

$books = BookTable::query()
    ->whereIn('ID', [1, 2])
    ->fetchCollection()
;

$book = $books->getByPrimary(1);

if ($book !== null)
{
    echo htmlspecialcharsbx($book->getTitle());
}
```

Для объекта с составным первичным ключом передайте массив, где ключи — имена полей первичного ключа. Если передать одно значение, метод выбросит `Bitrix\Main\ArgumentException`.

```php
use SomePartner\MyBooksCatalog\StoreBookTable;

$storeBooks = StoreBookTable::query()
    ->where('STORE_ID', 33)
    ->fetchCollection()
;

$storeBook = $storeBooks->getByPrimary([
    'STORE_ID' => 33,
    'BOOK_ID' => 1,
]);
```

Метод `collectValues()` возвращает значения полей всех объектов в виде массива. Ключ массива — ключ элемента коллекции, как в методе `walk()`. Значение — массив значений полей объекта. В него попадают только загруженные или заданные поля.

Аргументы метода:

-  `$valuesType` выбирает набор значений: `Values::ACTUAL` — значения, загруженные из базы данных, `Values::CURRENT` — измененные и еще не сохраненные значения, `Values::ALL` — загруженные значения, поверх которых наложены измененные. По умолчанию — `Values::ALL`.

-  `$fieldsMask` ограничивает типы полей через маску `FieldTypeMask`. Например, `FieldTypeMask::SCALAR` оставляет в результате только скалярные поля. По умолчанию — `FieldTypeMask::ALL`, все типы полей. Другие маски перечислены в разделе [Заполнить недостающие данные](#fill).

-  `$recursive` определяет вид загруженных отношений. С `true` метод превращает связанные объекты и коллекции в массивы значений, с `false` оставляет их объектами. По умолчанию — `false`.

Используйте аргументы, чтобы выбрать, какие данные попадут в результат:

-  `collectValues()` вернет загруженные и измененные значения всех полей.

-  `collectValues(Values::ALL, FieldTypeMask::SCALAR)` вернет только скалярные поля.

-  `collectValues(Values::CURRENT, FieldTypeMask::SCALAR)` вернет только измененные значения скалярных полей. Для объекта без изменений массив значений пустой.

-  `collectValues(Values::ALL, FieldTypeMask::ALL, true)` вернет загруженные отношения в виде массивов.

```php
use Bitrix\Main\ORM\Fields\FieldTypeMask;
use Bitrix\Main\ORM\Objectify\Values;
use SomePartner\MyBooksCatalog\BookTable;

$books = BookTable::query()
    ->setSelect(['*', 'PUBLISHER'])
    ->whereIn('ID', [1, 2])
    ->fetchCollection()
;

$allValues = $books->collectValues();
$scalarValues = $books->collectValues(Values::ALL, FieldTypeMask::SCALAR);
$changedScalarValues = $books->collectValues(Values::CURRENT, FieldTypeMask::SCALAR);
$valuesWithRelations = $books->collectValues(Values::ALL, FieldTypeMask::ALL, true);
```

## Проверить наличие объектов

Метод `has()` проверяет, есть ли в коллекции переданный объект. Метод сравнивает первичные ключи, поэтому вернет `true` и для другого объекта с тем же ключом. Объект должен быть экземпляром того же ORM-класса, с которым работает коллекция, иначе метод выбросит `Bitrix\Main\ArgumentException`.

```php
use SomePartner\MyBooksCatalog\BookTable;

$books = BookTable::query()
    ->whereIn('ID', [1, 2])
    ->fetchCollection()
;

$book = $books->getByPrimary(1);

if ($book !== null && $books->has($book))
{
    echo 'Book is in collection';
}
```

Метод `hasByPrimary()` проверяет наличие объекта по первичному ключу и возвращает `true` или `false`.

```php
use SomePartner\MyBooksCatalog\BookTable;

$books = BookTable::query()
    ->whereIn('ID', [1, 2])
    ->fetchCollection()
;

if ($books->hasByPrimary(1))
{
    echo 'Book is in collection';
}
```

Метод `isEmpty()` возвращает `true`, если коллекция не содержит объектов.

```php
use SomePartner\MyBooksCatalog\BookTable;

$books = BookTable::query()
    ->where('PUBLISHER_ID', 999)
    ->fetchCollection()
;

if ($books->isEmpty())
{
    echo 'No books found';
}
```

Метод `count()` возвращает количество объектов в коллекции.

```php
use SomePartner\MyBooksCatalog\BookTable;

$books = BookTable::query()
    ->where('PUBLISHER_ID', 253)
    ->fetchCollection()
;

$count = $books->count();
```

Метод `find()` возвращает первый объект, для которого callback вернул `true`. Если подходящего объекта нет, метод возвращает `null`.

Callback получает объект коллекции первым аргументом и ключ элемента вторым аргументом. Чтобы объект попал в результат, callback должен вернуть `true`.

```php
use SomePartner\MyBooksCatalog\BookTable;

$books = BookTable::query()
    ->where('PUBLISHER_ID', 253)
    ->fetchCollection()
;

$book = $books->find(static function ($book, $key)
{
    return $book->getIsbn() === '9780321127426';
});
```

Метод `filter()` возвращает новую коллекцию с объектами, для которых callback вернул `true`. Callback получает те же аргументы, что и в методе `find()`. Исходная коллекция не меняется.

Если состав коллекции изменили методом `add()`, `merge()`, `remove()` или `removeByPrimary()`, `filter()` выбросит `Bitrix\Main\ORM\Exception\CollectionFilterException`. Метод `save()` коллекции это ограничение не снимает. Отфильтруйте коллекцию до изменения состава или выберите записи заново. Изменение полей объектов фильтрации не мешает.

```php
use SomePartner\MyBooksCatalog\BookTable;

$books = BookTable::query()
    ->where('PUBLISHER_ID', 253)
    ->fetchCollection()
;

$archivedBooks = $books->filter(static function ($book, $key)
{
    return $book->getIsArchived();
});
```

## Изменить состав коллекции

Метод `add()` добавляет объект в коллекцию. Объект должен принадлежать тому же ORM-классу, иначе метод выбросит исключение `Bitrix\Main\ArgumentException`. Если в коллекции уже есть объект с таким же первичным ключом, метод оставит прежний объект.

Метод `add()` меняет только коллекцию в памяти. Чтобы записать новый объект в базу данных, [сохраните коллекцию](#save).

```php
use SomePartner\MyBooksCatalog\BookTable;

$books = BookTable::createCollection();

$book = BookTable::createObject()
    ->setTitle('Title 3')
    ->setIsbn('9780321127426')
;

$books->add($book);

$saveResult = $books->save();

if (!$saveResult->isSuccess())
{
    var_dump($saveResult->getErrorMessages());
}
```

Вместо `add()` можно использовать синтаксис `$collection[] = $object`. Чтение, проверка и удаление по индексу недоступны: `$collection[0]`, `isset($collection[0])` и `unset($collection[0])` выбрасывают `Bitrix\Main\NotImplementedException`.

```php
use SomePartner\MyBooksCatalog\BookTable;

$books = BookTable::createCollection();
$books[] = BookTable::createObject()
    ->setTitle('Title 4')
    ->setIsbn('9780134757599')
;
```

Метод `remove()` убирает из коллекции переданный объект. Метод `removeByPrimary()` убирает объект по первичному ключу. Оба метода меняют состав коллекции в памяти и ничего не возвращают.

{% note warning "" %}

Метод `save()` коллекции не обрабатывает убранные объекты: не удаляет их записи и не сохраняет их измененные поля. Чтобы удалить запись, вызовите [`delete()`](./objects.md#udalit-obuekt) объекта.

{% endnote %}

**Пример.** Код убирает из коллекции две книги. Записи книг остаются в базе данных.

```php
use SomePartner\MyBooksCatalog\BookTable;

$books = BookTable::query()
    ->whereIn('ID', [1, 2])
    ->fetchCollection()
;

$book = $books->getByPrimary(1);

if ($book !== null)
{
    $books->remove($book);
}

$books->removeByPrimary(2);
```

**Пример.** Код удаляет из базы данных записи книг, которые есть в коллекции.

```php
use SomePartner\MyBooksCatalog\BookTable;

$books = BookTable::query()
    ->whereIn('ID', [1, 2])
    ->fetchCollection()
;

foreach ($books as $book)
{
    $deleteResult = $book->delete();

    if (!$deleteResult->isSuccess())
    {
        var_dump($deleteResult->getErrorMessages());
    }
}
```

После `delete()` объект остается в коллекции в состоянии `DELETED`. Метод `remove()` такой объект не убирает, используйте `removeByPrimary()`.

Если коллекция — значение поля отношения, убранные объекты обрабатывает `save()` объекта-владельца. Результат зависит от типа отношения. Для `OneToMany` с политикой `CascadePolicy::FOLLOW` метод удалит запись. Чтобы изменить связь, вызывайте методы владельца, например `removeFromBooks()`. Подробнее — в разделе [Как управлять отношениями](./objects.md#kak-upravlyat-otnosheniyami).

## Заполнить недостающие данные {#fill}

Метод `fill()` загружает поля и отношения для объектов коллекции одним запросом. В метод можно передать имя поля, массив имен полей или маску `Bitrix\Main\ORM\Fields\FieldTypeMask`. По умолчанию метод использует маску `FieldTypeMask::ALL` и загружает все поля и отношения.

Метод загружает только те значения, которых нет в объектах, и не перечитывает уже загруженные. Измененные, но не сохраненные значения остаются в объектах. Если в коллекции есть новый объект без первичного ключа, метод выбросит `Bitrix\Main\SystemException`.

```php
use SomePartner\MyBooksCatalog\BookTable;

$books = BookTable::wakeUpCollection([
    ['ID' => 1],
    ['ID' => 2],
]);

$books->fill(['TITLE', 'PUBLISHER_ID']);
```

Если передать одно имя поля строкой или массивом из одного элемента, `fill()` вернет значения этого поля. Для обычного поля это список значений, для поля отношения — коллекция связанных объектов. В остальных случаях метод возвращает `null`.

```php
use SomePartner\MyBooksCatalog\BookTable;

$books = BookTable::wakeUpCollection([
    ['ID' => 1],
    ['ID' => 2],
]);

$titles = $books->fill('TITLE');
$publishers = $books->fill('PUBLISHER');
```

Маски `FieldTypeMask` помогают выбрать группу полей.

```php
use Bitrix\Main\ORM\Fields\FieldTypeMask;
use SomePartner\MyBooksCatalog\BookTable;

$books = BookTable::wakeUpCollection([
    ['ID' => 1],
    ['ID' => 2],
]);

$books->fill(FieldTypeMask::FLAT);
```

Если `fill()` с маской, именами полей или без аргументов загружает отношение с типом соединения `inner`, например `PUBLISHER`, запрос не вернет объекты без связанной записи. У таких объектов останутся незагруженными все поля из этого вызова. Загружайте такое отношение отдельным вызовом `fill()`.

Доступные маски:

#|
|| **Маска** | **Что заполняет** ||
|| `SCALAR` | Скалярные поля ||
|| `EXPRESSION` | Вычисляемые поля `ExpressionField` ||
|| `USERTYPE` | Пользовательские поля ||
|| `REFERENCE` | Отношения `Reference` ||
|| `ONE_TO_MANY` | Отношения `OneToMany` ||
|| `MANY_TO_MANY` | Отношения `ManyToMany` ||
|| `FLAT` | Скалярные и вычисляемые поля ||
|| `RELATION` | Все отношения ||
|| `ALL` | Все доступные поля и отношения ||
|#

## Сохранить объекты {#save}

Метод `save($ignoreEvents = false)` сохраняет новые и измененные объекты коллекции. Объекты без изменений метод пропускает, убранные объекты не обрабатывает.

Метод возвращает объект `Bitrix\Main\ORM\Data\Result` или его наследника. Класс зависит от того, что сохраняет метод.

#|
|| **Что есть в коллекции** | **Как сохраняет метод** | **Класс результата** ||
|| Только новые объекты | Групповое добавление `addMulti()` | `Bitrix\Main\ORM\Data\AddResult` ||
|| Измененные объекты с одинаковыми новыми значениями | Групповое обновление `updateMulti()` | `Bitrix\Main\ORM\Data\UpdateResult` ||
|| Измененные объекты с разными новыми значениями | Метод `save()` каждого объекта | `Bitrix\Main\ORM\Data\Result` с ошибками всех объектов ||
|| Нет новых и измененных объектов | Ничего не записывает | Успешный `Bitrix\Main\ORM\Data\Result` ||
|#

Ошибки проверки полей и обработчиков событий метод возвращает в результате. Проверяйте его через `isSuccess()`, а тексты ошибок получайте через `getErrorMessages()`. Ошибки базы данных, например повтор уникального ключа, метод выбрасывает как исключения.

{% note warning "" %}

Не сохраняйте новые и измененные объекты в одной коллекции. Если измененные объекты сохранились групповым обновлением, его результат заменяет результат добавления. Метод вернет успешный результат, даже если новые объекты не прошли проверку. Соберите новые объекты в отдельную коллекцию.

{% endnote %}

Полное описание метода — в справочнике [Collection::save](../api-reference/main/orm/objectify/collection/save.md).

### Сохранить новые объекты {#save-new}

Новые объекты метод добавляет вместе. Если хотя бы один объект не прошел проверку, метод не добавит ни одного.

**Пример.** Код добавляет две книги без событий ORM и проверяет результат.

```php
use SomePartner\MyBooksCatalog\BookTable;

$books = BookTable::createCollection();

$books[] = BookTable::createObject()
    ->setTitle('Title 3')
    ->setIsbn('9780321127426')
;

$books[] = BookTable::createObject()
    ->setTitle('Title 4')
    ->setIsbn('9780134757599')
;

$result = $books->save(true);

if (!$result->isSuccess())
{
    var_dump($result->getErrorMessages());
}
```

После успешного сохранения учитывайте состояние объектов:

-  новые объекты остаются в состоянии `RAW`. Повторный вызов `save()` добавит записи еще раз или завершится исключением, если ключ записи задан вручную,

-  если новых объектов два и больше, они не получают первичный ключ с автоинкрементом. Метод `getId()` вернет `null`. Единственный новый объект ключ получит, но `getByPrimary()` и `hasByPrimary()` не найдут его в коллекции,

-  связи новых объектов, например авторов из `addToAuthors()`, метод не записывает и не сообщает об этом в результате,

-  если новых объектов два и больше, не рассчитывайте на сохранение пользовательских полей.

Если после сохранения нужны ключи записей, связи, пользовательские поля или повторное сохранение, вызовите `save()` каждого объекта.

**Пример.** Код сохраняет новые книги по одной и получает их идентификаторы.

```php
use SomePartner\MyBooksCatalog\BookTable;

$books = BookTable::createCollection();

$books[] = BookTable::createObject()
    ->setTitle('Title 3')
    ->setIsbn('9780321127426')
;

$books[] = BookTable::createObject()
    ->setTitle('Title 4')
    ->setIsbn('9780134757599')
;

foreach ($books as $book)
{
    $result = $book->save();

    if (!$result->isSuccess())
    {
        var_dump($result->getErrorMessages());
    }
}

$ids = $books->getIdList();
```

У книги, которая не сохранилась, в списке `$ids` будет `null`. После `save()` сохраненные объекты переходят в конец коллекции, поэтому порядок `$ids` может отличаться от порядка добавления. Чтобы связать книгу с ее ключом, вызывайте `getId()` у самого объекта.

### Сохранить измененные объекты {#save-changed}

Если у всех измененных объектов изменились одни и те же поля на одни и те же значения, ORM сохраняет их одним запросом `UPDATE`. Если изменения различаются, ORM сохраняет объекты по отдельности.

**Пример.** Код назначает двум книгам одно издательство и сохраняет их одним запросом.

```php
use SomePartner\MyBooksCatalog\BookTable;
use SomePartner\MyBooksCatalog\PublisherTable;

$books = BookTable::query()
    ->whereIn('ID', [1, 2])
    ->fetchCollection()
;

$publisher = PublisherTable::wakeUpObject(['ID' => 254]);

foreach ($books as $book)
{
    $book->setPublisher($publisher);
}

$result = $books->save();

if (!$result->isSuccess())
{
    var_dump($result->getErrorMessages());
}
```

Состояние объектов после ошибки зависит от способа сохранения:

-  групповое обновление не записывает ни одного объекта, но переводит все объекты в состояние `ACTUAL` вместе с неверными значениями. Повторный `save()` ничего не запишет. Выберите записи заново и повторите изменения,

-  при сохранении по отдельности объекты без ошибок записываются, а объекты с ошибками остаются в состоянии `CHANGED`. Исправьте значения и вызовите `save()` еще раз.

При групповом обновлении обработчики событий получают копии объектов. Если обработчик `OnBeforeUpdate` изменит поле, новое значение попадет в базу данных, но не в объекты коллекции.

{% note warning "" %}

Если вы меняли связи `ManyToMany`, например через `addToAuthors()` или `removeAllAuthors()`, вызывайте `save()` каждого объекта. Групповое обновление таких объектов возвращает ошибку `There is no data to add.` или завершается исключением `Bitrix\Main\DB\DuplicateEntryException`. Как сохраняются связи, читайте в разделе [Сохранение и удаление связанных объектов](./entity-relations.md#cascade).

{% endnote %}

### Отключить события {#ignore-events}

По умолчанию `save()` отправляет [события ORM](./entity-operations.md#events) для каждого объекта. Если передать `true` в параметре `$ignoreEvents`, метод отключит события при добавлении и групповом обновлении. Проверка полей при этом выполняется.

Когда метод сохраняет измененные объекты по отдельности, параметр не действует: `save()` объекта всегда отправляет события.

Для двух и более новых объектов с автоинкрементным ключом режим событий влияет и на запросы:

-  с событиями ORM добавляет каждую запись отдельным запросом и выдает уведомление PHP `E_USER_NOTICE`. Обработчик `OnAfterAdd` получает идентификатор в параметре `id`, но в параметре `primary` значение ключа — `null`,

-  без событий ORM добавляет все записи одним запросом.

**Пример.** Код архивирует две книги без событий ORM.

```php
use SomePartner\MyBooksCatalog\BookTable;

$books = BookTable::query()
    ->whereIn('ID', [1, 2])
    ->fetchCollection()
;

foreach ($books as $book)
{
    $book->setIsArchived(true);
}

$result = $books->save(true);

if (!$result->isSuccess())
{
    var_dump($result->getErrorMessages());
}
```

## Получить значения и связанные коллекции

Для скалярного поля ORM генерирует метод `get*List()`, где `*` — имя поля в формате `CamelCase` с заглавной буквы. Метод возвращает список значений этого поля из объектов коллекции.

Метод собирает загруженные или заданные значения поля и не обращается к базе данных. Если в запросе задан `select`, укажите в нем это поле. Если у объекта поле не загружено и не задано, на его месте в списке будет `null`.

```php
use SomePartner\MyBooksCatalog\BookTable;

$books = BookTable::query()
    ->whereIn('ID', [1, 2])
    ->fetchCollection()
;

$titles = $books->getTitleList();
```

Для поля отношения ORM генерирует метод `get*Collection()`. Метод возвращает коллекцию уникальных связанных объектов.

Выберите отношение через `addSelect()` или `setSelect()` либо загрузите его методом [`fill()`](#fill). Если отношение не загружено, метод вернет пустую коллекцию.

```php
use SomePartner\MyBooksCatalog\AuthorTable;

$authors = AuthorTable::query()
    ->addSelect('BOOKS')
    ->fetchCollection()
;

$books = $authors->getBooksCollection();
```

Метод доступен для отношений `Reference`, `OneToMany` и `ManyToMany`.

## Восстановить коллекцию из данных

Метод `wakeUpCollection()` класса таблицы создает коллекцию из готовых данных без запроса к базе. Класс коллекции решает ту же задачу методом `wakeUp()`. В каждом элементе данных должен быть первичный ключ объекта, иначе метод выбросит `Bitrix\Main\ArgumentException`.

```php
use SomePartner\MyBooksCatalog\BookTable;

$books = BookTable::wakeUpCollection([
    ['ID' => 1, 'TITLE' => 'Title 1'],
    ['ID' => 2, 'TITLE' => 'Title 2'],
]);
```

Если известны только значения простого первичного ключа, передайте их списком: `BookTable::wakeUpCollection([1, 2])`. Остальные поля загрузите методом [`fill()`](#fill).

Для объектов с составным первичным ключом укажите все поля ключа.

```php
use SomePartner\MyBooksCatalog\StoreBookTable;

$storeBooks = StoreBookTable::wakeUpCollection([
    [
        'STORE_ID' => 33,
        'BOOK_ID' => 1,
        'QUANTITY' => 4,
    ],
    [
        'STORE_ID' => 33,
        'BOOK_ID' => 2,
        'QUANTITY' => 0,
    ],
]);
```

{% note warning "" %}

`wakeUpCollection()` и `wakeUp()` не проверяют, что объект уже есть в базе данных. Используйте их для данных, которые уже получены из надежного источника, например из кеша или предыдущего запроса.

{% endnote %}

## Объединить коллекции

Метод `merge()` добавляет в текущую коллекцию объекты из другой коллекции и возвращает текущую коллекцию. Если передать коллекцию другого класса, метод выбросит `Bitrix\Main\ArgumentException`. Если передать `null`, метод вернет текущую коллекцию без изменений.

```php
use SomePartner\MyBooksCatalog\BookTable;

$books = BookTable::query()
    ->where('ID', 1)
    ->fetchCollection()
;

$otherBooks = BookTable::query()
    ->where('ID', 2)
    ->fetchCollection()
;

$books->merge($otherBooks);
```

При объединении `merge()` вызывает `add()` для каждого объекта переданной коллекции. Поэтому объект, первичный ключ которого уже есть в текущей коллекции, метод не добавит, а `filter()` после объединения выбросит `Bitrix\Main\ORM\Exception\CollectionFilterException`.
