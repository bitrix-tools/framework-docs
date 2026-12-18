---
title: Обработать запрос к действию строки Rows::processRequest
description: Метод Grid\Row\Rows::processRequest находит действие строки грида по запросу, выполняет его и возвращает ответ или null.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Rows::processRequest` выполняет действие строки из запроса. Метод проверяет CSRF-токен, находит действие по идентификатору и вызывает его метод [processRequest](../action/action/process-request.md).

Обычно объект [Grid](../../grid/index.md) сам вызывает этот метод, когда обрабатывает запрос страницы, и отправляет ответ клиенту.

Сигнатура метода в классе `Bitrix\Main\Grid\Row\Rows`:

```php
public function processRequest(GridRequest $request): ?GridResponse
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| request\* | [Bitrix\Main\Grid\GridRequest](../../grid-request/index.md) | Задает запрос к гриду. Класс `Bitrix\Main\Grid\UI\GridRequest` реализует этот интерфейс для компонента `main.ui.grid` |

## Возвращаемое значение

Метод возвращает объект `Bitrix\Main\Grid\UI\GridResponse`, если действие вернуло `Result`. В ответ попадают тексты ошибок и данные из `Result`. Если `Result` не содержит ни ошибок, ни данных, метод `isSendable` ответа возвращает `false`.

Метод возвращает `null` в остальных случаях:

- в текущем запросе нет правильного CSRF-токена,
- в запросе нет идентификатора действия,
- в коллекции нет действия с таким идентификатором,
- действие вернуло `null`.

## Особенности

- Метод ищет токен в текущем запросе приложения — в параметре `sessid` или заголовке `X-Bitrix-Csrf-Token`. Для этой проверки метод не использует объект `request`.
- Класс `UI\GridRequest` берет идентификатор действия из параметра POST `action_button_<идентификатор грида>`. Идентификатор грида класс читает из параметра запроса `grid_id`.
- Метод не сверяет идентификатор грида из запроса со своим гридом. Если на странице несколько гридов, задавайте их действиям разные идентификаторы.
- Метод не проверяет права пользователя. Проверяйте их в методе `processRequest` своего действия.

## Примеры

**Пример.** Код имитирует запрос к действию строки без параметра `id`. Действие возвращает ошибку, и метод создает ответ:

```php
<?php
use Bitrix\Main\Context;
use Bitrix\Main\Error;
use Bitrix\Main\Grid\Row\Action\Action;
use Bitrix\Main\Grid\Row\Action\DataProvider;
use Bitrix\Main\Grid\Row\Assembler\EmptyRowAssembler;
use Bitrix\Main\Grid\Row\Rows;
use Bitrix\Main\Grid\UI\GridRequest;
use Bitrix\Main\HttpRequest;
use Bitrix\Main\Result;
use Bitrix\Main\Server;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

final class DemoArchiveUnitAction implements Action
{
    public static function getId(): ?string
    {
        return 'demo_archive_unit';
    }

    public function processRequest(HttpRequest $request): ?Result
    {
        $result = new Result();

        if ((int)$request->getPost('id') <= 0)
        {
            $result->addError(new Error('Row id is required'));
        }

        return $result;
    }

    public function getControl(array $rawFields): ?array
    {
        return ['TEXT' => 'Archive'];
    }
}

final class DemoUnitActionsProvider extends DataProvider
{
    public function prepareActions(): array
    {
        return [new DemoArchiveUnitAction()];
    }
}

// добавляем токен в текущий запрос
Context::getCurrent()->getRequest()->modifyByQueryString('sessid=' . bitrix_sessid());

$post = [
    'grid_id' => 'demo_units_grid',
    'action_button_demo_units_grid' => 'demo_archive_unit',
];
$request = new HttpRequest(new Server(['REQUEST_METHOD' => 'POST']), [], $post, [], []);

$rows = new Rows(
    new EmptyRowAssembler([]),
    new DemoUnitActionsProvider()
);
$response = $rows->processRequest(new GridRequest($request));

var_dump($response?->isSendable());
```

Код выведет `bool(true)`, потому что ответ содержит сообщение об ошибке.

## Смотрите также

- [Action::processRequest](../action/action/process-request.md)
- [Rows::getActions](get-actions.md)
- [Грид main.ui.grid](../../../../../ui/main-ui-grid.md)
