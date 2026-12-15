---
title: Добавить правило UrlRewriter::add
description: Метод UrlRewriter::add добавляет правило обработки адреса в файл urlrewrite.php сайта. Если правило с таким условием уже есть, метод ничего не меняет.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `UrlRewriter::add` добавляет правило обработки адреса в файл `/urlrewrite.php` сайта. Если файла нет, метод создает его.

Сигнатура метода в классе `Bitrix\Main\UrlRewriter`:

```php
public static function add($siteId, $fields)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| siteId\* | `string` | Задает идентификатор сайта, например `s1` |
| fields\* | `array` | Задает поля правила — `CONDITION`, `RULE`, `ID`, `PATH` и `SORT`. Назначение полей — в разделе [Поля правила](index.md#rule) |

Типы в таблице описывают назначение аргументов. Сигнатура PHP не объявляет их.

Передавайте `CONDITION`, `RULE`, `ID` и `PATH` всегда, даже если значение пустое. Если ключа нет, метод запишет в файл `null`. Ключ `SORT` можно не передавать. Без него сортировка равна `100`.

## Возвращаемое значение

Метод ничего не возвращает. Чтобы узнать, есть ли правило в файле, найдите его по условию методом [getList](get-list.md).

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `Bitrix\Main\ArgumentNullException` | Аргумент `siteId` пустой |

## Особенности

- Если в файле уже есть правило с таким же `CONDITION`, метод не добавляет новое и не обновляет прежнее, даже если остальные поля отличаются. Чтобы изменить правило, используйте метод [update](update.md).
- Метод не проверяет регулярное выражение и наличие файла из `PATH`.
- Перед записью метод упорядочивает все правила. Место нового правила зависит от `SORT` и длины условия.

## Примеры

{% note warning "" %}

Правила, которые во время работы примера добавит другой процесс, пропадут. Код перезаписывает файл `/urlrewrite.php` целиком. Запускайте пример на тестовом сайте.

Если скрипт прервется до `finally`, в файле останутся правила с адресами `/demo_api_*`. Удалите их методом [delete](delete.md).

{% endnote %}

**Пример.** Код дважды добавляет правило с одним условием и разными файлами. Второй вызов ничего не меняет. Блок `finally` возвращает прежнее содержимое файла правил:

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

$rule = [
    'CONDITION' => '#^/demo_api_units/#',
    'RULE' => '',
    'ID' => 'demo_api:units',
    'PATH' => '/demo_api_units/index.php',
];

try
{
    UrlRewriter::add($siteId, $rule);

    $rule['PATH'] = '/demo_api_units/new.php';
    UrlRewriter::add($siteId, $rule);

    $rules = UrlRewriter::getList($siteId, ['CONDITION' => '#^/demo_api_units/#']);

    echo count($rules) . ' ' . $rules[0]['PATH'];
}
finally
{
    file_put_contents($file, $source);
    Application::resetAccelerator($file);
}
```

Код выведет `1 /demo_api_units/index.php`.

## Смотрите также

- [UrlRewriter::getList](get-list.md)
- [UrlRewriter::update](update.md)
- [UrlRewriter::reindexFile](reindex-file.md)
