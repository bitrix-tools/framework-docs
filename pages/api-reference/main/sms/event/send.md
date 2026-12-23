---
title: Отправить СМС Event::send
description: Метод Event::send собирает СМС по шаблонам события и передает их модулю Служба сообщений — в очередь или сразу провайдеру.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Event::send` собирает СМС по шаблонам события и передает их модулю Служба сообщений `messageservice`. Если событию подходят несколько шаблонов, метод создает СМС по каждому.

Сигнатура метода в классе `Bitrix\Main\Sms\Event`:

```php
public function send($directly = false)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| directly | `bool` | Значение `true` — отправить сразу, `false` — поставить в очередь. По умолчанию — `false` |

## Возвращаемое значение

Метод возвращает объект [Result](../../result/index.md). Если сообщения не удалось собрать или отправить, результат содержит ошибки. Коды ошибок самого класса:

| Константа | Код | Когда возникает |
| --- | --- | --- |
| `Event::ERR_MODULE` | `module` | Модуль `messageservice` не установлен |
| `Event::ERR_SITE` | `site` | Сайт не задан, и текущего сайта нет |
| `Event::ERR_TEMPLATES` | `templates` | Нет подходящего активного шаблона |

## Особенности

- Подключать модуль `messageservice` перед вызовом не нужно, метод делает это сам.
- Перед отправкой каждого СМС метод вызывает событие `onBeforeSendSms` главного модуля. Обработчик может изменить СМС или отменить его. Отмену метод ошибкой не считает: результат останется успешным.
- СМС уходит через провайдера по умолчанию из настроек главного модуля. Если он не задан, модуль `messageservice` выбирает доступного.

## Примеры

**Пример.** Код отправляет СМС по событию, для которого нет шаблона, и выводит код ошибки:

```php
<?php
use Bitrix\Main\Sms\Event;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$event = new Event('DEMO_EVENT_WITHOUT_TEMPLATE', [
    'USER_PHONE' => '+442000000000',
]);
$event->setSite('s1');

$result = $event->send();

if ($result->isSuccess())
{
    echo 'СМС передано на отправку';
}
else
{
    echo $result->getErrors()[0]->getCode();
}
```

Если модуль `messageservice` установлен, код выведет `templates`.

## Смотрите также

- [Event::createMessageList](create-message-list.md)
- [Result](../../result/index.md)
- [Событие onBeforeSendSms](../../../../cms-basics/sms.md#on-before-send-sms)
