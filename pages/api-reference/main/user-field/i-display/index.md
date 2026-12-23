---
title: IDisplay — объект вывода пользовательского поля
description: 'Интерфейс Bitrix\Main\UserField\IDisplay описывает объект, который хранит описание пользовательского поля и возвращает его HTML. Объект передают в Dispatcher::setView.'
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\UserField`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Интерфейс `IDisplay` описывает объект вывода пользовательского поля. Объект получает описание поля и дополнительные параметры, а метод [display](display.md) возвращает HTML.

Объект вывода нужен классу [Dispatcher](../dispatcher/index.md). Класс обрабатывает набор полей и получает у объекта HTML каждого поля. Реализуйте интерфейс, если `Dispatcher` должен вывести поля в своей разметке, и передайте объект в метод [Dispatcher::setView](../dispatcher/set-view.md).

Серверный скрипт ядра `main/tools/uf.php` всегда создает объект класса `Display`. Свой объект вывода работает только в коде, который сам вызывает `Dispatcher`.

Чтобы вывести одно поле без `Dispatcher`, используйте класс [Renderer](../renderer/index.md). Он не реализует `IDisplay`, поэтому передать его в `setView` нельзя. Чтобы изменить вывод поля на всем сайте, используйте способы из раздела [Заменить стандартную отрисовку](../../../../cms-basics/userfields-main-rendering.md#replace-default-rendering).

## Методы интерфейса {#methods}

| Метод | Описание | С версии |
| --- | --- | --- |
| [display](display.md) | Возвращает HTML поля | |
| [getField](get-field.md) | Возвращает описание поля | |
| [setField](set-field.md) | Задает описание поля | |
| [setAdditionalParameter](set-additional-parameter.md) | Задает дополнительный параметр вывода | |
| [clear](clear.md) | Удаляет данные поля перед обработкой следующего | |

## Как Dispatcher вызывает методы {#calls}

Метод [Dispatcher::getResult](../dispatcher/get-result.md) использует один объект вывода для всех полей. Для каждого найденного поля с верной подписью метод выполняет такие шаги:

1. Передает описание и значение поля в [setField](set-field.md).
2. Вызывает [setAdditionalParameter](set-additional-parameter.md) для каждого элемента из ключа `ADDITIONAL` поля.
3. Вызывает [display](display.md) и записывает результат в ключ `HTML`.
4. Вызывает [clear](clear.md).

Класс `Dispatcher` не вызывает метод [getField](get-field.md). Этот метод нужен самой реализации и коду, который работает с объектом вывода.

## Готовые реализации {#implementations}

| Класс | Как выводит поле |
| --- | --- |
| `Bitrix\Main\UserField\Display` | В режиме, который передали в конструктор. Для `Display::MODE_EDIT` вызывает метод `GetPublicEdit` менеджера полей `$USER_FIELD_MANAGER`, для остальных режимов — `GetPublicView` |
| `Bitrix\Main\UserField\DisplayView` | Для просмотра, методом `GetPublicView` |
| `Bitrix\Main\UserField\DisplayEdit` | Для редактирования, методом `GetPublicEdit` |

В коде ядра у этих классов стоит тег `@deprecated`, поэтому не наследуйте от них свои классы. Другой готовой реализации для `Dispatcher` в модуле `main` нет, и ядро продолжает использовать класс `Display`. Для стандартного вывода через `Dispatcher` передавайте объект `Display`.

## Примеры

**Пример.** Класс `DemoUnitView` выводит значение поля с единицей измерения. Код создает поле, передает его в `Dispatcher` вместе с дополнительным параметром `unit` и выводит HTML. В конце код удаляет все поля тестового объекта `DEMO_API_DISPLAY` и таблицы с их значениями:

```php
<?php
use Bitrix\Main\Text\HtmlFilter;
use Bitrix\Main\UserField\Dispatcher;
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

$entityId = 'DEMO_API_DISPLAY';
$dispatcher = new Dispatcher();

$fieldInfo = [
    'ENTITY_ID' => $entityId,
    'FIELD' => 'UF_DEMO_WEIGHT',
    'USER_TYPE_ID' => 'string',
    'MULTIPLE' => 'N',
    'MANDATORY' => 'N',
    'SIGNATURE' => $dispatcher->getCreateSignature(['ENTITY_ID' => $entityId]),
];

try
{
    // Создаем поле и сбрасываем накопленный вывод
    $dispatcher->createField($fieldInfo);
    $dispatcher->setView(new DemoUnitView());
    $dispatcher->getResult();

    $field = [
        'ENTITY_ID' => $entityId,
        'FIELD' => 'UF_DEMO_WEIGHT',
        'VALUE' => '15',
        'ADDITIONAL' => ['unit' => 'kg'],
    ];
    $field['SIGNATURE'] = $dispatcher->getSignature($field);
    $dispatcher->addField($field);

    $dispatcher->setView(new DemoUnitView());
    $result = $dispatcher->getResult();

    echo $result['FIELD']['UF_DEMO_WEIGHT']['HTML'];
}
finally
{
    $userTypeEntity = new \CUserTypeEntity();
    $userTypeEntity->DropEntity($entityId);
}
```

Код выведет `<b>15 kg</b>`.

{% note warning "" %}

Передавайте в `DropEntity` только код тестового объекта. С кодом рабочего объекта, например `USER`, метод удалит все пользовательские поля этого объекта и таблицы с их значениями.

Пишите код объекта прописными латинскими буквами и не передавайте пустую строку. Метод убирает из кода объекта все символы, кроме `A-Z`, `0-9` и `_`. Если после этого код объекта пустой, метод удалит описания пользовательских полей всех объектов сайта. Так произойдет, например, со значением `user` и с пустой строкой.

{% endnote %}

После каждого вызова `getResult` класс `Dispatcher` сбрасывает объект вывода, поэтому код задает его дважды.

## Смотрите также

- [Dispatcher](../dispatcher/index.md)
- [Renderer](../renderer/index.md)
- [Отрисовка пользовательских полей в главном модуле](../../../../cms-basics/userfields-main-rendering.md)
