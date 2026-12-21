---
title: Проверить подпись строки SigningAlgorithm::verify
description: Метод SigningAlgorithm::verify сравнивает переданную подпись с подписью строки оператором === и возвращает true или false.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `SigningAlgorithm::verify` проверяет подпись строки. Базовый класс вычисляет подпись методом [getSignature](get-signature.md) и сравнивает ее с переданной оператором `===`.

Сигнатура метода в классе `Bitrix\Main\Security\Sign\SigningAlgorithm`:

```php
public function verify($value, $key, $sig)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| value\* | `string` | Задает строку, подпись которой проверяют |
| key\* | `string` | Задает секретный ключ, которым строка была подписана |
| sig\* | `string` | Задает подпись, которую нужно проверить |

## Возвращаемое значение

Метод возвращает `true`, если подпись совпала с подписью строки, и `false`, если не совпала.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `Bitrix\Main\NotImplementedException` | Наследник не переопределил [getSignature](get-signature.md): исключение приходит из него |

## Особенности

- Сравнение строгое, оператором `===`: подпись другого типа, например `null`, не совпадет ни с чем.
- Сравнение не защищено от атаки по времени: PHP прекращает сравнение на первом несовпавшем байте.
- Наследник может переопределить метод. Например, [HmacAlgorithm](../hmac-algorithm/verify.md) сравнивает подписи за постоянное время.

## Примеры

**Пример.** Свой алгоритм проверяет верную и измененную подпись:

```php
<?php
use Bitrix\Main\Security\Sign\SigningAlgorithm;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

class DemoVerifyAlgorithm extends SigningAlgorithm
{
    public function getSignature($value, $key)
    {
        return hash_hmac('sha256', $value, $key, true);
    }
}

$algorithm = new DemoVerifyAlgorithm();
$signature = $algorithm->getSignature('demo_value', 'demo_key');

var_dump($algorithm->verify('demo_value', 'demo_key', $signature));
var_dump($algorithm->verify('demo_value', 'demo_key', 'wrong'));
```

Код выведет:

```text
bool(true)
bool(false)
```

## Смотрите также

- [SigningAlgorithm::getSignature](get-signature.md)
- [HmacAlgorithm::verify](../hmac-algorithm/verify.md)
