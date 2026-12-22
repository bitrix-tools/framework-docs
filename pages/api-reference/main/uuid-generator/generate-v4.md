---
title: Создать UUID версии 4 UuidGenerator::generateV4
description: Метод UuidGenerator::generateV4 возвращает UUID версии 4 — строку из 36 символов в нижнем регистре, собранную из 16 случайных байтов.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `UuidGenerator::generateV4` создает UUID версии 4 из 16 случайных байтов. Метод статический и не принимает параметров.

Сигнатура метода в классе `Bitrix\Main\UuidGenerator`:

```php
public static function generateV4(): string
```

## Возвращаемое значение

Метод возвращает строку из 36 символов вида `xxxxxxxx-xxxx-4xxx-yxxx-xxxxxxxxxxxx`:

- 32 шестнадцатеричные цифры в нижнем регистре и четыре дефиса между группами из 8, 4, 4, 4 и 12 цифр,
- первая цифра третьей группы всегда `4` — это версия UUID,
- первая цифра четвертой группы — `8`, `9`, `a` или `b`. Это вариант UUID по RFC 4122.

## Особенности

- Метод получает 16 байтов методом [Random::getBytes](../security/random/get-bytes.md). Метод `Random::getBytes` берет криптостойкие байты из `openssl_random_pseudo_bytes`, затем из `/dev/urandom`, затем некриптостойкие байты OpenSSL. Если ни один источник не сработал, метод `Random::getBytes` собирает байты из `mt_rand` и хеширует их `sha512`. Формат UUID от источника не зависит.
- Метод не проверяет, занят ли идентификатор. Если UUID хранится в таблице, создайте уникальный индекс на колонку.

## Примеры

**Пример.** Код создает UUID и проверяет его формат регулярным выражением:

```php
<?php
use Bitrix\Main\UuidGenerator;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$uuid = UuidGenerator::generateV4();
$pattern = '/^[0-9a-f]{8}-[0-9a-f]{4}-4[0-9a-f]{3}-[89ab][0-9a-f]{3}-[0-9a-f]{12}$/';

echo strlen($uuid) . PHP_EOL;
var_dump(preg_match($pattern, $uuid) === 1);
var_dump($uuid === UuidGenerator::generateV4());
```

Код выведет `36`, `bool(true)` и `bool(false)`.

Строка совпадает с шаблоном UUID версии 4. Второй вызов вернул другой идентификатор.

## Смотрите также

- [Random::getBytes](../security/random/get-bytes.md)
- [Идентификатор UUID](../../../advanced/uuid.md#create)
