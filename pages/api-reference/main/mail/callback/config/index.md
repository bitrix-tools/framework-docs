---
title: Config — конфигурация обратного вызова письма
description: Класс Bitrix\Main\Mail\Callback\Config хранит модуль, тип и идентификатор объекта для обратного адреса письма и формирует подписанный идентификатор для уведомлений о доставке.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\Mail\Callback`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Класс `Config` задает обратный адрес письма, по которому сервис отправки сообщает о доставке. Адрес собирается из идентификатора модуля, типа и идентификатора объекта, к которому относится письмо. Готовую конфигурацию передают в [Context::setCallback](../../context/set-callback.md).

Модуль `sender` заполняет конфигурацию в облачном Битрикс24 и записывает тип `rcpt` и идентификатор получателя. Для тестовой отправки модуль записывает тип `test`. Обратный адрес разбирает `Callback\Controller`, который вызывается из `/bitrix/tools/track_mail_callback.php`. Он восстанавливает модуль и объект методом [unpackId](unpack-id.md) и проверяет подпись методом [verifySignature](verify-signature.md).

## Константы

| Константа | Значение | Описание |
| --- | --- | --- |
| `SIGHT_SALT` | `main_mail_callback` | Соль, которой подписывается идентификатор обратного вызова |

## Методы класса

| Метод | Описание | С версии |
| --- | --- | --- |
| [getModuleId](get-module-id.md) | Возвращает идентификатор модуля | |
| [setModuleId](set-module-id.md) | Задает идентификатор модуля | |
| [getEntityType](get-entity-type.md) | Возвращает тип объекта | |
| [setEntityType](set-entity-type.md) | Задает тип объекта | |
| [getEntityId](get-entity-id.md) | Возвращает идентификатор объекта | |
| [setEntityId](set-entity-id.md) | Задает идентификатор объекта | |
| [setHost](set-host.md) | Записывает хост обратного вызова | |
| [getHost](get-host.md) | Возвращает хост обратного вызова | |
| [getId](get-id.md) | Возвращает идентификатор обратного вызова | |
| [getSignature](get-signature.md) | Возвращает подпись идентификатора обратного вызова | |
| [verifySignature](verify-signature.md) | Проверяет подпись идентификатора обратного вызова | |
| [generateId](generate-id.md) | Формирует идентификатор из модуля, типа и идентификатора объекта | |
| [unpackId](unpack-id.md) | Разбирает идентификатор на модуль, тип и идентификатор объекта | |

## Примеры

**Пример.** Код создает конфигурацию для модуля `sender`, выводит ее свойства и проверяет подпись:

```php
<?php
use Bitrix\Main\Mail\Callback\Config;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$config = (new Config())
    ->setModuleId('sender')
    ->setEntityType('demo_letter')
    ->setEntityId('42');

echo $config->getModuleId() . PHP_EOL;
echo $config->getEntityType() . PHP_EOL;
echo $config->getEntityId() . PHP_EOL;
echo $config->getId() . PHP_EOL;
var_dump($config->verifySignature($config->getSignature()));
```

Код выведет:

```text
sender
demo_letter
42
c2VuZGVyL2RlbW9fbGV0dGVyLzQy
bool(true)
```

## Смотрите также

- [Context::setCallback](../../context/set-callback.md)
- [Context](../../context/index.md)
