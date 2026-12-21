---
title: Package — набор ресурсов модуля WebPacker
description: Класс Bitrix\Main\Web\WebPacker\Resource\Package хранит ресурсы модуля JS-пакета WebPacker — скрипты, стили, языковые фразы и верстку.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\Web\WebPacker\Resource`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Класс `Package` собирает ресурсы одного модуля JS-пакета WebPacker: скрипты, стили, языковые фразы и верстку. Пакет передают в [Module](../../module/index.md), а модули объединяет в один JS-файл [Builder](../../builder/index.md) или [FileController](../../file-controller/index.md).

Ресурсы — наследники абстрактного класса [Resource\Asset](../asset/index.md): `JsAsset` для скриптов, `CssAsset` для стилей, [LangAsset](../lang-asset/index.md) для языковых фраз, `LayoutAsset` для верстки. У `JsAsset`, `CssAsset` и `LayoutAsset` своих страниц нет.

В ядре пакет собирают двумя способами. Модуль CRM создает `JsAsset` с содержимым встроенного скрипта, кладет его в `Package` и передает пакет в `Module` — метод `getEmbeddedModule` класса `crm/lib/ui/webpack/base.php`. Модуль Landing добавляет в пакет файлы расширения по их путям методом [addAsset](add-asset.md) и собирает из пакета отдельный файл — класс `landing/lib/assets/webpackfile.php`.

## Методы класса {#methods}

| Метод | Описание | С версии |
| --- | --- | --- |
| [getOrderedTypeList](get-ordered-type-list.md) | Возвращает порядок типов ресурсов в пакете | |
| [__construct](construct.md) | Создает пакет из готового списка ресурсов | |
| [addAsset](add-asset.md) | Добавляет ресурс в конец пакета | |
| [getAssets](get-assets.md) | Возвращает ресурсы, все или одного типа | |
| [onDemand](on-demand.md) | Включает режим загрузки ресурсов по адресу | |
| [isOnDemand](is-on-demand.md) | Проверяет, включен ли режим загрузки по адресу | |
| [toArray](to-array.md) | Возвращает ресурсы массивом записей для сборки | |

## Смотрите также

- [Module — модуль JS-пакета WebPacker](../../module/index.md)
- [FileController — сборка пакета в файл](../../file-controller/index.md)
