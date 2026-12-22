---
title: Задать имя cookie Cookie::setName
description: Метод Cookie::setName записывает имя cookie целиком и префикс не добавляет.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Cookie::setName` записывает имя cookie. Возвращает текущий объект, поэтому вызов можно объединять в цепочку с другими сеттерами.

Сигнатура метода в классе `Bitrix\Main\Web\Http\Cookie`:

```php
public function setName(string $name): self
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| name\* | `string` | Новое имя cookie |

## Возвращаемое значение

Метод возвращает текущий объект `Bitrix\Main\Web\Http\Cookie`.

## Особенности

- Метод заменяет имя целиком. Префикс из настроек ядра он не добавляет: это делает конструктор наследника [Cookie](../../cookie/index.md).
- Метод не проверяет символы в имени.

## Примеры

**Пример.** Код меняет имя cookie:

```php
<?php
use Bitrix\Main\Web\Http\Cookie;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$cookie = new Cookie('demo_city', 'Москва');
$cookie->setName('demo_town');

echo $cookie->getName();
```

Код выведет `demo_town`.

## Смотрите также

- [Cookie::getName](get-name.md)
