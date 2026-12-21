---
title: Проверить, отключена ли проверка адреса Redirect::isSkippedSecurity
description: Метод Redirect::isSkippedSecurity возвращает true, если ответ просит защиту редиректов не проверять внешний адрес. По умолчанию — false.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Redirect::isSkippedSecurity` проверяет, просит ли ответ защиту редиректов не проверять адрес. Значение задают вторым аргументом конструктора или методом [setSkipSecurity](set-skip-security.md).

Сигнатура метода в классе `Bitrix\Main\Engine\Response\Redirect`:

```php
public function isSkippedSecurity(): bool
```

## Возвращаемое значение

Метод возвращает `true`, если проверка отключена. По умолчанию метод возвращает `false`.

Для ответов, которые создают методы [Controller::redirectTo](../../controller/redirect-to.md) и [HttpResponse::redirectTo](../../../http-response/redirect-to.md), метод тоже возвращает `false`.

## Примеры

**Пример.** Код создает два ответа — по умолчанию и без проверки:

```php
<?php
use Bitrix\Main\Engine\Response\Redirect;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

var_dump((new Redirect('https://example.ru/'))->isSkippedSecurity());
var_dump((new Redirect('https://example.ru/', true))->isSkippedSecurity());
```

Код выведет:

```text
bool(false)
bool(true)
```

## Смотрите также

- [Redirect::setSkipSecurity](set-skip-security.md)
