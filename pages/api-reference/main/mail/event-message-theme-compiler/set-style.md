---
title: Добавить файл стилей EventMessageThemeCompiler::setStyle
description: Метод EventMessageThemeCompiler::setStyle добавляет файл стилей к письму с указанием порядка сортировки. Файлы попадают в письмо через метку showStyles.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `EventMessageThemeCompiler::setStyle` добавляет файл стилей к письму. Содержимое файла попадает в письмо там, где тема выводит метку [showStyles](show-styles.md).

Сигнатура метода в классе `Bitrix\Main\Mail\EventMessageThemeCompiler`:

```php
public function setStyle($path, $sort = false)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| path\* | `string` | Путь к файлу стилей от корня сайта, например `/local/templates/demo/template_styles.css` |
| sort | `int`, `false` | Порядок вывода файла. Меньшее значение выводится раньше. При значении `false` берется порядок текущего этапа выполнения. По умолчанию — `false` |

## Возвращаемое значение

Метод не возвращает значение.

## Особенности

Порядок по умолчанию зависит от того, где вызван метод. Для тела письма он равен `100`, для пролога темы — `50`, для эпилога — `150`. Так стили, добавленные в шапке темы, оказываются выше стилей тела.

Ключом в списке стилей служит путь, поэтому повторный вызов с тем же путем заменяет порядок, а не добавляет второй файл.

## Примеры

**Пример.** Код добавляет два файла стилей и выводит их список с порядком:

```php
<?php
use Bitrix\Main\Mail\EventMessageThemeCompiler;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$compiler = new EventMessageThemeCompiler(null, '<p>Тело письма</p>', false);

$compiler->setStyle('/local/templates/demo/template_styles.css');
$compiler->setStyle('/local/templates/demo/print.css', 200);

echo json_encode($compiler->getStyles(), JSON_UNESCAPED_SLASHES) . PHP_EOL;
```

Код выведет:

```text
{"/local/templates/demo/template_styles.css":100,"/local/templates/demo/print.css":200}
```

## Смотрите также

- [EventMessageThemeCompiler::setStyleArray](set-style-array.md)
- [EventMessageThemeCompiler::getStylesString](get-styles-string.md)
- [EventMessageThemeCompiler::showStyles](show-styles.md)
