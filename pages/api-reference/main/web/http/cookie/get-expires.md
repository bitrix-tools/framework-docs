---
title: Получить срок действия cookie Cookie::getExpires
description: Метод Cookie::getExpires возвращает срок действия cookie как метку времени Unix. Значение 0 означает cookie на сеанс браузера.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Cookie::getExpires` возвращает срок действия cookie, который задал конструктор или метод [setExpires](set-expires.md).

Сигнатура метода в классе `Bitrix\Main\Web\Http\Cookie`:

```php
public function getExpires(): int
```

## Возвращаемое значение

Метод возвращает метку времени Unix. `0` означает cookie на сеанс браузера, у конструктора это значение по умолчанию.

## Особенности

- Метод возвращает срок в том виде, в каком его записали. Часовой пояс и региональные настройки он не учитывает.

## Примеры

**Пример.** Код выводит срок после создания cookie и после его смены:

```php
<?php
use Bitrix\Main\Web\Http\Cookie;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$cookie = new Cookie('demo_city', 'Москва');
echo $cookie->getExpires() . PHP_EOL;

$cookie->setExpires(1893456000);
echo $cookie->getExpires();
```

Код выведет:

```text
0
1893456000
```

## Смотрите также

- [Cookie::setExpires](set-expires.md)
