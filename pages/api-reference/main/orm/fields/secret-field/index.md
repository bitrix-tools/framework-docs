---
title: SecretField — поле ORM со случайным секретом
description: Класс Bitrix\Main\ORM\Fields\SecretField хранит случайный двоичный секрет, кодирует его в base64 и шифрует, если шифрование включено.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\ORM\Fields`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Поле `SecretField` хранит секрет, который не вводят руками: значение по умолчанию — случайные байты. Поле берут для кодов одноразовых паролей, ключей подтверждения и других секретов, которые приложение выдает само.

Поле наследует [CryptoField](../crypto-field/index.md) и добавляет к нему три вещи: случайное значение по умолчанию длиной 20 байт, кодирование двоичного значения в base64 и настройку длины методом [configureSecretLength](configure-secret-length.md).

Ключ шифрования, доступность `openssl` и исключение конструктора устроены так же, как у `CryptoField`, — см. [CryptoField](../crypto-field/index.md). Если шифрование выключено параметром `crypto_enabled => false`, секрет хранится просто в base64.

## Методы класса

| Метод | Описание | С версии |
| --- | --- | --- |
| [configureSecretLength](configure-secret-length.md) | Задает длину случайного секрета | |
| [encode](encode.md) | Кодирует двоичное значение в base64 | |
| [decode](decode.md) | Раскодирует значение из base64 | |
| [getRandomBytes](get-random-bytes.md) | Возвращает случайные байты для секрета | |

## Наследование

Класс наследует [CryptoField](../crypto-field/index.md). Через него поле наследует [TextField](../scalar-field/index.md), [ScalarField](../scalar-field/index.md) и [Field](../field/index.md).

### Реализация методов базового класса

#|
|| Метод | Особенность реализации ||
|| `__construct($name, $parameters = [])` | Добавляет модификатор сохранения `encode` и модификатор выборки `decode`, принимает параметр `secret_length` и задает значение по умолчанию — метод `getRandomBytes` ||
|#

## Особенности

- Порядок модификаторов важен. При сохранении значение сначала кодируется в base64 методом [encode](encode.md), затем шифруется методом `encrypt`. При выборке сначала выполняется `decrypt`, затем [decode](decode.md).
- Длина секрета по умолчанию — 20 байт. Метод [configureSecretLength](configure-secret-length.md) меняет ее, но ничего не возвращает, поэтому его вызывают отдельной строкой, а не в цепочке настройки поля.
- Длину поле читает при каждом вызове [getRandomBytes](get-random-bytes.md). Значение `0` и отрицательные числа метод `configureSecretLength` игнорирует.
- Значение по умолчанию поле задает через [configureDefaultValue](../scalar-field/configure-default-value.md). ORM подставляет его при создании объекта ORM, поэтому у новой записи секрет уже есть.
- Случайные байты возвращает класс [Random](../../../security/random/get-bytes.md), значение двоичное.

## Примеры

**Пример.** Код создает секрет, прогоняет его модификаторами сохранения и выборки и проверяет, что значение вернулось тем же:

```php
<?php
use Bitrix\Main\ORM\Fields\SecretField;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$field = new SecretField('DEMO_SECRET', ['crypto_key' => 'demo_key']);

$secret = $field->getRandomBytes();

$saved = $secret;
foreach ($field->getSaveDataModifiers() as $modifier)
{
    $saved = call_user_func($modifier, $saved, []);
}

$fetched = $saved;
foreach ($field->getFetchDataModifiers() as $modifier)
{
    $fetched = call_user_func($modifier, $fetched, []);
}

var_dump($fetched === $secret);
```

Код выведет `bool(true)`.

## Смотрите также

- [CryptoField](../crypto-field/index.md)
- [Random](../../../security/random/get-bytes.md)
- [ScalarField::configureDefaultValue](../scalar-field/configure-default-value.md)
