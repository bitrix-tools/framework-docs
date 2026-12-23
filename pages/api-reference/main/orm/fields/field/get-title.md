---
title: Получить заголовок поля Field::getTitle
description: Метод Field::getTitle возвращает заголовок поля. Метод проверяет заданный заголовок, затем языковую фразу и только потом имя поля.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Field::getTitle` возвращает заголовок поля. Метод проверяет источники по порядку: заголовок, заданный методом [configureTitle](configure-title.md), языковую фразу с кодом из [getLangCode](get-lang-code.md) и имя поля.

Сигнатура метода в классе `Bitrix\Main\ORM\Fields\Field`:

```php
public function getTitle()
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

Метод не принимает параметров.

## Возвращаемое значение

Метод возвращает строку с заголовком поля.

## Особенности

- Первый найденный заголовок метод запоминает в свойстве поля. Следующие вызовы возвращают запомненное значение.
- Языковую фразу метод ищет по коду `getLangCode()`. Если фразы нет, возвращается имя поля.
- После смены заголовка методом [configureTitle](configure-title.md) метод возвращает новое значение, потому что свойство перезаписано.

## Примеры

**Пример.** Код выводит заголовок поля без настройки, затем задает заголовок и выводит его повторно:

```php
<?php
use Bitrix\Main\UserTable;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$field = UserTable::getEntity()->getField('LOGIN');
echo $field->getTitle() . "\n";

$field->configureTitle('Логин пользователя');
echo $field->getTitle();
```

Код выведет:

```text
Логин
Логин пользователя
```

## Смотрите также

- [Field::configureTitle](configure-title.md)
- [Field::getLangCode](get-lang-code.md)
