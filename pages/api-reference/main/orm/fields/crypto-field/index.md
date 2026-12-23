---
title: CryptoField — поле ORM с зашифрованным значением
description: Класс Bitrix\Main\ORM\Fields\CryptoField шифрует значение поля перед записью и расшифровывает его при выборке.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\ORM\Fields`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Поле `CryptoField` хранит значение в зашифрованном виде: перед записью значение шифруется, при выборке расшифровывается. Поле берут для секретов, которые нельзя держать в базе открытым текстом: кодов восстановления, токенов, ключей доступа.

Шифрование выполняет класс [Cipher](../../../security/cipher/index.md). Ключ поле берет из параметра `crypto_key`, а если параметра нет — из секции `crypto` файла `.settings.php`.

Готовое поле для случайных секретов — [SecretField](../secret-field/index.md): оно добавляет к шифрованию случайное значение по умолчанию и кодирование в base64.

## Методы класса

| Метод | Описание | С версии |
| --- | --- | --- |
| [cryptoAvailable](crypto-available.md) | Проверяет, доступно ли шифрование с ключом | |
| [getDefaultKey](get-default-key.md) | Возвращает ключ шифрования из настроек | |
| [encrypt](encrypt.md) | Шифрует значение для сохранения | |
| [decrypt](decrypt.md) | Расшифровывает значение при выборке | |

## Наследование

Класс наследует [TextField](../scalar-field/index.md). Через него поле наследует `StringField` и [ScalarField](../scalar-field/index.md).

### Реализация методов базового класса

#|
|| Метод | Особенность реализации ||
|| `__construct($name, $parameters = [])` | Принимает параметры `crypto_key` и `crypto_enabled`, проверяет доступность шифрования и добавляет модификаторы `encrypt` и `decrypt`. Если шифрование недоступно, конструктор выбрасывает исключение ||
|#

## Особенности

- Если ключ не передан параметром и не задан в настройках, а также если расширение `openssl` недоступно, конструктор выбрасывает `Bitrix\Main\NotSupportedException` с текстом `Crypto is not available.`
- Параметр `crypto_enabled => false` отключает шифрование: модификаторы не добавляются, значение хранится как есть. Так поле используют, когда шифрование включают позже, через [DataManager::enableCrypto](../../data/data-manager/enable-crypto.md).
- Зашифрованное значение хранится в base64. Каждое шифрование дает новый результат, поэтому по такому полю нельзя искать равенством: фильтр подставляет значение как есть, а в базе лежит другой шифротекст.
- При ошибке шифрования и расшифрования метод пишет предупреждение `E_USER_WARNING` и возвращает `null`. Текст предупреждения содержит имя сущности поля.
- Доступность шифрования поле запоминает статически: объект `Cipher` создается один раз на процесс.

## Примеры

**Пример.** Код шифрует значение и расшифровывает его обратно:

```php
<?php
use Bitrix\Main\ORM\Fields\CryptoField;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$field = new CryptoField('DEMO_TOKEN', ['crypto_key' => 'demo_key']);

$cipherText = $field->encrypt('demo secret');

echo $cipherText === '' ? 'empty' : 'cipher text', "\n";
echo $field->decrypt($cipherText);
```

Код выведет:

```text
cipher text
demo secret
```

## Смотрите также

- [SecretField](../secret-field/index.md)
- [Cipher](../../../security/cipher/index.md)
- [TextField](../field/index.md)
