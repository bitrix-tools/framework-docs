---
title: SigningAlgorithm — основа алгоритма подписи
description: Абстрактный класс Bitrix\Main\Security\Sign\SigningAlgorithm задает методы, через которые алгоритм подписи возвращает подпись строки и проверяет ее.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\Security\Sign`

**Модуль:** `main` — подключать отдельно не нужно

**Доступно с версии:** 14.0.7

{% endnote %}

## Когда использовать

Класс `SigningAlgorithm` — основа для своего алгоритма подписи. Объект алгоритма принимают [Signer](../signer/index.md) и [TimeSigner](../time-signer/index.md): они вызывают у него методы [getSignature](get-signature.md) и [verify](verify.md).

Готовый алгоритм в ядре один — [HmacAlgorithm](../hmac-algorithm/index.md), его `Signer` берет по умолчанию. Свой класс наследует `SigningAlgorithm`, если нужна другая схема подписи: асимметричная, с внешним сервисом, с собственной кодировкой результата.

## Методы класса

| Метод | Описание | С версии |
| --- | --- | --- |
| [getSignature](get-signature.md) | Возвращает подпись строки | |
| [verify](verify.md) | Проверяет подпись строки | |

## Наследование {#inheritance}

Класс абстрактный, родителя нет. В ядре от него наследует [HmacAlgorithm](../hmac-algorithm/index.md), алгоритм HMAC.

## Как написать свой алгоритм {#extend}

Наследник переопределяет два метода:

- [getSignature](get-signature.md) — обязателен. Абстрактным метод не объявлен, но в базовом классе он бросает `Bitrix\Main\NotImplementedException`, поэтому наследник без переопределения падает при вызове.
- [verify](verify.md) — необязателен. Базовый класс сравнивает подпись оператором `===`. Если подпись секретная, переопределите `verify` и сравнивайте за постоянное время, как это делает [HmacAlgorithm](../hmac-algorithm/verify.md).

Подпись — двоичная строка: `Signer` кодирует ее функцией `bin2hex` перед тем, как присоединить к значению.

**Пример.** Свой алгоритм на HMAC и подпись через `Signer`:

```php
<?php
use Bitrix\Main\Security\Sign\Signer;
use Bitrix\Main\Security\Sign\SigningAlgorithm;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

class DemoHmacAlgorithm extends SigningAlgorithm
{
    public function getSignature($value, $key)
    {
        return hash_hmac('sha256', $value, $key, true);
    }
}

$algorithm = new DemoHmacAlgorithm();
$signer = new Signer($algorithm);
$signer->setKey('demo_key');

echo bin2hex($algorithm->getSignature('demo_value', 'demo_key')) . PHP_EOL;
echo $signer->sign('demo_value') . PHP_EOL;
```

Код выведет:

```text
9074e686f4d8ba37514cf9c6bdc792eae7bae2820c34480caf321d091aa262d9
demo_value.9074e686f4d8ba37514cf9c6bdc792eae7bae2820c34480caf321d091aa262d9
```

## Смотрите также

- [Signer](../signer/index.md)
- [TimeSigner](../time-signer/index.md)
- [HmacAlgorithm](../hmac-algorithm/index.md)
