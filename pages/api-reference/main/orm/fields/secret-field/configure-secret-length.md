---
title: Задать длину секрета SecretField::configureSecretLength
description: Метод SecretField::configureSecretLength задает длину случайного секрета в байтах. Значение ноль и меньше метод игнорирует.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `SecretField::configureSecretLength` задает длину случайного секрета в байтах. Длину поле использует в методе [getRandomBytes](get-random-bytes.md).

Сигнатура метода в классе `Bitrix\Main\ORM\Fields\SecretField`:

```php
public function configureSecretLength($length)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| length\* | `int` | Длина секрета в байтах |

Сигнатура PHP не объявляет тип `length`.

## Возвращаемое значение

Метод ничего не возвращает.

## Особенности

- Метод меняет длину, только если значение больше нуля. Ноль и отрицательные числа метод игнорирует.
- Длину поле читает при каждом вызове [getRandomBytes](get-random-bytes.md), поэтому метод действует и после создания поля.
- То же значение можно передать конструктору параметром `secret_length`.

## Примеры

**Пример.** Код выводит длину секрета по умолчанию, после настройки и после попытки задать ноль:

```php
<?php
use Bitrix\Main\ORM\Fields\SecretField;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$field = new SecretField('DEMO_SECRET', ['crypto_key' => 'demo_key']);
echo strlen($field->getRandomBytes()), "\n";

$field->configureSecretLength(32);
echo strlen($field->getRandomBytes()), "\n";

$field->configureSecretLength(0);
echo strlen($field->getRandomBytes()), "\n";
```

Код выведет:

```text
20
32
32
```

## Смотрите также

- [SecretField::getRandomBytes](get-random-bytes.md)
- [SecretField](../secret-field/index.md)
