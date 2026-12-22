---
title: Проверить, нужно ли расшифровывать cookie CookiesCrypter::shouldDecrypt
description: Метод CookiesCrypter::shouldDecrypt возвращает true для значения с префиксом -crpt- и для cookie kernel.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `CookiesCrypter::shouldDecrypt` проверяет, нужно ли расшифровывать значение cookie при чтении запроса.

Сигнатура метода в классе `Bitrix\Main\Web\CookiesCrypter`:

```php
public function shouldDecrypt(string $cookieName, string $cookieValue): bool
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| cookieName\* | `string` | Имя cookie без префикса из настроек ядра |
| cookieValue\* | `string` | Значение cookie из запроса |

## Возвращаемое значение

Метод возвращает `true` в двух случаях: если значение начинается с префикса `-crpt-` или если имя cookie равно `kernel`. Для остальных cookie возвращает `false`.

## Особенности

- Cookie с именем `kernel` метод считает шифрованной всегда. Поэтому незашифрованное значение `kernel` метод [decrypt](decrypt.md) не вернет как есть, а заменит пустой строкой.
- Метод не проверяет, что значение действительно расшифровывается. Неверное значение обработает [decrypt](decrypt.md).
- Метод вызывается из `HttpRequest` при подготовке cookie запроса.

## Примеры

**Пример.** Код проверяет три значения:

```php
<?php
use Bitrix\Main\Web\CookiesCrypter;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$crypter = new CookiesCrypter();

var_dump($crypter->shouldDecrypt('demo_city', 'Москва'));
var_dump($crypter->shouldDecrypt('demo_token', '-crpt-demo_token_0'));
var_dump($crypter->shouldDecrypt('kernel', 'plain'));
```

Код выведет:

```text
bool(false)
bool(true)
bool(true)
```

## Смотрите также

- [CookiesCrypter::decrypt](decrypt.md)
