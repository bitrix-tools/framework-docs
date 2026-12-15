---
title: Изменить правила UrlRewriter::update
description: Метод UrlRewriter::update изменяет поля всех правил обработки адресов, которые подходят под фильтр, и сохраняет файл urlrewrite.php сайта.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `UrlRewriter::update` изменяет поля всех правил, которые подходят под фильтр, и сохраняет файл `/urlrewrite.php` сайта.

Сигнатура метода в классе `Bitrix\Main\UrlRewriter`:

```php
public static function update($siteId, $filter, $fields)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| siteId\* | `string` | Задает идентификатор сайта, например `s1` |
| filter\* | `array` | Задает условия отбора правил. Ключи — `QUERY`, `CONDITION`, `ID` и `PATH`, как в разделе [Ключи фильтра](get-list.md#filter) |
| fields\* | `array` | Задает новые значения полей. Ключи — `CONDITION`, `RULE`, `ID`, `PATH` и `SORT`. Метод не меняет поля, которых нет в массиве, и пропускает другие ключи |

Типы в таблице описывают назначение аргументов. Сигнатура PHP не объявляет их.

{% note warning "" %}

С пустым фильтром `[]` метод изменит все правила в файле, потому что под такой фильтр подходит каждое правило. Чтобы изменить одно правило, задайте в фильтре его `CONDITION`.

{% endnote %}

## Возвращаемое значение

Метод ничего не возвращает.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `Bitrix\Main\ArgumentNullException` | Аргумент `siteId` пустой |
| `Bitrix\Main\ArgumentException` | В фильтре есть неизвестный ключ, например `SITE_ID` или `SORT`. Метод проверяет ключ, только когда доходит до него. Если в файле нет правил или ни одно правило не подошло под предыдущие ключи фильтра, исключения не будет |

## Особенности

- Метод не проверяет, есть ли в файле другое правило с новым значением `CONDITION`. После изменения в файле могут оказаться два правила с одинаковым условием.
- Метод сохраняет файл и отправляет событие [onUrlRewriteSaveRules](index.md#event), даже если под фильтр не подошло ни одно правило.

## Примеры

{% note warning "" %}

Правила, которые во время работы примера добавит другой процесс, пропадут. Код перезаписывает файл `/urlrewrite.php` целиком. Запускайте пример на тестовом сайте.

Если скрипт прервется до `finally`, в файле останутся правила с адресами `/demo_api_*`. Удалите их методом [delete](delete.md).

{% endnote %}

**Пример.** Код добавляет правило и меняет у него файл страницы и сортировку. Блок `finally` возвращает прежнее содержимое файла правил:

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

$condition = '#^/demo_api_units/#';

try
{
    UrlRewriter::add($siteId, [
        'CONDITION' => $condition,
        'RULE' => '',
        'ID' => 'demo_api:units',
        'PATH' => '/demo_api_units/index.php',
    ]);

    UrlRewriter::update(
        $siteId,
        ['CONDITION' => $condition],
        ['PATH' => '/demo_api_units/list.php', 'SORT' => 50]
    );

    $rule = UrlRewriter::getList($siteId, ['CONDITION' => $condition])[0];

    echo $rule['ID'] . ' ' . $rule['PATH'] . ' ' . $rule['SORT'];
}
finally
{
    file_put_contents($file, $source);
    Application::resetAccelerator($file);
}
```

Код выведет `demo_api:units /demo_api_units/list.php 50`. Поле `ID` не изменилось, потому что его нет в новых значениях.

## Смотрите также

- [UrlRewriter::getList](get-list.md)
- [UrlRewriter::add](add.md)
- [UrlRewriter::delete](delete.md)
