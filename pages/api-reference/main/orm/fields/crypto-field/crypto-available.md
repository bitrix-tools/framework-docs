---
title: Проверить доступность шифрования CryptoField::cryptoAvailable
description: Метод CryptoField::cryptoAvailable проверяет, что ключ шифрования задан и класс Cipher доступен.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `CryptoField::cryptoAvailable` проверяет, что ключ шифрования задан, а класс [Cipher](../../../security/cipher/index.md) доступен. Метод вызывает конструктор поля, чтобы решить, включать ли шифрование.

Сигнатура метода в классе `Bitrix\Main\ORM\Fields\CryptoField`:

```php
public static function cryptoAvailable($key = '')
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| key | `string` | Ключ шифрования. По умолчанию — `""`, тогда метод берет ключ из настроек методом [getDefaultKey](get-default-key.md) |

Сигнатура PHP не объявляет тип `key`.

## Возвращаемое значение

Метод возвращает `true`, если ключ не пустой и класс `Cipher` создан. Иначе метод возвращает `false`.

## Особенности

- Объект `Cipher` метод создает один раз и хранит статически. Если создание не удалось, метод запоминает отказ и больше не пробует.
- Конструктор `Cipher` выбрасывает `Bitrix\Main\Security\SecurityException`, когда расширения `openssl` нет. Метод перехватывает исключение и возвращает `false`.
- Пустая строка в параметре `key` означает «взять ключ из настроек», а не «шифрование без ключа».

## Примеры

**Пример.** Код проверяет шифрование с явным ключом:

```php
<?php
use Bitrix\Main\ORM\Fields\CryptoField;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

var_dump(CryptoField::cryptoAvailable('demo_key'));
```

Например, на установке с расширением `openssl` код выведет `bool(true)`.

## Смотрите также

- [CryptoField::getDefaultKey](get-default-key.md)
- [Cipher](../../../security/cipher/index.md)
