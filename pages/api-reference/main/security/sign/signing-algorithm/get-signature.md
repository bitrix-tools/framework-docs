---
title: Получить подпись строки SigningAlgorithm::getSignature
description: Метод SigningAlgorithm::getSignature объявляет вычисление подписи строки и бросает NotImplementedException, пока наследник его не переопределит.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `SigningAlgorithm::getSignature` возвращает подпись строки. В базовом классе тела нет: пока наследник не переопределил метод, вызов бросает `Bitrix\Main\NotImplementedException`. Метод не объявлен абстрактным, поэтому наследник без переопределения создается, а ошибка проявляется при первом вызове.

Сигнатура метода в классе `Bitrix\Main\Security\Sign\SigningAlgorithm`:

```php
public function getSignature($value, $key)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| value\* | `string` | Задает строку, которую нужно подписать |
| key\* | `string` | Задает секретный ключ подписи |

Типы в таблице описывают назначение аргументов. Сигнатура PHP не объявляет их, и базовый класс их не проверяет.

## Возвращаемое значение

Базовый класс значение не возвращает — он всегда бросает исключение. Наследник возвращает подпись в том виде, который задает сам. Например, [HmacAlgorithm](../hmac-algorithm/get-signature.md) возвращает двоичную строку.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `Bitrix\Main\NotImplementedException` | Наследник не переопределил метод. Сообщение — `Method getSignature must be overridden` |

## Особенности

- Метод вызывается из [Signer::getSignature](../signer/get-signature.md) при подписи и из [verify](verify.md) при проверке подписи.
- `Signer` кодирует подпись алгоритма функцией `bin2hex`, поэтому алгоритму не нужно возвращать шестнадцатеричную строку.
- Метод не проверяет типы аргументов: наследник получает значения как есть.

## Примеры

**Пример.** Наследник переопределяет метод и возвращает двоичную подпись HMAC:

```php
<?php
use Bitrix\Main\Security\Sign\SigningAlgorithm;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

class DemoValueAlgorithm extends SigningAlgorithm
{
    public function getSignature($value, $key)
    {
        return hash_hmac('sha256', $value, $key, true);
    }
}

$algorithm = new DemoValueAlgorithm();

echo bin2hex($algorithm->getSignature('demo_value', 'demo_key'));
```

Код выведет `9074e686f4d8ba37514cf9c6bdc792eae7bae2820c34480caf321d091aa262d9`.

**Пример.** Наследник не переопределил метод, и вызов бросает исключение:

```php
<?php
use Bitrix\Main\NotImplementedException;
use Bitrix\Main\Security\Sign\SigningAlgorithm;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

class DemoPlainAlgorithm extends SigningAlgorithm
{
}

$algorithm = new DemoPlainAlgorithm();

try
{
    $algorithm->getSignature('demo_value', 'demo_key');
}
catch (NotImplementedException $exception)
{
    echo $exception->getMessage();
}
```

Код выведет `Method getSignature must be overridden`.

## Смотрите также

- [SigningAlgorithm::verify](verify.md)
- [HmacAlgorithm::getSignature](../hmac-algorithm/get-signature.md)
