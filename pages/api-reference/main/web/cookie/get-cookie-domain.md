---
title: Получить домен cookie из настроек сайтов Cookie::getCookieDomain
description: Статический метод Cookie::getCookieDomain находит в списке доменов сайтов домен, который подходит текущему хосту, и возвращает его для атрибута Domain cookie.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Статический метод `Cookie::getCookieDomain` возвращает домен для атрибута `Domain` cookie. Метод ищет домен в списке доменов сайтов. Устаревший метод старого ядра `CMain::GetCookieDomain` вызывает этот метод.

Сигнатура метода в классе `Bitrix\Main\Web\Cookie`:

```php
public static function getCookieDomain()
```

## Возвращаемое значение

Метод возвращает строку с доменом из таблицы `SiteDomainTable`, которому соответствует хост текущего запроса. Если подходящего домена нет, метод возвращает пустую строку.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `\Bitrix\Main\DB\SqlQueryException` | Запрос к таблице доменов сайтов завершился ошибкой |

## Особенности

Метод берет хост из `HttpRequest::getHttpHost` — без порта и без точек по краям. Домен подходит, если хост совпадает с ним или оканчивается на `.` и этот домен. Регистр букв не учитывается. Например, для хоста `shop.example.com` подходит домен `example.com`.

Домены метод перебирает от коротких к длинным и возвращает первый подходящий. Если в списке есть `example.com` и `shop.example.com`, метод вернет `example.com`.

Список доменов кешируется на 86 400 секунд, сутки. Результат метод запоминает в статической переменной: повторный вызов в том же процессе PHP не обращается к базе данных, даже если хост поменялся.

Метод [Cookie::getDomain](index.md#реализация-методов-базового-класса) вызывает `getCookieDomain`, если домен не задан через `setDomain`. Тот же домен получает cookie сессии.

## Примеры

{% list tabs %}

- D7

  Код выводит домен, который получат cookie сайта:

  ```php
  <?php
  use Bitrix\Main\Web\Cookie;

  require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

  $domain = Cookie::getCookieDomain();

  echo $domain !== '' ? $domain : 'Домен не найден';
  ```

  Результат зависит от списка доменов сайтов. Если у сайта указан домен `example.com`, а запрос пришел на `www.example.com`, код выведет `example.com`.

- Старое ядро

  Метод `CMain::GetCookieDomain` устарел и вызывает `Cookie::getCookieDomain`:

  ```php
  <?php
  require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

  global $APPLICATION;

  echo $APPLICATION->GetCookieDomain();
  ```

{% endlist %}

## Смотрите также

- [Cookie-файлы](../../../../framework/cookies.md)
