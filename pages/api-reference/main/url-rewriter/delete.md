---
title: Удалить правила UrlRewriter::delete
description: Метод UrlRewriter::delete удаляет из файла urlrewrite.php сайта все правила обработки адресов, которые подходят под фильтр.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `UrlRewriter::delete` удаляет все правила, которые подходят под фильтр, и сохраняет файл `/urlrewrite.php` сайта. Используйте метод, когда модуль удаляет страницу, для которой создал правило.

Сигнатура метода в классе `Bitrix\Main\UrlRewriter`:

```php
public static function delete($siteId, $filter)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| siteId\* | `string` | Задает идентификатор сайта, например `s1` |
| filter\* | `array` | Задает условия отбора правил. Ключи — `QUERY`, `CONDITION`, `ID` и `PATH`, как в разделе [Ключи фильтра](get-list.md#filter) |

Типы в таблице описывают назначение аргументов. Сигнатура PHP не объявляет их.

{% note warning "" %}

С пустым фильтром `[]` метод удалит все правила из файла, потому что под такой фильтр подходит каждое правило.

С фильтром `['!ID' => '']` метод удалит не только правила компонентов, но и правила без ключа `ID` или со значением `null` в нем.

{% endnote %}

## Возвращаемое значение

Метод ничего не возвращает. Если подходящих правил нет, метод об этом не сообщает.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `Bitrix\Main\ArgumentNullException` | Аргумент `siteId` пустой |
| `Bitrix\Main\ArgumentException` | В фильтре есть неизвестный ключ, например `SITE_ID` или `SORT`. Метод проверяет ключ, только когда доходит до него. Если в файле нет правил или ни одно правило не подошло под предыдущие ключи фильтра, исключения не будет |

## Особенности

Метод сохраняет файл и отправляет событие [onUrlRewriteSaveRules](index.md#event), даже если не удалил ни одного правила.

## Примеры

{% note warning "" %}

Правила, которые во время работы примера добавит другой процесс, пропадут. Код перезаписывает файл `/urlrewrite.php` целиком. Запускайте пример на тестовом сайте.

Если скрипт прервется до `finally`, в файле останутся правила с адресами `/demo_api_*`. Удалите их методом `delete`.

{% endnote %}

**Пример.** Код добавляет два правила для одной страницы и удаляет их по пути к файлу. Блок `finally` возвращает прежнее содержимое файла правил:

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

$path = '/demo_api_units/index.php';

try
{
    foreach (['#^/demo_api_units/#', '#^/demo_api_sizes/#'] as $condition)
    {
        UrlRewriter::add($siteId, [
            'CONDITION' => $condition,
            'RULE' => '',
            'ID' => 'demo_api:units',
            'PATH' => $path,
        ]);
    }
    echo count(UrlRewriter::getList($siteId, ['PATH' => $path])) . ' ';

    UrlRewriter::delete($siteId, ['PATH' => $path]);
    echo count(UrlRewriter::getList($siteId, ['PATH' => $path]));
}
finally
{
    file_put_contents($file, $source);
    Application::resetAccelerator($file);
}
```

Код выведет `2 0`.

## Смотрите также

- [UrlRewriter::getList](get-list.md)
- [UrlRewriter::update](update.md)
