---
title: Получить служебные параметры адреса HttpRequest::getSystemParameters
description: Статический метод HttpRequest::getSystemParameters возвращает имена служебных параметров адреса, которые убирают из ссылок.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

**Доступно с версии:** 15.5.10

{% endnote %}

Статический метод `HttpRequest::getSystemParameters` возвращает имена служебных параметров адреса, например параметров входа и отладки. Список нужен, чтобы убрать такие параметры из ссылки, которую код строит по текущему адресу.

Компоненты постраничной навигации и списков ядра передают список в метод [Uri::deleteParams](../web/uri/delete-params.md).

Сигнатура метода в классе `Bitrix\Main\HttpRequest`:

```php
public static function getSystemParameters()
```

## Возвращаемое значение

Метод возвращает массив из 17 строк:

- `login`, `login_form`, `logout`, `register`, `forgot_password`, `change_password` — параметры входа, выхода и регистрации,
- `confirm_registration`, `confirm_code`, `confirm_user_id` — параметры подтверждения регистрации,
- `bitrix_include_areas`, `clear_cache` — параметры режима правки и сброса кеша,
- `show_page_exec_time`, `show_include_exec_time`, `show_sql_stat`, `show_cache_stat`, `show_link_stat` — параметры отладки,
- `sessid` — идентификатор сессии для защиты форм.

Метод возвращает один и тот же список при каждом вызове.

## Примеры

**Пример.** Код строит ссылку по текущему адресу без служебных параметров:

```php
<?php
use Bitrix\Main\HttpRequest;
use Bitrix\Main\Web\Uri;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$uri = new Uri('/catalog/?unit=kg&clear_cache=Y&sessid=abc123&logout=yes');
$uri->deleteParams(HttpRequest::getSystemParameters());

echo $uri->getUri();
```

Код выведет `/catalog/?unit=kg`.

## Смотрите также

- [Uri::deleteParams](../web/uri/delete-params.md)
- [HttpRequest::getQueryList](get-query-list.md)
