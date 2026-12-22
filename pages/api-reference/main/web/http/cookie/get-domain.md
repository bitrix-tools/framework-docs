---
title: Получить домен cookie Cookie::getDomain
description: Метод Cookie::getDomain возвращает домен cookie или null, если домен не задан.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Cookie::getDomain` возвращает домен, который записал [setDomain](set-domain.md).

Сигнатура метода в классе `Bitrix\Main\Web\Http\Cookie`:

```php
public function getDomain(): ?string
```

## Возвращаемое значение

Метод возвращает домен cookie. Если домен не задан, возвращает `null`.

## Особенности

- Метод ничего не вычисляет и не обращается к настройкам сайта. У наследника [Cookie](../../cookie/index.md) метод переопределен: он берет домен из списка доменов сайтов и возвращает пустую строку, когда подходящего домена нет.

## Примеры

**Пример.** Код выводит домен до и после вызова `setDomain`:

```php
<?php
use Bitrix\Main\Web\Http\Cookie;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$cookie = new Cookie('demo_city', 'Москва');
var_dump($cookie->getDomain());

$cookie->setDomain('example.ru');
echo $cookie->getDomain();
```

Код выведет:

```text
NULL
example.ru
```

## Смотрите также

- [Cookie::setDomain](set-domain.md)
