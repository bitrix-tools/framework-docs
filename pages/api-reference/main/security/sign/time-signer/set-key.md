---
title: Задать ключ подписи TimeSigner::setKey
description: Метод TimeSigner::setKey задает секретный ключ, которым объект подписывает и проверяет строки вместо ключа по умолчанию.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `TimeSigner::setKey` задает секретный ключ для подписи и проверки. Пока ключ не задан, объект берет ключ по умолчанию из параметра `signer_default_key` главного модуля.

Сигнатура метода в классе `Bitrix\Main\Security\Sign\TimeSigner`:

```php
public function setKey($value)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| value\* | `string` | Задает секретный ключ |

Тип в таблице описывает назначение аргумента. Сигнатура PHP не объявляет его.

## Возвращаемое значение

Метод возвращает тот же объект `TimeSigner`, поэтому вызовы можно объединять в цепочку.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `Bitrix\Main\ArgumentTypeException` | Ключ не строка |

## Особенности

Метод передает ключ внутреннему объекту `Signer`. Как `Signer` создает ключ по умолчанию и соединяет ключ с солью, описано на странице [Signer::setKey](../signer/set-key.md).

## Примеры

**Пример.** Код подписывает строку на час своим ключом и проверяет ее сначала тем же ключом, потом другим:

```php
<?php
use Bitrix\Main\Security\Sign\BadSignatureException;
use Bitrix\Main\Security\Sign\TimeSigner;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$signer =
    (new TimeSigner())
        ->setKey('demo-key')
;

$signed = $signer->sign('kg', '+1 hour');

echo $signer->unsign($signed) . PHP_EOL;

try
{
    (new TimeSigner())
        ->setKey('other-key')
        ->unsign($signed)
    ;
}
catch (BadSignatureException $exception)
{
    echo $exception->getMessage();
}
```

Код выведет:

```text
kg
Signature does not match
```

## Смотрите также

- [TimeSigner::__construct](construct.md)
- [TimeSigner::sign](sign.md)
- [Signer::setKey](../signer/set-key.md)
