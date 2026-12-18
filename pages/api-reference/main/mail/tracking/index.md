---
title: Tracking — ссылки отслеживания писем
description: Класс Bitrix\Main\Mail\Tracking строит ссылки прочтения, перехода и отписки для писем и передает события модулю, который отправил письмо.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\Mail`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Класс строит адреса, по которым письмо сообщает о прочтении, переходе по ссылке и отписке. Адреса нужны модулю, который отправляет письмо и хочет получать события о действиях получателя.

[Конструктор Mail](../mail/construct.md) вызывает [getLinkRead](get-link-read.md) и [getLinkClick](get-link-click.md), когда в параметрах письма есть ключи `TRACK_READ` и `TRACK_CLICK`. [EventMessageCompiler](../event-message-compiler/index.md) вызывает [getLinkUnsub](get-link-unsub.md) и кладет адрес отписки в поле `MAIL_EVENTS_UNSUBSCRIBE_LINK`.

Служебные страницы `/bitrix/tools/track_mail_read.php`, `/bitrix/tools/track_mail_click.php` и `/bitrix/tools/track_mail_unsub.php` принимают эти адреса. Первые две вызывают [readFromRequest](read-from-request.md) и [clickFromRequest](click-from-request.md), третья открывает компонент отписки.

## Как проходит событие от ссылки до обработчика

1. Модуль собирает тег методом [getTag](get-tag.md). В теге идентификатор модуля и поля получателя в кодировке base64.
2. Метод ссылки дописывает тег к адресу служебной страницы. Адрес отписки использует подписанный тег из [getSignedTag](get-signed-tag.md).
3. Получатель открывает адрес, служебная страница читает параметр `tag`.
4. Метод разбирает тег и отправляет событие модуля `main` с массивом `FIELDS`.
5. Обработчик модуля получает поля и выполняет действие, например отмечает прочтение письма.

Обработчик возвращает `EventResult`. Результат с типом `ERROR` отменяет действие, и метод возвращает `false`.

## Константы

| Константа | Значение | Назначение |
| --- | --- | --- |
| `SIGN_SALT_ACTION` | `event_mail_tracking` | Соль, с которой подписывается тег отписки |
| `onRead` | `OnMailEventMailRead` | Имя события прочтения письма |
| `onClick` | `OnMailEventMailClick` | Имя события перехода по ссылке из письма |
| `onUnsubscribe` | `OnMailEventSubscriptionDisable` | Имя события отписки |
| `onChangeStatus` | `OnMailEventMailChangeStatus` | Имя события смены статуса отправки |
| `onClickRedirect` | `OnMailEventMailClickRedirect` | Имя события перед перенаправлением по ссылке из письма |
| `CUSTOM_SIGNER_KEY` | `signer_sender_mail_key` | Имя опции модуля `sender` с ключом подписи |

## События

| Событие | Когда срабатывает | Что получает обработчик | Что значит результат |
| --- | --- | --- | --- |
| `OnMailEventMailRead` | При вызове `read` или `readFromRequest`, если включена опция `track_outgoing_emails_read` | Массив `FIELDS` из тега и адрес получателя в ключе `IP` | Тип `ERROR` — метод возвращает `false` |
| `OnMailEventMailClick` | При вызове `click` или `clickFromRequest`, если включена опция `track_outgoing_emails_click` | Массив `FIELDS`, адрес перехода в ключе `URL` и адрес получателя в ключе `IP` | Тип `ERROR` — метод возвращает `false` |
| `OnMailEventMailClickRedirect` | В `clickFromRequest` перед перенаправлением, если подпись адреса верна | Массив с ключами `url` и `isSigned` | Параметр `url` заменяет адрес перехода в пределах того же сайта |
| `OnMailEventSubscriptionList` | В `getSubscriptionList` | Массив `FIELDS` из тега | Параметр `LIST` добавляет список подписок модуля |
| `OnMailEventSubscriptionEnable` | В `subscribe` | Массив `FIELDS` из тега | Тип `ERROR` — метод возвращает `false` |
| `OnMailEventSubscriptionDisable` | В `unsubscribe` | Массив `FIELDS` из тега | Тип `ERROR` — метод возвращает `false` |
| `OnMailEventMailChangeStatus` | В `changeStatus` | Объект `Callback\Result` со статусом отправки | Тип `ERROR` — метод возвращает `false` |

Событие `OnMailEventMailClickRedirect` описано в статье [Почта](../../../../cms-basics/mail.md#click-redirect).

## Методы класса

| Метод | Описание | С версии |
| --- | --- | --- |
| [getTag](get-tag.md) | Возвращает тег с идентификатором модуля и полями | |
| [parseTag](parse-tag.md) | Разбирает тег на идентификатор модуля и поля | |
| [getSignedTag](get-signed-tag.md) | Подписывает тег ключом установки | |
| [parseSignedTag](parse-signed-tag.md) | Проверяет подпись тега и возвращает его данные | |
| [getLinkRead](get-link-read.md) | Строит адрес прочтения письма | |
| [getLinkClick](get-link-click.md) | Строит адрес перехода по ссылке из письма | |
| [getLinkUnsub](get-link-unsub.md) | Строит подписанный адрес отписки | |
| [getSign](get-sign.md) | Возвращает подпись адреса | |
| [validateSign](validate-sign.md) | Проверяет подпись адреса | |
| [getSubscriptionList](get-subscription-list.md) | Возвращает списки подписок модулей | |
| [subscribe](subscribe.md) | Включает подписку через событие модуля | |
| [unsubscribe](unsubscribe.md) | Выключает подписку через событие модуля | |
| [click](click.md) | Передает модулю событие перехода | |
| [clickFromRequest](click-from-request.md) | Обрабатывает переход по параметрам текущего запроса | |
| [readFromRequest](read-from-request.md) | Обрабатывает прочтение по параметру текущего запроса | |
| [read](read.md) | Передает модулю событие прочтения | |
| [changeStatus](change-status.md) | Передает модулю статус отправки письма | |

## Смотрите также

- [Mail](../mail/index.md)
- [Mail::trackClick](../mail/track-click.md)
- [EventMessageCompiler](../event-message-compiler/index.md)
- [Почта](../../../../cms-basics/mail.md)
