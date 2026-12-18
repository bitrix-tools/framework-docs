---
title: Получить метку для стилей EventMessageThemeCompiler::showStyles
description: Метод EventMessageThemeCompiler::showStyles возвращает метку, вместо которой в письмо подставляются стили. Для текстового письма метод возвращает пустую строку.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `EventMessageThemeCompiler::showStyles` возвращает метку для вставки стилей. Тему оформления вызывают этим методом в том месте письма, где нужны стили.

Метку заменяет [getStylesString](get-styles-string.md) после выполнения тела письма и темы.

Сигнатура метода в классе `Bitrix\Main\Mail\EventMessageThemeCompiler`:

```php
public function showStyles()
```

## Возвращаемое значение

Для HTML-письма метод возвращает строку `%BITRIX_MAIL_EVENT_TEMPLATE_THEME_CALLBACK_STYLE%`. Для текстового письма метод возвращает пустую строку.

## Особенности

Метод не выводит стили сразу. Он записывает обработчик замены, а саму замену выполняет [execute](execute.md) после того, как выполнены пролог, тело и эпилог. Поэтому стили, добавленные в шаблоне позже места вызова, тоже попадают в письмо.

Если пролога темы нет, `execute` сам добавляет вызов метода в начало тела HTML-письма. В текстовом письме и в письме с прологом автоматической вставки нет.

Пустая строка для текстового письма совпадает с поведением темы оформления, описанным в статье [Почта](../../../../cms-basics/mail.md#themes).

## Примеры

**Пример.** Код выводит метку для HTML-письма, собирает письмо и показывает результат для текстового письма:

```php
<?php
use Bitrix\Main\Mail\EventMessageThemeCompiler;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$compiler = new EventMessageThemeCompiler(null, '<?=$this->showStyles()?><p>Заказ №<?=$arParams["ORDER_ID"]?></p>', true);
$compiler->setParams(['ORDER_ID' => '42']);

var_dump($compiler->showStyles());

$compiler->execute();

echo $compiler->getResult() . PHP_EOL;

$textCompiler = new EventMessageThemeCompiler(null, '<p>Заказ принят</p>', false);

var_dump($textCompiler->showStyles());
```

Код выведет:

```text
string(49) "%BITRIX_MAIL_EVENT_TEMPLATE_THEME_CALLBACK_STYLE%"
<p>Заказ №42</p>
string(0) ""
```

## Смотрите также

- [EventMessageThemeCompiler::getStylesString](get-styles-string.md)
- [EventMessageThemeCompiler::execute](execute.md)
- [Статья «Почта»](../../../../cms-basics/mail.md#themes)
