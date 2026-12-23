---
title: Раскодировать значение из base64 SecretField::decode
description: Метод SecretField::decode раскодирует значение секрета из base64 после расшифровки и возвращает двоичные байты.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `SecretField::decode` раскодирует значение секрета из base64. Конструктор поля подключает метод модификатором выборки, поэтому ORM вызывает его сама.

Сигнатура метода в классе `Bitrix\Main\ORM\Fields\SecretField`:

```php
public function decode($data)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| data\* | `string` | Значение секрета в base64 |

Сигнатура PHP не объявляет тип `data`.

## Возвращаемое значение

Метод возвращает двоичные байты секрета.

## Особенности

- Метод стоит последним модификатором выборки: сначала значение расшифровывается методом `decrypt`, затем раскодируется.
- Метод раскодирует без строгого режима, поэтому на некорректной строке он возвращает не `false`, а строку из тех символов, которые удалось разобрать. Проверять результат на `false` в этом режиме бесполезно.
- Исходные байты метод не проверяет: за целостность отвечает расшифровка.

## Примеры

**Пример.** Код раскодирует значение секрета:

```php
<?php
use Bitrix\Main\ORM\Fields\SecretField;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$field = new SecretField('DEMO_SECRET', ['crypto_key' => 'demo_key']);

echo $field->decode('ZGVtbw==');
```

Код выведет `demo`.

## Смотрите также

- [SecretField::encode](encode.md)
- [SecretField](../secret-field/index.md)
