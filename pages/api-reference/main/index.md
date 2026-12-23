---
title: Главный модуль main
description: Классы главного модуля Bitrix Framework, сгруппированные по подсистемам.
---

## Классы

| Класс | Пространство имен | Назначение |
| --- | --- | --- |
| [Application](application/index.md) | `Bitrix\Main` | Дает доступ к контексту запроса, базе данных, кешу, в том числе тегированному, сессиям и фоновым задачам |
| [HttpApplication](http-application/index.md) | `Bitrix\Main` | Обрабатывает HTTP-запрос к сайту и запускает контроллеры |
| [Error](error/index.md) | `Bitrix\Main` | Хранит сообщение, код и дополнительные данные ошибки |
| [ErrorCollection](error-collection/index.md) | `Bitrix\Main` | Хранит список ошибок и ищет ошибку по коду |
| [Errorable](errorable/index.md) | `Bitrix\Main` | Описывает объект, который отдает накопленные ошибки списком и по коду |
| [ErrorableImplementation](errorable-implementation/index.md) | `Bitrix\Main` | Добавляет в класс готовые методы чтения ошибок из коллекции |
| [Исключения модуля](exceptions/index.md) | `Bitrix\Main` | Описывают ошибки ядра — базовый класс `SystemException` и исключения аргументов, базы данных, файлов, доступа, контроллеров, очередей и HTTP-клиента |
| [EventManager](event-manager/index.md) | `Bitrix\Main` | Добавляет и регистрирует обработчики событий и отправляет события |
| [ModuleManager](module-manager/index.md) | `Bitrix\Main` | Проверяет, установлен ли модуль, возвращает версии, регистрирует модули и удаляет их регистрацию |
| [Result](result/index.md) | `Bitrix\Main` | Хранит признак успеха, ошибки и данные результата операции |
| [EventResult](event-result/index.md) | `Bitrix\Main` | Хранит тип результата и данные обработчика события |
| [UserTable](user-table/index.md) | `Bitrix\Main` | Читает данные пользователей через ORM и обновляет поисковый индекс пользователей |
| [UserAccessTable](user-access-table/index.md) | `Bitrix\Main` | Хранит коды доступа пользователей и проверяет длину кода и идентификатора провайдера |
| [GroupTable](group-table/index.md) | `Bitrix\Main` | Читает через ORM группы пользователей из таблицы `b_group`: название, активность, символьный код и политику безопасности |
| [TaskTable](task-table/index.md) | `Bitrix\Main` | Читает уровни доступа — именованные наборы операций с буквой — и проверяет длину их полей |
| [TaskOperationTable](task-operation-table/index.md) | `Bitrix\Main` | Связывает уровни доступа с операциями и показывает, какие действия разрешает уровень |
| [UserGroupTable](user-group-table/index.md) | `Bitrix\Main` | Хранит привязки пользователей к группам с датами начала и окончания членства |
| [OperationTable](operation-table/index.md) | `Bitrix\Main` | Хранит операции модулей, из которых состоят уровни доступа |
| [GroupTaskTable](group-task-table/index.md) | `Bitrix\Main` | Связывает группы пользователей с уровнями доступа |
| [UserFieldTable](user-field-table/index.md) | `Bitrix\Main` | Читает описания пользовательских полей и подключает поля к ORM-классам |
| [UserCounterTable](user-counter-table/index.md) | `Bitrix\Main` | Хранит счетчики пользователей по сайтам |
| [UserAuthActionTable](user-auth-action-table/index.md) | `Bitrix\Main` | Хранит действия, которые ядро выполняет с сессией пользователя, — выход и обновление данных |
| [UserPhoneAuthTable](user-phone-auth-table/index.md) | `Bitrix\Main` | Хранит номера телефонов для входа и проверяет их формат |
| [UserIndexTable](user-index-table/index.md) | `Bitrix\Main` | Хранит поисковый индекс пользователей |
| [FinderDestTable](finder-dest-table/index.md) | `Bitrix\Main` | Хранит недавно выбранные элементы диалога выбора |
| [HttpResponse](http-response/index.md) | `Bitrix\Main` | Хранит статус, заголовки, cookie и тело HTTP-ответа и отправляет их клиенту |
| [Response](response/index.md) | `Bitrix\Main` | Служит базовым классом ответа — хранит и отправляет содержимое |
| [Context](context/index.md) | `Bitrix\Main` | Хранит запрос, ответ, сервер, сайт, язык и региональные настройки текущего запроса |
| [HttpContext](http-context/index.md) | `Bitrix\Main` | Хранит контекст HTTP-запроса и меняет адрес текущего запроса |
| [Event](event/index.md) | `Bitrix\Main` | Создает событие модуля, отправляет его обработчикам и собирает результаты |
| [Loader](loader/index.md) | `Bitrix\Main` | Подключает модули и регистрирует пространства имен и классы для автозагрузки |
| [Request](request/index.md) | `Bitrix\Main` | Задает общие методы запроса: запрошенная страница, административный раздел, AJAX-запрос, фильтры параметров |
| [HttpRequest](http-request/index.md) | `Bitrix\Main` | Читает параметры GET и POST, cookie, файлы, заголовки, тело JSON и метод HTTP-запроса |
| [Server](server/index.md) | `Bitrix\Main` | Читает данные окружения сервера — корень сайта, хост, адрес клиента и параметры запроса |
| [SiteTable](site-table/index.md) | `Bitrix\Main` | Читает сайты через ORM, находит сайт по домену и возвращает сайт и язык по умолчанию |
| [SiteDomainTable](site-domain-table/index.md) | `Bitrix\Main` | Хранит домены сайтов |
| [SiteTemplateTable](site-template-table/index.md) | `Bitrix\Main` | Хранит шаблоны сайта и условия их подключения |
| [UrlRewriter](url-rewriter/index.md) | `Bitrix\Main` | Читает и меняет правила ЧПУ в файле `urlrewrite.php` |
| [XmlWriter](xml-writer/index.md) | `Bitrix\Main` | Записывает XML в файл по частям |
| [UuidGenerator](uuid-generator/index.md) | `Bitrix\Main` | Создает идентификатор UUID версии 4 |
| [AccessCode](access/access-code/index.md) | `Bitrix\Main\Access` | Разбирает код доступа вида `U1` или `DR15` на тип объекта, префикс и идентификатор, проверяет формат кода |
| [AccessibleController](access/accessible-controller/index.md) | `Bitrix\Main\Access` | Описывает контроллер доступа. Проверяет право пользователя на действие с объектом, возвращает модель пользователя и фильтр доступных записей |
| [AccessibleItem](access/accessible-item/index.md) | `Bitrix\Main\Access` | Описывает объект, доступ к которому проверяет контроллер доступа: создает объект по идентификатору и возвращает идентификатор |
| [BaseAccessController](access/base-access-controller/index.md) | `Bitrix\Main\Access` | Проверяет право пользователя на действие с объектом через классы правил и строит фильтр доступных записей. Свой контроллер доступа пишут наследником |
| [DataManager](access/entity/data-manager/index.md) | `Bitrix\Main\Access\Entity` | Задает основу ORM-классов подсистемы прав. Добавляет метод `deleteList`, который удаляет записи по фильтру одним запросом `DELETE` без событий ORM |
| [Event](access/event/event/index.md) | `Bitrix\Main\Access\Event` | Событие проверки прав, которое контроллер доступа отправляет до и после проверки правила. Собирает решения обработчиков: один запрет отменяет разрешения остальных |
| [EventResult](access/event/event-result/index.md) | `Bitrix\Main\Access\Event` | Хранит решение обработчика события проверки прав — разрешить или запретить доступ. Учитывается при проверке в `BaseAccessController::check` |
| [AbstractAccessFilter](access/filter/abstract-access-filter/index.md) | `Bitrix\Main\Access\Filter` | Задает основу фильтра доступа: реализует `AccessFilter`, хранит контроллер и модель пользователя. Наследник реализует только `getFilter` |
| [AccessFilter](access/filter/access-filter/index.md) | `Bitrix\Main\Access\Filter` | Описывает фильтр выборки по правам доступа: реализация превращает права пользователя в условия фильтра ORM |
| [FilterFactory](access/filter/filter-factory/index.md) | `Bitrix\Main\Access\Filter` | Объявляет фабрику фильтров доступа: по действию и контроллеру прав создает фильтр или возвращает `null`. Фабрика по умолчанию в `BaseAccessController` — `FilterControllerFactory` |
| [AccessPermissionTable](access/permission/access-permission-table/index.md) | `Bitrix\Main\Access\Permission` | Задает основу ORM-класса прав ролей. Не дает разрешить право при запрещенном родителе и запрещает дочерние права при запрете родителя |
| [AccessiblePermissionDictionary](access/permission/accessible-permission-dictionary/index.md) | `Bitrix\Main\Access\Permission` | Описывает словарь прав модуля: тип, название, список прав и путь предков права. Основа реализации — `PermissionDictionary` |
| [PermissionDictionary](access/permission/permission-dictionary/index.md) | `Bitrix\Main\Access\Permission` | Задает основу словаря прав модуля. Наследник объявляет права константами, а методы класса отдают описание, название, тип, список прав и путь предков |
| [AccessRoleRelationTable](access/role/access-role-relation-table/index.md) | `Bitrix\Main\Access\Role` | Задает основу ORM-класса связей ролей. Связывает роль с кодом доступа пользователя, отдела или группы |
| [AccessRoleTable](access/role/access-role-table/index.md) | `Bitrix\Main\Access\Role` | Задает основу ORM-класса ролей. Хранит идентификатор и название роли |
| [AccessibleRoleDictionary](access/role/accessible-role-dictionary/index.md) | `Bitrix\Main\Access\Role` | Описывает словарь ролей модуля: возвращает название роли по ее коду. Основа реализации — `RoleDictionary` |
| [RoleDictionary](access/role/role-dictionary/index.md) | `Bitrix\Main\Access\Role` | Задает основу словаря ролей модуля. Переводит код системной роли в название на языке интерфейса |
| [RoleUtil](access/role/role-util/index.md) | `Bitrix\Main\Access\Role` | Управляет ролями подсистемы прав модуля. Создает и удаляет роли, назначает их кодам доступа и сохраняет права роли |
| [AbstractRule](access/rule/abstract-rule/index.md) | `Bitrix\Main\Access\Rule` | Задает основу правила, которое решает, разрешено ли пользователю одно действие с объектом. Свое правило пишут наследником, по одному классу на действие |
| [RuleFactory](access/rule/rule-factory/index.md) | `Bitrix\Main\Access\Rule` | Объявляет фабрику правил доступа: по действию и контроллеру прав создает правило или возвращает `null`. Фабрика по умолчанию в `BaseAccessController` — `RuleControllerFactory` |
| [RuleInterface](access/rule/rule-interface/index.md) | `Bitrix\Main\Access\Rule` | Описывает правило доступа: конструктор получает контроллер прав, метод `execute` решает, разрешено ли действие с объектом |
| [RuleControllerFactory](access/rule/factory/rule-controller-factory/index.md) | `Bitrix\Main\Access\Rule\Factory` | Находит класс правила доступа по строке действия и создает его объект. Служит фабрикой правил по умолчанию в `BaseAccessController` |
| [AccessibleUser](access/user/accessible-user/index.md) | `Bitrix\Main\Access\User` | Описывает пользователя, право которого проверяет контроллер доступа: возвращает идентификатор, имя, роли, отделы, коды доступа, признак администратора и значения прав |
| [UserModel](access/user/user-model/index.md) | `Bitrix\Main\Access\User` | Описывает пользователя для проверки прав: отделы, коды доступа, признак администратора, а роли и права задает наследник |
| [UserSubordinate](access/user/user-subordinate/index.md) | `Bitrix\Main\Access\User` | Определяет связь двух пользователей по структуре компании: тот же пользователь, коллега по отделу, подчиненный или руководитель. Нужен модуль `intranet` |
| [Application](authentication/application/index.md) | `Bitrix\Main\Authentication` | Задает основу приложения для паролей приложений. Наследник перечисляет адреса, которые открываются при входе по такому паролю |
| [ApplicationManager](authentication/application-manager/index.md) | `Bitrix\Main\Authentication` | Собирает приложения для паролей приложений и проверяет адрес запроса для приложения |
| [ApplicationPasswordTable](authentication/application-password-table/index.md) | `Bitrix\Main\Authentication` | Хранит пароли приложений через ORM, генерирует пароль и находит пароль по введенному значению |
| [Context](authentication/context/index.md) | `Bitrix\Main\Authentication` | Хранит способ входа пользователя, приложение, признак второго фактора и внешний источник |
| [Method](authentication/method/index.md) | `Bitrix\Main\Authentication` | Перечисляет способы входа пользователя |
| [ShortCode](authentication/short-code/index.md) | `Bitrix\Main\Authentication` | Создает и проверяет шестизначный код для входа по почте |
| [Rule](authentication/policy/rule/index.md) | `Bitrix\Main\Authentication\Policy` | Описывает правило политики безопасности: название, значение и группу, которая его задала |
| [RulesCollection](authentication/policy/rules-collection/index.md) | `Bitrix\Main\Authentication\Policy` | Хранит политику безопасности пользователя: требования к паролю, сессии и попыткам входа |
| [AbstractCommand](command/abstract-command/index.md) | `Bitrix\Main\Command` | Служит базовым классом команды: проверяет данные, выполняет действие и возвращает результат |
| [CommandInterface](command/command-interface/index.md) | `Bitrix\Main\Command` | Задает контракт команды с одним методом `run`, который выполняет команду и возвращает результат |
| [AbstractStorage](composite/data/abstract-storage/index.md) | `Bitrix\Main\Composite\Data` | Описывает хранилище статических копий страниц композитного сайта |
| [CacheProvider](composite/data/cache-provider/index.md) | `Bitrix\Main\Composite\Data` | Описывает провайдер, который запрещает кешировать страницу и разделяет копии по посетителям |
| [Configuration](config/configuration/index.md) | `Bitrix\Main\Config` | Читает и меняет секции конфигурационных PHP-файлов |
| [Ini](config/ini/index.md) | `Bitrix\Main\Config` | Читает директивы `php.ini` как логическое значение или число и поднимает предел `pcre.backtrack_limit` |
| [Option](config/option/index.md) | `Bitrix\Main\Config` | Читает и меняет параметры модулей в базе данных |
| [Culture](context/culture/index.md) | `Bitrix\Main\Context` | Хранит региональные настройки — форматы даты, времени и имени, первый день недели, кодировку и разделители чисел |
| [Export](controller/export/index.md) | `Bitrix\Main\Controller` | Служит основой контроллера пошаговой выгрузки списка в файл CSV или Excel |
| [Base](controller/filter/base/index.md) | `Bitrix\Main\Controller\Filter` | Служит основой контроллера, который отдает поля фильтра `main.ui.filter` по запросу |
| [Cache](data/cache/index.md) | `Bitrix\Main\Data` | Кеширует данные и HTML-вывод в файлах, Redis или Memcache |
| [KeyValueEngine](data/cache/key-value-engine/index.md) | `Bitrix\Main\Data\Cache` | Служит базовым классом механизма хранения кеша «ключ — значение» |
| [TaggedCache](data/tagged-cache/index.md) | `Bitrix\Main\Data` | Помечает кеш тегами и сбрасывает кеш по тегу |
| [ManagedCache](data/managed-cache/index.md) | `Bitrix\Main\Data` | Кеширует выборки модуля и сбрасывает кеш при изменении данных |
| [CacheEngineInterface](data/cache-engine-interface/index.md) | `Bitrix\Main\Data` | Описывает механизм, который хранит кеш класса `Cache` |
| [CacheEngineStatInterface](data/cache-engine-stat-interface/index.md) | `Bitrix\Main\Data` | Описывает механизм кеша, который сообщает размер и путь последнего чтения или записи |
| [Connection](data/connection/index.md) | `Bitrix\Main\Data` | Служит базовым классом соединения с базой данных или хранилищем NoSQL |
| [ConnectionPool](data/connection-pool/index.md) | `Bitrix\Main\Data` | Создает именованные соединения и выбирает для SQL-запроса основной или подчиненный сервер |
| [NosqlConnection](data/nosql-connection/index.md) | `Bitrix\Main\Data` | Добавляет к соединению с Redis, Memcache или Memcached чтение и запись по ключу |
| [ConnectionConfigurator](data/configurator/connection-configurator/index.md) | `Bitrix\Main\Data\Configurator` | Хранит настройки NoSQL-соединения и готовит список серверов |
| [StorageInterface](data/storage/storage-interface/index.md) | `Bitrix\Main\Data\Storage` | Описывает хранилище «ключ — значение» по стандарту PSR-16 |
| [PersistentStorageInterface](data/storage/persistent-storage-interface/index.md) | `Bitrix\Main\Data\Storage` | Описывает постоянное хранилище «ключ — значение» в базе данных |
| [ConnectionBasedPersistentStorage](data/storage/connection-based-persistent-storage/index.md) | `Bitrix\Main\Data\Storage` | Хранит значения по ключу в базе данных на заданное время |
| [SessionLocalStorage](data/local-storage/session-local-storage/index.md) | `Bitrix\Main\Data\LocalStorage` | Хранит данные текущей сессии под отдельным именем и работает как массив |
| [StorageInterface](data/local-storage/storage/storage-interface/index.md) | `Bitrix\Main\Data\LocalStorage\Storage` | Описывает, где хранить данные локальных хранилищ сессии — в кеше или в сессии |
| [CacheEngineInterface](data/local-storage/storage/cache-engine-interface/index.md) | `Bitrix\Main\Data\LocalStorage\Storage` | Отмечает механизм кеша, в котором ядро может хранить данные локальных хранилищ сессии |
| [Connection](db/connection/index.md) | `Bitrix\Main\DB` | Выполняет SQL-запросы, управляет транзакциями и структурой таблиц |
| [MysqliConnection](db/mysqli-connection/index.md) | `Bitrix\Main\DB` | Реализует соединение с MySQL через расширение `mysqli` |
| [PgsqlConnection](db/pgsql-connection/index.md) | `Bitrix\Main\DB` | Реализует соединение с PostgreSQL |
| [Result](db/result/index.md) | `Bitrix\Main\DB` | Читает строки результата запроса и преобразует значения |
| [ResultIterator](db/result-iterator/index.md) | `Bitrix\Main\DB` | Обходит строки результата запроса в цикле `foreach` |
| [ArrayResult](db/array-result/index.md) | `Bitrix\Main\DB` | Отдает строки массива как результат запроса |
| [Order](db/order/index.md) | `Bitrix\Main\DB` | Задает направление сортировки — по возрастанию или по убыванию |
| [MysqliResult](db/mysqli-result/index.md) | `Bitrix\Main\DB` | Реализует результат запроса MySQL |
| [PgsqlResult](db/pgsql-result/index.md) | `Bitrix\Main\DB` | Реализует результат запроса PostgreSQL |
| [SqlHelper](db/sql-helper/index.md) | `Bitrix\Main\DB` | Экранирует значения и имена, строит SQL под тип базы данных |
| [MysqliSqlHelper](db/mysqli-sql-helper/index.md) | `Bitrix\Main\DB` | Реализует экранирование и SQL-выражения для MySQL |
| [PgsqlSqlHelper](db/pgsql-sql-helper/index.md) | `Bitrix\Main\DB` | Реализует экранирование и SQL-выражения для PostgreSQL |
| [SqlExpression](db/sql-expression/index.md) | `Bitrix\Main\DB` | Подставляет произвольное SQL-выражение в запрос с экранированием значений |
| [ServiceLocator](di/service-locator/index.md) | `Bitrix\Main\DI` | Регистрирует сервисы и создает их объекты с подстановкой зависимостей |
| [Logger](diag/logger/index.md) | `Bitrix\Main\Diag` | Служит базовым классом логгеров PSR-3: уровень, форматирование и запись сообщений |
| [LoggerFactory](diag/logger-factory/index.md) | `Bitrix\Main\Diag` | Создает логгер по идентификатору из настроек `.settings.php` или логгер по умолчанию |
| [LoggerRegistry](diag/logger-registry/index.md) | `Bitrix\Main\Diag` | Хранит признак включения журнала по его идентификатору |
| [FileLogger](diag/file-logger/index.md) | `Bitrix\Main\Diag` | Пишет сообщения логгера в файл и ограничивает его размер |
| [LogFormatter](diag/log-formatter/index.md) | `Bitrix\Main\Diag` | Подставляет значения из контекста в метки сообщения логгера и превращает дату, исключение и стек вызовов в текст |
| [LogFormatterInterface](diag/log-formatter-interface/index.md) | `Bitrix\Main\Diag` | Описывает форматтер, который превращает сообщение логгера и контекст в готовую строку |
| [EventLogger](diag/event-logger/index.md) | `Bitrix\Main\Diag` | Пишет сообщения логгера в журнал событий |
| [Debug](diag/debug/index.md) | `Bitrix\Main\Diag` | Выводит отладочные данные, пишет их в файл и замеряет время выполнения кода |
| [ExceptionHandler](diag/exception-handler/index.md) | `Bitrix\Main\Diag` | Обрабатывает ошибки и исключения приложения, пишет их в журнал и выводит сообщение |
| [ExceptionHandlerLog](diag/exception-handler-log/index.md) | `Bitrix\Main\Diag` | Описывает журнал обработчика исключений: типы записей, уровни PSR-3 и методы записи |
| [IExceptionHandlerOutput](diag/i-exception-handler-output/index.md) | `Bitrix\Main\Diag` | Описывает объект, который показывает сообщение о необработанном исключении |
| [SqlTracker](diag/sql-tracker/index.md) | `Bitrix\Main\Diag` | Собирает сведения о SQL-запросах соединения: число, время, текст и стек вызовов |
| [SqlTrackerQuery](diag/sql-tracker-query/index.md) | `Bitrix\Main\Diag` | Хранит сведения об одном SQL-запросе, который записал трассировщик |
| [StopWatch](diag/stop-watch/index.md) | `Bitrix\Main\Diag` | Измеряет время участка кода и накапливает его в секундах |
| [Base](engine/action-filter/base/index.md) | `Bitrix\Main\Engine\ActionFilter` | Задает общие методы фильтров, которые выполняются до и после действия контроллера |
| [Csrf](engine/action-filter/csrf/index.md) | `Bitrix\Main\Engine\ActionFilter` | Проверяет CSRF-токен перед AJAX-действием контроллера |
| [HttpMethod](engine/action-filter/http-method/index.md) | `Bitrix\Main\Engine\ActionFilter` | Проверяет HTTP-метод запроса перед действием контроллера |
| [Cors](engine/action-filter/cors/index.md) | `Bitrix\Main\Engine\ActionFilter` | Добавляет в ответ действия заголовки CORS для запросов со страниц другого сайта |
| [FilterAttributeInterface](engine/action-filter/attribute/filter-attribute-interface/index.md) | `Bitrix\Main\Engine\ActionFilter\Attribute` | Описывает атрибут, который добавляет фильтры к действию контроллера |
| [ActionAccess](engine/action-filter/attribute/access/action-access/index.md) | `Bitrix\Main\Engine\ActionFilter\Attribute\Access` | Ограничивает доступ к действию контроллера правом пользователя |
| [AccessCheckStrategyInterface](engine/action-filter/access/access-check-strategy-interface/index.md) | `Bitrix\Main\Engine\ActionFilter\Access` | Описывает стратегию, по которой фильтр проверяет право на действие |
| [ExactParameter](engine/auto-wire/exact-parameter/index.md) | `Bitrix\Main\Engine\AutoWire` | Создает объект для аргумента действия контроллера с заданным классом и именем |
| [Parameter](engine/auto-wire/parameter/index.md) | `Bitrix\Main\Engine\AutoWire` | Создает объект для аргумента действия контроллера с заданным классом |
| [Binder](engine/auto-wire/binder/index.md) | `Bitrix\Main\Engine\AutoWire` | Подбирает значения аргументов метода или функции из источников параметров и правил автоподстановки |
| [Controllerable](engine/contract/controllerable/index.md) | `Bitrix\Main\Engine\Contract` | Описывает класс с AJAX-действиями и настройками фильтров |
| [AccessCheckControllerInterface](engine/contract/access-check-controller-interface/index.md) | `Bitrix\Main\Engine\Contract` | Описывает контроллер, который отдает контроллер прав для проверки доступа к действию |
| [FallbackActionInterface](engine/contract/fallback-action-interface/index.md) | `Bitrix\Main\Engine\Contract` | Описывает контроллер, который обрабатывает запрос к несуществующему действию |
| [RoutableAction](engine/contract/routable-action/index.md) | `Bitrix\Main\Engine\Contract` | Описывает класс действия, который можно указать обработчиком маршрута |
| [CurrentUser](engine/current-user/index.md) | `Bitrix\Main\Engine` | Возвращает данные, группы и права текущего пользователя |
| [Action](engine/action/index.md) | `Bitrix\Main\Engine` | Подбирает аргументы и выполняет метод `run` действия контроллера, служит базовым классом действий |
| [Controller](engine/controller/index.md) | `Bitrix\Main\Engine` | Выполняет действие AJAX-контроллера с фильтрами, событиями и подбором аргументов, служит базовым классом контроллеров |
| [JsonPayload](engine/json-payload/index.md) | `Bitrix\Main\Engine` | Передает в действие контроллера данные из тела JSON-запроса |
| [AjaxJson](engine/response/ajax-json/index.md) | `Bitrix\Main\Engine\Response` | Формирует ответ JSON с ключами `status`, `data` и `errors` |
| [BFile](engine/response/b-file/index.md) | `Bitrix\Main\Engine\Response` | Отдает из действия контроллера файл, сохраненный через `CFile` |
| [File](engine/response/file/index.md) | `Bitrix\Main\Engine\Response` | Отдает из действия контроллера файл с диска |
| [ResizedImage](engine/response/resized-image/index.md) | `Bitrix\Main\Engine\Response` | Отдает из действия контроллера уменьшенную копию изображения |
| [ContentAreaInterface](engine/response/content-area/content-area-interface/index.md) | `Bitrix\Main\Engine\Response\ContentArea` | Описывает блок HTML-содержимого в ответе действия |
| [DataSectionInterface](engine/response/content-area/data-section-interface/index.md) | `Bitrix\Main\Engine\Response\ContentArea` | Описывает раздел данных в ответе действия |
| [Converter](engine/response/converter/index.md) | `Bitrix\Main\Engine\Response` | Переводит строки, ключи и значения массивов между snake_case, camelCase и регистрами |
| [Page](engine/response/data-type/page/index.md) | `Bitrix\Main\Engine\Response\DataType` | Передает из действия контроллера записи одной страницы списка и общее число записей |
| [Json](engine/response/json/index.md) | `Bitrix\Main\Engine\Response` | Отправляет ответ JSON из действия контроллера или AJAX-скрипта |
| [Redirect](engine/response/redirect/index.md) | `Bitrix\Main\Engine\Response` | Перенаправляет клиента на другой адрес из действия контроллера |
| [Archive](engine/response/zip/archive/index.md) | `Bitrix\Main\Engine\Response\Zip` | Отдает из действия контроллера zip-архив из нескольких файлов |
| [EntryBuilder](engine/response/zip/entry-builder/index.md) | `Bitrix\Main\Engine\Response\Zip` | Создает элементы архива из файлов и каталогов |
| [FileEntry](engine/response/zip/file-entry/index.md) | `Bitrix\Main\Engine\Response\Zip` | Описывает файл в zip-архиве ответа |
| [DirectoryEntry](engine/response/zip/directory-entry/index.md) | `Bitrix\Main\Engine\Response\Zip` | Описывает пустой каталог в zip-архиве ответа |
| [EntryInterface](engine/response/zip/entry-interface/index.md) | `Bitrix\Main\Engine\Response\Zip` | Описывает элемент zip-архива ответа — путь, размер, адрес на сервере и контрольную сумму |
| [UrlManager](engine/url-manager/index.md) | `Bitrix\Main\Engine` | Строит адреса действий контроллеров и компонентов |
| [EntityCollection](entity/entity-collection/index.md) | `Bitrix\Main\Entity` | Хранит набор объектов одного класса, ищет, отбирает и преобразует их |
| [EntityInterface](entity/entity-interface/index.md) | `Bitrix\Main\Entity` | Описывает объект с идентификатором для коллекции `EntityCollection` |
| [EntityCollectionInterface](entity/entity-collection-interface/index.md) | `Bitrix\Main\Entity` | Описывает коллекцию сущностей — перебор, поиск, фильтрацию и преобразование |
| [Image](file/image/index.md) | `Bitrix\Main\File` | Обрабатывает изображение: читает размеры и формат, поворачивает, масштабирует, накладывает фильтр и водяной знак, сохраняет файл. Работу выполняет движок GD или Imagick |
| [Color](file/image/color/index.md) | `Bitrix\Main\File\Image` | Хранит цвет RGBA для фона поворота и текстового водяного знака. Создает цвет из шестнадцатеричной записи и переводит его в `#rrggbb` и `rgba()` |
| [ImageWatermark](file/image/image-watermark/index.md) | `Bitrix\Main\File\Image` | Описывает водяной знак-картинку: файл знака, режим наложения и прозрачность |
| [Info](file/image/info/index.md) | `Bitrix\Main\File\Image` | Хранит сведения об изображении: ширину, высоту, формат и MIME-тип. Объект возвращает `Image::getInfo` |
| [Mask](file/image/mask/index.md) | `Bitrix\Main\File\Image` | Хранит матрицу свертки 3×3 для `Image::filter`. Метод `createSharpen` строит матрицу повышения резкости |
| [Rectangle](file/image/rectangle/index.md) | `Bitrix\Main\File\Image` | Хранит размеры и смещение области изображения. Метод `resize` рассчитывает размеры для масштабирования и обрезки |
| [TextWatermark](file/image/text-watermark/index.md) | `Bitrix\Main\File\Image` | Описывает текстовый водяной знак: текст, файл шрифта TrueType, цвет и ширину надписи |
| [Watermark](file/image/watermark/index.md) | `Bitrix\Main\File\Image` | Задает основу водяного знака: выравнивание, отступ, размер и коэффициент. Рисуются наследники `TextWatermark` и `ImageWatermark` |
| [ComponentParams](filter/component/component-params/index.md) | `Bitrix\Main\Filter\Component` | Собирает параметры компонента `main.ui.filter` из объекта `Filter`. Переданные параметры перекрывают значения по умолчанию |
| [DataProvider](filter/data-provider/index.md) | `Bitrix\Main\Filter` | Задает основу провайдера данных фильтра: наследник описывает поля, их варианты и подготовку значений для выборки |
| [EntitySettings](filter/entity-settings/index.md) | `Bitrix\Main\Filter` | Задает основу настроек фильтра для типа объекта: флаги, тип объекта и идентификатор пользовательских полей |
| [EntityUFDataProvider](filter/entity-uf-data-provider/index.md) | `Bitrix\Main\Filter` | Добавляет в фильтр пользовательские поля объекта и превращает их типы в типы полей фильтра |
| [Factory](filter/factory/index.md) | `Bitrix\Main\Filter` | Создает фильтр по типу объекта через обработчики события `OnBuildFilterFactoryMethods` |
| [Field](filter/field/index.md) | `Bitrix\Main\Filter` | Описывает одно поле фильтра: идентификатор, название, тип и данные. Метод `toArray` превращает поле в массив для `main.ui.filter` |
| [Filter](filter/filter/index.md) | `Bitrix\Main\Filter` | Собирает поля фильтра из провайдеров данных и читает значения фильтра пользователя |
| [Range](filter/range/index.md) | `Bitrix\Main\Filter` | Превращает значения полей диапазона `_from` и `_to` в условия фильтра с операторами сравнения |
| [Settings](filter/settings/index.md) | `Bitrix\Main\Filter` | Хранит идентификатор фильтра для провайдера данных |
| [TabletDataProvider](filter/tablet-data-provider/index.md) | `Bitrix\Main\Filter` | Строит поля фильтра по скалярным полям ORM-класса и сам подбирает тип поля |
| [UserDataProvider](filter/user-data-provider/index.md) | `Bitrix\Main\Filter` | Описывает поля фильтра списка пользователей и скрывает часть полей по правам и настройкам портала |
| [Grid](grid/grid/index.md) | `Bitrix\Main\Grid` | Служит базовым классом грида и объединяет колонки, строки, фильтр, навигацию и панель действий |
| [TabletGrid](grid/tablet-grid/index.md) | `Bitrix\Main\Grid` | Служит базовым классом грида, который создает колонки по полям ORM-класса |
| [Settings](grid/settings/index.md) | `Bitrix\Main\Grid` | Хранит идентификатор грида и режим вывода — HTML или Excel |
| [Context](grid/context/index.md) | `Bitrix\Main\Grid` | Проверяет, отправил ли текущий запрос грид `main.ui.grid`, и определяет запрошенное действие |
| [GridRequest](grid/grid-request/index.md) | `Bitrix\Main\Grid` | Описывает запрос к гриду — идентификатор грида и идентификаторы вызванных действий |
| [GridResponse](grid/grid-response/index.md) | `Bitrix\Main\Grid` | Описывает ответ грида после обработки действия |
| [Declension](grid/declension/index.md) | `Bitrix\Main\Grid` | Выбирает форму слова для числа по правилам русского языка: форму для одного предмета, для двух и для пяти |
| [Action](grid/action/action/index.md) | `Bitrix\Main\Grid\Action` | Описывает действие самого грида и обработку запроса к нему |
| [Columns](grid/column/columns/index.md) | `Bitrix\Main\Grid\Column` | Хранит колонки грида и собирает список полей для выборки ORM |
| [DataProvider](grid/column/data-provider/index.md) | `Bitrix\Main\Grid\Column` | Служит базовым классом провайдера колонок, который описывает колонки грида |
| [TabletColumnsProvider](grid/column/data-provider/tablet-columns-provider/index.md) | `Bitrix\Main\Grid\Column\DataProvider` | Создает колонки грида по скалярным полям ORM-класса |
| [UfColumnsProvider](grid/column/data-provider/uf-columns-provider/index.md) | `Bitrix\Main\Grid\Column\DataProvider` | Создает колонки грида по пользовательским полям объекта |
| [Column](grid/column/column/index.md) | `Bitrix\Main\Grid\Column` | Описывает колонку грида: идентификатор, тип, название, сортировку и редактирование |
| [Config](grid/column/editable/config/index.md) | `Bitrix\Main\Grid\Column\Editable` | Описывает поле редактирования колонки грида |
| [Hint](grid/column/ui/hint/index.md) | `Bitrix\Main\Grid\Column\UI` | Хранит подсказку рядом с названием колонки — текст, вывод текста как HTML и интерактивный режим |
| [Icon](grid/column/ui/icon/index.md) | `Bitrix\Main\Grid\Column\UI` | Хранит иконку перед названием колонки — адрес картинки и подпись для атрибутов title и alt |
| [Layout](grid/column/ui/layout/index.md) | `Bitrix\Main\Grid\Column\UI` | Собирает атрибуты ячейки заголовка и контейнера колонки, хранит признаки счетчика с левым выравниванием и сортировки |
| [ComponentParams](grid/component/component-params/index.md) | `Bitrix\Main\Grid\Component` | Собирает из объекта грида параметры для компонента `main.ui.grid` |
| [GridComponent](grid/component/grid-component/index.md) | `Bitrix\Main\Grid\Component` | Служит базовым классом компонента, который выводит грид |
| [PageNavigationStorage](grid/pagination/page-navigation-storage/index.md) | `Bitrix\Main\Grid\Pagination` | Описывает хранилище номера страницы грида между запросами |
| [Panel](grid/panel/panel/index.md) | `Bitrix\Main\Grid\Panel` | Собирает действия панели от провайдеров, готовит элементы управления и обрабатывает запрос к действию |
| [Action](grid/panel/action/action/index.md) | `Bitrix\Main\Grid\Panel\Action` | Описывает действие панели грида для выбранных строк |
| [DataProvider](grid/panel/action/data-provider/index.md) | `Bitrix\Main\Grid\Panel\Action` | Служит базовым классом провайдера групповых действий панели грида |
| [GroupAction](grid/panel/action/group-action/index.md) | `Bitrix\Main\Grid\Panel\Action` | Служит базовым классом действия панели с выпадающим списком вложенных действий |
| [EditAction](grid/panel/action/edit-action/index.md) | `Bitrix\Main\Grid\Panel\Action` | Служит базовым классом действия «Редактировать» на панели грида |
| [RemoveAction](grid/panel/action/remove-action/index.md) | `Bitrix\Main\Grid\Panel\Action` | Служит базовым классом действия «Удалить» на панели грида |
| [GroupChildAction](grid/panel/action/group/group-child-action/index.md) | `Bitrix\Main\Grid\Panel\Action\Group` | Служит базовым классом вложенного действия — пункта выпадающего списка групповых действий |
| [Snippet](grid/panel/snippet/index.md) | `Bitrix\Main\Grid\Panel` | Строит описания стандартных кнопок и действий панели грида |
| [Onchange](grid/panel/snippet/onchange/index.md) | `Bitrix\Main\Grid\Panel\Snippet` | Собирает действия для ключа `ONCHANGE` элемента панели и дополняет подтверждения текстами по умолчанию |
| [Button](grid/panel/snippet/button/index.md) | `Bitrix\Main\Grid\Panel\Snippet` | Собирает описание кнопки для панели групповых действий |
| [Checkbox](grid/panel/snippet/checkbox/index.md) | `Bitrix\Main\Grid\Panel\Snippet` | Собирает описание флажка для панели групповых действий грида |
| [Action](grid/row/action/action/index.md) | `Bitrix\Main\Grid\Row\Action` | Описывает действие из контекстного меню строки грида |
| [BaseAction](grid/row/action/base-action/index.md) | `Bitrix\Main\Grid\Row\Action` | Служит базовым классом действия строки, которое строит пункт меню из своих свойств |
| [MenuAction](grid/row/action/menu-action/index.md) | `Bitrix\Main\Grid\Row\Action` | Служит базовым классом пункта с вложенным меню для строки грида |
| [DataProvider](grid/row/action/data-provider/index.md) | `Bitrix\Main\Grid\Row\Action` | Служит базовым классом провайдера действий строк, который собирает меню строки |
| [SeparatorAction](grid/row/action/separator-action/index.md) | `Bitrix\Main\Grid\Row\Action` | Добавляет разделитель между пунктами контекстного меню строки |
| [Rows](grid/row/rows/index.md) | `Bitrix\Main\Grid\Row` | Готовит строки грида к выводу и обрабатывает запросы к действиям строк |
| [RowAssembler](grid/row/row-assembler/index.md) | `Bitrix\Main\Grid\Row` | Служит базовым классом сборщика строк, который готовит значения всех колонок |
| [FieldAssembler](grid/row/field-assembler/index.md) | `Bitrix\Main\Grid\Row` | Служит базовым классом сборщика колонок, который задает вид значений |
| [NumberFieldAssembler](grid/row/assembler/field/number-field-assembler/index.md) | `Bitrix\Main\Grid\Row\Assembler\Field` | Форматирует числовые значения колонок грида |
| [ExcelExporter](grid/export/excel-exporter/index.md) | `Bitrix\Main\Grid\Export` | Выгружает грид в файл Excel |
| [Base](grid/uf/base/index.md) | `Bitrix\Main\Grid\Uf` | Добавляет в грид колонки пользовательских полей |
| [User](grid/uf/user/index.md) | `Bitrix\Main\Grid\Uf` | Добавляет в грид пользователей колонки пользовательских полей |
| [GridRequest](grid/ui/grid-request/index.md) | `Bitrix\Main\Grid\UI` | Реализует запрос к гриду для компонента `main.ui.grid`: читает из HTTP-запроса идентификаторы грида, действий панели и строк, флажок «для всех» |
| [GridResponse](grid/ui/grid-response/index.md) | `Bitrix\Main\Grid\UI` | Хранит сообщения и данные ответа грида для компонента `main.ui.grid` и отправляет их клиенту в JSON |
| [GridRequestFactory](grid/ui/request/grid-request-factory/index.md) | `Bitrix\Main\Grid\UI\Request` | Создает объект запроса к гриду из HTTP-запроса |
| [GridResponseFactory](grid/ui/response/grid-response-factory/index.md) | `Bitrix\Main\Grid\UI\Response` | Создает ответ грида из результата действия |
| [Options](grid/options/index.md) | `Bitrix\Main\Grid` | Читает и сохраняет пользовательские настройки грида — колонки, сортировку и размер страницы |
| [Attributes](html/attributes/index.md) | `Bitrix\Main\Html` | Собирает атрибуты HTML-элемента и выводит их строкой с экранированием имен и значений |
| [FileSystemEntry](io/file-system-entry/index.md) | `Bitrix\Main\IO` | Задает общие методы файла и каталога: путь, имя, время изменения, права, удаление и переименование |
| [FileEntry](io/file-entry/index.md) | `Bitrix\Main\IO` | Задает методы файла: расширение, чтение, запись, размер и права |
| [DirectoryEntry](io/directory-entry/index.md) | `Bitrix\Main\IO` | Задает методы каталога: создание, содержимое и подкаталоги |
| [Directory](io/directory/index.md) | `Bitrix\Main\IO` | Создает, удаляет и перебирает каталог на диске |
| [File](io/file/index.md) | `Bitrix\Main\IO` | Читает, записывает и удаляет файл, открывает его для потоковой работы |
| [Path](io/path/index.md) | `Bitrix\Main\IO` | Нормализует и объединяет пути, проверяет имена файлов и переводит пути в URI |
| [Loc](localization/loc/index.md) | `Bitrix\Main\Localization` | Загружает фразы языковых файлов и возвращает фразы по коду |
| [LocalizableMessageInterface](localization/localizable-message-interface/index.md) | `Bitrix\Main\Localization` | Описывает сообщение, которое возвращает текст на заданном языке |
| [LocalizableMessage](localization/localizable-message/index.md) | `Bitrix\Main\Localization` | Хранит код фразы и переводит ее на нужный язык при выводе |
| [LocalizableMessagePlural](localization/localizable-message-plural/index.md) | `Bitrix\Main\Localization` | Откладывает перевод фразы с формой множественного числа и выбирает форму по числу |
| [LanguageTable](localization/language-table/index.md) | `Bitrix\Main\Localization` | Читает языки интерфейса через ORM |
| [CultureTable](localization/culture-table/index.md) | `Bitrix\Main\Localization` | Читает и меняет региональные настройки — форматы дат, чисел и имени |
| [Address](mail/address/index.md) | `Bitrix\Main\Mail` | Разбирает адрес почты вида `Имя <email>` или `email`, проверяет его и собирает значение для заголовка письма |
| [Config](mail/callback/config/index.md) | `Bitrix\Main\Mail\Callback` | Задает обратный адрес письма для уведомлений о доставке и подписывает его идентификатор |
| [Result](mail/callback/result/index.md) | `Bitrix\Main\Mail\Callback` | Хранит статус доставки письма от сервиса отправки и передает его обработчикам события `OnMailEventMailChangeStatus` |
| [Config](mail/smtp/config/index.md) | `Bitrix\Main\Mail\Smtp` | Хранит параметры SMTP-сервера для одной отправки письма и проверяет подключение и авторизацию |
| [Context](mail/context/index.md) | `Bitrix\Main\Mail` | Хранит настройки одной отправки письма: категорию, приоритет, SMTP-конфигурацию, режим соединения, отправителя и ошибку отправки |
| [Converter](mail/converter/index.md) | `Bitrix\Main\Mail` | Переводит HTML-письмо в текст для текстовой версии письма |
| [Event](mail/event/index.md) | `Bitrix\Main\Mail` | Записывает почтовые события в очередь и отправляет письма по шаблонам события |
| [EventMessageCompiler](mail/event-message-compiler/index.md) | `Bitrix\Main\Mail` | Собирает письмо из почтового шаблона и полей события: получателя, тему, заголовки, тело и вложения |
| [EventMessageThemeCompiler](mail/event-message-theme-compiler/index.md) | `Bitrix\Main\Mail` | Выполняет тело почтового шаблона внутри темы оформления и собирает тело письма из пролога, тела и эпилога |
| [Mail](mail/mail/index.md) | `Bitrix\Main\Mail` | Собирает письмо из массива параметров и отправляет его функцией `bxmail` |
| [Multipart](mail/multipart/index.md) | `Bitrix\Main\Mail` | Собирает составную MIME-часть письма из нескольких частей и разделяет их уникальным разделителем |
| [Part](mail/part/index.md) | `Bitrix\Main\Mail` | Описывает одну MIME-часть письма: заголовки и тело, кодирование и сборку строки части |
| [Sender](mail/sender/index.md) | `Bitrix\Main\Mail` | Управляет записями отправителей писем: создает и подтверждает отправителя, хранит SMTP-настройки и лимит писем |
| [Tracking](mail/tracking/index.md) | `Bitrix\Main\Mail` | Строит ссылки прочтения, перехода и отписки и передает события о действиях получателя модулю, который отправил письмо |
| [AbstractMessage](messenger/entity/abstract-message/index.md) | `Bitrix\Main\Messenger\Entity` | Отправляет сообщение в очередь, служит базовым классом сообщений |
| [DelayParam](messenger/entity/processing-param/delay-param/index.md) | `Bitrix\Main\Messenger\Entity\ProcessingParam` | Откладывает обработку сообщения очереди на заданное время |
| [ItemIdParam](messenger/entity/processing-param/item-id-param/index.md) | `Bitrix\Main\Messenger\Entity\ProcessingParam` | Помечает сообщение очереди идентификатором объекта |
| [Numerator](numerator/numerator/index.md) | `Bitrix\Main\Numerator` | Создает, сохраняет и загружает нумератор, выдает номера по шаблону |
| [Hashable](numerator/hashable/index.md) | `Bitrix\Main\Numerator` | Сообщает нумератору хеш счетчика, например идентификатор компании |
| [NumberGenerator](numerator/generator/number-generator/index.md) | `Bitrix\Main\Numerator\Generator` | Подставляет значение слова в шаблон номера, служит базовым классом генераторов |
| [SequentNumberGenerator](numerator/generator/sequent-number-generator/index.md) | `Bitrix\Main\Numerator\Generator` | Подставляет в номер число из счетчика нумератора |
| [DateNumberGenerator](numerator/generator/date-number-generator/index.md) | `Bitrix\Main\Numerator\Generator` | Подставляет в номер текущий день, месяц и год |
| [PrefixNumberGenerator](numerator/generator/prefix-number-generator/index.md) | `Bitrix\Main\Numerator\Generator` | Подставляет вместо `{PREFIX}` строку из настроек нумератора |
| [RandomNumberGenerator](numerator/generator/random-number-generator/index.md) | `Bitrix\Main\Numerator\Generator` | Подставляет вместо `{RANDOM}` случайную строку из заглавных латинских букв и цифр |
| [DynamicConfigurable](numerator/generator/contract/dynamic-configurable/index.md) | `Bitrix\Main\Numerator\Generator\Contract` | Принимает в генератор данные объекта, для которого выдают номер |
| [Sequenceable](numerator/generator/contract/sequenceable/index.md) | `Bitrix\Main\Numerator\Generator\Contract` | Описывает генератор, который ведет счетчик номеров в базе данных |
| [UserConfigurable](numerator/generator/contract/user-configurable/index.md) | `Bitrix\Main\Numerator\Generator\Contract` | Описывает генератор с настройками, которые нумератор хранит в базе данных |
| [NumeratorTable](numerator/model/numerator-table/index.md) | `Bitrix\Main\Numerator\Model` | Хранит нумераторы через ORM, читает их списком и по коду |
| [DataManager](orm/data/data-manager/index.md) | `Bitrix\Main\ORM\Data` | Описывает таблицу и поля ORM, выбирает, добавляет, изменяет и удаляет записи, служит базовым классом таблиц |
| [AddStrategy](orm/data/add-strategy/contract/add-strategy/index.md) | `Bitrix\Main\ORM\Data\AddStrategy\Contract` | Описывает стратегию, которая добавляет строки ORM-класса в таблицу |
| [AddInsertIgnoreTrait](orm/data/add-strategy/trait/add-insert-ignore-trait/index.md) | `Bitrix\Main\ORM\Data\AddStrategy\Trait` | Добавляет ORM-классу методы, которые не добавляют строку при совпадении уникального ключа |
| [AddMergeTrait](orm/data/add-strategy/trait/add-merge-trait/index.md) | `Bitrix\Main\ORM\Data\AddStrategy\Trait` | Добавляет ORM-классу методы, которые добавляют строку или обновляют существующую |
| [Result](orm/data/result/index.md) | `Bitrix\Main\ORM\Data` | Хранит результат операции ORM и объект записи, предупреждает о непрочитанных ошибках |
| [AddResult](orm/data/add-result/index.md) | `Bitrix\Main\ORM\Data` | Хранит результат добавления записи ORM и ее первичный ключ |
| [UpdateResult](orm/data/update-result/index.md) | `Bitrix\Main\ORM\Data` | Хранит результат изменения записи ORM, ее первичный ключ и число измененных строк |
| [DeleteByFilterTrait](orm/data/internal/delete-by-filter-trait/index.md) | `Bitrix\Main\ORM\Data\Internal` | Удаляет строки ORM-класса по фильтру одним запросом |
| [MergeTrait](orm/data/internal/merge-trait/index.md) | `Bitrix\Main\ORM\Data\Internal` | Добавляет запись или изменяет существующую одним запросом |
| [Entity](orm/entity/index.md) | `Bitrix\Main\ORM` | Описывает сущность ORM — таблицу, поля, первичный ключ, классы объекта и коллекции |
| [Event](orm/event/index.md) | `Bitrix\Main\ORM` | Передает обработчикам событие ORM и собирает ошибки и изменения полей |
| [EventResult](orm/event-result/index.md) | `Bitrix\Main\ORM` | Передает из обработчика события ORM ошибки и изменения полей |
| [EventManager](orm/event-manager/index.md) | `Bitrix\Main\ORM` | Подписывает обработчики на события ORM-класса |
| [Field](orm/fields/field/index.md) | `Bitrix\Main\ORM\Fields` | Базовый класс полей ORM: имя, сущность, заголовок, параметры, валидаторы, модификаторы выборки и сохранения |
| [ArrayField](orm/fields/array-field/index.md) | `Bitrix\Main\ORM\Fields` | Описывает поле ORM, которое хранит массив в формате JSON или PHP |
| [DatetimeField](orm/fields/datetime-field/index.md) | `Bitrix\Main\ORM\Fields` | Описывает поле с датой и временем и настраивает часовой пояс |
| [EnumField](orm/fields/enum-field/index.md) | `Bitrix\Main\ORM\Fields` | Описывает поле ORM со значением из заданного списка |
| [FieldError](orm/fields/field-error/index.md) | `Bitrix\Main\ORM\Fields` | Описывает ошибку проверки значения поля ORM |
| [IReadable](orm/fields/i-readable/index.md) | `Bitrix\Main\ORM\Fields` | Задает операции поля ORM над значением: приведение к типу, чтение из базы данных и запись в SQL-фрагмент |
| [ITypeHintable](orm/fields/i-type-hintable/index.md) | `Bitrix\Main\ORM\Fields` | Задает контракт поля, которое сообщает типы значений геттера и сеттера для аннотаций ORM |
| [ScalarField](orm/fields/scalar-field/index.md) | `Bitrix\Main\ORM\Fields` | Задает общие настройки скалярного поля ORM: первичный ключ, автоинкремент, обязательность, имя колонки |
| [ObjectField](orm/fields/object-field/index.md) | `Bitrix\Main\ORM\Fields` | Хранит в колонке PHP-объект и превращает его в строку при сохранении и обратно при выборке |
| [CryptoField](orm/fields/crypto-field/index.md) | `Bitrix\Main\ORM\Fields` | Шифрует значение поля перед записью и расшифровывает его при выборке |
| [SecretField](orm/fields/secret-field/index.md) | `Bitrix\Main\ORM\Fields` | Хранит случайный секрет, кодирует его в base64 и шифрует, если шифрование включено |
| [ExpressionField](orm/fields/expression-field/index.md) | `Bitrix\Main\ORM\Fields` | Описывает поле, значение которого вычисляет SQL-выражение над другими полями |
| [Relation](orm/fields/relations/relation/index.md) | `Bitrix\Main\ORM\Fields\Relations` | Задает тип соединения таблиц и правила каскадного сохранения и удаления для полей связи |
| [Reference](orm/fields/relations/reference/index.md) | `Bitrix\Main\ORM\Fields\Relations` | Описывает связь с записью другой ORM-сущности |
| [OneToMany](orm/fields/relations/one-to-many/index.md) | `Bitrix\Main\ORM\Fields\Relations` | Описывает связь ORM «один ко многим» |
| [ManyToMany](orm/fields/relations/many-to-many/index.md) | `Bitrix\Main\ORM\Fields\Relations` | Описывает связь «многие ко многим» через сущность-посредник и таблицу связи |
| [IValidator](orm/fields/validators/i-validator/index.md) | `Bitrix\Main\ORM\Fields\Validators` | Контракт валидатора поля ORM: единственный метод проверяет значение перед записью |
| [Validator](orm/fields/validators/validator/index.md) | `Bitrix\Main\ORM\Fields\Validators` | Базовый класс валидаторов ORM: хранит текст ошибки и подставляет в него значение, имя и заголовок поля |
| [LengthValidator](orm/fields/validators/length-validator/index.md) | `Bitrix\Main\ORM\Fields\Validators` | Проверяет длину значения поля |
| [Collection](orm/objectify/collection/index.md) | `Bitrix\Main\ORM\Objectify` | Хранит набор объектов ORM, загружает и сохраняет их вместе |
| [EntityObject](orm/objectify/entity-object/index.md) | `Bitrix\Main\ORM\Objectify` | Представляет запись ORM объектом: читает и меняет поля, сохраняет и удаляет запись |
| [ConditionTree](orm/query/filter/condition-tree/index.md) | `Bitrix\Main\ORM\Query\Filter` | Хранит условия фильтра ORM, объединяет их через AND или OR и строит SQL |
| [Helper](orm/query/filter/helper/index.md) | `Bitrix\Main\ORM\Query\Filter` | Готовит фразу для полнотекстового поиска и делит ее на слова |
| [Condition](orm/query/filter/condition/index.md) | `Bitrix\Main\ORM\Query\Filter` | Хранит одно условие фильтра — поле, оператор и значение |
| [ColumnExpression](orm/query/filter/expressions/column-expression/index.md) | `Bitrix\Main\ORM\Query\Filter\Expressions` | Указывает в условии фильтра поле вместо значения |
| [Query](orm/query/query/index.md) | `Bitrix\Main\ORM\Query` | Строит и выполняет запрос к сущности ORM — выборку, фильтр, группировку, сортировку и объединение |
| [Expression](orm/query/expression/index.md) | `Bitrix\Main\ORM\Query` | Создает поля-выражения для агрегатов и строковых функций в запросе |
| [QueryHelper](orm/query/query-helper/index.md) | `Bitrix\Main\ORM\Query` | Разбивает запрос со связями на несколько запросов и строит фильтр по первичному ключу |
| [Join](orm/query/join/index.md) | `Bitrix\Main\ORM\Query` | Строит условие связи и хранит типы SQL-соединения |
| [Result](orm/query/result/index.md) | `Bitrix\Main\ORM\Query` | Читает строки ORM-выборки массивами, объектами и коллекциями |
| [Asset](page/asset/index.md) | `Bitrix\Main\Page` | Подключает CSS- и JS-файлы и строки на страницу и объединяет их в наборы |
| [Parser](phone-number/parser/index.md) | `Bitrix\Main\PhoneNumber` | Разбирает строку с телефонным номером в объект, определяет страну и проверяет номер |
| [PhoneNumber](phone-number/phone-number/index.md) | `Bitrix\Main\PhoneNumber` | Хранит результат разбора телефонного номера и возвращает номер строкой в нужном формате |
| [Formatter](phone-number/formatter/index.md) | `Bitrix\Main\PhoneNumber` | Возвращает телефонный номер строкой в формате E.164, международном или национальном формате, сохраняет цифры исходной строки, скрывает цифры звездочками |
| [PagerInterface](provider/params/pager-interface/index.md) | `Bitrix\Main\Provider\Params` | Описывает размер страницы и смещение для выборки списка провайдером |
| [Router](routing/router/index.md) | `Bitrix\Main\Routing` | Находит маршрут для запроса и строит URL по имени маршрута |
| [Route](routing/route/index.md) | `Bitrix\Main\Routing` | Хранит шаблон URL, обработчик и настройки маршрута, возвращает значения параметров из пути запроса |
| [Options](routing/options/index.md) | `Bitrix\Main\Routing` | Хранит HTTP-методы, префикс, имя и настройки параметров маршрута |
| [RoutingConfigurator](routing/routing-configurator/index.md) | `Bitrix\Main\Routing` | Объявляет маршруты в файле маршрутов и передает их маршрутизатору |
| [RoutingConfiguration](routing/routing-configuration/index.md) | `Bitrix\Main\Routing` | Хранит один маршрут или группу маршрутов вместе с настройками |
| [PublicPageController](routing/controllers/public-page-controller/index.md) | `Bitrix\Main\Routing\Controllers` | Подключает по маршруту файл публичной страницы |
| [Content](search/content/index.md) | `Bitrix\Main\Search` | Готовит слова и числа для полнотекстового индекса |
| [MapBuilder](search/map-builder/index.md) | `Bitrix\Main\Search` | Собирает строку для полнотекстового индекса записи из текста, чисел, телефонов, адресов почты и данных пользователей |
| [ResultItem](search/result-item/index.md) | `Bitrix\Main\Search` | Описывает найденный элемент в ответе действия поиска и отдает его данные в JSON |
| [SearchAction](search/search-action/index.md) | `Bitrix\Main\Search` | Выполняет поиск по строке как действие контроллера. Найденные элементы возвращает наследник |
| [AsymmetricCipher](security/asymmetric-cipher/index.md) | `Bitrix\Main\Security` | Задает порядок асимметричного шифрования кусками; наследник выбирает функции OpenSSL |
| [Cipher](security/cipher/index.md) | `Bitrix\Main\Security` | Шифрует и расшифровывает данные симметричным алгоритмом через OpenSSL |
| [OtpAlgorithm](security/mfa/otp-algorithm/index.md) | `Bitrix\Main\Security\Mfa` | Задает контракт алгоритма одноразовых паролей: проверку кода, синхронизацию и адрес для приложения |
| [Password](security/password/index.md) | `Bitrix\Main\Security` | Хеширует пароли, сверяет пароль с хешем и определяет устаревший формат хеша |
| [Random](security/random/index.md) | `Bitrix\Main\Security` | Генерирует случайные числа, строки и байты |
| [HmacAlgorithm](security/sign/hmac-algorithm/index.md) | `Bitrix\Main\Security\Sign` | Считает подпись строки по схеме HMAC и проверяет ее за постоянное время |
| [Signer](security/sign/signer/index.md) | `Bitrix\Main\Security\Sign` | Подписывает строки ключом и проверяет подпись |
| [SigningAlgorithm](security/sign/signing-algorithm/index.md) | `Bitrix\Main\Security\Sign` | Задает контракт алгоритма подписи: вычисление подписи строки и ее проверку |
| [TimeSigner](security/sign/time-signer/index.md) | `Bitrix\Main\Security\Sign` | Подписывает строки и ограничивает срок действия подписи |
| [Manager](service/geo-ip/manager/index.md) | `Bitrix\Main\Service\GeoIp` | Возвращает страну, город, координаты и другие геоданные по IP-адресу |
| [Base](service/geo-ip/base/index.md) | `Bitrix\Main\Service\GeoIp` | Задает методы обработчика геолокации, от него наследуют свой обработчик |
| [Result](service/geo-ip/result/index.md) | `Bitrix\Main\Service\GeoIp` | Хранит геоданные и ошибки ответа обработчика |
| [Data](service/geo-ip/data/index.md) | `Bitrix\Main\Service\GeoIp` | Хранит геоданные по IP-адресу |
| [ProvidingData](service/geo-ip/providing-data/index.md) | `Bitrix\Main\Service\GeoIp` | Описывает, какие поля сведений о местоположении заполняет обработчик |
| [HandlerTable](service/geo-ip/handler-table/index.md) | `Bitrix\Main\Service\GeoIp` | Хранит настройки обработчиков геолокации через ORM |
| [SessionInterface](session/session-interface/index.md) | `Bitrix\Main\Session` | Описывает сессию пользователя — запуск, сохранение, идентификатор, значения по ключу |
| [Toolbar](side-panel/toolbar/index.md) | `Bitrix\Main\SidePanel` | Хранит панель свернутых слайдеров пользователя и ее элементы |
| [Event](sms/event/index.md) | `Bitrix\Main\Sms` | Находит СМС-шаблон по имени события, подставляет данные и отправляет СМС |
| [Message](sms/message/index.md) | `Bitrix\Main\Sms` | Хранит СМС, собранное по шаблону: отправителя, получателя и текст |
| [TemplateTable](sms/template-table/index.md) | `Bitrix\Main\Sms` | Читает и сохраняет СМС-шаблоны через ORM |
| [Base32](text/base32/index.md) | `Bitrix\Main\Text` | Кодирует данные в Base32 и декодирует обратно |
| [Converter](text/converter/index.md) | `Bitrix\Main\Text` | Задает кодирование значений для HTML и XML и возвращает готовые объекты-кодировщики |
| [DateConverter](text/date-converter/index.md) | `Bitrix\Main\Text` | Находит в тексте слова о дате и времени, например «завтра утром», и вычисляет дату |
| [DateConverterResult](text/date-converter-result/index.md) | `Bitrix\Main\Text` | Хранит дату, найденную в тексте, и позицию фрагмента |
| [Diff](text/diff/index.md) | `Bitrix\Main\Text` | Сравнивает две версии текста по словам и выделяет правки в HTML |
| [Emoji](text/emoji/index.md) | `Bitrix\Main\Text` | Заменяет эмодзи текстовыми кодами для хранения и восстанавливает их |
| [Encoding](text/encoding/index.md) | `Bitrix\Main\Text` | Переводит строки и массивы из одной кодировки в другую |
| [GeoHash](text/geo-hash/index.md) | `Bitrix\Main\Text` | Кодирует широту и долготу в строку geohash и обратно |
| [HtmlConverter](text/html-converter/index.md) | `Bitrix\Main\Text` | Экранирует значения для HTML с учетом типа текста |
| [HtmlFilter](text/html-filter/index.md) | `Bitrix\Main\Text` | Экранирует специальные символы HTML |
| [StringHelper](text/string-helper/index.md) | `Bitrix\Main\Text` | Меняет регистр и стиль имен между camelCase и snake_case, заменяет подстроки в массивах |
| [Arrayable](type/contract/arrayable/index.md) | `Bitrix\Main\Type\Contract` | Описывает объект, который отдает свои данные массивом для ответа JSON |
| [Jsonable](type/contract/jsonable/index.md) | `Bitrix\Main\Type\Contract` | Описывает объект, который сам кодирует свои данные в строку JSON |
| [Collection](type/collection/index.md) | `Bitrix\Main\Type` | Сортирует массивы по колонкам и работает со значениями по вложенному ключу |
| [Date](type/date/index.md) | `Bitrix\Main\Type` | Хранит дату без времени, разбирает и форматирует ее по региональным настройкам |
| [DateTime](type/date-time/index.md) | `Bitrix\Main\Type` | Хранит дату со временем и часовым поясом, переводит время сервера во время пользователя |
| [Dictionary](type/dictionary/index.md) | `Bitrix\Main\Type` | Хранит значения по ключам и дает работать с ними как с массивом |
| [IRequestFilter](type/i-request-filter/index.md) | `Bitrix\Main\Type` | Описывает фильтр, который меняет входящие данные запроса или сервера |
| [ParameterDictionary](type/parameter-dictionary/index.md) | `Bitrix\Main\Type` | Хранит параметры запроса, сервера и окружения только для чтения и возвращает их значения до фильтра |
| [RandomSequence](type/random-sequence/index.md) | `Bitrix\Main\Type` | Выдает повторяемые псевдослучайные числа и строки по начальному значению |
| [Extension](ui/extension/index.md) | `Bitrix\Main\UI` | Подключает JS-расширения и возвращает их конфигурацию и зависимости |
| [PageNavigation](ui/page-navigation/index.md) | `Bitrix\Main\UI` | Читает номер и размер страницы из адреса, рассчитывает смещение и лимит выборки |
| [ReversePageNavigation](ui/reverse-page-navigation/index.md) | `Bitrix\Main\UI` | Нумерует страницы от конца выборки |
| [FileInputUtility](ui/file-input-utility/index.md) | `Bitrix\Main\UI` | Привязывает файлы к полю загрузки и отбрасывает файлы, которые через него не загружали |
| [FileInput](ui/file-input/index.md) | `Bitrix\Main\UI` | Строит поле выбора файлов для формы административного раздела |
| [Spotlight](ui/spotlight/index.md) | `Bitrix\Main\UI` | Проверяет, показывать ли пользователю подсказку о новой функции, и хранит отметку о просмотре |
| [DataProvider](ui/access-rights/data-provider/index.md) | `Bitrix\Main\UI\AccessRights` | Создает участника интерфейса настройки прав по коду доступа |
| [AccessRightEntityInterface](ui/access-rights/entity/access-right-entity-interface/index.md) | `Bitrix\Main\UI\AccessRights\Entity` | Описывает участника интерфейса настройки прав — пользователя, отдел или группу |
| [EntityBase](ui/access-rights/entity/entity-base/index.md) | `Bitrix\Main\UI\AccessRights\Entity` | Служит базовым классом участника интерфейса настройки прав |
| [Converter](ui/entity-selector/converter/index.md) | `Bitrix\Main\UI\EntitySelector` | Переводит коды старого селектора в сущности диалога выбора и обратно |
| [EntityUsageTable](ui/entity-selector/entity-usage-table/index.md) | `Bitrix\Main\UI\EntitySelector` | Хранит недавно выбранные элементы диалога выбора |
| [Options](ui/filter/options/index.md) | `Bitrix\Main\UI\Filter` | Читает значения фильтра `main.ui.filter`, хранит пресеты и сохраняет настройки фильтра |
| [Field](ui/filter/field/index.md) | `Bitrix\Main\UI\Filter` | Собирает готовые описания полей фильтра `main.ui.filter` |
| [Uploader](ui/uploader/uploader/index.md) | `Bitrix\Main\UI\Uploader` | Принимает файлы от поля загрузки, проверяет их и передает обработчику, который назначил разработчик |
| [File](ui/uploader/file/index.md) | `Bitrix\Main\UI\Uploader` | Хранит данные загружаемого файла, собирает его из частей, отдает и удаляет временный файл |
| [FileRemoved](ui/uploader/file-removed/index.md) | `Bitrix\Main\UI\Uploader` | Описывает файл, который пользователь убрал из поля загрузки |
| [Storable](ui/uploader/storable/index.md) | `Bitrix\Main\UI\Uploader` | Описывает хранилище, в которое загрузчик помещает принятые файлы |
| [ItemAttributes](ui/viewer/item-attributes/index.md) | `Bitrix\Main\UI\Viewer` | Готовит атрибуты ссылки, которая открывает файл в просмотрщике |
| [FilePreviewTable](ui/viewer/file-preview-table/index.md) | `Bitrix\Main\UI\Viewer` | Хранит превью файлов для просмотрщика и удаляет устаревшие |
| [Renderer](ui/viewer/renderer/renderer/index.md) | `Bitrix\Main\UI\Viewer\Renderer` | Описывает отрисовщик файла в просмотрщике |
| [Transformation](ui/viewer/transformation/transformation/index.md) | `Bitrix\Main\UI\Viewer\Transformation` | Описывает, какие файлы и в какой формат преобразовать для просмотрщика |
| [HtmlDocument](url-preview/html-document/index.md) | `Bitrix\Main\UrlPreview` | Хранит HTML-код страницы и метаданные ссылки, которые из него извлекают парсеры |
| [ParserChain](url-preview/parser-chain/index.md) | `Bitrix\Main\UrlPreview` | Запускает парсеры метаданных для страницы и регистрирует свой парсер для хоста |
| [Router](url-preview/router/index.md) | `Bitrix\Main\UrlPreview` | Регистрирует обработчики предпросмотра внутренних ссылок и находит обработчик по адресу |
| [UrlMetadataTable](url-preview/url-metadata-table/index.md) | `Bitrix\Main\UrlPreview` | Хранит метаданные предпросмотра ссылок и находит запись по адресу |
| [UrlPreview](url-preview/url-preview/index.md) | `Bitrix\Main\UrlPreview` | Получает метаданные внешних страниц и строит предпросмотр внутренних страниц сайта |
| [Agreement](user-consent/agreement/index.md) | `Bitrix\Main\UserConsent` | Читает и сохраняет пользовательское соглашение: текст, подпись к флажку и ссылку на внешний текст |
| [AgreementLink](user-consent/agreement-link/index.md) | `Bitrix\Main\UserConsent` | Строит подписанную ссылку на текст соглашения и восстанавливает соглашение по ее параметрам |
| [Consent](user-consent/consent/index.md) | `Bitrix\Main\UserConsent` | Записывает и читает согласия пользователей, получает названия объектов источника и тексты пунктов |
| [Policy](user-consent/policy/index.md) | `Bitrix\Main\UserConsent` | Отвечает, обязательно ли согласие для языка и есть ли для него стандартный текст соглашения |
| [Dispatcher](user-field/dispatcher/index.md) | `Bitrix\Main\UserField` | Обрабатывает запросы интерфейса к пользовательским полям: создает, меняет, удаляет и проверяет поля, возвращает их HTML и ресурсы |
| [IDisplay](user-field/i-display/index.md) | `Bitrix\Main\UserField` | Описывает объект, который возвращает HTML пользовательского поля |
| [HtmlBuilder](user-field/html-builder/index.md) | `Bitrix\Main\UserField` | Собирает разметку значения поля в шаблонах компонентов `main.field.*`: обертки, разделители, кнопки добавления строки, атрибуты тегов |
| [Renderer](user-field/renderer/index.md) | `Bitrix\Main\UserField` | Выводит пользовательское поле в режиме, заданном параметром `mode` |
| [UserFieldAccess](user-field/user-field-access/index.md) | `Bitrix\Main\UserField` | Проверяет, с какими пользовательскими полями работает пользователь, и готовит фильтр по доступным объектам |
| [UserAccessibleInterface](user-field/access/user-accessible-interface/index.md) | `Bitrix\Main\UserField\Access` | Описывает пользователя, для которого проверяют права на пользовательские поля |
| [UserFieldPermissionTable](user-field/access/permission/user-field-permission-table/index.md) | `Bitrix\Main\UserField\Access\Permission` | Хранит права на пользовательские поля по кодам доступа |
| [BaseType](user-field/types/base-type/index.md) | `Bitrix\Main\UserField\Types` | Служит базовым классом типа пользовательского поля |
| [ValidationService](validation/validation-service/index.md) | `Bitrix\Main\Validation` | Проверяет объекты и параметры функций по атрибутам валидации |
| [ValidationError](validation/validation-error/index.md) | `Bitrix\Main\Validation` | Хранит ошибку проверки данных: сообщение, код с путем к свойству и валидатор |
| [ValidationGroup](validation/group/validation-group/index.md) | `Bitrix\Main\Validation\Group` | Задает группу правил, по которой сервис выбирает атрибуты проверки |
| [PropertyValidationAttributeInterface](validation/rule/property-validation-attribute-interface/index.md) | `Bitrix\Main\Validation\Rule` | Описывает атрибут, который проверяет значение свойства |
| [AbstractPropertyValidationAttribute](validation/rule/abstract-property-validation-attribute/index.md) | `Bitrix\Main\Validation\Rule` | Служит базовым классом атрибута проверки свойства |
| [ClassValidationAttributeInterface](validation/rule/class-validation-attribute-interface/index.md) | `Bitrix\Main\Validation\Rule` | Описывает атрибут, который проверяет объект целиком |
| [AbstractClassValidationAttribute](validation/rule/abstract-class-validation-attribute/index.md) | `Bitrix\Main\Validation\Rule` | Служит базовым классом атрибута проверки объекта |
| [ValidateByGroupInterface](validation/rule/validate-by-group-interface/index.md) | `Bitrix\Main\Validation\Rule` | Описывает атрибут, который проверяет значение только в своих группах |
| [ValidatorInterface](validation/validator/validator-interface/index.md) | `Bitrix\Main\Validation\Validator` | Описывает валидатор, который проверяет значение |
| [Cookie](web/cookie/index.md) | `Bitrix\Main\Web` | Описывает cookie ответа сайта: добавляет префикс к имени, берет домен из списка доменов сайтов, передает cookie на другие сайты |
| [CookiesCrypter](web/cookies-crypter/index.md) | `Bitrix\Main\Web` | Шифрует и подписывает значения cookie, делит их на части по размеру браузерного лимита |
| [CryptoCookie](web/crypto-cookie/index.md) | `Bitrix\Main\Web` | Cookie, значение которой ядро шифрует при отправке и расшифровывает при чтении |
| [Document](web/dom/document/index.md) | `Bitrix\Main\Web\DOM` | Разбирает HTML в дерево узлов, ищет и меняет элементы, собирает HTML обратно |
| [Element](web/dom/element/index.md) | `Bitrix\Main\Web\DOM` | Описывает элемент HTML: имя тега, атрибуты, классы и стили |
| [Node](web/dom/node/index.md) | `Bitrix\Main\Web\DOM` | Описывает узел дерева HTML: связи с родителем и детьми, атрибуты, поиск и сборку разметки |
| [Parser](web/dom/parser/index.md) | `Bitrix\Main\Web\DOM` | Базовый класс разбора HTML: строит дерево узлов и возвращает исходный код узла |
| [StyleInliner](web/dom/style-inliner/index.md) | `Bitrix\Main\Web\DOM` | Переносит правила CSS в атрибуты `style` элементов, например для HTML писем |
| [HttpClient](web/http-client/index.md) | `Bitrix\Main\Web` | Отправляет HTTP-запросы к внешним сервисам, скачивает файлы, поддерживает PSR-18 и асинхронные запросы |
| [HttpCookies](web/http-cookies/index.md) | `Bitrix\Main\Web` | Хранит cookie HTTP-клиента, разбирает заголовки `Set-Cookie` и собирает заголовок `Cookie` |
| [HttpHeaders](web/http-headers/index.md) | `Bitrix\Main\Web` | Хранит HTTP-заголовки и статус, разбирает `Content-Type`, `Content-Disposition` и `Set-Cookie` |
| [Cookie](web/http/cookie/index.md) | `Bitrix\Main\Web\Http` | Описывает cookie HTTP-клиента: имя, значение, домен, срок и флаги `Secure`, `HttpOnly`, `SameSite` |
| [Etag](web/http/etag/index.md) | `Bitrix\Main\Web\Http` | Заключает тег сущности в кавычки для заголовка `ETag` и сравнивает его с заголовком `If-None-Match` |
| [Message](web/http/message/index.md) | `Bitrix\Main\Web\Http` | Хранит заголовки, тело и версию протокола HTTP-сообщения и реализует PSR-7 `MessageInterface` |
| [Promise](web/http/promise/index.md) | `Bitrix\Main\Web\Http` | Обещание асинхронного HTTP-запроса: состояние, обработчики и ожидание ответа |
| [Range](web/http/range/index.md) | `Bitrix\Main\Web\Http` | Разбирает заголовок Range и хранит границы запрошенного фрагмента файла |
| [Request](web/http/request/index.md) | `Bitrix\Main\Web\Http` | Описывает исходящий HTTP-запрос PSR-7 для отправки через `HttpClient` |
| [RequestEvent](web/http/request-event/index.md) | `Bitrix\Main\Web\Http` | Событие перед отправкой запроса: отдает клиент и запрос обработчикам |
| [RequestEventResult](web/http/request-event-result/index.md) | `Bitrix\Main\Web\Http` | Результат обработчика события: подменяет запрос, который уйдет на сервер |
| [Response](web/http/response/index.md) | `Bitrix\Main\Web\Http` | Описывает ответ на исходящий HTTP-запрос по PSR-7: код состояния, текст состояния, заголовки и тело |
| [Stream](web/http/stream/index.md) | `Bitrix\Main\Web\Http` | Описывает поток PSR-7 поверх ресурса PHP — тело запроса и ответа |
| [IpAddress](web/ip-address/index.md) | `Bitrix\Main\Web` | Хранит IP-адрес, проверяет, частный ли он и входит ли в подсеть IPv4 |
| [Json](web/json/index.md) | `Bitrix\Main\Web` | Кодирует, разбирает и проверяет JSON |
| [JWK](web/jwk/index.md) | `Bitrix\Main\Web` | Преобразует ключи и наборы ключей JWK в открытые ключи OpenSSL для проверки подписи JWT |
| [JWT](web/jwt/index.md) | `Bitrix\Main\Web` | Создает и проверяет токены JWT, подписывает данные алгоритмами HS\*, RS\* и ES256 |
| [MimeType](web/mime-type/index.md) | `Bitrix\Main\Web` | Определяет MIME-тип по расширению, имени, содержимому файла или данным в base64, проверяет тип и приводит его к стандартному виду |
| [Uri](web/uri/index.md) | `Bitrix\Main\Web` | Разбирает адрес на части, меняет параметры запроса, хост и путь и собирает адрес обратно |
| [Browser](web/user-agent/browser/index.md) | `Bitrix\Main\Web\UserAgent` | Определяет браузер, платформу и тип устройства по строке User-Agent |
| [DetectorInterface](web/user-agent/detector-interface/index.md) | `Bitrix\Main\Web\UserAgent` | Интерфейс определителя браузера по строке User-Agent |
| [DeviceType](web/user-agent/device-type/index.md) | `Bitrix\Main\Web\UserAgent` | Задает константы типов устройств и возвращает их названия |
| [Platform](web/user-agent/platform/index.md) | `Bitrix\Main\Web\UserAgent` | Перечисление платформ устройства посетителя: мобильные, настольные и два вида Linux |
| [Builder](web/web-packer/builder/index.md) | `Bitrix\Main\Web\WebPacker` | Собирает модули с ресурсами в одну строку JS и отдает ее через выбранный вывод |
| [FileController](web/web-packer/file-controller/index.md) | `Bitrix\Main\Web\WebPacker` | Собирает ресурсы модулей в JS-файл, сохраняет его в `b_file` и выдает код загрузчика |
| [Loader](web/web-packer/loader/index.md) | `Bitrix\Main\Web\WebPacker` | Выдает тег `<script>` и код асинхронной загрузки собранного файла WebPacker |
| [Module](web/web-packer/module/index.md) | `Bitrix\Main\Web\WebPacker` | Модуль JS-пакета: имя, пакет ресурсов и профиль сборки |
| [File](web/web-packer/output/file/index.md) | `Bitrix\Main\Web\WebPacker\Output` | Сохраняет собранный пакет в файл модуля и выдает адрес файла |
| [Result](web/web-packer/output/result/index.md) | `Bitrix\Main\Web\WebPacker\Output` | Хранит ID файла и содержимое собранного пакета WebPacker |
| [Asset](web/web-packer/resource/asset/index.md) | `Bitrix\Main\Web\WebPacker\Resource` | Описывает ресурс пакета: скрипт, стили, верстку или языковой файл |
| [LangAsset](web/web-packer/resource/lang-asset/index.md) | `Bitrix\Main\Web\WebPacker\Resource` | Поставляет языковые фразы модуля в JS-пакет |
| [Package](web/web-packer/resource/package/index.md) | `Bitrix\Main\Web\WebPacker\Resource` | Набор ресурсов модуля JS-пакета: скрипты, стили, языковые фразы и верстка |
| [Profile](web/web-packer/resource/profile/index.md) | `Bitrix\Main\Web\WebPacker\Resource` | Задает свойства, метод вызова и настройки языковых фраз модуля в сборке |

## Смотрите также

- [Справочник API](../index.md)
- [Конфигурация ядра](../../framework/settings.md)
