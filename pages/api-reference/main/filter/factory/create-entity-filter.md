---
title: Создать фильтр объекта Factory::createEntityFilter
description: Метод Bitrix\Main\Filter\Factory::createEntityFilter создает фильтр Filter по имени типа объекта через обработчик из события OnBuildFilterFactoryMethods.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Factory::createEntityFilter` создает фильтр [Filter](../filter/index.md) по имени типа объекта. Обработчик типа метод выбирает из списка, который собирают подписчики события `OnBuildFilterFactoryMethods`.

Сигнатура метода в классе `Bitrix\Main\Filter\Factory`:

```php
public static function createEntityFilter(
    $entityTypeName,
    array $settingsParams,
    ?array $additionalParams = null
)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| entityTypeName\* | `string` | Задает тип объекта. Это ключ, под которым обработчик зарегистрировал свой callback |
| settingsParams\* | `array` | Задает параметры настроек фильтра. Обработчик передает их в конструктор настроек, например `UserSettings` |
| additionalParams | `array`, `null` | Задает дополнительные параметры обработчика. По умолчанию — `null` |

Тип `entityTypeName` в таблице описывает назначение аргумента. Сигнатура PHP не объявляет его.

## Возвращаемое значение

Метод возвращает объект `Bitrix\Main\Filter\Filter`. Это результат callback, который зарегистрирован для типа объекта.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `Bitrix\Main\NotSupportedException` | В списке нет callback для типа объекта или callback вернул не объект `Bitrix\Main\Filter\Filter` |

## Особенности

- Список обработчиков метод получает из защищенного `prepareMethods`. Список строится один раз за хит и хранится в статическом свойстве `$methods`.
- Защищенный метод `prepareMethods` отправляет событие `main` с именем `OnBuildFilterFactoryMethods` и читает результаты. Метод учитывает только результаты с типом `EventResult::SUCCESS`, а параметр `callbacks` должен быть массивом.
- В массиве `callbacks` ключ задает тип объекта, значение — callable. Значения, которые не проходят проверку `is_callable`, метод пропускает.
- Обработчик получает три аргумента. Это имя типа объекта, параметры настроек и дополнительные параметры. Если `additionalParams` не передан, обработчик получает `null`.
- Метод возвращает результат callback, только когда это объект `Bitrix\Main\Filter\Filter`. Если callback для типа объекта не найден или вернул другой результат, метод выбрасывает `NotSupportedException`.
- Обработчик, который добавили после первого вызова `createEntityFilter` в том же хите, в список не попадет. К этому моменту `$methods` уже заполнено. Регистрируйте обработчик до первого вызова.

## Примеры

Встроенный обработчик модуля `main` отвечает на тип `USER`. Он создает фильтр с настройками `UserSettings` и провайдерами [UserDataProvider](../user-data-provider/index.md) и `UserUFDataProvider`.

**Пример.** Код создает фильтр для типа `USER` и выводит класс и идентификатор фильтра:

```php
<?php
use Bitrix\Main\Filter\Factory;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$filter = Factory::createEntityFilter('USER', ['ID' => 'user_filter']);

echo get_class($filter) . ' ' . $filter->getID();
```

Код выведет `Bitrix\Main\Filter\Filter user_filter`.

Свой обработчик регистрируют в событии `OnBuildFilterFactoryMethods`. Он возвращает `EventResult` с типом `SUCCESS` и массивом `callbacks`.

**Пример.** Код регистрирует обработчик для типа `DEMO_TYPE` и создает по нему фильтр:

```php
<?php
use Bitrix\Main\Event;
use Bitrix\Main\EventManager;
use Bitrix\Main\EventResult;
use Bitrix\Main\Filter\DataProvider;
use Bitrix\Main\Filter\Factory;
use Bitrix\Main\Filter\Filter;
use Bitrix\Main\Filter\Settings;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

final class DemoDataProvider extends DataProvider
{
    public function __construct(private Settings $settings)
    {
    }

    public function getSettings()
    {
        return $this->settings;
    }

    public function prepareFields()
    {
        return [];
    }

    public function prepareFieldData($fieldID)
    {
        return null;
    }
}

EventManager::getInstance()->addEventHandler(
    'main',
    'OnBuildFilterFactoryMethods',
    static function (Event $event) {
        return new EventResult(
            EventResult::SUCCESS,
            [
                'callbacks' => [
                    'DEMO_TYPE' => static function ($entityTypeName, array $settingsParams, ?array $additionalParams = null) {
                        $settings = new Settings($settingsParams);

                        return new Filter($settings->getID(), new DemoDataProvider($settings));
                    },
                ],
            ],
            'main'
        );
    }
);

$filter = Factory::createEntityFilter('DEMO_TYPE', ['ID' => 'demo_filter']);

echo get_class($filter) . ' ' . $filter->getID();
```

Код выведет `Bitrix\Main\Filter\Filter demo_filter`.

## Смотрите также

- [Filter](../filter/index.md)
- [Создать фильтр Filter::__construct](../filter/construct.md)
- [EventResult — результат обработчика события](../../event-result/index.md)
