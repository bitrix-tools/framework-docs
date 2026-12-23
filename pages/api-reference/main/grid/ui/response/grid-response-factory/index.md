---
title: Grid\UI\Response\GridResponseFactory — фабрика ответов грида
description: Класс Bitrix\Main\Grid\UI\Response\GridResponseFactory создает ответ грида UI\GridResponse из результата действия — ошибки становятся сообщениями, данные — данными ответа.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\Grid\UI\Response`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Класс `GridResponseFactory` создает [ответ грида](../../../grid-response/index.md) из объекта [Result](../../../../result/index.md), который вернуло действие грида, панели или строки. Фабрика возвращает объект класса `Bitrix\Main\Grid\UI\GridResponse`. Фабрика превращает тексты ошибок в сообщения с типом `MessageType::ERROR`, а данные результата — в данные ответа.

Ядро создает ответы этой фабрикой в трех местах:

- конструктор [Grid](../../../grid/index.md) записывает фабрику в защищенное свойство `gridResponseFactory`, и защищенный метод `processGridActionsRequest` создает этой фабрикой ответ на действие грида,
- метод [Panel::processRequest](../../../panel/panel/process-request.md) создает новую фабрику для ответа на действие панели,
- метод [Rows::processRequest](../../../row/rows/process-request.md) создает новую фабрику для ответа на действие строки.

Вызывайте фабрику сами, если обрабатываете действие вне объекта `Grid` и результат нужно отправить в формате, который ждет компонент `main.ui.grid`.

## Методы класса {#methods}

| Метод | Описание | С версии |
| --- | --- | --- |
| [createFromResult](create-from-result.md) | Создает ответ грида из результата действия | |

## Как заменить фабрику {#extend}

Класс не финальный. Наследник [Grid](../../../grid/index.md) может записать свою фабрику в свойство `gridResponseFactory` в конструкторе, после вызова родительского конструктора. Своя фабрика меняет только ответы на действия самого грида. Панель и строки создают ответы стандартной фабрикой.

Метод `createFromResult` наследника должен возвращать объект класса [UI\GridResponse](../../grid-response/index.md) или его наследника — этого требует тип результата в сигнатуре.

## Примеры

**Пример.** Код создает ответ из результата действия с ошибкой и проверяет, есть ли что отправить:

```php
<?php
use Bitrix\Main\Error;
use Bitrix\Main\Grid\UI\Response\GridResponseFactory;
use Bitrix\Main\Result;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$result = new Result();
$result->addError(new Error('Unit 5 is locked'));

$response = (new GridResponseFactory())->createFromResult($result);

var_dump($response->isSendable());
```

Код выведет `bool(true)`.

## Смотрите также

- [Grid\GridResponse](../../../grid-response/index.md)
- [GridRequestFactory](../../request/grid-request-factory/index.md)
- [Grid::processRequest](../../../grid/process-request.md)
