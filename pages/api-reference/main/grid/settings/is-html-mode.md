---
title: Проверить режим HTML Settings::isHtmlMode
description: Метод Grid\Settings::isHtmlMode проверяет, выводит ли грид данные в режиме HTML.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Settings::isHtmlMode` проверяет, включен ли режим HTML. Используйте его в провайдере колонок или сборщике колонок, чтобы добавить то, что нужно только на странице, — ссылки, кнопки, превью.

Сигнатура метода в классе `Bitrix\Main\Grid\Settings`:

```php
public function isHtmlMode(): bool
```

## Возвращаемое значение

Метод возвращает `true`, если режим равен `Settings::MODE_HTML`, иначе — `false`. Этот режим действует по умолчанию.

## Примеры

**Пример.** Код добавляет колонку с превью только для вывода на страницу:

```php
<?php
use Bitrix\Main\Grid\Settings;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$settings = new Settings(['ID' => 'demo_units_grid']);

$columnIds = ['ID', 'TITLE'];
if ($settings->isHtmlMode())
{
    $columnIds[] = 'PREVIEW';
}

echo implode(', ', $columnIds);
```

Код выведет `ID, TITLE, PREVIEW`.

## Смотрите также

- [Settings::isExcelMode](is-excel-mode.md)
- [Settings::setMode](set-mode.md)
- [Grid\Column\DataProvider](../column/data-provider/index.md)
- [Grid\Row\FieldAssembler](../row/field-assembler/index.md)
