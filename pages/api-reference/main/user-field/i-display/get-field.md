---
title: Получить описание поля IDisplay::getField
description: Метод IDisplay::getField возвращает описание пользовательского поля, которое задал метод setField.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `IDisplay::getField` возвращает описание поля, которое задал метод [setField](set-field.md). Класс `Dispatcher` не вызывает `getField`. Готовые классы вызывают его внутри [display](display.md), чтобы передать описание менеджеру полей.

Сигнатура метода в интерфейсе `Bitrix\Main\UserField\IDisplay`:

```php
public function getField();
```

## Возвращаемое значение

Метод возвращает массив с описанием поля. Ключи описаны на странице [setField](set-field.md#field).

Интерфейс не определяет, что вернуть, если описания нет. Готовые классы возвращают `null` до вызова `setField` и после вызова [clear](clear.md). В своей реализации тоже возвращайте `null`, чтобы код отличал пустой объект от объекта с полем.

## Примеры

**Пример.** Код читает описание до вызова `setField` и после него:

```php
<?php
use Bitrix\Main\Text\HtmlFilter;
use Bitrix\Main\UserField\IDisplay;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

final class DemoUnitView implements IDisplay
{
    private ?array $field = null;
    private array $parameters = [];

    public function display()
    {
        $value = HtmlFilter::encode((string)($this->field['VALUE'] ?? ''));
        $unit = HtmlFilter::encode((string)($this->parameters['unit'] ?? ''));

        return '<b>' . trim($value . ' ' . $unit) . '</b>';
    }

    public function getField()
    {
        return $this->field;
    }

    public function setField(array $field)
    {
        $this->field = $field;
    }

    public function setAdditionalParameter($param, $value)
    {
        $this->parameters[$param] = $value;
    }

    public function clear()
    {
        $this->field = null;
        $this->parameters = [];
    }
}

$view = new DemoUnitView();
var_dump($view->getField());

$view->setField(['FIELD_NAME' => 'UF_DEMO_WEIGHT', 'VALUE' => '15']);
echo $view->getField()['FIELD_NAME'];
```

Код выведет:

```text
NULL
UF_DEMO_WEIGHT
```

## Смотрите также

- [IDisplay::setField](set-field.md)
- [IDisplay::clear](clear.md)
