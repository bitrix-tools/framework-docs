---
title: Собрать пункт меню строки BaseAction::getControl
description: Метод Grid\Row\Action\BaseAction::getControl собирает пункт контекстного меню строки грида из подписи и свойств действия.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `BaseAction::getControl` возвращает пункт контекстного меню строки. Метод берет подпись пункта из защищенного метода `getText` наследника, а остальные ключи — из свойств объекта.

Сигнатура метода в классе `Bitrix\Main\Grid\Row\Action\BaseAction`:

```php
public function getControl(array $rawFields): ?array
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| rawFields\* | `array` | Задает исходные данные строки. Базовый метод их не использует. Наследник может прочитать их в переопределенном методе |

## Возвращаемое значение

Метод возвращает массив с описанием пункта меню. Базовый метод не возвращает `null`.

| Ключ | Тип | Описание |
| --- | --- | --- |
| `TEXT` | `string` | Содержит подпись из метода `getText`. Ключ есть всегда |
| `DEFAULT` | `bool` | Содержит значение свойства `$default` |
| `ICONCLASS` | `string` | Содержит CSS-класс из свойства `$className` |
| `TITLE` | `string` | Содержит подсказку из свойства `$title` |
| `HREF` | `string` | Содержит адрес из свойства `$href` |
| `ONCLICK` | `string` | Содержит JS-код из свойства `$onclick` |

Остальные ключи есть в массиве, только если соответствующее свойство задано и не равно `null`.

## Особенности

- Чтобы скрыть пункт для части строк, переопределите метод и верните `null`. Провайдер действий пропускает такой пункт.
- Чтобы пункт зависел от строки, задайте свойства в переопределенном методе и затем вызовите `parent::getControl`.
- Компонент `main.ui.grid` переводит ключ `DEFAULT` в `default`. При этом компонент назначает действие по двойному клику, только если в исходном пункте есть ключ `default` в нижнем регистре. Поэтому свойство `$default` не назначает действие по двойному клику на строке. Чтобы задать такое действие, переопределите метод и добавьте в результат ключи в нижнем регистре — `default` со значением `true` и `onclick` или `href`.
- Компонент берет подсказку строки о двойном клике из ключа `text` в нижнем регистре. Если ключа нет, подпись в подсказке будет пустой. Если в пункте есть и `href`, и `onclick`, по двойному клику сработает `href`.

## Примеры

**Пример.** Действие удаления показывает пункт только для строк, которые можно удалять. При выборе пункта выполняется JS-код из свойства `$onclick`:

```php
<?php
use Bitrix\Main\Grid\Row\Action\BaseAction;
use Bitrix\Main\HttpRequest;
use Bitrix\Main\Result;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

final class DemoDeleteUnitAction extends BaseAction
{
    public static function getId(): ?string
    {
        return 'demo_delete_unit';
    }

    public function processRequest(HttpRequest $request): ?Result
    {
        return null;
    }

    protected function getText(): string
    {
        return 'Delete';
    }

    public function getControl(array $rawFields): ?array
    {
        if (($rawFields['LOCKED'] ?? 'N') === 'Y')
        {
            return null;
        }

        $this->title = 'Delete unit ' . (int)$rawFields['ID'];
        $this->onclick = 'demoDeleteUnit(' . (int)$rawFields['ID'] . ');';

        return parent::getControl($rawFields);
    }
}

$action = new DemoDeleteUnitAction();

print_r($action->getControl(['ID' => 5, 'LOCKED' => 'N']));
var_dump($action->getControl(['ID' => 7, 'LOCKED' => 'Y']));
```

Код выведет массив с ключами `TEXT` — `Delete`, `TITLE` — `Delete unit 5` и `ONCLICK` — `demoDeleteUnit(5);`, затем `NULL`.

## Смотрите также

- [Action::getControl](../action/get-control.md)
- [DataProvider::prepareControls](../data-provider/prepare-controls.md)
