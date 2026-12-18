---
title: Result — результат доставки письма
description: Класс Bitrix\Main\Mail\Callback\Result хранит статус доставки одного письма, который прислал сервис отправки, и передает его обработчикам события OnMailEventMailChangeStatus.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\Mail\Callback`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Класс `Result` описывает результат доставки одного письма: адрес получателя, время отправки, текст статуса и признаки ошибки. Объект создает `Callback\Controller`, когда разбирает уведомление сервиса отправки, а модуль получает его в обработчике события `OnMailEventMailChangeStatus`.

Обработчик проверяет методом [isBelongTo](is-belong-to.md), что результат относится к его модулю и типу объекта, и по методам [isError](is-error.md), [isPermanentError](is-permanent-error.md) и [isBlacklistable](is-blacklistable.md) решает, что делать с адресом. Обратный адрес, по которому приходит уведомление, задает [Config](../config/index.md).

## Как контроллер заполняет результат

`Callback\Controller` вызывает метод `processItem` для каждого элемента уведомления, заполняет объект `Result` и отправляет событие методом [sendEvent](send-event.md). Контроллер получает модуль, тип и идентификатор объекта из обратного адреса письма, а статус, описание и время отправки — из самого уведомления.

| Поле результата | Метод заполнения | Источник значения |
| --- | --- | --- |
| Модуль | [setModuleId](set-module-id.md) | Модуль из конфигурации обратного вызова |
| Тип объекта | [setEntityType](set-entity-type.md) | Тип объекта из конфигурации обратного вызова |
| Идентификатор объекта | [setEntityId](set-entity-id.md) | Идентификатор объекта из конфигурации обратного вызова |
| Адрес | [setEmail](set-email.md) | Адрес из уведомления после проверки объектом `Address` |
| Время отправки | [setDateSent](set-date-sent.md) | Поле `completedAt` уведомления, приведенное к целому числу |
| Признак ошибки | [setError](set-error.md) | Результат проверки статуса методом `Controller::isStatusError` |
| Признак постоянной ошибки | [setPermanentError](set-permanent-error.md) | Результат проверки статуса методом `Controller::isStatusPermanentError` |
| Признак допустимости черного списка | [setBlacklistable](set-blacklistable.md) | Результат проверки описания статуса методом `Controller::isBlacklistable` |
| Описание статуса | [setDescription](set-description.md) | Поле `statusDescription` уведомления |
| Текст сообщения | [setMessage](set-message.md) | Поле `message` уведомления |

## Константы контроллера

Статусы и описания, по которым контроллер заполняет признаки результата:

| Константа | Значение | Описание |
| --- | --- | --- |
| `STATUS_DEFERED` | `defered` | Доставка отложена |
| `STATUS_BOUNCED` | `bounced` | Сервис отправки отказал в доставке |
| `STATUS_DELIVERED` | `delivered` | Письмо доставлено |
| `DESC_AUTH` | `AUTH_ERROR` | Ошибка авторизации на стороне получателя |
| `DESC_UNKNOWN_USER` | `UNKNOWN_USER` | Адресат неизвестен |
| `DESC_UNROUTEABLE` | `UNROUTEABLE` | Адрес нельзя маршрутизировать |

Константы объявлены в `Callback\Controller`. Константа `DESC_SMTP_LIMITED` со значением `SMTP_LIMITED` объявлена закрытой: контроллер использует ее сам, чтобы снизить лимит отправки с адреса.

Проверки контроллера дают такие признаки:

| Статус | `isError` | `isPermanentError` |
| --- | --- | --- |
| `defered` | `true` | `false` |
| `bounced` | `true` | `true` |
| `delivered` | `false` | `false` |

| Описание статуса | `isBlacklistable` |
| --- | --- |
| `UNKNOWN_USER`, `UNROUTEABLE` | `true` |
| Пустое значение и другие описания | `false` |

Когда ошибка постоянная и адрес допускает черный список, контроллер добавляет адрес в черный список и записывает его пачкой после обработки всех элементов уведомления.

## Методы класса

| Метод | Описание | С версии |
| --- | --- | --- |
| [isBelongTo](is-belong-to.md) | Проверяет, что результат относится к модулю и типу объекта | |
| [isNewest](is-newest.md) | Проверяет, что результат новее указанной даты | |
| [getModuleId](get-module-id.md) | Возвращает идентификатор модуля | |
| [setModuleId](set-module-id.md) | Задает идентификатор модуля | |
| [getEntityType](get-entity-type.md) | Возвращает тип объекта | |
| [setEntityType](set-entity-type.md) | Задает тип объекта | |
| [getEntityId](get-entity-id.md) | Возвращает идентификатор объекта | |
| [setEntityId](set-entity-id.md) | Задает идентификатор объекта | |
| [getEmail](get-email.md) | Возвращает адрес получателя | |
| [setEmail](set-email.md) | Задает адрес получателя | |
| [getDateSent](get-date-sent.md) | Возвращает время отправки | |
| [setDateSent](set-date-sent.md) | Задает время отправки | |
| [isError](is-error.md) | Проверяет признак ошибки доставки | |
| [setError](set-error.md) | Задает признак ошибки доставки | |
| [isPermanentError](is-permanent-error.md) | Проверяет признак постоянной ошибки | |
| [setPermanentError](set-permanent-error.md) | Задает признак постоянной ошибки | |
| [isBlacklistable](is-blacklistable.md) | Проверяет, что адрес можно занести в черный список | |
| [setBlacklistable](set-blacklistable.md) | Задает допустимость черного списка для адреса | |
| [getMessage](get-message.md) | Возвращает текст сообщения сервиса отправки | |
| [setMessage](set-message.md) | Задает текст сообщения сервиса отправки | |
| [getDescription](get-description.md) | Возвращает описание статуса | |
| [setDescription](set-description.md) | Задает описание статуса | |
| [sendEvent](send-event.md) | Отправляет событие о смене статуса письма | |

## Событие о смене статуса

Метод [sendEvent](send-event.md) передает результат в `Tracking::changeStatus`. Тот отправляет событие `OnMailEventMailChangeStatus` — значение константы `onChangeStatus` класса `Tracking` — с фильтром по модулю результата: обработчики других модулей событие не получают.

Модуль подписывается на событие при установке и передает его своему обработчику. Событие в подписке указывают по имени:

```php
->registerCompatible("main", "OnMailEventMailChangeStatus", \Bitrix\Sender\Integration\EventHandler::class, "onMailEventMailChangeStatus")
```

В обработчике модуль проверяет, что результат его, и дальше работает с объектом:

```php
if (!$result->isBelongTo('sender', 'rcpt'))
{
    return;
}
```

## Примеры

**Пример.** Код заполняет результат доставки для модуля `sender` и проверяет принадлежность и время отправки:

```php
<?php
use Bitrix\Main\Mail\Callback\Result;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$result = (new Result())
    ->setModuleId('sender')
    ->setEntityType('demo_letter')
    ->setEntityId('42')
    ->setEmail('demo@example.ru')
    ->setDateSent(1700000000)
    ->setError(false)
    ->setPermanentError(false)
    ->setBlacklistable(false);

var_dump($result->isBelongTo('sender', 'demo_letter'));
var_dump($result->isBelongTo('crm', 'demo_letter'));
var_dump($result->isNewest(1700000100));
var_dump($result->isNewest(1700000000));
```

Код выведет:

```text
bool(true)
bool(false)
bool(true)
bool(false)
```

## Смотрите также

- [Config](../config/index.md)
- [Context::setCallback](../../context/set-callback.md)
- [isBelongTo](is-belong-to.md)
- [sendEvent](send-event.md)
