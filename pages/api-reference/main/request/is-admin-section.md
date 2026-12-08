---
title: Проверить административный раздел Request::isAdminSection
description: Метод Request::isAdminSection проверяет, относится ли запрос к административному разделу, по каталогу страницы и константам ADMIN_SECTION и BX_PUBLIC_TOOLS.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Request::isAdminSection` проверяет, относится ли запрос к административному разделу. Метод проверяет каталог запрошенной страницы и константы `ADMIN_SECTION` и `BX_PUBLIC_TOOLS`.

Сигнатура метода в классе `Bitrix\Main\Request`:

```php
public function isAdminSection()
```

## Возвращаемое значение

Метод возвращает `true`, если выполняется хотя бы одно условие:

- каталог [getRequestedPageDirectory](get-requested-page-directory.md) начинается с `/bitrix/admin/` или `/bitrix/updates/`,
- константа `ADMIN_SECTION` равна `true`,
- константа `BX_PUBLIC_TOOLS` равна `true`.

Иначе метод возвращает `false`.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `Bitrix\Main\IO\InvalidPathException` | Путь запрошенной страницы содержит нулевой байт или `..` поднимается выше начала пути. Метод `getRequestedPage` берет путь из `SCRIPT_NAME`, у `HttpRequest` — из адреса `REQUEST_URI`, и выбрасывает исключение |

## Особенности

- Метод сравнивает каталог с учетом регистра.
- Константы должны быть строго равны `true`. Константа со значением `1` или `'Y'` не делает запрос административным.

## Примеры

**Пример 1.** Код выводит, открыт ли административный раздел:

```php
<?php
use Bitrix\Main\Context;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$request = Context::getCurrent()->getRequest();

echo $request->isAdminSection() ? 'Admin section' : 'Public section';
```

На странице `/bitrix/admin/index.php` код выведет `Admin section`. В публичной части и при запуске из консоли код выведет `Public section`.

**Пример 2.** Код создает запросы к двум страницам и проверяет их:

```php
<?php
use Bitrix\Main\HttpRequest;
use Bitrix\Main\Server;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

foreach (['/bitrix/admin/user_admin.php', '/catalog/index.php'] as $scriptName)
{
    $request = new HttpRequest(new Server(['SCRIPT_NAME' => $scriptName]), [], [], [], []);
    var_dump($request->isAdminSection());
}
```

Код выведет `bool(true)` и `bool(false)`.

## Смотрите также

- [Request::getRequestedPageDirectory](get-requested-page-directory.md)
- [Request::isAjaxRequest](is-ajax-request.md)
