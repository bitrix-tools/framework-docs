---
title: Расшифровать значение CryptoField::decrypt
description: Метод CryptoField::decrypt расшифровывает значение поля из base64 и возвращает исходную строку. При ошибке возвращает null.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `CryptoField::decrypt` расшифровывает значение поля ключом поля. Конструктор поля подключает метод как модификатор выборки, поэтому ORM вызывает его сама.

Сигнатура метода в классе `Bitrix\Main\ORM\Fields\CryptoField`:

```php
public function decrypt($data)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| data\* | `string` | Шифротекст из базы данных в base64 |

Сигнатура PHP не объявляет тип `data`.

## Возвращаемое значение

Метод возвращает расшифрованную строку. Пустое значение метод возвращает без изменений. При ошибке метод возвращает `null`.

## Особенности

- Перед расшифровкой метод раскодирует base64. Некорректная строка не отвергается на этом шаге: расшифровка падает позже, на проверке хеша.
- При ошибке метод пишет предупреждение `E_USER_WARNING` с текстом `Error on decrypting the field ...` и возвращает `null`. Имя сущности метод берет у поля, поэтому у поля без сущности вместо предупреждения PHP выбрасывает `Error`.
- На поврежденном значении перед предупреждением поля бывает и предупреждение самого OpenSSL о длине вектора инициализации.

## Примеры

**Пример.** Код шифрует значение и расшифровывает его обратно:

```php
<?php
use Bitrix\Main\ORM\Fields\CryptoField;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$field = new CryptoField('DEMO_TOKEN', ['crypto_key' => 'demo_key']);

echo $field->decrypt($field->encrypt('demo secret'));
```

Код выведет `demo secret`.

## Смотрите также

- [CryptoField::encrypt](encrypt.md)
- [Cipher::decrypt](../../../security/cipher/decrypt.md)
