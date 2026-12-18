---
title: Получить подпись идентификатора Config::getSignature
description: Метод Config::getSignature подписывает идентификатор обратного вызова классом Signer с солью SIGHT_SALT и возвращает null, если подпись создать не удалось.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Config::getSignature` подписывает идентификатор обратного вызова классом `Security\Sign\Signer` с солью `SIGHT_SALT`. Подпись защищает адрес от подмены, проверяет ее метод [verifySignature](verify-signature.md).

Сигнатура метода в классе `Bitrix\Main\Mail\Callback\Config`:

```php
public function getSignature()
```

## Возвращаемое значение

Метод возвращает строку подписи. Если `Signer` бросает `ArgumentTypeException`, метод возвращает `null`.

## Особенности

Подпись считается ключом установки, поэтому у одинаковых конфигураций на разных установках подписи различаются. Проверять подпись нужно на той же установке, где она создана.

## Примеры

**Пример.** Код получает подпись и проверяет ее методом [verifySignature](verify-signature.md):

```php
<?php
use Bitrix\Main\Mail\Callback\Config;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$config = (new Config())
    ->setModuleId('sender')
    ->setEntityType('demo_letter')
    ->setEntityId('42');

var_dump($config->verifySignature($config->getSignature()));
```

Код выведет:

```text
bool(true)
```

## Смотрите также

- [Config::verifySignature](verify-signature.md)
- [Config::getId](get-id.md)
