---
title: Profile — профиль модуля в сборке
description: 'Класс Bitrix\Main\Web\WebPacker\Resource\Profile задает, как модуль JS-пакета попадет в загрузчик: свойства, метод вызова и настройки языковых фраз.'
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\Web\WebPacker\Resource`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Класс `Profile` описывает, как модуль попадет в JS: какие свойства передать загрузчику, какой метод вызвать в конце и как обработать языковые фразы.

Профиль передают третьим аргументом в [Module::__construct](../../module/construct.md) или задают методом [Module::setProfile](../../module/set-profile.md). Сборка [Builder::getModules](../../builder/get-modules.md) заполняет профиль сама, если расширение объявило настройки в ключе `webpacker` своих опций.

## Константы класса {#constants}

| Константа | Значение | Где используется |
| --- | --- | --- |
| `WEBPACKER` | `webpacker` | Ключ опций расширения, в котором лежат настройки профиля |
| `PROPERTIES` | `properties` | Свойства модуля |
| `CALL_METHOD` | `callMethod` | Метод, который вызывается в конце модуля |
| `USE_ALL_LANGS` | `useAllLangs` | Читать фразы для всех языков |
| `USE_LANG_CAMEL_CASE` | `useLangCamelCase` | Переводить коды фраз в camelCase |
| `DELETE_LANG_PREFIXES` | `deleteLangPrefixes` | Префиксы, которые убираются из кодов фраз |

## Что делает сборка с настройками {#build}

| Настройка | Что попадает в JS |
| --- | --- |
| [getProperties](get-properties.md) | В начале модуля, `module.setProperties(…)` с объектом свойств. Только при подключенном расширении `ui.webpacker` |
| [getCallMethod](get-call-method.md) и [getCallParameter](get-call-parameter.md) | В конце модуля, вызов `<метод>(<параметры JSON>);`. Без параметров — `{}` |
| [isAllLangs](is-all-langs.md) | Фразы читаются для всех языков каталога `lang` |
| [isLangCamelCase](is-lang-camel-case.md) | Коды фраз переводятся в camelCase |
| [getDeleteLangPrefixes](get-delete-lang-prefixes.md) | Префиксы убираются из кодов фраз |
| [getLanguage](get-language.md) | Значение `module.language`. Только пометка языка: фразы читаются для текущего языка |

Языковые настройки действуют на ресурсы [LangAsset](../lang-asset/index.md). Без профиля фразы в пакет не попадают. Подробнее — в разделе [Как фразы попадают в пакет](../lang-asset/index.md#converter).

## Методы класса {#methods}

| Метод | Описание | С версии |
| --- | --- | --- |
| [__construct](construct.md) | Создает профиль с методом вызова и параметрами | |
| [setProperty](set-property.md) | Задает свойство модуля | |
| [getProperty](get-property.md) | Возвращает свойство по коду | |
| [getProperties](get-properties.md) | Возвращает все свойства | |
| [getCallMethod](get-call-method.md) | Возвращает метод вызова | |
| [getCallParameter](get-call-parameter.md) | Возвращает параметры вызова | |
| [setCallMethod](set-call-method.md) | Задает метод вызова | |
| [setCallParameter](set-call-parameter.md) | Задает параметры вызова | |
| [useLangCamelCase](use-lang-camel-case.md) | Включает camelCase для кодов фраз | |
| [useAllLangs](use-all-langs.md) | Включает чтение всех языков | |
| [deleteLangPrefixes](delete-lang-prefixes.md) | Задает префиксы кодов фраз | |
| [isLangCamelCase](is-lang-camel-case.md) | Проверяет режим camelCase | |
| [isAllLangs](is-all-langs.md) | Проверяет режим всех языков | |
| [getLanguage](get-language.md) | Возвращает язык модуля | |
| [setLanguage](set-language.md) | Задает язык модуля | |
| [getDeleteLangPrefixes](get-delete-lang-prefixes.md) | Возвращает префиксы кодов фраз | |

## Примеры

**Пример.** Код собирает модуль с профилем и проверяет, что свойства и вызов попали в JS:

```php
<?php
use Bitrix\Main\Web\WebPacker\Builder;
use Bitrix\Main\Web\WebPacker\Module;
use Bitrix\Main\Web\WebPacker\Resource\JsAsset;
use Bitrix\Main\Web\WebPacker\Resource\Package;
use Bitrix\Main\Web\WebPacker\Resource\Profile;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$profile = (new Profile())
    ->setProperty('color', 'red')
    ->setCallMethod('window.demoInit');

$package = (new Package())->addAsset((new JsAsset())->setContent("console.log('demo');"));

$js = (new Builder())
    ->addModule(new Module('demo.module', $package, $profile))
    ->addExtension('ui.webpacker', false)
    ->stringify();

var_dump(str_contains($js, 'module.setProperties({"color":"red"});'));
var_dump(str_contains($js, 'window.demoInit({});'));
```

Код выведет:

```text
bool(true)
bool(true)
```

## Смотрите также

- [Module — модуль JS-пакета WebPacker](../../module/index.md)
- [LangAsset — языковой ресурс пакета](../lang-asset/index.md)
- [Builder::getModules](../../builder/get-modules.md)
