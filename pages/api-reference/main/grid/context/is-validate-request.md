---
title: Проверить запрос на проверку строк Context::isValidateRequest
description: Метод Grid\Context::isValidateRequest проверяет, что грид main.ui.grid запросил проверку отредактированных строк перед сохранением.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Context::isValidateRequest` проверяет, что грид `main.ui.grid` запросил проверку отредактированных строк. Грид отправляет такой запрос, если компоненту передали параметр `ALLOW_VALIDATE` со значением `true`. Когда пользователь нажимает «Сохранить» в режиме редактирования, грид сначала отправляет строки серверу на проверку.

Сигнатура метода в классе `Bitrix\Main\Grid\Context`:

```php
public static function isValidateRequest()
```

## Возвращаемое значение

Метод возвращает `true`, если [isInternalRequest](is-internal-request.md) возвращает `true` и параметр `grid_action` равен `validate`. Иначе метод возвращает `false`.

## Особенности

- В запросе на проверку грид передает значения полей в параметре POST `FIELDS`, как при сохранении. Формат описан в разделе [Сохранить изменения](../../../../ui/main-ui-grid.md#inline-edit-save) статьи о гриде.
- Грид ждет в ответе JSON с ключом `messages` — массивом сообщений. Формат сообщения описан в разделе [Показать результат действия](../../../../ui/main-ui-grid.md#show-messages). Если массив пуст, грид отправляет запрос на сохранение с параметром `action_button_<GRID_ID>`, равным `edit`. Если в массиве есть сообщения, грид показывает их и оставляет строки в режиме редактирования.
- Метод не проверяет идентификатор сессии и идентификатор грида. Проверьте их сами, как описано на странице [isInternalRequest](is-internal-request.md).

## Примеры

**Пример.** Код страницы проверяет название в отредактированных строках и возвращает гриду сообщения об ошибках. Чтобы показать результат из консоли, пример добавляет в запрос параметры грида и пустое название строки `5`:

```php
<?php
use Bitrix\Main\Application;
use Bitrix\Main\Grid\Context;
use Bitrix\Main\Grid\MessageType;
use Bitrix\Main\Web\Json;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$request = Application::getInstance()->getContext()->getRequest();

// из консоли запрос пустой, поэтому пример добавляет параметры грида
$request->modifyByQueryString(
    'internal=true&grid_id=demo_units_grid&grid_action=validate&FIELDS[5][TITLE]='
);

if (Context::isValidateRequest())
{
    $messages = [];
    foreach ((array)$request->get('FIELDS') as $rowId => $fields)
    {
        if (trim((string)($fields['TITLE'] ?? '')) === '')
        {
            $messages[] = [
                'TYPE' => MessageType::ERROR,
                'TEXT' => 'Row ' . (int)$rowId . ': title is required',
            ];
        }
    }

    echo Json::encode(['messages' => $messages]);
}
```

Код выведет `{"messages":[{"TYPE":"ERROR","TEXT":"Row 5: title is required"}]}`.

На странице с гридом перед выводом JSON сбросьте буфер методом `$APPLICATION->RestartBuffer()` и завершите скрипт после ответа.

## Смотрите также

- [Context::isInternalRequest](is-internal-request.md)
- [Context::isShowpageRequest](is-showpage-request.md)
