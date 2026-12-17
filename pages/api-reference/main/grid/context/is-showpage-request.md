---
title: Проверить запрос на перезагрузку таблицы Context::isShowpageRequest
description: Метод Grid\Context::isShowpageRequest проверяет, что грид main.ui.grid запросил перезагрузку таблицы, например после сохранения строк или группового действия.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Context::isShowpageRequest` проверяет, что грид `main.ui.grid` запросил перезагрузку таблицы. Грид отправляет такой запрос, когда действие не задает свое значение `grid_action`. Так бывает после сохранения отредактированных строк, после группового действия и при смене размера страницы.

Сигнатура метода в классе `Bitrix\Main\Grid\Context`:

```php
public static function isShowpageRequest()
```

## Возвращаемое значение

Метод возвращает `true`, если [isInternalRequest](is-internal-request.md) возвращает `true` и параметр `grid_action` равен `showpage`. Иначе метод возвращает `false`.

## Особенности

- Запросы сортировки и перехода по страницам приходят с другими значениями `grid_action` — `sort` и `pagination`. Для них метод возвращает `false`.
- В ответ на такой запрос грид ждет HTML страницы и берет из него обновленную таблицу.
- Если компоненту передали параметр `HANDLE_RESPONSE_ERRORS` со значением `true`, страница может вместо HTML вернуть JSON с ключом `messages`, как в ответе на [проверку строк](is-validate-request.md). Тогда грид показывает сообщения и не обновляет таблицу. Класс [ComponentParams](../component/component-params/index.md) включает этот параметр. Например, так отвечает на ошибки список административного раздела `CAdminUiList`.
- Метод не проверяет идентификатор сессии и идентификатор грида. Проверьте их сами, как описано на странице [isInternalRequest](is-internal-request.md).

## Примеры

**Пример.** Код возвращает гриду ошибку группового действия в JSON, а без ошибок продолжает вывод страницы. Чтобы показать результат из консоли, пример добавляет в запрос параметры грида:

```php
<?php
use Bitrix\Main\Application;
use Bitrix\Main\Grid\Context;
use Bitrix\Main\Grid\MessageType;
use Bitrix\Main\Web\Json;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$request = Application::getInstance()->getContext()->getRequest();

// из консоли запрос пустой, поэтому пример добавляет параметры грида
$request->modifyByQueryString('internal=true&grid_id=demo_units_grid&grid_action=showpage');

// ошибки, которые вернул обработчик группового действия
$errorMessages = [
    ['TYPE' => MessageType::ERROR, 'TEXT' => 'Unit 7 is locked'],
];

if (Context::isShowpageRequest() && !empty($errorMessages))
{
    echo Json::encode(['messages' => $errorMessages]);
}
else
{
    echo 'Render page';
}
```

Код выведет `{"messages":[{"TYPE":"ERROR","TEXT":"Unit 7 is locked"}]}`.

## Смотрите также

- [Context::isInternalRequest](is-internal-request.md)
- [Context::isValidateRequest](is-validate-request.md)
- [Grid::processRequest](../grid/process-request.md)
