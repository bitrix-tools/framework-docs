---
title: Задать эпилог темы EventMessageThemeCompiler::setThemeEpilog
description: Метод EventMessageThemeCompiler::setThemeEpilog записывает эпилог темы оформления. Эпилог выполняется последним и образует конец письма.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `EventMessageThemeCompiler::setThemeEpilog` записывает эпилог темы оформления — PHP-код ее подвала. Эпилог выполняет [execute](execute.md) и ставит его в конец письма.

Сигнатура метода в классе `Bitrix\Main\Mail\EventMessageThemeCompiler`:

```php
public function setThemeEpilog($themeEpilog)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| themeEpilog\* | `mixed` | PHP-код эпилога темы |

## Возвращаемое значение

Метод не возвращает значение.

## Особенности

Метод только записывает строку. Код эпилога выполняется при вызове [execute](execute.md) после тела письма и после пролога.

Конструктор задает эпилог сам, если у шаблона сайта есть файлы `header.php` и `footer.php`.

## Примеры

**Пример.** Код задает эпилог и собирает письмо:

```php
<?php
use Bitrix\Main\Mail\EventMessageThemeCompiler;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$compiler = new EventMessageThemeCompiler(null, '<p>Тело письма</p>', false);
$compiler->setThemeEpilog('<footer>Подвал письма</footer>');
$compiler->execute();

echo $compiler->getResult() . PHP_EOL;
```

Код выведет:

```text
<p>Тело письма</p><footer>Подвал письма</footer>
```

## Смотрите также

- [EventMessageThemeCompiler::getThemeEpilog](get-theme-epilog.md)
- [EventMessageThemeCompiler::setThemeProlog](set-theme-prolog.md)
- [EventMessageThemeCompiler::execute](execute.md)
