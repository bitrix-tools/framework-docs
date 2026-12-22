---
title: Создать объект шифрования CookiesCrypter::__construct
description: Конструктор CookiesCrypter::__construct создает объект без параметров. Ключ и объекты шифрования класс готовит при первом шифровании или расшифровке.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Конструктор `CookiesCrypter::__construct` создает объект шифрования cookie. Параметров у конструктора нет.

Сигнатура метода в классе `Bitrix\Main\Web\CookiesCrypter`:

```php
public function __construct()
```

## Возвращаемое значение

Конструктор не возвращает значение.

## Особенности

- Конструктор ничего не читает из настроек и не проверяет ключ. Объект шифрования и ключ класс готовит при первом шифровании в [encrypt](encrypt.md) или первой расшифровке в [decrypt](decrypt.md).
- Поэтому объект создается и без ключа в конфигурации. Ошибка появится только при шифровании или расшифровке.

## Примеры

**Пример.** Код создает объект и выводит его класс:

```php
<?php
use Bitrix\Main\Web\CookiesCrypter;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$crypter = new CookiesCrypter();

echo get_class($crypter);
```

Код выведет `Bitrix\Main\Web\CookiesCrypter`.

## Смотрите также

- [CookiesCrypter::encrypt](encrypt.md)
- [CookiesCrypter::decrypt](decrypt.md)
