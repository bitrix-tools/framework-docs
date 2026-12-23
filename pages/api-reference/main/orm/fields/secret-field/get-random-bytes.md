---
title: Получить случайные байты SecretField::getRandomBytes
description: Метод SecretField::getRandomBytes возвращает случайные байты для секрета. Длину задает configureSecretLength, по умолчанию 20 байт.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `SecretField::getRandomBytes` возвращает случайные байты для значения секрета. Конструктор поля задает метод значением по умолчанию, поэтому ORM вызывает его при создании объекта ORM.

Сигнатура метода в классе `Bitrix\Main\ORM\Fields\SecretField`:

```php
public function getRandomBytes()
```

## Возвращаемое значение

Метод возвращает строку случайных байтов. Длина строки равна значению, которое задает [configureSecretLength](configure-secret-length.md), по умолчанию — 20 байт.

## Особенности

- Случайные байты возвращает метод `Bitrix\Main\Security\Random::getBytes`. Это криптостойкий генератор, а не `rand` или `uniqid`.
- Значение двоичное, поэтому его нельзя выводить как текст: используйте `strlen` или `bin2hex`.
- Метод читает текущую длину поля при каждом вызове.
- Как значение по умолчанию метод вызывается из [ScalarField::getDefaultValue](../scalar-field/get-default-value.md), когда ORM создает объект ORM.

## Примеры

**Пример.** Код выводит длину секрета по умолчанию и после настройки:

```php
<?php
use Bitrix\Main\ORM\Fields\SecretField;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$field = new SecretField('DEMO_SECRET', ['crypto_key' => 'demo_key']);

echo strlen($field->getRandomBytes()), "\n";

$field->configureSecretLength(32);

echo strlen($field->getRandomBytes()), "\n";
```

Код выведет:

```text
20
32
```

## Смотрите также

- [SecretField::configureSecretLength](configure-secret-length.md)
- [Random::getBytes](../../../security/random/get-bytes.md)
