---
title: Message — СМС, собранное по шаблону
description: 'Класс Bitrix\Main\Sms\Message хранит СМС, собранное по шаблону: отправителя, получателя, текст и сам шаблон.'
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\Sms`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Класс `Message` хранит СМС, в котором метки шаблона уже заменены данными. Объекты возвращает метод [Event::createMessageList](../event/create-message-list.md), по одному на каждый подходящий шаблон.

Объект нужен, чтобы проверить готовое СМС до отправки или передать его текст в свой канал. Изменить СМС перед отправкой через этот объект нельзя: метод [Event::send](../event/send.md) собирает сообщения заново. Для этого используйте [событие onBeforeSendSms](../../../../cms-basics/sms.md#on-before-send-sms).

## Методы класса {#methods}

| Метод | Описание | С версии |
| --- | --- | --- |
| [getSender](get-sender.md) | Возвращает отправителя СМС | |
| [getReceiver](get-receiver.md) | Возвращает номер получателя СМС | |
| [getText](get-text.md) | Возвращает текст СМС | |
| [getTemplate](get-template.md) | Возвращает шаблон, по которому собрано СМС | |

## Смотрите также

- [Event](../event/index.md)
- [TemplateTable](../template-table/index.md)
- [Отправка СМС](../../../../cms-basics/sms.md)
