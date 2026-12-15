---
title: Grid\Settings — настройки объекта грида
description: Класс Bitrix\Main\Grid\Settings хранит идентификатор грида и режим вывода — HTML или Excel. Конструктор Grid принимает этот объект.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\Grid`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Класс `Settings` хранит идентификатор грида и режим вывода. Создайте объект настроек и передайте его в конструктор своего наследника [Grid](../grid/index.md).

Тот же объект передайте провайдерам и сборщикам, если им нужен идентификатор или режим. Конструкторы [провайдера колонок](../column/data-provider/index.md), [сборщика колонок](../row/field-assembler/index.md), провайдеров действий строк и панели принимают его. Внутри этих классов защищенный метод `getSettings` возвращает настройки.

Не путайте классы с похожими именами:

- `Bitrix\Main\Grid\Settings` — параметры, которые задает код,
- [Bitrix\Main\Grid\Options](../options/index.md) — колонки, сортировка и размер страницы, которые выбрал пользователь,
- `Bitrix\Main\Filter\Settings` — настройки [фильтра](../../filter/filter/index.md).

## Методы класса

| Метод | Описание | С версии |
| --- | --- | --- |
| [__construct](construct.md) | Создает настройки с идентификатором и режимом вывода | |
| [getID](get-id.md) | Возвращает идентификатор грида | |
| [setMode](set-mode.md) | Задает режим вывода | |
| [isHtmlMode](is-html-mode.md) | Проверяет, включен ли режим HTML | |
| [isExcelMode](is-excel-mode.md) | Проверяет, включен ли режим Excel | |

## Константы

| Константа | Значение | Описание |
| --- | --- | --- |
| `MODE_HTML` | `html` | Грид выводит данные на страницу. Режим по умолчанию |
| `MODE_EXCEL` | `excel` | Грид выводит данные в файл Excel |

Режим сам не меняет вывод. Провайдеры и сборщики проверяют его и выбирают колонки и вид значений.

## Наследование

Чтобы передать в провайдеры и сборщики свои параметры, создайте наследника `Settings`. В конструкторе наследника вызовите родительский конструктор. Например, так устроены классы `Bitrix\Iblock\Grid\Entity\IblockSettings` и `Bitrix\Intranet\User\Grid\Settings\UserSettings`.

## Примеры

**Пример.** Наследник добавляет к настройкам признак, который разрешает редактирование:

```php
<?php
use Bitrix\Main\Grid\Settings;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

final class DemoUnitSettings extends Settings
{
    private bool $canEdit;

    public function __construct(array $params)
    {
        parent::__construct($params);

        $this->canEdit = (bool)($params['CAN_EDIT'] ?? false);
    }

    public function canEdit(): bool
    {
        return $this->canEdit;
    }
}

$settings = new DemoUnitSettings([
    'ID' => 'demo_units_grid',
    'CAN_EDIT' => true,
]);

echo $settings->getID() . PHP_EOL;
var_dump($settings->canEdit(), $settings->isHtmlMode());
```

Код выведет `demo_units_grid`, `bool(true)` и `bool(true)`.

## Смотрите также

- [Grid\Grid](../grid/index.md)
- [Grid\Options](../options/index.md)
- [Грид main.ui.grid](../../../../ui/main-ui-grid.md)
