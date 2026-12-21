---
title: LangAsset — языковой ресурс пакета
description: Класс Bitrix\Main\Web\WebPacker\Resource\LangAsset поставляет языковые фразы модуля в JS-пакет WebPacker.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\Web\WebPacker\Resource`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Класс `LangAsset` передает в JS-пакет языковые фразы модуля. Ресурс кладут в пакет [Package](../package/index.md), пакет — в [Module](../../module/index.md), а сборка превращает фразы в объект `module.messages`.

Путь указывают к файлу модуля, а не к языковому файлу: `Loc::loadLanguageFile` сам находит каталог `lang` с нужным языком. Например, для `/bitrix/modules/main/classes/general/time.php` читаются фразы из `/bitrix/modules/main/lang/<язык>/classes/general/time.php`. Путь внутри каталога `lang` фраз не дает.

Фразы можно и не читать из файла: массив `[код => фраза]` передают методом [Asset::setContent](../asset/set-content.md).

## Методы класса {#methods}

| Метод | Описание | С версии |
| --- | --- | --- |
| [useAllLangs](use-all-langs.md) | Включает чтение фраз для всех языков | |
| [toCamelCase](to-camel-case.md) | Переводит коды фраз в camelCase | |
| [deletePrefixes](delete-prefixes.md) | Убирает префиксы из кодов фраз | |

## Реализация методов базового класса {#implemented-methods}

| Метод | Особенность реализации |
| --- | --- |
| [Asset::getContent](../asset/get-content.md) | Возвращает не строку, а массив `[язык => [код => фраза]]`. Своей страницы у метода нет — описание ниже |
| [Asset::isExists](../asset/is-exists.md) | Всегда возвращает `true`: наличие языкового файла не проверяется |

### Как getContent собирает фразы

| Что задано у ресурса | Что возвращает `getContent` |
| --- | --- |
| Массив фраз в [setContent](../asset/set-content.md) | Массив под текущим языком: `[Loc::getCurrentLang() => фразы]` |
| Путь к файлу модуля | Фразы из языкового файла для текущего языка. После [useAllLangs](use-all-langs.md) — для всех языков каталога `/bitrix/modules/main/lang/` |
| Ничего | Пустой массив |

Языки, для которых фраз нет, в результат не попадают.

## Как фразы попадают в пакет {#converter}

Сборка берет фразы только при профиле модуля:

1. `Converter` вызывает `getContent` у каждого языкового ресурса модуля и передает в [useAllLangs](use-all-langs.md) значение из профиля.
2. Коды фраз очищаются методом [deletePrefixes](delete-prefixes.md) с префиксами из профиля, затем [toCamelCase](to-camel-case.md), если профиль включает camelCase.
3. Фразы объединяются по языкам. Если язык один, объект в JS остается плоским.
4. Загрузчик получает `module.language`, `module.languages` и `module.messages`.

Без профиля фразы в пакет не попадают: сборка пишет пустой `module.messages`. Настройки профиля описаны на странице [Profile](../profile/index.md).

## Примеры

**Пример.** Код берет фразы из массива и из файла модуля:

```php
<?php
use Bitrix\Main\Web\WebPacker\Resource\LangAsset;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$inline = (new LangAsset())->setContent([
    'DEMO_ORDER_TITLE' => 'Заказ №42',
    'DEMO_ORDER_STATUS' => 'Принят',
]);

$content = $inline->getContent();
echo implode(', ', array_keys($content)) . PHP_EOL;
echo implode(', ', array_keys($content['ru'])) . PHP_EOL;

$file = new LangAsset('/bitrix/modules/main/classes/general/time.php');
echo json_encode($file->getContent(), JSON_UNESCAPED_UNICODE) . PHP_EOL;
```

Код выведет:

```text
ru
DEMO_ORDER_TITLE, DEMO_ORDER_STATUS
{"ru":{"tz_local_time":"(локальное время сервера)"}}
```

## Смотрите также

- [Asset — ресурс сборки WebPacker](../asset/index.md)
- [Profile — профиль модуля в сборке](../profile/index.md)
- [Package — набор ресурсов модуля](../package/index.md)
