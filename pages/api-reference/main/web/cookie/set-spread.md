---
title: Задать режим передачи cookie Cookie::setSpread
description: Метод Cookie::setSpread задает, куда ядро отправит cookie — на текущий домен, на домены других сайтов или в оба места.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Cookie::setSpread` задает режим передачи cookie. Режим определяет, отправит ли ядро cookie в заголовке ответа текущего домена и передаст ли ее на домены других сайтов. В старом ядре режим задает параметр `$spread` метода `CMain::set_cookie`.

Сигнатура метода в классе `Bitrix\Main\Web\Cookie`:

```php
public function setSpread($spread)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| spread\* | `int` | Задает режим передачи. Принимает флаг `Cookie::SPREAD_DOMAIN`, флаг `Cookie::SPREAD_SITES` или их сочетание через побитовое «или». Тип в сигнатуре не объявлен, метод не проверяет значение |

## Возвращаемое значение

Метод возвращает текущий объект `Cookie`, поэтому вызовы можно объединять в цепочку.

## Особенности

По умолчанию конструктор включает оба флага.

Флаг `SPREAD_DOMAIN` проверяет `HttpResponse` при отправке заголовков. Без этого флага ядро не вызывает `setcookie`, и текущий домен cookie не получит.

Флаг `SPREAD_SITES` проверяет `CMain::GetSpreadCookieUrls`. Такие cookie ядро передает на домены других активных сайтов через `/bitrix/spread.php`, атрибут `Domain` при этом не задается. Передача работает, если опция главного модуля `ALLOW_SPREAD_COOKIE` равна `Y`, это значение по умолчанию.

Если указать `0`, cookie не уйдет ни на один домен.

## Примеры

{% list tabs %}

- D7

  Код устанавливает cookie только на текущий домен, без передачи на другие сайты:

  ```php
  <?php
  use Bitrix\Main\Context;
  use Bitrix\Main\Web\Cookie;

  require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

  $cookie = (new Cookie('city', 'Granada', time() + 3600))->setSpread(Cookie::SPREAD_DOMAIN);

  Context::getCurrent()->getResponse()->addCookie($cookie);

  require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/epilog_after.php';
  ```

  Браузер получит cookie `BITRIX_SM_city` только для текущего домена. Адреса `/bitrix/spread.php` для нее ядро не строит. Cookie уходит в ответе, когда эпилог вызывает `Application::end`, поэтому без эпилога она не будет отправлена.

- Старое ядро

  Метод `CMain::set_cookie` устарел, вместо него используйте `HttpResponse::addCookie`. Седьмой аргумент `$spread = false` включает только флаг `SPREAD_DOMAIN`. Метод сам задает флаги `Secure` и `HttpOnly` из своих аргументов, поэтому `HttpOnly` передан явно девятым аргументом:

  ```php
  <?php
  require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

  global $APPLICATION;

  $APPLICATION->set_cookie('city', 'Granada', time() + 3600, '/', false, false, false, false, true);

  require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/epilog_after.php';
  ```

{% endlist %}

## Смотрите также

- [Cookie::getSpread](get-spread.md)
- [HttpResponse::addCookie](../../http-response/add-cookie.md)
