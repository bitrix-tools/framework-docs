---
title: Получить ключ из настроек CryptoField::getDefaultKey
description: Метод CryptoField::getDefaultKey возвращает ключ шифрования из секции crypto файла .settings.php.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `CryptoField::getDefaultKey` возвращает ключ шифрования из настроек установки. Ключ хранится в секции `crypto` файла `.settings.php`.

Сигнатура метода в классе `Bitrix\Main\ORM\Fields\CryptoField`:

```php
public static function getDefaultKey()
```

## Возвращаемое значение

Метод возвращает значение параметра `crypto_key` из секции `crypto`. Если секции или параметра нет, метод возвращает пустую строку.

## Особенности

- Метод читает настройки через `Bitrix\Main\Config\Configuration::getValue`. Кешированием настроек занимается сам класс конфигурации.
- Ключ из параметра `crypto_key` конструктора важнее: метод используется, только когда параметр не задан или пуст.

## Примеры

**Пример.** Код проверяет, задан ли ключ в настройках установки, не выводя его:

```php
<?php
use Bitrix\Main\ORM\Fields\CryptoField;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

var_dump(CryptoField::getDefaultKey() !== '');
```

Например, на установке с заданным ключом код выведет `bool(true)`.

## Смотрите также

- [CryptoField::cryptoAvailable](crypto-available.md)
- [CryptoField::encrypt](encrypt.md)
