---
title: Кодировать значение в base64 SecretField::encode
description: Метод SecretField::encode кодирует двоичное значение секрета в base64 перед шифрованием и записью.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `SecretField::encode` кодирует двоичное значение секрета в base64. Конструктор поля подключает метод модификатором сохранения, поэтому ORM вызывает его сама.

Сигнатура метода в классе `Bitrix\Main\ORM\Fields\SecretField`:

```php
public function encode($data)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| data\* | `string` | Двоичное значение секрета |

Сигнатура PHP не объявляет тип `data`.

## Возвращаемое значение

Метод возвращает значение в base64.

## Особенности

- Метод стоит первым модификатором сохранения: значение кодируется в base64, а затем шифруется методом `encrypt`.
- Кодирование нужно потому, что секрет — двоичные байты, а колонка хранит текст.
- Метод кодирует любое значение, включая пустую строку.

## Примеры

**Пример.** Код кодирует строку секрета:

```php
<?php
use Bitrix\Main\ORM\Fields\SecretField;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$field = new SecretField('DEMO_SECRET', ['crypto_key' => 'demo_key']);

echo $field->encode('demo');
```

Код выведет `ZGVtbw==`.

## Смотрите также

- [SecretField::decode](decode.md)
- [SecretField](../secret-field/index.md)
