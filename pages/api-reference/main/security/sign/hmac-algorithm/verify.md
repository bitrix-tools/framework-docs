---
title: Проверить подпись строки HmacAlgorithm::verify
description: Метод HmacAlgorithm::verify сравнивает подпись строки с переданной за постоянное время и возвращает true или false.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `HmacAlgorithm::verify` проверяет подпись строки. В отличие от базового класса [SigningAlgorithm::verify](../signing-algorithm/verify.md), он сравнивает строки за постоянное время: цикл проходит все байты и не прерывается на первом несовпадении.

Сигнатура метода в классе `Bitrix\Main\Security\Sign\HmacAlgorithm`:

```php
public function verify($value, $key, $sig)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| value\* | `string` | Задает строку, подпись которой проверяют |
| key\* | `string` | Задает секретный ключ, которым строка была подписана |
| sig\* | `string` | Задает двоичную подпись, которую нужно проверить |

## Возвращаемое значение

Метод возвращает `true`, если подпись совпала, и `false`, если не совпала или если длины подписей различаются.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `Bitrix\Main\ArgumentTypeException` | Подпись `sig` не строка, например `null`. Имя параметра в исключении — `actual` |

## Особенности

- Сравнение идет за постоянное время: защищенный метод `compareStrings` проходит по всем байтам обеих строк и учитывает разницу длин.
- Подпись должна быть двоичной, как ее возвращает [getSignature](get-signature.md). Шестнадцатеричная строка не совпадет ни с чем.
- Метод вызывается из [Signer::validate](../signer/validate.md) и [Signer::unsign](../signer/unsign.md) через цепочку проверки подписи.

## Примеры

**Пример.** Код проверяет верную и измененную подпись, а затем передает `null` вместо подписи:

```php
<?php
use Bitrix\Main\ArgumentTypeException;
use Bitrix\Main\Security\Sign\HmacAlgorithm;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$algorithm = new HmacAlgorithm();
$signature = $algorithm->getSignature('demo_value', 'demo_key');

var_dump($algorithm->verify('demo_value', 'demo_key', $signature));
var_dump($algorithm->verify('demo_value', 'demo_key', $signature . 'x'));

try
{
    $algorithm->verify('demo_value', 'demo_key', null);
}
catch (ArgumentTypeException $exception)
{
    echo $exception->getMessage();
}
```

Код выведет:

```text
bool(true)
bool(false)
The value of an argument 'actual' must be of type string
```

## Смотрите также

- [HmacAlgorithm::getSignature](get-signature.md)
- [SigningAlgorithm::verify](../signing-algorithm/verify.md)
- [Signer::validate](../signer/validate.md)
