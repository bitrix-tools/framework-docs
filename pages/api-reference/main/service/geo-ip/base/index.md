---
title: Base — базовый класс обработчика геолокации
description: Абстрактный класс Bitrix\Main\Service\GeoIp\Base — основа обработчиков геолокации. Обработчик определяет местоположение по IP-адресу, класс Manager опрашивает обработчики по сортировке. Свой обработчик пишут наследником и подключают через событие onMainGeoIpHandlersBuildList.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\Service\GeoIp`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Класс `Base` — родитель обработчиков геолокации. Обработчик получает геоданные по IP-адресу из своего источника — файла базы, веб-сервиса или расширения PHP. В ядре четыре обработчика, они перечислены в разделе [Готовые обработчики](#implementations).

Код сайта получает геоданные через класс [Manager](../manager/index.md), а не через обработчик. Метод [Manager::getDataResult](../manager/get-data-result.md) перебирает обработчики по возрастанию [getSort](get-sort.md) и возвращает первый успешный результат. Метод пропускает обработчик, если:

- [isInstalled](is-installed.md) или [isActive](is-active.md) возвращает `false`,
- вызов передал язык, которого нет в [getSupportedLanguages](get-supported-languages.md),
- вызов требует поля, которых нет в [getProvidingData](get-providing-data.md),
- [getDataResult](get-data-result.md) вернул `null` или результат с ошибкой.

Объекты обработчиков создает класс `Manager`. В конструктор он передает запись настроек обработчика из [HandlerTable](../handler-table/index.md). Объекты возвращают методы [Manager::getHandlers](../manager/get-handlers.md) и [Manager::getHandlerByClassName](../manager/get-handler-by-class-name.md).

Свой источник геоданных подключают наследником `Base`. Как написать и подключить свой обработчик, описано в статье [Геолокация](../../../../../advanced/geolocation.md#custom-handler).

## Методы класса {#methods}

| Метод | Описание | С версии |
| --- | --- | --- |
| [getId](get-id.md) | Возвращает идентификатор записи настроек обработчика | |
| [getSort](get-sort.md) | Возвращает значение сортировки, по которому `Manager` упорядочивает обработчики | |
| [isActive](is-active.md) | Проверяет, включен ли обработчик в настройках | |
| [getTitle](get-title.md) | Возвращает название обработчика. Абстрактный метод | |
| [getDescription](get-description.md) | Возвращает описание обработчика. Абстрактный метод | |
| [getDataResult](get-data-result.md) | Возвращает геоданные для IP-адреса. Абстрактный метод | |
| [getSupportedLanguages](get-supported-languages.md) | Возвращает коды языков, на которых обработчик возвращает названия | |
| [isInstalled](is-installed.md) | Проверяет, готов ли обработчик к работе | |
| [getConfigForAdmin](get-config-for-admin.md) | Возвращает описание полей настроек для формы обработчика в административном разделе | |
| [createConfigField](create-config-field.md) | Собирает настройки обработчика из значений формы | |
| [getProvidingData](get-providing-data.md) | Возвращает набор полей, которые обработчик заполняет | |

## Готовые обработчики {#implementations}

Класс `Manager` подключает четыре обработчика из пространства имен `Bitrix\Main\Service\GeoIp`. Публичных методов сверх методов `Base` у них нет, отличаются источник данных, условия готовности и настройки. Настройки обработчик хранит в поле `CONFIG` своей записи [HandlerTable](../handler-table/index.md#fields).

| Класс | Источник данных | Готов к работе, если | Языки | Ключи `CONFIG` |
| --- | --- | --- | --- | --- |
| `GeoIP2` | Локальный файл базы GeoIP2 или GeoLite2 в формате MMDB | Ключ `FILE` не пустой и файл по этому пути существует | `de`, `en`, `es`, `fr`, `ja`, `pt-BR`, `ru`, `zh-CN` | `TYPE` — тип базы `city` или `country`, по умолчанию `city`. `FILE` — путь к файлу базы |
| `MaxMind` | HTTP-запрос к веб-сервису MaxMind | Ключи `USER_ID` и `LICENSE_KEY` не пустые | `de`, `en`, `es`, `fr`, `ja`, `pt-BR`, `ru`, `zh-CN` | `SERVICE` — веб-сервис `GeoLite2Country`, `GeoLite2City`, `GeoIP2Country`, `GeoIP2City` или `GeoIP2Insights`, по умолчанию `GeoIP2City`. `USER_ID` и `LICENSE_KEY` — учетные данные MaxMind |
| `Extension` | Функции расширения PHP `geoip` | Есть функция `geoip_db_avail` | `en` | Настроек нет |
| `SypexGeo` | HTTP-запрос к веб-сервису Sypex Geo | Всегда | `en`, `ru` | `KEY` — ключ сервиса, необязательный |

Набор полей, который обработчики `GeoIP2` и `MaxMind` возвращают из [getProvidingData](get-providing-data.md), зависит от настроек. Для базы `country` и сервисов `GeoLite2Country`, `GeoIP2Country` это континент и страна, как в [ProvidingData::createForCountry](../providing-data/create-for-country.md). Для остальных баз и сервисов — также регион, город, координаты и другие поля, как в [ProvidingData::createForCity](../providing-data/create-for-city.md).

Обработчик `Extension` заполняет поля в зависимости от того, какие базы расширения `geoip` доступны на сервере. В описании обработчика сказано, что формат устарел и не поддерживается.

Класс `SypexGeo` объявлен как `final`.

## Смотрите также

- [Manager](../manager/index.md)
- [HandlerTable](../handler-table/index.md)
- [Result](../result/index.md)
- [Data](../data/index.md)
- [ProvidingData](../providing-data/index.md)
- [Геолокация](../../../../../advanced/geolocation.md#custom-handler)
