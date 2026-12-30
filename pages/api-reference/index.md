---
title: Справочник API Bitrix Framework
description: Классы и методы Bitrix Framework, сгруппированные по модулям.
---

Справочник описывает классы и методы Bitrix Framework. На странице метода есть сигнатура, параметры, возвращаемое значение, исключения и пример кода.

Сейчас справочник охватывает более 450 классов и интерфейсов [главного модуля main](main/index.md), классы [модуля highloadblock](highloadblock/index.md) и семнадцать классов [модуля Информационные блоки iblock](iblock/index.md) для работы с элементами, разделами, инфоблоками, свойствами и типами инфоблоков. Другие классы iblock и классы остальных модулей добавим позже.

## Основные классы {#main-classes}

В таблице — основные классы для частых задач. Полный список с назначением каждого класса — на страницах [Главный модуль main](main/index.md), [Модуль Highload-блоки highloadblock](highloadblock/index.md) и [Модуль Информационные блоки iblock](iblock/index.md).

| Задача | Классы |
| --- | --- |
| Приложение, запрос и ответ | [Application](main/application/index.md), [HttpRequest](main/http-request/index.md), [HttpResponse](main/http-response/index.md), [Server](main/server/index.md), [Context](main/context/index.md) |
| Ошибки и результат операций | [Result](main/result/index.md), [Error](main/error/index.md), [Исключения модуля](main/exceptions/index.md) |
| События и модули | [EventManager](main/event-manager/index.md), [Event](main/event/index.md), [ModuleManager](main/module-manager/index.md), [Loader](main/loader/index.md) |
| База данных | [Connection](main/db/connection/index.md), [SqlHelper](main/db/sql-helper/index.md) |
| ORM | [DataManager](main/orm/data/data-manager/index.md), [Query](main/orm/query/query/index.md), [Entity](main/orm/entity/index.md) |
| Highload-блоки | [HighloadBlockTable](highloadblock/highload-block-table/index.md), [{Имя блока}Table](highloadblock/data-manager/index.md) |
| Контроллеры и маршрутизация | [Controller](main/engine/controller/index.md), [CurrentUser](main/engine/current-user/index.md), [RoutingConfigurator](main/routing/routing-configurator/index.md) |
| HTTP-клиент, адреса и JSON | [HttpClient](main/web/http-client/index.md), [Uri](main/web/uri/index.md), [Json](main/web/json/index.md) |
| Кеш и хранение данных | [Cache](main/data/cache/index.md), [TaggedCache](main/data/tagged-cache/index.md), [SessionInterface](main/session/session-interface/index.md) |
| Дата и время | [DateTime](main/type/date-time/index.md), [Date](main/type/date/index.md) |
| Файлы и каталоги | [IO\File](main/io/file/index.md), [IO\Directory](main/io/directory/index.md), [Image](main/file/image/index.md) |
| Интерфейс и гриды | [Grid](main/grid/grid/index.md), [PageNavigation](main/ui/page-navigation/index.md), [Filter\Options](main/ui/filter/options/index.md), [Asset](main/page/asset/index.md) |
| Пользователи и доступ | [UserTable](main/user-table/index.md), [ApplicationPasswordTable](main/authentication/application-password-table/index.md), [BaseAccessController](main/access/base-access-controller/index.md) |
| Безопасность | [Random](main/security/random/index.md), [Cipher](main/security/cipher/index.md), [Signer](main/security/sign/signer/index.md) |
| Письма, SMS и очереди сообщений | [Mail\Event](main/mail/event/index.md), [Sms\Message](main/sms/message/index.md), [AbstractMessage](main/messenger/entity/abstract-message/index.md) |
| Конфигурация, сервисы и локализация | [Option](main/config/option/index.md), [Configuration](main/config/configuration/index.md), [ServiceLocator](main/di/service-locator/index.md), [Loc](main/localization/loc/index.md) |
| Проверка данных | [ValidationService](main/validation/validation-service/index.md) |
| Инфоблоки | [IblockTable](iblock/iblock-table/index.md), [SectionTable](iblock/section-table/index.md), [ElementTable](iblock/element-table/index.md), [PropertyTable](iblock/property-table/index.md), [CIBlockElement](iblock/ciblock-element/index.md), [CIBlockSection](iblock/ciblock-section/index.md), [CIBlock](iblock/ciblock/index.md), [CIBlockProperty](iblock/ciblock-property/index.md) |
| Журналы и диагностика | [Logger](main/diag/logger/index.md), [Debug](main/diag/debug/index.md), [FileLogger](main/diag/file-logger/index.md) |

Как применять классы вместе, описано в статьях документации. Ссылки на статьи ищите на страницах классов.

## Если класса нет в справочнике {#feedback}

Если не нашли нужный класс, заметили ошибку или хотите предложить, какие классы описать следующими, напишите нам через [обратную связь](../../feedback.md).
