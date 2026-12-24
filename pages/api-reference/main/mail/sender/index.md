---
title: Sender — адреса отправителей писем
description: Класс Bitrix\Main\Mail\Sender управляет записями отправителей писем. Он создает и подтверждает отправителя, хранит SMTP-настройки и лимит писем и выбирает транспорт для исходящего письма.
---

{% note info "" %}

**Пространство имен:** `\Bitrix\Main\Mail`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Класс `Sender` работает с записями отправителей писем. Запись хранит адрес, имя, владельца, SMTP-настройки и лимит писем.

К классу приходят, когда форма отправки письма собирает адреса, доступные пользователю. Еще три сценария — проверить право пользователя на изменение отправителя, ограничить число писем с адреса и выбрать транспорт для исходящего письма.

Модули `mail`, `crm` и `sender` используют класс, чтобы выбрать SMTP-отправителя и проверить лимит адреса.

Транспорт для исходящего письма класс подставляет обработчиком события `OnBeforePhpMail`. Обработчик [applyCustomSmtp](apply-custom-smtp.md) записывает SMTP-настройки отправителя в контекст письма и может отклонить отправку.

## Методы класса

| Метод | Описание | С версии |
| --- | --- | --- |
| [add](add.md) | Создает отправителя, а без подтверждения отправляет код на его адрес | |
| [updateSender](update-sender.md) | Обновляет адрес, имя и SMTP-настройки отправителя | |
| [checkEmail](check-email.md) | Проверяет подключение к SMTP-серверу и подтверждает отправителя | |
| [confirm](confirm.md) | Подтверждает отправителей по идентификаторам | |
| [deleteSenderByMailboxId](delete-sender-by-mailbox-id.md) | Удаляет отправителя почтового ящика | |
| [delete](delete.md) | Удаляет отправителей и оставшиеся без доступа псевдонимы | |
| [clearCustomSmtpCache](clear-custom-smtp-cache.md) | Сбрасывает кеш адреса и его отправителей | |
| [clearSenderCache](clear-sender-cache.md) | Сбрасывает кеш одной записи отправителя | |
| [clearIdentitySenderCache](clear-identity-sender-cache.md) | Сбрасывает кеш выбора отправителя по идентичности и ящику | |
| [getById](get-by-id.md) | Возвращает запись отправителя по идентификатору | |
| [getByParentId](get-by-parent-id.md) | Возвращает отправителей связанного объекта | |
| [getByEmail](get-by-email.md) | Возвращает записи отправителей по адресу | |
| [resolveIdentityForOwner](resolve-identity-for-owner.md) | Возвращает идентичность отправителя владельца по адресу | |
| [getCustomSmtp](get-custom-smtp.md) | Возвращает SMTP-настройки отправителя для адреса или идентичности | |
| [resolveSenderId](resolve-sender-id.md) | Определяет запись отправителя по идентичности или адресу | |
| [getEmailLimit](get-email-limit.md) | Возвращает лимит писем для адреса | |
| [setSenderLimit](set-sender-limit.md) | Задает лимит одной записи отправителя | |
| [setEmailLimit](set-email-limit.md) | Задает лимит всем подтвержденным записям адреса | |
| [removeEmailLimit](remove-email-limit.md) | Снимает лимит со всех подтвержденных записей адреса | |
| [applyCustomSmtp](apply-custom-smtp.md) | Подставляет SMTP-настройки отправителя при отправке письма | |
| [prepareUserMailboxes](prepare-user-mailboxes.md) | Возвращает отправителей, доступных пользователю | |
| [prepareUserMailboxesWithSignatures](prepare-user-mailboxes-with-signatures.md) | Возвращает доступных отправителей вместе с подписями | |
| [prepareSmtpConfigForSender](prepare-smtp-config-for-sender.md) | Проверяет и нормализует SMTP-настройки отправителя | |
| [hasUserSenderWithEmail](has-user-sender-with-email.md) | Проверяет отправителя пользователя с таким адресом | |
| [canEditSender](can-edit-sender.md) | Проверяет право пользователя изменить отправителя | |
| [getPublicSmtpSenderByEmail](get-public-smtp-sender-by-email.md) | Возвращает публичного отправителя с SMTP по адресу | |
| [hasUserAvailableSmtpSenderByEmail](has-user-available-smtp-sender-by-email.md) | Проверяет доступного пользователю SMTP-отправителя по адресу | |
| [checkSenderNameCharacters](check-sender-name-characters.md) | Проверяет имя отправителя на недопустимые символы | |

## Запись отправителя {#zapis-otpravitelya}

Запись отправителя хранит ORM-класс `Bitrix\Main\Mail\Internal\SenderTable`. Через него класс `Sender` читает и меняет данные, прямые запросы к базе данных в классе не используются.

| Поле | Тип | Описание |
| --- | --- | --- |
| `ID` | `int` | Идентификатор записи, создается автоматически |
| `EMAIL` | `string` | Адрес отправителя, обязательное поле. При сохранении адрес приводится к нижнему регистру и обрезается от пробелов |
| `NAME` | `string` | Имя отправителя. Пустая строка означает, что в письме используется имя владельца |
| `USER_ID` | `int` | Идентификатор владельца записи |
| `IS_CONFIRMED` | `bool` | Признак подтверждения отправителя. По умолчанию `0` |
| `IS_PUBLIC` | `bool` | Признак публичного отправителя, доступного другим пользователям. По умолчанию `0` |
| `OPTIONS` | `array` | Настройки записи с ключами `useSenderName`, `smtp`, `confirm_code`, `confirm_time`, `smtpGeneration`, `__replaces`. Пароль SMTP-сервера хранится в зашифрованном виде |
| `PARENT_MODULE_ID` | `string` | Модуль связанного объекта, по умолчанию `main`. Для отправителя почтового ящика содержит `mail` |
| `PARENT_ID` | `int` | Идентификатор связанного объекта, например почтового ящика |

Настройки `OPTIONS['smtp']` описывают подключение к SMTP-серверу и содержат ключи `server`, `port`, `login`, `password`, `protocol`, `isOauth`, `limit`. Если протокол не задан, при чтении записи его определяют по порту. Порт `465` дает `smtps`, порт `587` дает `smtp`.

## Константы

| Константа | Значение | Назначение |
| --- | --- | --- |
| `MAIN_SENDER_SMTP_LIMIT_DECREASE` | `MainSenderSmtpLimitDecrease` | Имя события о снижении лимита писем. Событие отправляет [setEmailLimit](set-email-limit.md) с параметром `EMAIL` |
| `ON_MAIL_SENDER_LIST_BUILD` | `OnMailSenderListBuild` | Имя события сборки списка отправителей с подписями. Событие отправляет [prepareUserMailboxesWithSignatures](prepare-user-mailboxes-with-signatures.md) |
| `ADDRESS_MISMATCH_ERROR` | `MAIL_SENDER_ADDRESS_MISMATCH` | Код ошибки, которой [applyCustomSmtp](apply-custom-smtp.md) отклоняет письмо. Адрес в заголовке `From` не совпадает с адресом выбранного отправителя |
| `SENDER_UNAVAILABLE_ERROR` | `MAIL_SENDER_UNAVAILABLE` | Код ошибки о недоступном отправителе. Его возвращают модули `crm` и `mail`, когда отправитель письма больше не пригоден |
| `IDENTITY_ADDRESS_FALLBACK_OPTION` | `sender_identity_address_fallback` | Имя опции модуля `main`. Пока значение опции не `N`, идентичность без пригодной записи сохраняет выбор отправителя по адресу письма. Модуль `mail` выставляет `N`, когда записи его ящиков привязаны к ним |

## События

| Событие | Когда срабатывает |
| --- | --- |
| `OnMailSenderListBuild` | При сборе подписей для списка отправителей. Обработчики получают `userId` и список `senders`, возвращают подписи и выбор по отправителям |
| `MainSenderSmtpLimitDecrease` | При снижении лимита адреса через [setEmailLimit](set-email-limit.md) с третьим параметром `false`. Обработчик получает `EMAIL` |

## Особенности

Класс кеширует выбор отправителя, его SMTP-настройки и лимит. Кеш в `CPHPCache` живет между запросами, а часть данных дополнительно кешируется в статических свойствах на время запроса.

Настройки SMTP-сервера одной записи кешируются на 30 дней. Выбор по идентичности хранится 60 секунд, выбор по адресу письма — 300 секунд, лимит отправителя и адреса — один час. Оповещение о неоднозначном выборе по адресу записывается в журнал событий не чаще одного раза в сутки.

Кеш сбрасывают сами методы записи ORM-класса `SenderTable`. После добавления, изменения и удаления записи они вызывают [clearSenderCache](clear-sender-cache.md) и [clearIdentitySenderCache](clear-identity-sender-cache.md). Поэтому записи, сделанные через ORM-класс, не оставляют устаревший кеш. Методы [clearCustomSmtpCache](clear-custom-smtp-cache.md) и [clearSenderCache](clear-sender-cache.md) нужны, когда данные меняют в обход класса.

## Смотрите также

- [Mail::sendResult](../mail/send-result.md)
- [Context::setSendingError](../context/set-sending-error.md)
- [Context](../context/index.md)
- [Настройка почтовой системы](../../../../cms-basics/mail.md)
