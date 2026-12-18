---
title: Создать настройку поля ввода Config::__construct
description: Конструктор Grid\Column\Editable\Config создает настройку поля ввода редактируемой колонки грида по имени поля и типу, по умолчанию — TEXT.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Конструктор `Config::__construct` создает настройку поля ввода для редактируемой колонки. Подсказку и доступность поля задайте сеттерами.

Сигнатура метода в классе `Bitrix\Main\Grid\Column\Editable\Config`:

```php
public function __construct(string $name, ?string $type = null)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| name\* | `string` | Задает имя поля. Под этим именем грид отправляет значение ячейки на сервер. Обычно имя совпадает с идентификатором колонки |
| type | `string`, `null` | Задает тип поля ввода — константу класса `Bitrix\Main\Grid\Editor\Types`, например `Types::TEXTAREA`. По умолчанию — `null`. Для `null` конструктор задает `Types::TEXT` |

Константы класса `Bitrix\Main\Grid\Editor\Types`: `TEXT`, `TEXTAREA`, `NUMBER`, `RANGE`, `CHECKBOX`, `DATE`, `DROPDOWN`, `MULTISELECT`, `MONEY`, `IMAGE`, `CUSTOM`.

## Особенности

- Конструктор не проверяет имя и тип. Пустая строка и тип, которого нет в классе `Types`, тоже подходят.
- Сменить тип после создания нельзя: у класса нет метода `setType`. Для другого типа создайте новый объект.
- Для типов `DROPDOWN` и `MULTISELECT` нужны варианты списка. Базовый класс их не хранит — используйте наследника `Bitrix\Main\Grid\Column\Editable\ListConfig`.

## Примеры

**Пример.** Код создает настройку с типом по умолчанию и настройку числового поля:

```php
<?php
use Bitrix\Main\Grid\Column\Editable\Config;
use Bitrix\Main\Grid\Editor\Types;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$title = new Config('TITLE');
$price = new Config('PRICE', Types::NUMBER);

echo $title->getName() . ': ' . $title->getType() . PHP_EOL;
echo $price->getName() . ': ' . $price->getType();
```

Код выведет:

```text
TITLE: TEXT
PRICE: NUMBER
```

## Смотрите также

- [Config::getType](get-type.md)
- [Column::setEditable](../../column/set-editable.md)
