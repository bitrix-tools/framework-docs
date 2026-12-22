---
title: Получить данные источника Consent::getOriginData
description: Метод Consent::getOriginData возвращает название объекта источника согласия и адрес его страницы по коду источника и идентификатору объекта.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод возвращает название объекта, к которому относится согласие, и адрес страницы объекта. Данные метод берет у источника из обработчика события `OnUserConsentProviderList`. Список полученных согласий выводит по этим данным ссылку в колонке *Источник*.

Сигнатура метода в классе `Bitrix\Main\UserConsent\Consent`:

```php
public static function getOriginData($originatorId, $originId = null)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| originatorId\* | `string` | Код `CODE` источника из обработчика события `OnUserConsentProviderList` |
| originId | `string` или `int` | Идентификатор объекта в источнике, например формы. По умолчанию — `null` |

## Возвращаемое значение

Метод возвращает массив с двумя ключами или `null`:

#|
|| Ключ | Тип | Описание ||
|| `NAME` | `string` | Название объекта. Без `originId` — название источника из ключа `NAME` обработчика ||
|| `URL` | `string` или `null` | Адрес страницы объекта из ключа `URL`, который вернула функция `DATA`. Без `originId` — `null` ||
|#

Метод возвращает `null` в трех случаях:

- источника с кодом `originatorId` в списке нет;

- функция `DATA` вернула не массив;

- в массиве функции `DATA` нет ключа `NAME`.

## Особенности

Метод перебирает источники по порядку и останавливается на первом источнике с кодом `originatorId`. Если два обработчика зарегистрировали источники с одинаковым кодом, метод берет источник того обработчика, который оказался в списке раньше.

С аргументом `originId` метод вызывает функцию `DATA` источника и передает ей это значение. Без аргумента метод функцию `DATA` не вызывает и берет название источника из ключа `NAME`.

Список источников метод получает у защищенного метода `getList`. Тот отправляет событие `OnUserConsentProviderList` при каждом вызове, поэтому обработчики выполняются при каждом обращении к [getOriginData](get-origin-data.md) и [getItems](get-items.md). Разобранный список запоминается в статической переменной после первого вызова: источники, которые обработчик зарегистрировал позже в том же запросе, повторно не разбираются.

## Примеры

**Пример.** Код регистрирует источник `demo/source` и выводит данные объекта, данные без объекта и результат для неизвестного источника:

```php
<?php
use Bitrix\Main\EventManager;
use Bitrix\Main\EventResult;
use Bitrix\Main\UserConsent\Consent;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$calls = 0;
EventManager::getInstance()->addEventHandler('main', 'OnUserConsentProviderList', static function () use (&$calls)
{
    $calls++;

    return new EventResult(EventResult::SUCCESS, [
        [
            'CODE' => 'demo/source',
            'NAME' => 'Demo source',
            'DATA' => static function ($id = null)
            {
                return [
                    'NAME' => 'Заявка ' . $id,
                    'URL' => 'https://example.ru/request/' . $id . '/',
                ];
            },
            'ITEMS' => static function ($value = null)
            {
                return (string)$value;
            },
        ],
    ], 'demo.module');
});

$data = Consent::getOriginData('demo/source', 42);
echo 'название: ', $data['NAME'], "\n";
echo 'адрес: ', $data['URL'], "\n";

$providerData = Consent::getOriginData('demo/source');
echo 'без объекта название: ', $providerData['NAME'], "\n";
echo 'без объекта адрес: ', $providerData['URL'] === null ? 'не задан' : $providerData['URL'], "\n";

$none = Consent::getOriginData('unknown/source', 42);
echo 'неизвестный источник: ', $none === null ? 'null' : 'массив', "\n";
echo 'обработчик вызван раз: ', $calls, "\n";
```

Код выведет:

```text
название: Заявка 42
адрес: https://example.ru/request/42/
без объекта название: Demo source
без объекта адрес: не задан
неизвестный источник: null
обработчик вызван раз: 3
```

## Смотрите также

- [Consent::getItems](get-items.md)
- [Пользовательские соглашения: добавить нестандартный источник](../../../../advanced/user-consent.md)
- [Пользовательские соглашения: проверить согласия](../../../../advanced/user-consent.md)
