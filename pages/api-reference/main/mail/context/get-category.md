---
title: Получить категорию письма Context::getCategory
description: Метод Context::getCategory возвращает категорию письма или null, если категорию не задавали.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Context::getCategory` возвращает категорию письма. Если категорию не задавали, метод возвращает `null`.

Сигнатура метода в классе `Bitrix\Main\Mail\Context`:

```php
public function getCategory()
```

## Возвращаемое значение

Метод возвращает значение свойства `category`, которое записал [setCategory](set-category.md). До первого вызова сеттера свойство не заполнено, и метод возвращает `null`.

## Примеры

**Пример.** Код проверяет категорию нового контекста, затем задает ее и выводит значение:

```php
<?php
use Bitrix\Main\Mail\Context;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$context = new Context();
var_dump($context->getCategory());

$context->setCategory(Context::CAT_EXTERNAL);
echo $context->getCategory() . PHP_EOL;
```

Код выведет:

```text
NULL
1
```

## Смотрите также

- [Context::setCategory](set-category.md)
