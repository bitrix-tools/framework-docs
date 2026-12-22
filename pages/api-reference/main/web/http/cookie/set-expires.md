---
title: Задать срок действия cookie Cookie::setExpires
description: Метод Cookie::setExpires записывает срок действия cookie как метку времени Unix. Значение 0 делает cookie сеансовой.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Cookie::setExpires` записывает срок действия cookie. Возвращает текущий объект, поэтому вызов можно объединять в цепочку с другими сеттерами.

Сигнатура метода в классе `Bitrix\Main\Web\Http\Cookie`:

```php
public function setExpires(int $expires): self
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| expires\* | `int` | Срок действия — метка времени Unix. `0` — cookie на сеанс браузера |

## Возвращаемое значение

Метод возвращает текущий объект `Bitrix\Main\Web\Http\Cookie`.

## Особенности

- Метод не переводит дату в метку времени и не проверяет, что срок в будущем. Передавайте готовое значение, например результат `strtotime`.
- Метка в прошлом означает удаление cookie: так значение передается в функцию `setcookie`.

## Примеры

**Пример.** Код задает срок до 1 января 2030 года и выводит метку:

```php
<?php
use Bitrix\Main\Web\Http\Cookie;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$cookie = new Cookie('demo_city', 'Москва', 0);
$cookie->setExpires(1893456000);

echo $cookie->getExpires();
```

Код выведет `1893456000`.

## Смотрите также

- [Cookie::getExpires](get-expires.md)
