---
title: Получить ошибки Agreement::getErrors
description: Метод Agreement::getErrors возвращает ошибки загрузки и проверки полей соглашения массивом объектов Bitrix\Main\Error.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод возвращает ошибки, которые класс записал при загрузке соглашения и при проверке полей перед сохранением. Исключений класс не бросает, поэтому ошибки читают через этот метод и [hasErrors](has-errors.md).

Сигнатура метода в классе `Bitrix\Main\UserConsent\Agreement`:

```php
public function getErrors()
```

## Возвращаемое значение

Метод возвращает массив объектов [Error](../../error/index.md). Пустой массив означает, что ошибок нет.

## Особенности

Метод возвращает ошибки загрузки: пустой идентификатор и отсутствие соглашения с таким идентификатором. Сюда же попадают ошибки проверки обязательных полей при [save](save.md), например незаполненное название.

Ошибку записи в таблицу метод не возвращает: если добавление или обновление записи не удалось, класс завершает сохранение без новой ошибки в коллекции.

Коллекция ошибок не очищается при загрузке. Ее очищает только [save](save.md) в начале вызова.

## Примеры

**Пример.** Код создает объект с пустым идентификатором и выводит ошибки:

```php
<?php
use Bitrix\Main\UserConsent\Agreement;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$agreement = new Agreement(0);

echo 'ошибок: ', count($agreement->getErrors()), "\n";
foreach ($agreement->getErrors() as $error)
{
    echo get_class($error), ': ', $error->getMessage(), "\n";
}
```

Код выведет:

```text
ошибок: 1
Bitrix\Main\Error: Parameter `Agreement ID` required.
```

## Смотрите также

- [Agreement::hasErrors](has-errors.md)
- [Agreement::save](save.md)
- [ErrorCollection](../../error-collection/index.md)
