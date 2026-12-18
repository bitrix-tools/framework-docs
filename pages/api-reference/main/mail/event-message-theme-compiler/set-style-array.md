---
title: Добавить список файлов стилей EventMessageThemeCompiler::setStyleArray
description: Метод EventMessageThemeCompiler::setStyleArray добавляет несколько файлов стилей одним вызовом. Каждому файлу ставится один и тот же порядок сортировки.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `EventMessageThemeCompiler::setStyleArray` добавляет несколько файлов стилей одним вызовом. Для каждого файла он вызывает [setStyle](set-style.md) с общим порядком сортировки.

Сигнатура метода в классе `Bitrix\Main\Mail\EventMessageThemeCompiler`:

```php
public function setStyleArray(array $arPaths, $sort = false)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| arPaths\* | `array` | Список путей к файлам стилей от корня сайта |
| sort | `int`, `false` | Порядок вывода для всех файлов списка. При значении `false` берется порядок текущего этапа выполнения. По умолчанию — `false` |

## Возвращаемое значение

Метод не возвращает значение.

## Особенности

Все файлы списка получают одинаковый порядок. Порядок их вывода внутри этапа зависит от порядка ключей в массиве стилей.

## Примеры

**Пример.** Код добавляет два файла стилей с общим порядком и выводит список:

```php
<?php
use Bitrix\Main\Mail\EventMessageThemeCompiler;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$compiler = new EventMessageThemeCompiler(null, '<p>Тело письма</p>', false);

$compiler->setStyleArray([
    '/local/templates/demo/template_styles.css',
    '/local/templates/demo/print.css',
], 150);

echo json_encode($compiler->getStyles(), JSON_UNESCAPED_SLASHES) . PHP_EOL;
```

Код выведет:

```text
{"/local/templates/demo/template_styles.css":150,"/local/templates/demo/print.css":150}
```

## Смотрите также

- [EventMessageThemeCompiler::setStyle](set-style.md)
- [EventMessageThemeCompiler::getStyles](get-styles.md)
