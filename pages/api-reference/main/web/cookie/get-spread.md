---
title: Получить режим передачи cookie Cookie::getSpread
description: Метод Cookie::getSpread возвращает режим передачи cookie — набор флагов SPREAD_DOMAIN и SPREAD_SITES.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Cookie::getSpread` возвращает режим передачи cookie: отправит ли ядро ее на текущий домен и передаст ли на домены других сайтов.

Сигнатура метода в классе `Bitrix\Main\Web\Cookie`:

```php
public function getSpread()
```

## Возвращаемое значение

Метод возвращает значение, которое задал конструктор или метод [setSpread](set-spread.md). Конструктор задает `3` — сочетание флагов `Cookie::SPREAD_SITES` (`1`) и `Cookie::SPREAD_DOMAIN` (`2`). Тип в сигнатуре не объявлен: метод возвращает то, что передали в `setSpread`.

## Особенности

Чтобы проверить отдельный флаг, используйте побитовое «и» с константой. Так флаги проверяют `HttpResponse` перед отправкой заголовка и `CMain` перед передачей cookie на другие сайты.

Метод [CryptoCookie::copyAttributesTo](../crypto-cookie/copy-attributes-to.md) переносит режим в другую cookie через `getSpread` и `setSpread`.

## Примеры

**Пример.** Код проверяет, передаст ли ядро cookie на домены других сайтов:

```php
<?php
use Bitrix\Main\Web\Cookie;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$cookie = new Cookie('city', 'Granada');
$cookie->setSpread(Cookie::SPREAD_DOMAIN);

if ($cookie->getSpread() & Cookie::SPREAD_SITES)
{
    echo 'Cookie уйдет на другие сайты';
}
else
{
    echo 'Cookie останется на текущем домене';
}
```

Код выведет `Cookie останется на текущем домене`.

## Смотрите также

- [Cookie::setSpread](set-spread.md)
