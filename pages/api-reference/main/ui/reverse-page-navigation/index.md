---
title: ReversePageNavigation — навигация с обратной нумерацией страниц
description: 'Класс Bitrix\Main\UI\ReversePageNavigation нумерует страницы от конца выборки. По умолчанию он открывает страницу с наибольшим номером и добавляет к ней остаток записей.'
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\UI`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Класс `ReversePageNavigation` разбивает список на страницы и нумерует их от конца выборки. Первая страница содержит последние записи выборки, страница с наибольшим номером — первые. По умолчанию класс открывает страницу с наибольшим номером.

Класс подходит для лент, где новые записи стоят в начале. Когда появляется новая запись, страницы с меньшими номерами не меняются, поэтому старая ссылка на такую страницу открывает те же записи. В классе [PageNavigation](../page-navigation/index.md) новая запись сдвигает записи на всех страницах.

Классу нужно точное число записей. Если подсчет записей занимает много времени, используйте `PageNavigation`.

Подробнее — в статье [Класс ReversePageNavigation](../../../../cms-basics/reverse-page-navigation.md).

## Как создать объект {#construct}

Сигнатура конструктора:

```php
public function __construct($id, $count)
```

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| id\* | `string` | Задает идентификатор навигации — имя параметра в адресе, например `nav-units` |
| count\* | `int` | Задает общее число записей. Конструктор передает его в метод [setRecordCount](../page-navigation/set-record-count.md) |

Типы в таблице описывают назначение аргументов. Сигнатура PHP не объявляет их.

После создания задайте размер страницы методом [setPageSize](../page-navigation/set-page-size.md) и только затем вызовите [initFromUri](../page-navigation/init-from-uri.md). Этот метод сравнивает номер из адреса с числом страниц, а число страниц зависит от размера страницы.

## Методы класса {#methods}

У класса нет собственных методов. Он наследует [PageNavigation](../page-navigation/index.md) и переопределяет конструктор и методы расчета.

### Реализация методов базового класса {#implemented-methods}

| Метод | Особенность реализации |
| --- | --- |
| [__construct](../page-navigation/construct.md) | Принимает второй обязательный аргумент — число записей |
| [getPageCount](../page-navigation/get-page-count.md) | Делит число записей на размер страницы и отбрасывает остаток. Если записей меньше размера страницы, возвращает `1`. Если записей нет, возвращает `0` |
| [getCurrentPage](../page-navigation/get-current-page.md) | Если номер не задан, возвращает наибольший номер страницы, а не `1`. Для пустого списка без заданного номера возвращает `0` |
| [getOffset](../page-navigation/get-offset.md) | Для страницы с наибольшим номером возвращает `0`. Для остальных страниц считает смещение с учетом остатка на странице с наибольшим номером |
| [getLimit](../page-navigation/get-limit.md) | Для страницы с наибольшим номером возвращает размер страницы плюс остаток от деления числа записей на размер. Для остальных страниц — размер страницы |

Если посетитель открыл все записи на одной странице, методы возвращают те же значения, что и в базовом классе. Метод `getPageCount` возвращает `1`, `getOffset` — `0`, `getLimit` — число записей.

### Унаследованные методы {#inherited-methods}

Остальные методы работают как в классе [PageNavigation](../page-navigation/index.md):

- чтение параметров из адреса — [initFromUri](../page-navigation/init-from-uri.md),
- ссылки на страницы — [addParams](../page-navigation/add-params.md) и [clearParams](../page-navigation/clear-params.md),
- размер страницы — [setPageSize](../page-navigation/set-page-size.md), [getPageSize](../page-navigation/get-page-size.md), [setPageSizes](../page-navigation/set-page-sizes.md) и [getPageSizes](../page-navigation/get-page-sizes.md),
- показ всех записей — [allowAllRecords](../page-navigation/allow-all-records.md), [allRecordsAllowed](../page-navigation/all-records-allowed.md) и [allRecordsShown](../page-navigation/all-records-shown.md),
- номер страницы, число записей и идентификатор — [setCurrentPage](../page-navigation/set-current-page.md), [setRecordCount](../page-navigation/set-record-count.md), [getRecordCount](../page-navigation/get-record-count.md) и [getId](../page-navigation/get-id.md).

## Как записи распределяются по страницам {#layout}

Остаток не образует отдельную страницу. Он попадает на страницу с наибольшим номером, поэтому записей на ней может быть почти вдвое больше размера страницы. Для 47 записей по 20 на странице методы возвращают такие значения:

| Номер страницы | getOffset | getLimit | Записи в выборке |
| --- | --- | --- | --- |
| 2, открывается по умолчанию | `0` | `27` | С 1 по 27 |
| 1 | `27` | `20` | С 28 по 47 |

Если записей меньше размера страницы, `getLimit` возвращает число больше, чем записей в списке. Например, для 7 записей при размере страницы 20 метод возвращает `27`. Это не влияет на результат выборки.

Компонент `bitrix:main.pagenavigation` сам определяет класс навигации, поэтому отдельный параметр не нужен. Шаблоны компонента `.default`, `grid` и `modern` показывают страницу с наибольшим номером первой и подписывают ее номером `1`. В адресе остается номер из объекта навигации.

{% note warning "" %}

Не передавайте в [setCurrentPage](../page-navigation/set-current-page.md) номер без проверки. Если номер больше числа страниц, `getOffset` возвращает отрицательное число. Если список пустой, смещение отрицательное уже при номере `1`.

Читайте номер из адреса методом [initFromUri](../page-navigation/init-from-uri.md) — он ограничивает номер числом страниц.

{% endnote %}

## Исключения {#exceptions}

| Исключение | Когда возникает |
| --- | --- |
| `\DivisionByZeroError` | Код задал размер страницы `0` и вызвал метод `getPageCount`, `getOffset` или `getLimit`. При таком размере исключение возникает и в методе `getCurrentPage`, если номер не задан, и в методе `initFromUri`, если в адресе есть номер страницы |

## Примеры

**Пример.** Функция `getDemoPage` возвращает записи страницы из списка, где новые записи стоят в начале. Код выводит страницу по умолчанию и страницу 1 для 47 записей. Затем код добавляет в список три записи и снова выводит страницу 1:

```php
<?php
use Bitrix\Main\UI\ReversePageNavigation;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

function getDemoPage(array $ids, ?int $page = null): string
{
    $nav = new ReversePageNavigation('nav-units', count($ids));
    $nav->setPageSize(20);

    if ($page !== null)
    {
        $nav->setCurrentPage($page);
    }

    $items = array_slice($ids, $nav->getOffset(), $nav->getLimit());

    return 'Страница ' . $nav->getCurrentPage() . ' из ' . $nav->getPageCount()
        . ', записей ' . count($items)
        . ', ID от ' . reset($items) . ' до ' . end($items);
}

$ids = range(47, 1);
echo getDemoPage($ids) . PHP_EOL;
echo getDemoPage($ids, 1) . PHP_EOL;

$ids = range(50, 1);
echo getDemoPage($ids, 1);
```

Код выведет:

```text
Страница 2 из 2, записей 27, ID от 47 до 21
Страница 1 из 2, записей 20, ID от 20 до 1
Страница 1 из 2, записей 20, ID от 20 до 1
```

После добавления трех записей страница 1 содержит те же записи.

Для выборки из базы данных передайте результаты `getOffset` и `getLimit` в параметры `offset` и `limit` метода `getList`. Вместе с ними задайте порядок в параметре `order`, иначе состав страниц не определен.

## Смотрите также

- [PageNavigation](../page-navigation/index.md)
- [Класс ReversePageNavigation](../../../../cms-basics/reverse-page-navigation.md)
- [Постраничная навигация](../../../../cms-basics/page-navigation.md)
