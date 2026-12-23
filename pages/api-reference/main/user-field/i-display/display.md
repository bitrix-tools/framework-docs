---
title: Получить HTML поля IDisplay::display
description: Метод IDisplay::display возвращает HTML пользовательского поля, описание которого объект получил методом setField.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `IDisplay::display` возвращает HTML пользовательского поля. Класс [Dispatcher](../dispatcher/index.md) вызывает метод после того, как передал объекту описание поля и дополнительные параметры.

Сигнатура метода в интерфейсе `Bitrix\Main\UserField\IDisplay`:

```php
public function display();
```

## Возвращаемое значение

Метод возвращает строку с HTML. Метод [Dispatcher::getResult](../dispatcher/get-result.md) записывает эту строку в ключ `HTML` поля без изменений и проверок.

Готовые классы `Display`, `DisplayView` и `DisplayEdit` возвращают результат методов `GetPublicView` и `GetPublicEdit` менеджера полей `$USER_FIELD_MANAGER`.

## Что должна сделать реализация {#contract}

- Вернуть HTML, а не вывести его через `echo`. Класс `Dispatcher` использует только возвращенное значение, а прямой вывод попадет в ответ страницы отдельно.
- Экранировать значение поля и дополнительные параметры, например методом [HtmlFilter::encode](../../text/html-filter/encode.md). Класс `Dispatcher` не экранирует результат.
- Учесть, что ключа `VALUE` в описании может не быть, а у множественного поля значение — массив.

## Примеры

**Пример.** Класс `DemoUnitView` экранирует значение и единицу измерения. Код передает значение с HTML-тегом:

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
$view->setField(['FIELD_NAME' => 'UF_DEMO_WEIGHT', 'VALUE' => '<i>15</i>']);
$view->setAdditionalParameter('unit', 'kg');

echo $view->display();
```

Код выведет `<b>&lt;i&gt;15&lt;/i&gt; kg</b>`.

## Смотрите также

- [IDisplay::setField](set-field.md)
- [Dispatcher::getResult](../dispatcher/get-result.md)
