---
title: Проверить режим Excel Settings::isExcelMode
description: Метод Grid\Settings::isExcelMode проверяет, выводит ли грид данные в режиме Excel.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Settings::isExcelMode` проверяет, включен ли режим Excel. Используйте его в провайдере колонок или сборщике колонок, чтобы вывести в файл простой текст вместо ссылок и кнопок.

Сигнатура метода в классе `Bitrix\Main\Grid\Settings`:

```php
public function isExcelMode(): bool
```

## Возвращаемое значение

Метод возвращает `true`, если режим равен `Settings::MODE_EXCEL`, иначе — `false`.

## Примеры

**Пример.** Код готовит значение ячейки — ссылку для страницы или текст для файла Excel:

```php
<?php
use Bitrix\Main\Grid\Settings;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$settings = new Settings([
    'ID' => 'demo_units_grid',
    'MODE' => Settings::MODE_EXCEL,
]);

$title = 'North';
$value =
    $settings->isExcelMode()
        ? $title
        : '<a href="/units/1/">' . htmlspecialcharsbx($title) . '</a>'
;

echo $value;
```

Код выведет `North`.

## Смотрите также

- [Settings::isHtmlMode](is-html-mode.md)
- [Settings::setMode](set-mode.md)
- [Grid\Column\DataProvider](../column/data-provider/index.md)
- [Grid\Row\FieldAssembler](../row/field-assembler/index.md)
