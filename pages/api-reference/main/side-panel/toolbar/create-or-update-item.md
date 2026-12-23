---
title: Добавить элемент или обновить дату его использования Toolbar::createOrUpdateItem
description: Метод Toolbar::createOrUpdateItem добавляет ссылку в панель свернутых слайдеров. Если элемент уже есть, метод обновляет только дату его использования.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Toolbar::createOrUpdateItem` ищет в панели элемент по типу и идентификатору. Если элемента нет, метод добавляет его. Если элемент есть, метод записывает в него текущую дату использования, и элемент становится первым в списке [getItems](get-items.md).

Метод не меняет название и адрес существующего элемента. Чтобы заменить их, удалите элемент методом [removeItem](remove-item.md) и добавьте заново.

Сигнатура метода в классе `Bitrix\Main\SidePanel\Toolbar`:

```php
public function createOrUpdateItem(array $options): Result
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| options\* | `array` | Задает элемент. Описание ключей — в разделе [Ключи массива options](#options) |

### Ключи массива options {#options}

Чтобы добавить элемент, передайте все четыре ключа. Для существующего элемента метод использует только `entityType` и `entityId`.

| Ключ | Описание |
| --- | --- |
| entityType<br>`string` | Тип объекта, например `unit`. От 2 до 50 символов — латинские буквы, цифры, `_`, `:` и `-`. Метод приводит значение к нижнему регистру |
| entityId<br>`string` | Идентификатор объекта. От 1 до 50 символов — латинские буквы, цифры, `_`, `:` и `-`. Метод приводит значение к нижнему регистру |
| title<br>`string` | Название ссылки. От 1 до 255 символов |
| url<br>`string` | Адрес страницы слайдера. От 1 до 2000 символов, первый символ — `/` |

Проверяйте длину значений до вызова. Метод не возвращает ошибку для слишком длинной строки — ORM обрезает ее до допустимой длины.

Не используйте тип или идентификатор длиннее 50 символов. Методы ищут элемент по полной строке и не находят обрезанную запись. Элементы, у которых совпадают первые 50 символов типа и идентификатора, попадают в одну запись, и новый вызов заменяет ее название и адрес.

Идентификаторы, которые различаются только регистром букв, указывают на один элемент.

## Возвращаемое значение

Метод возвращает объект [Result](../../result/index.md). При успехе ключ `item` в данных результата содержит объект ORM `EO_ToolbarItem`. Прочитайте его поля методами `getId`, `getEntityType`, `getEntityId`, `getTitle`, `getUrl`, `getCreatedDate` и `getLastUseDate`.

Если новый элемент не прошел проверку, результат содержит ошибки, а данных в нем нет. Для одного поля метод может вернуть несколько ошибок.

| Код ошибки | Причина |
| --- | --- |
| `BX_EMPTY_REQUIRED` | Обязательное поле пустое |
| `BX_INVALID_VALUE` | Значение не подходит по длине или формату |
| `BX_FOREIGN_NOT_EXISTS` | Запись панели уже удалена |

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `\TypeError` | Код передал в ключе `entityType` или `entityId` массив или объект, который нельзя привести к строке |

## Особенности

- Метод сбрасывает [кеш элементов](index.md#cache) при каждом вызове, даже если элемент не сохранился.
- Для существующего элемента метод всегда возвращает успешный результат. Он не проверяет, удалось ли сохранить дату.
- Метод не ограничивает число элементов в панели, но `getItems` возвращает не больше 100.
- Метод не проверяет права. Подробнее — в разделе [Права доступа](index.md#access).

### Адрес ссылки {#url}

Метод проверяет, что адрес начинается с `/`, но не проверяет, что он ведет на ваш сайт. Например, адрес `//example.ru/` проходит проверку, но браузер откроет по нему сайт `example.ru`.

Если адрес приходит из запроса, проверьте его до вызова. Адрес должен начинаться с одного символа `/`, а второй символ не должен быть `/` или `\`. Адрес не должен содержать управляющие символы. Браузер удаляет табуляцию и перевод строки, поэтому адрес с табуляцией между двумя `/` тоже ведет на другой сайт.

**Пример.** Функция `isLocalPath` проверяет, что адрес ведет на текущий сайт:

```php
<?php
function isLocalPath(string $url): bool
{
    return preg_match('~^/(?![/\\\\])[^\x00-\x1F\x7F]*$~D', $url) === 1;
}

var_dump(isLocalPath('/units/15/'));
var_dump(isLocalPath('//example.ru/'));
var_dump(isLocalPath("/\t/example.ru/"));
```

Код выведет:

```text
bool(true)
bool(false)
bool(false)
```

### Вывод названия {#title}

Метод сохраняет название без изменений. При выводе в HTML экранируйте его функцией `htmlspecialcharsbx`.

## Примеры

**Пример 1.** Код добавляет элемент, а затем вызывает метод для того же элемента с другим названием. Название не меняется. В конце код удаляет элементы и запись панели:

```php
<?php
use Bitrix\Main\SidePanel\Toolbar;
use Bitrix\Main\SidePanel\ToolbarTable;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

// Идентификатор существующего пользователя
$userId = 1;

$toolbar = Toolbar::getOrCreate('demo_api_units', $userId);

try
{
    $toolbar->createOrUpdateItem([
        'entityType' => 'unit',
        'entityId' => '15',
        'title' => 'Метр',
        'url' => '/units/15/',
    ]);

    $result = $toolbar->createOrUpdateItem([
        'entityType' => 'unit',
        'entityId' => '15',
        'title' => 'Новое название',
        'url' => '/units/new/',
    ]);

    if ($result->isSuccess())
    {
        $item = $result->getData()['item'];
        echo $item->getTitle() . ' ' . $item->getUrl();
    }
}
finally
{
    // Удаляем элементы, запись панели и ее кеш
    $toolbar->removeAll();
    ToolbarTable::delete($toolbar->getId());
    $toolbar->clearToolbarCache();
}
```

Код выведет `Метр /units/15/`.

**Пример 2.** Код передает полный адрес вместо пути от корня сайта и выводит код ошибки. В конце код удаляет элементы и запись панели:

```php
<?php
use Bitrix\Main\SidePanel\Toolbar;
use Bitrix\Main\SidePanel\ToolbarTable;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

// Идентификатор существующего пользователя
$userId = 1;

$toolbar = Toolbar::getOrCreate('demo_api_units', $userId);

try
{
    $result = $toolbar->createOrUpdateItem([
        'entityType' => 'unit',
        'entityId' => '15',
        'title' => 'Метр',
        'url' => 'https://example.ru/units/15/',
    ]);

    foreach ($result->getErrors() as $error)
    {
        echo $error->getCode();
    }
}
finally
{
    // Удаляем элементы, запись панели и ее кеш
    $toolbar->removeAll();
    ToolbarTable::delete($toolbar->getId());
    $toolbar->clearToolbarCache();
}
```

Код выведет `BX_INVALID_VALUE`.

## Смотрите также

- [Toolbar::getItem](get-item.md)
- [Toolbar::getItems](get-items.md)
- [Toolbar::removeItem](remove-item.md)
