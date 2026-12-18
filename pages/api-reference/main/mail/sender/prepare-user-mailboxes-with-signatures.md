---
title: Получить отправителей с подписями Sender::prepareUserMailboxesWithSignatures
description: Метод Sender::prepareUserMailboxesWithSignatures возвращает доступных пользователю отправителей и подписи, которые для них собрало событие OnMailSenderListBuild.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Sender::prepareUserMailboxesWithSignatures` возвращает адреса, от имени которых пользователь может отправлять письма, и подписи для этих адресов. Подписи собирает событие `OnMailSenderListBuild`, его имя хранит константа `ON_MAIL_SENDER_LIST_BUILD`.

Сигнатура метода в классе `Bitrix\Main\Mail\Sender`:

```php
array public static
\Bitrix\Main\Mail\Sender::prepareUserMailboxesWithSignatures(
    ?int $userId = null
);
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| userId | `int` | Идентификатор пользователя. Если не передан, метод берет текущего авторизованного пользователя |

## Возвращаемое значение

Метод возвращает массив с тремя ключами.

#|
|| Ключ | Описание ||
|| senders<br>`array` | Список отправителей, тот же, что возвращает [prepareUserMailboxes](prepare-user-mailboxes.md) ||
|| signatures<br>`array` | Список подписей. Каждая подпись содержит `id` и `signature`, а также другие ключи, которые вернул обработчик события ||
|| signaturesBySender<br>`array` | Подписи по отправителям. Ключ — значение `formated` отправителя, значение — массив с ключами `availableSignatureIds` и `selectedSignatureId` ||
|#

## Особенности

Событие метод отправляет, только когда у пользователя есть хотя бы один отправитель. Без отправителей и без пользователя метод возвращает пустые списки и событие не отправляет.

Результат кешируется на время запроса по идентификатору пользователя. Подпись, выбранную в том же запросе, метод не увидит. Сохранение выбора и чтение подписей выполняются разными запросами.

Ответы обработчиков метод объединяет. Подпись с повторяющимся `id` попадает в результат один раз, списки `availableSignatureIds` объединяются, `selectedSignatureId` берет первый обработчик, который его задал. Отправителей, которых нет среди отправителей события, метод отбрасывает.

Исключение внутри обработчика метод перехватывает, списки подписей в этом случае остаются пустыми.

## Примеры

**Пример.** Обработчик добавляет отправителям подпись, и метод возвращает ее вместе со списком:

```php
<?php
use Bitrix\Main\Event;
use Bitrix\Main\EventManager;
use Bitrix\Main\EventResult;
use Bitrix\Main\Mail\Sender;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$senderId = 0;
try
{
    $result = Sender::add([
        'EMAIL' => 'demo@example.ru',
        'NAME' => 'Demo Sender',
        'USER_ID' => 1,
        'IS_CONFIRMED' => true,
        'OPTIONS' => [
            'smtp' => [
                'server' => 'smtp.example.ru',
                'port' => 25,
                'protocol' => 'smtp',
                'login' => 'demo@example.ru',
                'password' => 'demo-password',
            ],
        ],
    ]);
    $senderId = (int)$result['senderId'];

    EventManager::getInstance()->addEventHandler(
        'main',
        Sender::ON_MAIL_SENDER_LIST_BUILD,
        function (Event $event): EventResult
        {
            $senderSignatures = [];
            foreach ($event->getParameter('senders') as $sender)
            {
                $senderSignatures[$sender['key']] = [
                    'availableSignatureIds' => [9001],
                    'selectedSignatureId' => 9001,
                ];
            }

            return new EventResult(EventResult::SUCCESS, [
                'signatures' => [
                    ['id' => 9001, 'signature' => 'Demo signature'],
                ],
                'senders' => $senderSignatures,
            ]);
        }
    );

    $mailboxes = Sender::prepareUserMailboxesWithSignatures(1);

    echo count($mailboxes['signatures']), ' ', count($mailboxes['signaturesBySender']);
}
finally
{
    if ($senderId > 0)
    {
        Sender::delete([$senderId]);
    }
}
```

Код выведет `1 1`.

## Смотрите также

- [Sender::prepareUserMailboxes](prepare-user-mailboxes.md)
- [Получить отправителей с подписями](../../../../cms-basics/mail.md#senders-with-signatures)
