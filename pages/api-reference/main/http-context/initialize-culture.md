---
title: Выбрать сайт, язык и региональные настройки HttpContext::initializeCulture
description: Метод HttpContext::initializeCulture выбирает сайт по домену и пути страницы или по идентификатору и задает контексту сайт, язык и региональные настройки.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `HttpContext::initializeCulture` выбирает сайт, язык и региональные настройки запроса и задает их контексту.

Ядро само вызывает метод, когда подключает `prolog_before.php`. Ядро передает аргументами константы `LANG` и `LANGUAGE_ID`, если их задали до подключения. Если код задал константу `SITE_ID`, ядро задает из нее `LANG`.

Сигнатура метода в классе `Bitrix\Main\HttpContext`:

```php
public function initializeCulture($definedSite = null, $definedLanguage = null): void
```

## Параметры

{% include [Сноска об обязательных параметрах](../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| definedSite | `string` или `null` | Задает идентификатор сайта, например `s1`. По умолчанию — `null`, метод выбирает сайт сам |
| definedLanguage | `string` или `null` | Задает идентификатор языка, например `en`. По умолчанию — `null`, метод берет язык сайта. В административном разделе без `definedSite` метод не учитывает параметр |

Типы в таблице описывают назначение аргументов. Сигнатура PHP не объявляет их.

## Возвращаемое значение

Метод ничего не возвращает. Методы контекста [getSite](../context/get-site.md), [getLanguage](../context/get-language.md) и [getCulture](../context/get-culture.md) возвращают результат.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `Bitrix\Main\SystemException` | Сайта с идентификатором `definedSite` нет. Текст исключения — `Incorrect site: <идентификатор>.` |
| `Bitrix\Main\SystemException` | Метод не нашел язык или региональные настройки, например код передал несуществующий `definedLanguage` или метод не нашел активный сайт для домена и каталога. Текст исключения — `Culture not found, or there are no active sites or languages.` |

## Особенности

Метод выбирает сайт и язык так:

- Код передал `definedSite` — метод берет этот сайт. Язык — `definedLanguage`, а без него — язык сайта.
- Код не передал `definedSite`, и запрос не относится к административному разделу, — метод выбирает активный сайт по домену и каталогу страницы методом `SiteTable::getByDomain`.
- Код не передал `definedSite`, и запрос относится к административному разделу, — метод не задает сайт. Язык берет из параметра запроса `lang`, а без него — из настройки `admin_lid` модуля `main`. Если активного языка с таким идентификатором нет, метод берет язык по умолчанию.

Метод берет региональные настройки у сайта, а в административном разделе — у языка. Результаты запросов к базе данных попадают в кеш на время из константы [CACHE_TTL](index.md#constants).

Метод заменяет сайт, язык и региональные настройки только у своего объекта контекста. Метод не задает и не меняет константы `SITE_ID` и `LANGUAGE_ID`.

## Примеры

**Пример.** Код собирает отдельный контекст для запроса к главной странице и вызывает метод без аргументов. Затем код передает несуществующий сайт. Код не меняет контекст текущего запроса:

```php
<?php
use Bitrix\Main\HttpApplication;
use Bitrix\Main\HttpContext;
use Bitrix\Main\HttpRequest;
use Bitrix\Main\HttpResponse;
use Bitrix\Main\Server;
use Bitrix\Main\SystemException;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$server = new Server([
    'HTTP_HOST' => 'example.ru',
    'REQUEST_URI' => '/',
    'SCRIPT_NAME' => '/index.php',
]);
$request = new HttpRequest($server, [], [], [], []);

$context = new HttpContext(HttpApplication::getInstance());
$context->initialize($request, new HttpResponse(), $server);
$context->initializeCulture();

echo $context->getSite() . ' ' . $context->getLanguage() . PHP_EOL;

try
{
    $context->initializeCulture('zz');
}
catch (SystemException $exception)
{
    echo $exception->getMessage();
}
```

Код выведет идентификаторы сайта и языка и текст исключения, например:

```text
s1 ru
Incorrect site: zz.
```

Сайт и язык зависят от настроек сайтов в административном разделе.

## Смотрите также

- [Context::setSite](../context/set-site.md)
- [Context::setLanguage](../context/set-language.md)
- [Context::setCulture](../context/set-culture.md)
- [Приложение и контекст](../../../framework/app-and-context.md)
