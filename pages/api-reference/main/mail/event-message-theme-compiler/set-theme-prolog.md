---
title: Задать пролог темы EventMessageThemeCompiler::setThemeProlog
description: Метод EventMessageThemeCompiler::setThemeProlog записывает пролог темы оформления. Пролог выполняется первым и образует начало письма.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `EventMessageThemeCompiler::setThemeProlog` записывает пролог темы оформления — PHP-код ее шапки. Пролог выполняет [execute](execute.md) и ставит его в начало письма.

Сигнатура метода в классе `Bitrix\Main\Mail\EventMessageThemeCompiler`:

```php
public function setThemeProlog($themeProlog)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| themeProlog\* | `mixed` | PHP-код пролога темы |

## Возвращаемое значение

Метод не возвращает значение.

## Особенности

Метод только записывает строку. Код пролога выполняется при вызове [execute](execute.md) после тела письма.

Пока пролог задан, HTML-письмо не получает автоматическую вставку стилей в начало тела. Стили в этом случае выводит сам пролог методом [showStyles](show-styles.md).

Конструктор задает пролог сам, если у шаблона сайта есть файлы `header.php` и `footer.php`.

## Примеры

**Пример.** Код задает пролог и собирает письмо:

```php
<?php
use Bitrix\Main\Mail\EventMessageThemeCompiler;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$compiler = new EventMessageThemeCompiler(null, '<p>Тело письма</p>', false);
$compiler->setThemeProlog('<header>Шапка письма</header>');
$compiler->execute();

echo $compiler->getResult() . PHP_EOL;
```

Код выведет:

```text
<header>Шапка письма</header><p>Тело письма</p>
```

## Смотрите также

- [EventMessageThemeCompiler::getThemeProlog](get-theme-prolog.md)
- [EventMessageThemeCompiler::setThemeEpilog](set-theme-epilog.md)
- [EventMessageThemeCompiler::execute](execute.md)
