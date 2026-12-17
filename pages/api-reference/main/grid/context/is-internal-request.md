---
title: Проверить запрос от грида Context::isInternalRequest
description: Метод Grid\Context::isInternalRequest проверяет, что текущий запрос — AJAX-запрос грида main.ui.grid с параметрами internal и grid_id.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Context::isInternalRequest` проверяет, что текущий запрос отправил грид `main.ui.grid`. Грид добавляет к каждому AJAX-запросу параметры `internal=true` и `grid_id`. По результату метода код страницы решает, вернуть всю страницу или только данные для грида.

Сигнатура метода в классе `Bitrix\Main\Grid\Context`:

```php
public static function isInternalRequest()
```

## Возвращаемое значение

Метод возвращает `true`, если в параметрах GET или POST текущего запроса есть непустые `internal` и `grid_id`. Иначе метод возвращает `false`.

## Особенности

- Метод сравнивает `internal` с `true` нестрого. Подходит любое непустое значение, кроме `0`, в том числе строка `false`.
- Метод не сравнивает `grid_id` с идентификатором грида на странице. Если на странице несколько гридов, сравните параметр `grid_id` с идентификатором своего грида.
- Метод не проверяет идентификатор сессии. Перед тем как менять данные по запросу грида, проверьте идентификатор сессии функцией `check_bitrix_sessid`.
- Компонент `main.ui.grid` вызывает этот метод сам. По результату метода шаблон компонента решает, выводить ли скрипт обновления таблицы.

## Примеры

**Пример.** Код определяет, что запрос отправил грид `demo_units_grid`. Чтобы показать результат из консоли, пример добавляет в запрос параметры грида:

```php
<?php
use Bitrix\Main\Application;
use Bitrix\Main\Grid\Context;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$gridId = 'demo_units_grid';
$request = Application::getInstance()->getContext()->getRequest();

// из консоли запрос пустой, поэтому пример добавляет параметры грида
$request->modifyByQueryString('internal=true&grid_id=' . $gridId);

if (Context::isInternalRequest() && $request->get('grid_id') === $gridId)
{
    echo 'Request from grid ' . $gridId;
}
else
{
    echo 'Regular request';
}
```

Код выведет `Request from grid demo_units_grid`.

## Смотрите также

- [Context::isShowpageRequest](is-showpage-request.md)
- [Context::isValidateRequest](is-validate-request.md)
