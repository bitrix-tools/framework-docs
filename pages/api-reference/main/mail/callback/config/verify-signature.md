---
title: Проверить подпись идентификатора Config::verifySignature
description: Метод Config::verifySignature проверяет подпись идентификатора обратного вызова той же солью SIGHT_SALT и возвращает true или false.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Config::verifySignature` проверяет подпись, которую создал [getSignature](get-signature.md) для текущего идентификатора обратного вызова. Проверку выполняет метод `validate` класса `Security\Sign\Signer` с солью `SIGHT_SALT`.

Сигнатура метода в классе `Bitrix\Main\Mail\Callback\Config`:

```php
public function verifySignature($signature)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| signature\* | `string` | Подпись идентификатора в шестнадцатеричной записи |

## Возвращаемое значение

Метод возвращает `true`, если подпись соответствует идентификатору, и `false`, если не соответствует. Если хотя бы один аргумент `validate` не строка, проверка возвращает `false`.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `\Bitrix\Main\Security\Sign\BadSignatureException` | В подписи есть символы, кроме шестнадцатеричных цифр |

## Примеры

**Пример.** Код проверяет верную подпись, затем меняет последний символ и проверяет измененную:

```php
<?php
use Bitrix\Main\Mail\Callback\Config;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$config = (new Config())
    ->setModuleId('sender')
    ->setEntityType('demo_letter')
    ->setEntityId('42');

$signature = $config->getSignature();
var_dump($config->verifySignature($signature));

$lastChar = substr($signature, -1);
$modified = substr($signature, 0, -1) . ($lastChar === '0' ? '1' : '0');
var_dump($config->verifySignature($modified));
```

Код выведет:

```text
bool(true)
bool(false)
```

## Смотрите также

- [Config::getSignature](get-signature.md)
