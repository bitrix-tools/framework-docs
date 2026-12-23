---
title: Зашифровать значение CryptoField::encrypt
description: Метод CryptoField::encrypt шифрует значение поля и возвращает шифротекст в base64. Пустое значение метод возвращает без изменений.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `CryptoField::encrypt` шифрует значение поля ключом поля. Конструктор поля подключает метод как модификатор сохранения, поэтому ORM вызывает его сама.

Сигнатура метода в классе `Bitrix\Main\ORM\Fields\CryptoField`:

```php
public function encrypt($data)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| data\* | `string` | Значение поля |

Сигнатура PHP не объявляет тип `data`.

## Возвращаемое значение

Метод возвращает шифротекст в base64. Пустое значение метод возвращает без изменений. При ошибке шифрования метод возвращает `null`.

## Особенности

- Метод не выбрасывает исключение шифрования: `Bitrix\Main\Security\SecurityException` из класса `Cipher` он перехватывает.
- Шифрование каждый раз новое: `Cipher` строит случайный вектор инициализации, поэтому два вызова с одним значением дают разные шифротексты.
- При ошибке метод пишет предупреждение `E_USER_WARNING` и возвращает `null`. Текст предупреждения берет имя сущности поля. У поля без сущности предупреждение не строится и PHP выбрасывает `Error`.

## Примеры

**Пример.** Код шифрует одно значение дважды и проверяет, что шифротексты различаются, а пустое значение остается пустым:

```php
<?php
use Bitrix\Main\ORM\Fields\CryptoField;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$field = new CryptoField('DEMO_TOKEN', ['crypto_key' => 'demo_key']);

$first = $field->encrypt('demo');
$second = $field->encrypt('demo');

var_dump($first !== $second);
echo $field->decrypt($first), ' ', $field->decrypt($second), "\n";
var_dump($field->encrypt(''));
```

Код выведет:

```text
bool(true)
demo demo
string(0) ""
```

## Смотрите также

- [CryptoField::decrypt](decrypt.md)
- [CryptoField::cryptoAvailable](crypto-available.md)
- [Cipher::encrypt](../../../security/cipher/encrypt.md)
