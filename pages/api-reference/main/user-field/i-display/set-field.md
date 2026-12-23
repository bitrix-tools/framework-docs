---
title: Задать описание поля IDisplay::setField
description: Метод IDisplay::setField задает описание пользовательского поля вместе со значением, которое выведет метод display.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `IDisplay::setField` задает описание поля и его значение. Для каждого поля класс [Dispatcher](../dispatcher/index.md) сначала вызывает этот метод, затем передает дополнительные параметры и вызывает [display](display.md).

Сигнатура метода в интерфейсе `Bitrix\Main\UserField\IDisplay`:

```php
public function setField(array $field);
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| field\* | `array` | Задает описание поля. Ключи — в разделе [Что передает Dispatcher](#field) |

## Возвращаемое значение

Класс `Dispatcher` не использует результат метода. Готовые классы ничего не возвращают.

## Что передает Dispatcher {#field}

Класс `Dispatcher` берет описание поля у менеджера полей методом `GetUserFields`. В описании есть код поля `FIELD_NAME`, тип `USER_TYPE_ID`, признак множественного поля `MULTIPLE`, настройки `SETTINGS` и языковые подписи поля. Для поля типа `enumeration` класс добавляет варианты списка в ключ `ENUM`.

Затем класс переносит в описание данные из метода [Dispatcher::addField](../dispatcher/add-field.md):

#|
|| Ключ | Описание ||
|| VALUE<br>`mixed` | Содержит значение поля. Если в `addField` значения нет, класс удаляет ключ из описания ||
|| ENTITY_VALUE_ID<br>`int` | Содержит идентификатор записи, если его передали в `addField` ||
|| CONTEXT<br>`mixed` | Содержит контекст поля. Ключ есть, только если контекст передали в `addField` ||
|#

## Что должна сделать реализация {#contract}

Запомнить массив, чтобы метод `display` мог его прочитать, и полностью заменить прежнее описание. Объект вывода один на все поля, поэтому не объединяйте новое описание с прежним.

## Примеры

**Пример.** Код задает одному объекту описания двух полей по очереди и выводит каждое:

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
echo $view->display() . PHP_EOL;

$view->setField(['FIELD_NAME' => 'UF_DEMO_LENGTH', 'VALUE' => '20']);
echo $view->display();
```

Код выведет:

```text
<b>15</b>
<b>20</b>
```

## Смотрите также

- [IDisplay::getField](get-field.md)
- [IDisplay::setAdditionalParameter](set-additional-parameter.md)
- [Dispatcher::addField](../dispatcher/add-field.md)
