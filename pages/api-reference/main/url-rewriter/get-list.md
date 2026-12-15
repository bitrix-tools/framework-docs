---
title: Получить правила UrlRewriter::getList
description: Метод UrlRewriter::getList возвращает правила обработки адресов сайта по фильтру и сортирует их по одному полю. Фильтр QUERY находит правила, которые подходят для адреса.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `UrlRewriter::getList` читает файл `/urlrewrite.php` сайта и возвращает правила обработки адресов, которые подходят под фильтр.

Сигнатура метода в классе `Bitrix\Main\UrlRewriter`:

```php
public static function getList($siteId, $filter = [], $order = [])
```

## Параметры

{% include [Сноска об обязательных параметрах](../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| siteId\* | `string` | Задает идентификатор сайта, например `s1` |
| filter | `array` | Задает условия отбора. Правило должно подходить под все условия. По умолчанию — `[]`, тогда метод возвращает все правила |
| order | `array` | Задает поле и направление сортировки, например `['SORT' => 'DESC']`. По умолчанию — `[]`, тогда метод сохраняет порядок правил из файла |

Типы в таблице описывают назначение аргументов. Сигнатура PHP не объявляет их.

### Ключи фильтра {#filter}

| Ключ | Описание |
| --- | --- |
| `QUERY` | Задает адрес, например `/units/kg/`. Подходят правила, у которых регулярное выражение `CONDITION` совпадает с адресом |
| `CONDITION` | Задает условие правила целиком, например `#^/units/#` |
| `ID` | Задает имя компонента. Правило без ключа `ID` или со значением `null` в нем не подходит под это условие |
| `PATH` | Задает путь к файлу страницы от корня сайта |

Знак `!` перед ключом меняет условие на обратное. Фильтр `['!ID' => '']` отбирает правила с именем компонента, а вместе с ними — правила без ключа `ID` или со значением `null` в нем.

## Возвращаемое значение

Метод возвращает список правил. Ключи списка — номера от нуля. Состав правила — в разделе [Поля правила](index.md#rule). Если у правила в файле нет ключа `SORT`, метод добавляет его со значением `100`.

Если подходящих правил или самого файла нет, метод возвращает пустой массив.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `Bitrix\Main\ArgumentNullException` | Аргумент `siteId` пустой |
| `Bitrix\Main\ArgumentException` | В фильтре есть неизвестный ключ, например `SITE_ID` или `SORT`. Метод проверяет ключ, только когда доходит до него. Если в файле нет правил или ни одно правило не подошло под предыдущие ключи фильтра, исключения не будет |

## Особенности

- Метод сортирует только по первому полю из `order`. Регистр имени и направления не важен. Любое направление, кроме `DESC`, означает сортировку по возрастанию.
- При отборе по ключу `QUERY` метод не проверяет, существует ли файл из `PATH`. Обработчик адресов пропустит правило без файла.

## Примеры

{% note warning "" %}

Правила, которые во время работы примера добавит другой процесс, пропадут. Код перезаписывает файл `/urlrewrite.php` целиком. Запускайте пример на тестовом сайте.

Если скрипт прервется до `finally`, в файле останутся правила с адресами `/demo_api_*`. Удалите их методом [delete](delete.md).

{% endnote %}

**Пример.** Код добавляет правило и находит его по адресу. Блок `finally` возвращает прежнее содержимое файла правил:

```php
<?php
use Bitrix\Main\Application;
use Bitrix\Main\SiteTable;
use Bitrix\Main\UrlRewriter;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$siteId = 's1';
$file = SiteTable::getDocumentRoot($siteId) . '/urlrewrite.php';
$source = file_get_contents($file);
if ($source === false)
{
    exit('Cannot read urlrewrite.php');
}

try
{
    UrlRewriter::add($siteId, [
        'CONDITION' => '#^/demo_api_units/([a-z]+)/#',
        'RULE' => 'code=$1',
        'ID' => 'demo_api:units',
        'PATH' => '/demo_api_units/index.php',
    ]);

    $rules = UrlRewriter::getList($siteId, ['QUERY' => '/demo_api_units/kg/', 'ID' => 'demo_api:units']);

    foreach ($rules as $rule)
    {
        echo $rule['CONDITION'] . ' ' . $rule['RULE'] . ' ' . $rule['PATH'] . ' ' . $rule['SORT'];
    }
}
finally
{
    file_put_contents($file, $source);
    Application::resetAccelerator($file);
}
```

Код выведет `#^/demo_api_units/([a-z]+)/# code=$1 /demo_api_units/index.php 100`.

## Смотрите также

- [UrlRewriter::add](add.md)
- [UrlRewriter::update](update.md)
- [UrlRewriter::delete](delete.md)
