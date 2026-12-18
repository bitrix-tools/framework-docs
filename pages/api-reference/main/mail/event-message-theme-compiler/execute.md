---
title: Выполнить тему и тело письма EventMessageThemeCompiler::execute
description: Метод EventMessageThemeCompiler::execute выполняет тело письма, пролог и эпилог темы, собирает результат и подставляет стили. Результат читается методом getResult.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `EventMessageThemeCompiler::execute` выполняет тело письма и тему оформления, затем собирает результат в строку. Готовую строку возвращает [getResult](get-result.md).

Сигнатура метода в классе `Bitrix\Main\Mail\EventMessageThemeCompiler`:

```php
public function execute()
```

## Возвращаемое значение

Метод не возвращает значение. Результат он записывает в свойство объекта.

## Особенности

Сначала метод выполняет тело письма, затем пролог темы, затем эпилог. Результат склеивается в обратном порядке, пролог, тело и эпилог.

Для HTML-письма без пролога в начало тела добавляется вызов [showStyles](show-styles.md). В текстовом письме и в письме с прологом такой вставки нет.

Каждая часть выполняется отдельно с переменной `$arParams` из [setParams](set-params.md). Порядок текущего этапа меняется перед каждой частью, поэтому стили из шапки темы оказываются выше стилей тела.

После сборки метод заменяет метки стилей их содержимым. Пролог и эпилог метод не перезагружает, их загружает конструктор.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `\Exception` | Код тела письма, пролога или эпилога бросил исключение. Метод записывает его в журнал и пробрасывает дальше |

## Примеры

**Пример.** Код собирает письмо из пролога, тела и эпилога:

```php
<?php
use Bitrix\Main\Mail\EventMessageThemeCompiler;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$compiler = new EventMessageThemeCompiler(null, '<p>Заказ №<?=$arParams["ORDER_ID"]?></p>', true);
$compiler->setThemeProlog('<header>Шапка письма</header>');
$compiler->setThemeEpilog('<footer>Подвал письма</footer>');
$compiler->setParams(['ORDER_ID' => '42']);
$compiler->execute();

echo $compiler->getResult() . PHP_EOL;
```

Код выведет:

```text
<header>Шапка письма</header><p>Заказ №42</p><footer>Подвал письма</footer>
```

## Смотрите также

- [EventMessageThemeCompiler::getResult](get-result.md)
- [EventMessageThemeCompiler::showStyles](show-styles.md)
- [EventMessageThemeCompiler::setParams](set-params.md)
