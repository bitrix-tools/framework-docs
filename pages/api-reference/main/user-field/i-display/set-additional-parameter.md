---
title: Задать дополнительный параметр IDisplay::setAdditionalParameter
description: Метод IDisplay::setAdditionalParameter задает один дополнительный параметр вывода пользовательского поля по имени.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `IDisplay::setAdditionalParameter` задает один дополнительный параметр вывода. Класс [Dispatcher](../dispatcher/index.md) вызывает метод для каждого элемента из ключа `ADDITIONAL`, который передали в [Dispatcher::addField](../dispatcher/add-field.md).

Сигнатура метода в интерфейсе `Bitrix\Main\UserField\IDisplay`:

```php
public function setAdditionalParameter($param, $value);
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| param\* | `string` | Задает имя параметра |
| value\* | `mixed` | Задает значение параметра |

Типы в таблице описывают назначение аргументов. Сигнатура PHP не объявляет их.

## Возвращаемое значение

Класс `Dispatcher` не использует результат метода. Готовые классы ничего не возвращают.

## Параметры по умолчанию {#defaults}

Метод `setAdditionalParameter` готовых классов принимает третий необязательный аргумент `$storeAsDefault`. Если он равен `true`, параметр остается после вызова [clear](clear.md) и действует для всех следующих полей. Интерфейс не объявляет этот аргумент, поэтому не рассчитывайте на него в коде, который принимает любой объект `IDisplay`.

## Что должна сделать реализация {#contract}

- Запомнить параметр, чтобы метод [display](display.md) мог его прочитать. Новое значение с тем же именем заменяет прежнее.
- Проверить имя и значение, если поля приходят из запроса. Подпись поля не защищает ключ `ADDITIONAL`, поэтому пользователь может передать в нем любые данные.
- Не сужать типы параметров. Интерфейс не объявляет типы параметров `$param` и `$value`. Если реализация объявит тип `string`, PHP завершит работу с фатальной ошибкой о несовместимом объявлении.

## Примеры

**Пример.** Код задает единицу измерения, а затем заменяет ее:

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

$view->setAdditionalParameter('unit', 'g');
echo $view->display();
```

Код выведет:

```text
<b>15 kg</b>
<b>15 g</b>
```

## Смотрите также

- [IDisplay::display](display.md)
- [Dispatcher::addField](../dispatcher/add-field.md)
- [Dispatcher::getSignature](../dispatcher/get-signature.md)
