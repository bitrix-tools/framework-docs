---
title: Получить идентификатор вложенного действия GroupChildAction::getId
description: Метод Grid\Panel\Action\Group\GroupChildAction::getId возвращает идентификатор вложенного действия — значение пункта в списке групповых действий панели грида.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `GroupChildAction::getId` возвращает идентификатор вложенного действия. Метод абстрактный и статический — наследник обязан его реализовать.

Сигнатура метода в классе `Bitrix\Main\Grid\Panel\Action\Group\GroupChildAction`:

```php
abstract public static function getId(): string;
```

## Возвращаемое значение

Метод возвращает строку с идентификатором действия.

## Особенности

- Метод [getDropdownItem](get-dropdown-item.md) записывает идентификатор в ключ `VALUE` пункта списка. Когда пользователь применяет действие, значение приходит в параметре POST `controls[group_action]`.
- Метод [GroupAction::processRequest](../../group-action/process-request.md) строго сравнивает значение из запроса с идентификатором каждого вложенного действия и вызывает первое совпавшее. Задавайте вложенным действиям одного списка разные идентификаторы.
- Не возвращайте `default`, пустую строку или `'0'`. Класс `GroupAction` сам добавляет в список первый пункт со значением `default`. Если значение пустое или равно `'0'`, метод `GroupAction::processRequest` не вызывает вложенное действие.

## Примеры

**Пример.** Код реализует вложенное действие `demo_archive` и выводит его идентификатор:

```php
<?php
use Bitrix\Main\Filter\Filter;
use Bitrix\Main\Grid\Panel\Action\Group\GroupChildAction;
use Bitrix\Main\Grid\Panel\Snippet\Onchange;
use Bitrix\Main\HttpRequest;
use Bitrix\Main\Result;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

final class DemoArchiveChildAction extends GroupChildAction
{
    public static function getId(): string
    {
        return 'demo_archive';
    }

    public function getName(): string
    {
        return 'Archive';
    }

    public function processRequest(HttpRequest $request, bool $isSelectedAllRows, ?Filter $filter): ?Result
    {
        return null;
    }

    protected function getOnchange(): Onchange
    {
        return new Onchange();
    }
}

echo DemoArchiveChildAction::getId();
```

Код выведет `demo_archive`.

## Смотрите также

- [GroupChildAction::getDropdownItem](get-dropdown-item.md)
- [GroupAction::processRequest](../../group-action/process-request.md)
