---
title: Создать отправителя и отправить код подтверждения Sender::add
description: Метод Sender::add создает запись отправителя. Без подтверждения он генерирует код и отправляет письмо с кодом на адрес отправителя.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Sender::add` создает запись отправителя и возвращает ее идентификатор. Если адрес не подтвержден, метод генерирует код подтверждения и сразу отправляет письмо с кодом на адрес отправителя.

Сигнатура метода в классе `Bitrix\Main\Mail\Sender`:

```php
array public static
\Bitrix\Main\Mail\Sender::add(
    array $fields,
    ?string &$writtenGeneration = null
);
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| fields\* | `array` | Поля записи. Обязательно поле `EMAIL`. Остальные поля и настройки описаны в разделе [Запись отправителя](index.md#запись-отправителя) |
| writtenGeneration | `string` | Поколение записанной SMTP-конфигурации. Метод заполняет параметр, когда запись сохранена и содержит SMTP-настройки. Иначе значение равно `null` |

## Возвращаемое значение

Метод возвращает массив. При успехе в нем два ключа.

#|
|| Ключ | Описание ||
|| senderId<br>`int` | Идентификатор созданной записи. `0`, если запись не сохранилась ||
|| confirmed<br>`bool` | `true`, если отправитель подтвержден сразу, `false`, если письмо с кодом отправлено ||
|#

При ошибке метод возвращает массив с ключом `error` для одиночной ошибки проверки SMTP или с ключом `errors` с коллекцией ошибок. Ошибки имени отправителя приходят в ключе `errors`, ошибки проверки права и SMTP — в ключах `error` и `errors` вместе.

## Особенности

Без ключа `IS_CONFIRMED` метод записывает в `OPTIONS` код подтверждения `confirm_code` и время `confirm_time`, затем отправляет почтовое событие `MAIN_MAIL_CONFIRM_CODE` на адрес отправителя. Адрес отправителя подставляется и в `DEFAULT_EMAIL_FROM`, и в `EMAIL_TO`.

Если в `OPTIONS` передан ключ `useSenderName`, метод управляет именем. Со значением `true` и пустым именем он подставляет имя владельца из `USER_ID`. Со значением `false` он очищает имя.

Когда запись подтверждена и в `OPTIONS['__replaces']` передан идентификатор, метод удаляет эту замененную запись.

## Примеры

**Пример.** Метод создает подтвержденного отправителя и выводит результат:

```php
<?php
use Bitrix\Main\Mail\Sender;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$senderId = 0;
try
{
    $result = Sender::add([
        'EMAIL' => 'demo@example.ru',
        'NAME' => 'Demo Sender',
        'IS_CONFIRMED' => true,
    ]);

    $senderId = (int)$result['senderId'];

    echo json_encode([
        'created' => $senderId > 0,
        'confirmed' => $result['confirmed'],
    ]);
}
finally
{
    if ($senderId > 0)
    {
        Sender::delete([$senderId]);
    }
}
```

Код выведет `{"created":true,"confirmed":true}`.

## Смотрите также

- [Sender::confirm](confirm.md)
- [Sender::checkEmail](check-email.md)
- [Sender::delete](delete.md)
