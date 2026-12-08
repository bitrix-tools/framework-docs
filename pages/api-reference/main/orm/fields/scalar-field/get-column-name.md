---
title: Получить имя колонки ScalarField::getColumnName
description: Метод ScalarField::getColumnName возвращает имя колонки поля в таблице. Без настройки оно совпадает с именем поля.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `ScalarField::getColumnName` возвращает имя колонки поля в таблице. Имя задают методы [configureColumnName](configure-column-name.md) и [setColumnName](set-column-name.md). Без них имя колонки совпадает с именем поля. ORM подставляет это имя в SQL-запросы и в запрос создания таблицы.

Сигнатура метода в классе `Bitrix\Main\ORM\Fields\ScalarField`:

```php
public function getColumnName()
```

## Возвращаемое значение

Метод возвращает имя колонки строкой.

## Примеры

**Пример.** Код выводит имя колонки у поля без настройки и у поля с `configureColumnName`:

```php
<?php
use Bitrix\Main\ORM\Fields\StringField;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$code = new StringField('CODE');
$name = (new StringField('NAME'))->configureColumnName('UNIT_NAME');

echo $code->getColumnName() . ' ' . $name->getColumnName();
```

Код выведет `CODE UNIT_NAME`.

## Смотрите также

- [ScalarField::configureColumnName](configure-column-name.md)
- [ScalarField::setColumnName](set-column-name.md)
