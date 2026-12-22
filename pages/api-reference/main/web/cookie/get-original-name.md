---
title: Получить имя cookie без префикса Cookie::getOriginalName
description: Метод Cookie::getOriginalName возвращает имя cookie, которое передали в конструктор, без префикса BITRIX_SM_.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Cookie::getOriginalName` возвращает имя cookie в том виде, в каком его передали в конструктор. Метод [getName](index.md#inherited-methods) возвращает полное имя с префиксом, например `BITRIX_SM_city`, а `getOriginalName` — имя `city`.

Сигнатура метода в классе `Bitrix\Main\Web\Cookie`:

```php
public function getOriginalName(): string
```

## Возвращаемое значение

Метод возвращает первый аргумент конструктора.

## Особенности

Конструктор запоминает исходное имя один раз. Метод `setName` меняет полное имя, но не исходное: после `setName` метод `getOriginalName` вернет прежнее значение.

Если конструктор вызвали с `$addPrefix = false` или имя уже начиналось с префикса, исходное и полное имена совпадают.

Класс [CookiesCrypter](../cookies-crypter/index.md) строит по исходному имени ключи частей шифрованной cookie.

## Примеры

**Пример.** Код создает cookie и выводит полное и исходное имена:

```php
<?php
use Bitrix\Main\Web\Cookie;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$cookie = new Cookie('city', 'Granada');

echo $cookie->getName() . PHP_EOL;
echo $cookie->getOriginalName() . PHP_EOL;

$cookie->setName('user_city');

echo $cookie->getOriginalName();
```

При стандартном значении опции `cookie_name` код выведет `BITRIX_SM_city`, `city` и снова `city`.

## Смотрите также

- [Cookie::normalizeName](normalize-name.md)
- [Префикс имени cookie](../../../../framework/cookies.md#cookie-prefix)
