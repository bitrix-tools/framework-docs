---
title: Очистить ответ Response::clear
description: Метод Response::clear в базовом классе ничего не делает и не очищает тело ответа. Наследник может переопределить метод.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Response::clear` — точка расширения для очистки ответа. В базовом классе метод пустой. В модуле `main` ни один класс ответа, в том числе [HttpResponse](../http-response/index.md), его не переопределяет.

Сигнатура метода в классе `Bitrix\Main\Response`:

```php
public function clear()
```

## Возвращаемое значение

Метод ничего не возвращает.

## Особенности

Метод не очищает тело ответа. Чтобы очистить тело, вызывайте `setContent('')` или `setContent(null)` — подробнее на странице [setContent](set-content.md).

## Примеры

**Пример.** Код задает тело ответа, вызывает `clear` и очищает тело методом `setContent`:

```php
<?php
use Bitrix\Main\HttpResponse;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$response = new HttpResponse();
$response->setContent('Unit: kg');
$response->clear();

var_dump($response->getContent());

$response->setContent('');

var_dump($response->getContent());
```

Код выведет:

```text
string(8) "Unit: kg"
string(0) ""
```

После вызова `clear` тело ответа осталось прежним.

## Смотрите также

- [Response::setContent](set-content.md)
- [Response::getContent](get-content.md)
