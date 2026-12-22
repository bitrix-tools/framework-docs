---
title: Получить тексты пунктов Consent::getItems
description: Метод Consent::getItems возвращает тексты пунктов согласия через запятую с пробелом или null, если пунктов нет или у пункта нет значения.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод переводит значения пунктов согласия в тексты. Тексты берет у источника функция `ITEMS`. Список полученных согласий выводит эти тексты в колонке *Пункты*.

Сигнатура метода в классе `Bitrix\Main\UserConsent\Consent`:

```php
public static function getItems($originatorId, $items = [])
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| originatorId\* | `string` | Код `CODE` источника из обработчика события `OnUserConsentProviderList` |
| items | `array` | Пункты согласия, каждый пункт — массив с ключом `VALUE`. По умолчанию — пустой массив |

## Возвращаемое значение

Метод возвращает строку с текстами пунктов через запятую с пробелом, например `Cookie, Analytics`, или `null`. Значение `null` метод возвращает в трех случаях:

- массив `items` пуст;

- у хотя бы одного пункта нет ключа `VALUE`;

- источника с кодом `originatorId` в списке нет.

## Особенности

Значение ключа `VALUE` метод передает функции `ITEMS` источника и берет из нее текст пункта. Значения в базу данных метод не записывает, он только переводит их в тексты при выводе.

Пункт без ключа `VALUE` метод не пропускает: он сразу возвращает `null`, и согласие выводится без пунктов. Остальные пункты в этом случае не обрабатываются.

Метод не проверяет, что источник вернул именно ключ `ITEMS`: список источников отбирает их по ключам `CODE`, `NAME` и функции `DATA`. Если функция `ITEMS` у источника не зарегистрирована, вызов ее для пункта завершается ошибкой PHP.

## Примеры

**Пример.** Код регистрирует источник `demo/source` с функцией `ITEMS` и выводит тексты пунктов, а также результаты для пункта без значения, без пунктов и для неизвестного источника:

```php
<?php
use Bitrix\Main\EventManager;
use Bitrix\Main\EventResult;
use Bitrix\Main\UserConsent\Consent;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

EventManager::getInstance()->addEventHandler('main', 'OnUserConsentProviderList', static function ()
{
    return new EventResult(EventResult::SUCCESS, [
        [
            'CODE' => 'demo/source',
            'NAME' => 'Demo source',
            'DATA' => static function ($id = null)
            {
                return ['NAME' => 'Demo object'];
            },
            'ITEMS' => static function ($value = null)
            {
                $names = [
                    'cookie' => 'Cookie',
                    'analytics' => 'Analytics',
                ];

                return $names[$value] ?? (string)$value;
            },
        ],
    ], 'demo.module');
});

echo 'пункты: ', Consent::getItems('demo/source', [['VALUE' => 'cookie'], ['VALUE' => 'analytics']]), "\n";
echo 'пункт без VALUE: ', Consent::getItems('demo/source', [['NAME' => 'cookie']]) === null ? 'null' : 'строка', "\n";
echo 'без пунктов: ', Consent::getItems('demo/source') === null ? 'null' : 'строка', "\n";
echo 'неизвестный источник: ', Consent::getItems('unknown/source', [['VALUE' => 'cookie']]) === null ? 'null' : 'строка', "\n";
```

Код выведет:

```text
пункты: Cookie, Analytics
пункт без VALUE: null
без пунктов: null
неизвестный источник: null
```

## Смотрите также

- [Consent::getOriginData](get-origin-data.md)
- [Consent::addByContext](add-by-context.md)
- [Пользовательские соглашения: добавить нестандартный источник](../../../../advanced/user-consent.md)
