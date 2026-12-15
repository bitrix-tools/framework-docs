---
title: Создать правила по файлу страницы UrlRewriter::reindexFile
description: Метод UrlRewriter::reindexFile находит в файле страницы вызовы компонентов, сохраняет их параметры и добавляет правила обработки адресов для компонентов в режиме ЧПУ.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `UrlRewriter::reindexFile` находит в файле страницы вызовы `$APPLICATION->IncludeComponent` и сохраняет параметры каждого компонента через ORM-класс `Bitrix\Main\Component\ParametersTable`. Если параметр `SEF_MODE` компонента равен `Y`, метод добавляет правило обработки адреса в файл `/urlrewrite.php`.

Используйте метод, если код модуля создал страницу с комплексным компонентом, а правило нужно получить из параметров компонента.

Сигнатура метода в классе `Bitrix\Main\UrlRewriter`:

```php
public static function reindexFile($siteId, $rootPath, $path, $maxFileSize = 0)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| siteId\* | `string` | Задает идентификатор сайта, например `s1` |
| rootPath\* | `string` | Задает корневой каталог сайта. Получите его методом [SiteTable::getDocumentRoot](../site-table/get-document-root.md) |
| path\* | `string` | Задает путь к файлу от корневого каталога, например `/units/index.php`. Метод записывает это значение в поле `PATH` правила |
| maxFileSize | `int` | Задает максимальный размер файла в килобайтах. Файл большего размера метод пропускает. По умолчанию — `0`, тогда размер не ограничен |

Типы в таблице описывают назначение аргументов. Сигнатура PHP не объявляет их.

## Возвращаемое значение

Метод возвращает `true`, если обработал файл, даже когда компонентов в нем нет. Если метод пропустил файл, он возвращает `0`. Метод пропускает файл в трех случаях:

- путь не прошел проверку [checkPath](check-path.md),
- файл больше `maxFileSize`,
- файл пустой.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `Bitrix\Main\IO\FileNotFoundException` | Путь прошел проверку по маскам, но файла нет |
| `Bitrix\Main\IO\InvalidPathException` | Путь содержит нулевой байт или выходит через `..` выше корня файловой системы |
| `Bitrix\Main\ArgumentNullException` | Аргумент `siteId` пустой, а в файле есть компонент с `SEF_MODE`, равным `Y` |

## Особенности

Метод заполняет поля правила из параметров компонента.

| Поле правила | Если у компонента есть `SEF_RULE` | Если `SEF_RULE` нет |
| --- | --- | --- |
| `CONDITION` | Регулярное выражение, которое метод строит по шаблону адреса из `SEF_RULE` | `#^<значение SEF_FOLDER>#` |
| `RULE` | Параметры с именами меток из `SEF_RULE`, а после них — остаток адреса после шаблона, например параметры после `?` | Пустая строка |
| `ID` | Имя компонента | Имя компонента |
| `PATH` | Значение аргумента `path` | Значение аргумента `path` |
| `SORT` | `100` | `100` |

- Если правило с таким же условием уже есть, метод не меняет его.
- Метод разбирает текст файла, но не выполняет код. Он распознает значение `SEF_MODE`, только если в файле стоит строка `'Y'`, а не переменная. Если в `SEF_FOLDER` стоит переменная, в условие попадет ее имя, например `#^={$folder}#`, и правило не сработает.

{% note warning "" %}

Метод может добавить правило, под которое подходит любой адрес. Так происходит в двух случаях.

- У компонента включен `SEF_MODE`, но нет ни `SEF_RULE`, ни `SEF_FOLDER`. Метод добавляет правило с условием `#^#`. Задавайте `SEF_FOLDER` всегда, когда не используете `SEF_RULE`.
- В `SEF_RULE` стоит пустая строка. Метод проверяет только наличие ключа, поэтому не учитывает `SEF_FOLDER` и добавляет правило с условием `#^\??(.*)#`. Не передавайте пустую строку в `SEF_RULE`.

{% endnote %}

### Повторный вызов

Метод не удаляет прежние данные страницы. При повторном вызове он сохраняет параметры компонентов еще раз и добавляет правило с новым адресом к старому. Перед повторным вызовом удалите прежние данные.

1. Удалите правила компонентов страницы методом [delete](delete.md) с фильтром `['PATH' => $path, '!ID' => '']`. Метод удалит и правила этой страницы без ключа `ID` или со значением `null` в нем.
2. Удалите параметры компонентов методом `ParametersTable::deleteByFilter`.

Ядро делает то же самое, когда пользователь сохраняет страницу в визуальном редакторе.

## Примеры

{% note warning "" %}

Правила, которые во время работы примера добавит другой процесс, пропадут. Код перезаписывает файл `/urlrewrite.php` целиком. Запускайте пример на тестовом сайте.

Если скрипт прервется до `finally`, удалите вручную каталог `/demo_api_units/`, а также правила и параметры компонентов этой страницы.

{% endnote %}

**Пример.** Код создает страницу с двумя компонентами и получает для них правила. Блок `finally` удаляет страницу и параметры компонентов и возвращает прежнее содержимое файла правил:

```php
<?php
use Bitrix\Main\Application;
use Bitrix\Main\Component\ParametersTable;
use Bitrix\Main\IO\Directory;
use Bitrix\Main\IO\File;
use Bitrix\Main\SiteTable;
use Bitrix\Main\UrlRewriter;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$siteId = 's1';
$root = SiteTable::getDocumentRoot($siteId);
$file = $root . '/urlrewrite.php';
$source = file_get_contents($file);
if ($source === false)
{
    exit('Cannot read urlrewrite.php');
}

$path = '/demo_api_units/index.php';
$page = <<<'PAGE'
<?php
$APPLICATION->IncludeComponent('demo_api:units', '', [
    'SEF_MODE' => 'Y',
    'SEF_FOLDER' => '/demo_api_units/',
]);
$APPLICATION->IncludeComponent('demo_api:unit.view', '', [
    'SEF_MODE' => 'Y',
    'SEF_RULE' => '/demo_api_unit/#CODE#/',
]);
PAGE;

try
{
    File::putFileContents($root . $path, $page);

    var_dump(UrlRewriter::reindexFile($siteId, $root, $path));

    foreach (UrlRewriter::getList($siteId, ['PATH' => $path], ['ID' => 'DESC']) as $rule)
    {
        echo $rule['ID'] . ' ' . $rule['CONDITION'] . ' "' . $rule['RULE'] . "\"\n";
    }
}
finally
{
    ParametersTable::deleteByFilter(['=SITE_ID' => $siteId, '=REAL_PATH' => $path]);
    Directory::deleteDirectory($root . '/demo_api_units');
    file_put_contents($file, $source);
    Application::resetAccelerator($file);
}
```

Код выведет:

```text
bool(true)
demo_api:units #^/demo_api_units/# ""
demo_api:unit.view #^/demo_api_unit/([^/]+?)/\??(.*)# "CODE=$1&$2"
```

Метод построил условие для первого компонента по `SEF_FOLDER`, а для второго — по шаблону `SEF_RULE`.

## Смотрите также

- [UrlRewriter::reindexAll](reindex-all.md)
- [UrlRewriter::checkPath](check-path.md)
- [UrlRewriter::add](add.md)
