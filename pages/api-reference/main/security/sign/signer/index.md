---
title: Signer — подпись строк
description: Класс Bitrix\Main\Security\Sign\Signer подписывает строку секретным ключом и проверяет подпись, чтобы обнаружить подмену значения.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\Security\Sign`

**Модуль:** `main` — подключать отдельно не нужно

**Доступно с версии:** 14.0.7

{% endnote %}

## Когда использовать

Класс `Signer` подписывает строку, которую код передает клиенту и потом получает обратно, например параметры в форме, в ссылке, в cookie. Метод [sign](sign.md) добавляет к строке подпись, метод [unsign](unsign.md) проверяет подпись и возвращает исходную строку. Если строку изменили, проверка не проходит. Подпись не шифрует строку, значение остается читаемым.

Например, класс `Bitrix\Main\Component\ParameterSigner` подписывает параметры компонента через `Signer`, а контроллер проверяет их методом [Controller::getUnsignedParameters](../../../engine/controller/get-unsigned-parameters.md).

Класс [TimeSigner](../time-signer/index.md) добавляет к подписи срок действия. Он не наследует `Signer`, а создает его объект внутри себя.

## Как устроена подпись {#signature-format}

- Алгоритм по умолчанию — HMAC с хеш-функцией `sha256`, класс `Bitrix\Main\Security\Sign\HmacAlgorithm`. Другой алгоритм передают в [конструктор](construct.md).
- Ключ по умолчанию — значение параметра `signer_default_key` главного модуля. Если параметра нет, `Signer` создает случайный ключ и сохраняет его в параметр. Если в файле `.settings.php` в секции `crypto` задан `crypto_key`, `Signer` добавляет его к ключу. Свой ключ задает метод [setKey](set-key.md).
- Соль — необязательная строка от трех до пятидесяти символов `a-z`, `A-Z`, `0-9`, `_`, `.`, `-`. Класс ставит соль перед ключом, поэтому подписи с разной солью не совпадают.
- Подпись — шестнадцатеричная строка. Подписанное значение имеет вид `{строка}{разделитель}{подпись}`, разделитель по умолчанию — точка.

## Методы класса

| Метод | Описание | С версии |
| --- | --- | --- |
| [__construct](construct.md) | Создает объект с алгоритмом подписи | |
| [setKey](set-key.md) | Задает секретный ключ вместо ключа по умолчанию | |
| [getSeparator](get-separator.md) | Возвращает разделитель строки и подписи | |
| [setSeparator](set-separator.md) | Задает разделитель строки и подписи | |
| [getSignature](get-signature.md) | Возвращает подпись строки | |
| [sign](sign.md) | Подписывает строку и возвращает ее вместе с подписью | |
| [unsign](unsign.md) | Проверяет подпись и возвращает исходную строку | |
| [validate](validate.md) | Проверяет подпись строки и возвращает `true` или `false` | |
| [pack](pack.md) | Соединяет значения массива через разделитель | |
| [unpack](unpack.md) | Разбивает строку по разделителю, начиная с конца строки | |

## Исключение BadSignatureException

Если подпись не прошла проверку, методы выбрасывают `Bitrix\Main\Security\Sign\BadSignatureException`. Класс наследует `Bitrix\Main\SystemException`, код исключения — `140`.

| Сообщение | Когда возникает |
| --- | --- |
| `Separator not found in value` | В строке нет разделителя |
| `Signature must be hexadecimal string` | Подпись содержит символы, кроме `0-9`, `a-f`, `A-F` |
| `Signature does not match` | Подпись не совпала с подписью строки |
| `Malformed salt, only [a-zA-Z0-9_.-]{3,50} characters are acceptable` | Соль короче трех или длиннее пятидесяти символов либо содержит недопустимые символы |

**Пример.** Код подписывает строку, проверяет подпись и обрабатывает подмену:

```php
<?php
use Bitrix\Main\Security\Sign\BadSignatureException;
use Bitrix\Main\Security\Sign\Signer;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$signer = new Signer();
$signed = $signer->sign('kg', 'unit_form');

echo $signer->unsign($signed, 'unit_form') . PHP_EOL;

try
{
    $signer->unsign('g' . mb_substr($signed, 2), 'unit_form');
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

- [Random](../../random/index.md)
- [Option](../../../config/option/index.md)
