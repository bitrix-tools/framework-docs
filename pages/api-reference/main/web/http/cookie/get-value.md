---
title: Получить значение cookie Cookie::getValue
description: Метод Cookie::getValue возвращает значение cookie или null.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Cookie::getValue` возвращает значение cookie, которое задал конструктор или метод [setValue](set-value.md).

Сигнатура метода в классе `Bitrix\Main\Web\Http\Cookie`:

```php
public function getValue(): ?string
```

## Возвращаемое значение

Метод возвращает значение cookie. Если в конструктор или сеттер передали `null`, возвращает `null`.

## Особенности

- Метод возвращает значение без декодирования и расшифровки. Значение шифрованной cookie расшифровывает [CookiesCrypter](../../cookies-crypter/index.md) в методе `decrypt`.

## Примеры

**Пример.** Код выводит значение и результат для `null`:

```php
<?php
use Bitrix\Main\Web\Http\Cookie;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$cookie = new Cookie('demo_city', 'Москва');
echo $cookie->getValue() . PHP_EOL;

$cookie->setValue(null);
var_dump($cookie->getValue());
```

Код выведет:

```text
Москва
NULL
```

## Смотрите также

- [Cookie::setValue](set-value.md)
