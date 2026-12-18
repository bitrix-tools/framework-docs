---
title: Получить подпись вложенного действия GroupChildAction::getName
description: Метод Grid\Panel\Action\Group\GroupChildAction::getName возвращает подпись пункта в выпадающем списке групповых действий панели грида.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `GroupChildAction::getName` возвращает подпись вложенного действия, которую пользователь видит в выпадающем списке групповых действий. Метод абстрактный — наследник обязан его реализовать.

Сигнатура метода в классе `Bitrix\Main\Grid\Panel\Action\Group\GroupChildAction`:

```php
abstract public function getName(): string;
```

## Возвращаемое значение

Метод возвращает строку с подписью пункта. Метод [getDropdownItem](get-dropdown-item.md) записывает ее в ключ `NAME` пункта списка.

## Особенности

Сигнатура метода объявляет возвращаемый тип `string`. Если метод `Loc::getMessage` не находит фразу, он возвращает `null`, и PHP выбрасывает `TypeError`. Приводите результат к строке — `(string)Loc::getMessage(...)`.

## Примеры

**Пример.** Действие берет подпись из языкового файла. В языковом файле нет фразы `DEMO_UNIT_ARCHIVE`, поэтому код выводит пустую строку в скобках:

```php
<?php
use Bitrix\Main\Filter\Filter;
use Bitrix\Main\Grid\Panel\Action\Group\GroupChildAction;
use Bitrix\Main\Grid\Panel\Snippet\Onchange;
use Bitrix\Main\HttpRequest;
use Bitrix\Main\Localization\Loc;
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
        return (string)Loc::getMessage('DEMO_UNIT_ARCHIVE');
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

echo '[' . (new DemoArchiveChildAction())->getName() . ']';
```

Код выведет `[]`.

В своем модуле подключите языковой файл, например вызовом `Loc::loadMessages(__FILE__)`. Тогда метод вернет подпись на языке пользователя.

## Смотрите также

- [GroupChildAction::getDropdownItem](get-dropdown-item.md)
- [GroupChildAction::getId](get-id.md)
