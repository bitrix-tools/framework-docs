---
title: Получить имя cookie Cookie::getName
description: Метод Cookie::getName возвращает имя cookie вместе с префиксом, если он есть.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Cookie::getName` возвращает имя cookie, которое задал конструктор или метод [setName](set-name.md).

Сигнатура метода в классе `Bitrix\Main\Web\Http\Cookie`:

```php
public function getName(): string
```

## Возвращаемое значение

Метод возвращает имя cookie. Если объект создал наследник [Cookie](../../cookie/index.md) с префиксом, имя вернется вместе с префиксом.

## Особенности

- Метод возвращает имя в том виде, в каком оно хранится в объекте. Префикс из настроек ядра он не отрезает: для этого у наследника есть метод `getOriginalName`.

## Примеры

**Пример.** Код выводит имя, заданное в конструкторе:

```php
<?php
use Bitrix\Main\Web\Http\Cookie;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$cookie = new Cookie('demo_city', 'Москва');

echo $cookie->getName();
```

Код выведет `demo_city`.

## Смотрите также

- [Cookie::setName](set-name.md)
