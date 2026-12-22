---
title: Задать домен cookie Cookie::setDomain
description: Метод Cookie::setDomain записывает домен, на который браузер отправит cookie. Возвращает текущий объект.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Cookie::setDomain` записывает домен cookie. Возвращает текущий объект, поэтому вызов можно объединять в цепочку с другими сеттерами.

Сигнатура метода в классе `Bitrix\Main\Web\Http\Cookie`:

```php
public function setDomain(string $domain): self
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| domain\* | `string` | Домен, на который браузер отправит cookie |

## Возвращаемое значение

Метод возвращает текущий объект `Bitrix\Main\Web\Http\Cookie`.

## Особенности

- Метод не проверяет формат домена и не приводит его к нижнему регистру.
- Домен не задан, пока его не запишет этот метод. Метод [getDomain](get-domain.md) тогда возвращает `null`. У наследника [Cookie](../../cookie/index.md) метод `getDomain` переопределен и берет домен из списка доменов сайтов.

## Примеры

**Пример.** Код задает домен и выводит его:

```php
<?php
use Bitrix\Main\Web\Http\Cookie;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$cookie = new Cookie('demo_city', 'Москва');
$result = $cookie->setDomain('example.ru');

echo $cookie->getDomain() . PHP_EOL;
var_dump($result === $cookie);
```

Код выведет:

```text
example.ru
bool(true)
```

## Смотрите также

- [Cookie::getDomain](get-domain.md)
