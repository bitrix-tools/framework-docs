---
title: Удалить данные поля IDisplay::clear
description: Метод IDisplay::clear удаляет описание поля и дополнительные параметры, чтобы объект вывода обработал следующее поле.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `IDisplay::clear` удаляет из объекта данные текущего поля. Класс [Dispatcher](../dispatcher/index.md) вызывает его для каждого поля после метода [display](display.md).

Сигнатура метода в интерфейсе `Bitrix\Main\UserField\IDisplay`:

```php
public function clear();
```

## Возвращаемое значение

Класс `Dispatcher` не использует результат метода. Готовые классы ничего не возвращают.

## Что должна сделать реализация {#contract}

Удалить описание поля и дополнительные параметры. Если параметры останутся, они попадут в вывод следующего поля.

Готовые классы удаляют описание и возвращают параметры к значениям по умолчанию. Параметры, которые код задал с аргументом `$storeAsDefault`, остаются в объекте. Подробнее — в разделе [Параметры по умолчанию](set-additional-parameter.md#defaults).

Храните общие для всех полей настройки, например CSS-класс обертки, отдельно от параметров поля и не удаляйте их в `clear`.

## Примеры

**Пример.** Код выводит поле с единицей измерения, очищает объект и выводит второе поле. Параметр `unit` первого поля не попадает во второе:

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

$view->setField(['FIELD_NAME' => 'UF_DEMO_WEIGHT', 'VALUE' => '15']);
$view->setAdditionalParameter('unit', 'kg');
echo $view->display() . PHP_EOL;

$view->clear();
var_dump($view->getField());

$view->setField(['FIELD_NAME' => 'UF_DEMO_COUNT', 'VALUE' => '3']);
echo $view->display();
```

Код выведет:

```text
<b>15 kg</b>
NULL
<b>3</b>
```

## Смотрите также

- [IDisplay::setField](set-field.md)
- [IDisplay::setAdditionalParameter](set-additional-parameter.md)
- [Dispatcher::getResult](../dispatcher/get-result.md)
