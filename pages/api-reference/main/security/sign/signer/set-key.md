---
title: Задать ключ подписи Signer::setKey
description: Метод Signer::setKey задает секретный ключ, которым объект подписывает и проверяет строки вместо ключа по умолчанию.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Signer::setKey` задает секретный ключ для подписи и проверки. Пока ключ не задан, объект берет ключ по умолчанию из параметра `signer_default_key` главного модуля.

Сигнатура метода в классе `Bitrix\Main\Security\Sign\Signer`:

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

Метод возвращает тот же объект `Signer`, поэтому вызовы можно объединять в цепочку.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `Bitrix\Main\ArgumentTypeException` | Ключ не строка |

## Особенности

- Ключ по умолчанию — значение параметра `signer_default_key` главного модуля. Если параметр пустой, `Signer` создает случайный ключ и сохраняет его в параметр. Если в `.settings.php` в секции `crypto` задан `crypto_key`, `Signer` добавляет его в конец ключа. Класс `Signer` запоминает ключ по умолчанию до конца запроса.
- Ключ из `setKey` заменяет ключ по умолчанию целиком, и `Signer` не добавляет к нему `crypto_key`.
- Класс ставит соль перед ключом. Подпись с солью `unit_form` и ключом `demo-key` совпадает с HMAC от ключа `unit_formdemo-key`.

## Примеры

**Пример.** Код подписывает строку своим ключом и сравнивает подпись с HMAC `sha256`:

```php
<?php
use Bitrix\Main\Security\Sign\Signer;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$signer =
    (new Signer())
        ->setKey('demo-key')
;

echo $signer->getSignature('kg') . PHP_EOL;
echo hash_hmac('sha256', 'kg', 'demo-key');
```

Код выведет:

```text
7ded01724a1f7e7060865fb291d675b11e3bbdbc219a1f38f9dbc391de596007
7ded01724a1f7e7060865fb291d675b11e3bbdbc219a1f38f9dbc391de596007
```

## Смотрите также

- [Signer::__construct](construct.md)
- [Signer::sign](sign.md)
- [Option](../../../config/option/index.md)
