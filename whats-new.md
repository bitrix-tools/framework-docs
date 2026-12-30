---
title: Что нового
---

Документация находится в активной разработке. Мы постоянно добавляем новые разделы и улучшаем существующие материалы. Если вы не нашли нужную информацию, возможно, мы уже работаем над ней.

Чтобы узнавать о новых статьях и дополнениях, подпишитесь на наш репозиторий.

1. Откройте репозиторий [framework-docs](https://github.com/bitrix-tools/framework-docs) на Github.

2. Нажмите кнопку Watch вверху страницы.

3. Выберите Custom > Releases, чтобы получать уведомления о новых версиях.

Все значимые обновления мы публикуем в разделе [Releases](https://github.com/bitrix-tools/framework-docs/releases). Там вы найдете подробный список новинок с описанием изменений.

Также вы можете выбрать All activity, чтобы следить за обсуждениями и issues.

## История изменений

### 2026

#### 30 декабря

- Добавили в [справочник API](./pages/api-reference/index.md) четыре ORM-класса [модуля Информационные блоки iblock](./pages/api-reference/iblock/index.md#d7): [IblockTable](./pages/api-reference/iblock/iblock-table/index.md), [SectionTable](./pages/api-reference/iblock/section-table/index.md), [ElementTable](./pages/api-reference/iblock/element-table/index.md) и [PropertyTable](./pages/api-reference/iblock/property-table/index.md).
- Добавили в [справочник API](./pages/api-reference/index.md) классы D7 [модуля Информационные блоки iblock](./pages/api-reference/iblock/index.md#d7): [TypeTable](./pages/api-reference/iblock/type-table/index.md), [TypeLanguageTable](./pages/api-reference/iblock/type-language-table/index.md), [PropertyEnumerationTable](./pages/api-reference/iblock/property-enumeration-table/index.md), [SectionElementTable](./pages/api-reference/iblock/section-element-table/index.md), [IblockSiteTable](./pages/api-reference/iblock/iblock-site-table/index.md), [IblockFieldTable](./pages/api-reference/iblock/iblock-field-table/index.md) и [Iblock](./pages/api-reference/iblock/iblock/index.md).
- Обновили статью [Участники и роли](./pages/modules/humanresources/node-members.md) — описали, как [получить идентификаторы участников узлов](./pages/modules/humanresources/node-members.md#get-employee-ids), [отобрать участников по ORM-запросу](./pages/modules/humanresources/node-members.md#member-entity-query) и [учесть неактивные связи](./pages/modules/humanresources/node-members.md#member-active). Новые методы доступны с версий 26.800.0 и 26.900.0 модуля `humanresources`.
- Обновили статью [Пользователи и управленческая иерархия](./pages/modules/humanresources/users-and-hierarchy.md) — добавили раздел [Проверить доступ ко всем подразделениям](./pages/modules/humanresources/users-and-hierarchy.md#check-all-departments-access).
- Обновили статью [Постраничная навигация](./pages/cms-basics/page-navigation.md) — добавили пример [своего шаблона с выбором размера страницы](./pages/cms-basics/page-navigation.md#custom-template), описали ограничение ЧПУ и добавили сортировку в запросы.
- Обновили статьи [Класс PageNavigation](./pages/cms-basics/page-navigation-class.md) и [Класс ReversePageNavigation](./pages/cms-basics/reverse-page-navigation.md) — исправили [проверку пустого списка](./pages/cms-basics/page-navigation-class.md#zadat-chislo-zapisej).
- Обновили статьи [Свойства страницы и раздела](./pages/cms-basics/properties.md) и [Заголовки страницы: на сайте и в браузере](./pages/cms-basics/titles.md).
- Добавили новую статью [Аватар ui.avatar](./pages/ui/ui-avatar.md).
- Добавили информацию про преобразование BBCode в HTML и обычный текст на сервере в статью [Текстовый редактор ui.text-editor](./pages/ui/ui-text-editor.md#convert-php).
- Добавили новую статью [Сетка плиток ui.tilegrid](./pages/ui/ui-tilegrid.md).

#### 29 декабря

- Добавили в [справочник API](./pages/api-reference/index.md) раздел [Модуль Информационные блоки iblock](./pages/api-reference/iblock/index.md). Описали шесть классов классического API: [CIBlockElement](./pages/api-reference/iblock/ciblock-element/index.md), [CIBlockSection](./pages/api-reference/iblock/ciblock-section/index.md), [CIBlock](./pages/api-reference/iblock/ciblock/index.md), [CIBlockProperty](./pages/api-reference/iblock/ciblock-property/index.md), [CIBlockPropertyEnum](./pages/api-reference/iblock/ciblock-property-enum/index.md) и [CIBlockType](./pages/api-reference/iblock/ciblock-type/index.md). На странице раздела можно [выбрать метод по задаче](./pages/api-reference/iblock/index.md#tasks).
- Добавили в [справочник API](./pages/api-reference/index.md) классы и событие [модуля highloadblock](./pages/api-reference/highloadblock/index.md). Классы D7 — [HighloadBlockTable](./pages/api-reference/highloadblock/highload-block-table/index.md), [HighloadBlock](./pages/api-reference/highloadblock/highload-block/index.md), [DataManager](./pages/api-reference/highloadblock/data-manager/index.md), [HighloadBlockLangTable](./pages/api-reference/highloadblock/highload-block-lang-table/index.md), [HighloadBlockRightsTable](./pages/api-reference/highloadblock/highload-block-rights-table/index.md). Классический API — [CIBlockPropertyDirectory](./pages/api-reference/highloadblock/ciblock-property-directory/index.md). События — [onBeforeItemImportAdd](./pages/api-reference/highloadblock/events/on-before-item-import-add.md).
- Обновили статью [Нумератор](./pages/advanced/numerator.md) — добавили раздел [Настроить доступ к форме нумератора](./pages/advanced/numerator.md#access). С версии 26.1300.100 главного модуля форму по умолчанию открывает и сохраняет только администратор.
- Добавили в справочник API метод [ShortCode::getIntervals](./pages/api-reference/main/authentication/short-code/get-intervals.md) и [константы класса ShortCode](./pages/api-reference/main/authentication/short-code/index.md#constants).
- Обновили статью [Местоположения и налоги](./pages/modules/sale/locations-taxes.md) — добавили раздел [Прочитать ставки через ORM](./pages/modules/sale/locations-taxes.md#rate-table). С версии 26.900.0 модуля `sale` класс `RateTable` описывает все поля ставки.
- Обновили статью [Работа с корзиной](./pages/modules/sale/basket.md) — исправили поиск товара и [расчет скидок](./pages/modules/sale/basket.md#show-basket-discounts), описали корзину без покупателя. Если вы использовали прежние примеры, проверьте свой код.
- Обновили статьи [Статусы и события](./pages/modules/sale/statuses-events.md) и [Уведомления по заказам](./pages/modules/sale/order-notifications.md) — добавили проверку прав и [запрет смены статуса](./pages/modules/sale/statuses-events.md#forbid-status-change), описали порядок и параметры [событий](./pages/modules/sale/statuses-events.md#order-events). Исправили обработчик письма: прежний мог пропустить финальный статус.
- Обновили статьи [Правила работы с корзиной](./pages/modules/sale/discounts-coupons.md) и [Изменение и чтение заказа](./pages/modules/sale/order-update.md) — исправили проверку купона и [удаление купона из заказа](./pages/modules/sale/discounts-coupons.md#remove-order-coupon), добавили обновление суммы оплаты после скидки и описали [сохраненный результат расчета](./pages/modules/sale/discounts-coupons.md#saved-result).
- Обновили статью [Доставка и отгрузки](./pages/modules/sale/delivery-shipments.md) — исправили расчет стоимости и пример ограничения, дополнили настройки [обработчика доставки](./pages/modules/sale/delivery-shipments.md#delivery-handler-class), профили и трекинг.
- Обновили статьи [Оформление заказа и публичные сценарии](./pages/modules/sale/order-checkout-component.md) и [Корзина, личный кабинет и оплата на сайте](./pages/modules/sale/components.md) — описали [поля запроса](./pages/modules/sale/order-checkout-component.md#request-fields), подпись параметров, формат ошибок и [изменение выбора покупателя](./pages/modules/sale/order-checkout-component.md#user-result-keys).
- Обновили статью [Свойства заказа](./pages/modules/sale/properties.md) — исправили пример загрузки файла, который позволял покупателю изменить другие свойства заказа, и описали форматы значений.
- Обновили статьи [Таблица main.ui.grid](./pages/ui/main-ui-grid.md) и [Фильтр main.ui.filter](./pages/ui/main-ui-filter.md) — добавили в примеры экранирование данных для защиты от XSS.
- Обновили статью [Работа с товарами и торговыми предложениями](./pages/modules/catalog/products-and-offers.md) — добавили в примеры создания инфоблоков права групп, без которых посетители не видят товары.
- Обновили статьи [Как писать код, совместимый с PostgreSQL](./pages/database/postgresql/compatible-code.md) и [Как перейти с MySQL на PostgreSQL](./pages/database/postgresql/migration.md) — добавили замены для конструкций MySQL и уточнили порядок переноса данных.
- Обновили статью [Криптографические поля в ORM](./pages/security/cryptofield.md) — заменили пример [миграции данных](./pages/security/cryptofield.md#migrate-data): прежний при повторном запуске шифровал записи второй раз. Если вы использовали его, проверьте свои данные. Уточнили длину колонки и описали ограничения поиска.
- Обновили статью [Просмотр файлов](./pages/ui/ui-viewer.md) — добавили проверку прав в примеры [отдачи файла](./pages/ui/ui-viewer.md#file-endpoint). Если вы использовали прежний пример, добавьте проверку в свой код. Описали вложенное меню и [свой тип файла](./pages/ui/ui-viewer.md#custom-file-type).
- Обновили статьи [Коллекции](./pages/orm/collections.md) и [Аннотации классов](./pages/orm/annotations.md) — описали [сохранение новых объектов](./pages/orm/collections.md#save-new), удаление записей, [классы EO_*](./pages/orm/annotations.md#eo-classes) и опции команды `orm:annotate`. Описание команды уточнили и в статье [Консольные команды](./pages/framework/console-commands.md).
- Обновили статью [Vue.js](./pages/advanced/vue.md) — исправили примеры Pinia, Vuex и локализации, показали [структуру приложения](./pages/advanced/vue.md#app-structure) целиком, дополнили описание мутаций и отложенной загрузки компонентов.
- Обновили статью [Агенты и фоновые задачи](./pages/framework/background-jobs.md) — заменили пример загрузки файла в фоновой задаче: прежний принимал файл без проверки прав и сохранял его в публичную папку. Если вы использовали его, проверьте свой код. Исправили расчет даты первого запуска, описали [журнал выполнения агентов](./pages/framework/background-jobs.md#agents-log-function) и [выбор сайта и языка в агенте](./pages/framework/background-jobs.md#agent-site-language).
- Обновили статью [Итератор](./pages/advanced/stepper.md) — исправили примеры [передачи параметров](./pages/advanced/stepper.md#params) и [сохранения прогресса](./pages/advanced/stepper.md#save-progress): прежний итератор мог не завершиться, если записи удалили во время работы. Описали [остановку итератора](./pages/advanced/stepper.md#stop) и обработку исключений.
- Обновили статью [Отладка кода с помощью Xdebug](./pages/get-started/debug-xdebug.md) — добавили [настройку PhpStorm и VS Code](./pages/get-started/debug-xdebug.md#ide) и [запуск отладки](./pages/get-started/debug-xdebug.md#start-debugging) страниц, AJAX-запросов и CLI-скриптов, исправили путь к скрипту агентов.

#### 28 декабря

- Обновили статьи раздела [Генератор документов](./pages/modules/documentgenerator/overview.md). Исправили проверки прав в примерах работы с [документами](./pages/modules/documentgenerator/document-generation.md) и [шаблонами](./pages/modules/documentgenerator/permissions.md). Если вы использовали прежние примеры, проверьте свой код. Вместо удаленного метода `actualize()` описали [обновление данных](./pages/modules/documentgenerator/document-generation.md#actualize-provider-data) через `update()`. Добавили примеры [своего типа значения](./pages/modules/documentgenerator/data-providers.md#create-value-class) и [своего формата шаблона](./pages/modules/documentgenerator/events-and-extension.md#assign-body-type).
- Обновили статью [Шаблоны, поля и форматирование](./pages/modules/documentgenerator/templates-and-fields.md) — исправили примеры [повторяемых блоков](./pages/modules/documentgenerator/templates-and-fields.md#repeat-block-for-object-list), путей к полям списков и формата дат. Если вы использовали прежние примеры, проверьте свои шаблоны. Описали, как [получить все поля провайдера](./pages/modules/documentgenerator/templates-and-fields.md#get-all-fields), [убрать пустую строку списка](./pages/modules/documentgenerator/templates-and-fields.md#empty-list) и добавить шаблон для своего модуля.
- Обновили статьи [Провайдеры данных](./pages/modules/documentgenerator/data-providers.md) и [Файлы, форматы и преобразование](./pages/modules/documentgenerator/files-and-transformation.md) — дополнили описание полей, проверку доступа, чтение результата преобразования и защиту от повторных заданий.
- Обновили статью [Транспортные заявки](./pages/modules/sale/delivery-requests.md) — добавили проверку прав на заказы и обработку ошибок отдельных отгрузок.
- Обновили статьи [Кнопки ui.buttons](./pages/ui/ui-buttons.md) и [Панель инструментов ui.toolbar](./pages/ui/ui-toolbar.md) — уточнили параметры, работу счетчиков и порядок вызовов.

#### 24 декабря

- Обновили статьи [Результат работы и ошибки](./pages/framework/results-and-errors.md), [Типы и компоненты пользовательских полей в главном модуле](./pages/cms-basics/userfields-main-types.md) и [Отношения между сущностями](./pages/orm/entity-relations.md).
- Обновили статьи [Кассы и чеки](./pages/modules/sale/cashbox-checks.md) и [Оплаты и платежные системы](./pages/modules/sale/payments.md).
- Обновили статью [Ранжирование, теги и поисковые подсказки](./pages/modules/search/search-quality.md).
- Обновили статью [Роутинг](./pages/framework/routing.md) — исправили [настройку Nginx](./pages/framework/routing.md#enable-routing), описали HTTP-методы и результаты метода `route()`. В [переносе страницы на контроллер](./pages/framework/routing.md#migrate-page-to-controller) добавили предупреждение: права доступа к файлам для такого маршрута не проверяются.
- Обновили статью [Валидация](./pages/framework/validation.md) — добавили параметры готовых атрибутов и валидаторов, раздел [Необязательные свойства](./pages/framework/validation.md#optional-properties), правила для классов-наследников и параметров действий контроллера.
- Обновили статью [Дата и время](./pages/advanced/datetime.md) — исправили таблицу масок формата, добавили раздел [Сравнить даты](./pages/advanced/datetime.md#compare) и пример [строгой проверки строки](./pages/advanced/datetime.md#is-correct), уточнили запись интервалов в методе `add()`.
- Обновили статью [Поле выбора файлов FileInput](./pages/ui/file-input.md) — исправили пример сохранения файлов из формы. Прежний обработчик удалял файл по номеру из запроса и не проверял, что файл относится к документу. Если вы использовали этот пример, обновите свой код.
- Обновили статью [Загрузка файлов Uploader](./pages/ui/uploader.md) — исправили пример приема файлов своим обработчиком, описали [отправку файлов из своего интерфейса](./pages/ui/uploader.md#own-interface).
- Обновили статью [Загрузчик файлов ui.uploader](./pages/ui/ui-uploader.md) — добавили [параметры виджета TileWidget](./pages/ui/ui-uploader.md#widget-options), [компактный виджет StackWidget](./pages/ui/ui-uploader.md#stack-widget), [управление файлами из кода](./pages/ui/ui-uploader.md#manage-files) и [загрузку без виджета](./pages/ui/ui-uploader.md#own-interface).
- Обновили статьи о выборе элементов ui.entity-selector. В [Провайдерах данных](./pages/ui/entity-selector/data-providers.md) исправили примеры провайдера и фильтра, описали [показ сохраненных значений](./pages/ui/entity-selector/data-providers.md#preselected), [загрузку дочерних элементов](./pages/ui/entity-selector/data-providers.md#children) и [сообщения об ошибках](./pages/ui/entity-selector/data-providers.md#errors). В [Стандартных провайдерах](./pages/ui/entity-selector/standard-providers.md) показали, как [прочитать данные выбранного элемента](./pages/ui/entity-selector/standard-providers.md#custom-data) и [исключить элементы из выбора](./pages/ui/entity-selector/standard-providers.md#exclude). В [TagSelector](./pages/ui/entity-selector/tag-selector.md) добавили поле с одним тегом и отправку выбранных значений с формой. В [Dialog](./pages/ui/entity-selector/dialog.md) и [Общих параметрах](./pages/ui/entity-selector/options.md) исправили примеры, в которых элементы не появлялись в списке.
- Обновили статью [Лента событий ui.timeline](./pages/ui/ui-timeline.md) — добавили примеры своего редактора, сохранения комментария на сервере и загрузки его текста.
- Обновили статью [Окно сообщения](./pages/ui/dialogs-messagebox.md) — уточнили, что должен вернуть [обработчик кнопки](./pages/ui/dialogs-messagebox.md#handle-button-click), чтобы кнопка не осталась заблокированной.
- Обновили статью [Менеджер уведомлений](./pages/ui/notification-manager.md) — исправили описание события `close` и замены уведомлений с одинаковой `category`.
- Обновили статьи [Подсказка](./pages/ui/hint.md) и [Анимации Lottie](./pages/ui/lottie.md) — добавили подключение расширений подсказки для Vue 3 из PHP, пример подсказки без иконки и [управление анимацией по имени](./pages/ui/lottie.md#control-by-name).
- Обновили статью [Экспорт и импорт](./pages/modules/catalog/export-import.md) — описали [запуск по расписанию](./pages/modules/catalog/export-import.md#schedule-export).
- Обновили статьи [Как выбрать API торгового каталога](./pages/modules/catalog/choose-catalog-api.md) и [Складской учет](./pages/modules/catalog/inventory-management.md).
- Обновили статьи [Схема работы интернет-магазина и основные объекты](./pages/modules/sale/architecture.md) и [Резервирование и списание](./pages/modules/sale/reservation-deduct.md).
- Обновили статьи [Диагностика и обслуживание Push and Pull](./pages/modules/pull/maintenance-and-troubleshooting.md) и [Стандартные провайдеры в ui.entity-selector](./pages/ui/entity-selector/standard-providers.md) — уточнили проверку клиента и сервера очередей, условия показа ссылки приглашения гостя.

#### 23 декабря

- Добавили в [справочник API](./pages/api-reference/main/index.md) класс модуля main. Engine — [Response\Component](./pages/api-reference/main/engine/response/component/index.md).
- Добавили новую статью [Текстовый редактор ui.text-editor](./pages/ui/ui-text-editor.md).
- Добавили в [справочник API](./pages/api-reference/main/index.md) 8 классов модуля main. Authentication — [Policy\Rule](./pages/api-reference/main/authentication/policy/rule/index.md), [Policy\RulesCollection](./pages/api-reference/main/authentication/policy/rules-collection/index.md). Sms — [Event](./pages/api-reference/main/sms/event/index.md), [Message](./pages/api-reference/main/sms/message/index.md), [TemplateTable](./pages/api-reference/main/sms/template-table/index.md). UI — [FileInput](./pages/api-reference/main/ui/file-input/index.md), [Spotlight](./pages/api-reference/main/ui/spotlight/index.md), [Uploader\Uploader](./pages/api-reference/main/ui/uploader/uploader/index.md).
- Добавили в [справочник API](./pages/api-reference/main/index.md) 24 класса модуля main. Diag — [ExceptionHandlerLog](./pages/api-reference/main/diag/exception-handler-log/index.md), [IExceptionHandlerOutput](./pages/api-reference/main/diag/i-exception-handler-output/index.md), [LogFormatterInterface](./pages/api-reference/main/diag/log-formatter-interface/index.md), [LoggerRegistry](./pages/api-reference/main/diag/logger-registry/index.md), [SqlTracker](./pages/api-reference/main/diag/sql-tracker/index.md), [StopWatch](./pages/api-reference/main/diag/stop-watch/index.md). Grid — [Column\UI\Hint](./pages/api-reference/main/grid/column/ui/hint/index.md), [Column\UI\Icon](./pages/api-reference/main/grid/column/ui/icon/index.md), [Column\UI\Layout](./pages/api-reference/main/grid/column/ui/layout/index.md), [Declension](./pages/api-reference/main/grid/declension/index.md), [UI\GridRequest](./pages/api-reference/main/grid/ui/grid-request/index.md), [UI\GridResponse](./pages/api-reference/main/grid/ui/grid-response/index.md). Html — [Attributes](./pages/api-reference/main/html/attributes/index.md). Localization — [LocalizableMessagePlural](./pages/api-reference/main/localization/localizable-message-plural/index.md). ORM — [Fields\Field](./pages/api-reference/main/orm/fields/field/index.md), [Fields\IReadable](./pages/api-reference/main/orm/fields/i-readable/index.md), [Fields\ITypeHintable](./pages/api-reference/main/orm/fields/i-type-hintable/index.md), [Fields\ObjectField](./pages/api-reference/main/orm/fields/object-field/index.md), [Fields\CryptoField](./pages/api-reference/main/orm/fields/crypto-field/index.md), [Fields\SecretField](./pages/api-reference/main/orm/fields/secret-field/index.md), [Fields\Relations\Relation](./pages/api-reference/main/orm/fields/relations/relation/index.md), [Fields\Relations\ManyToMany](./pages/api-reference/main/orm/fields/relations/many-to-many/index.md), [Fields\Validators\Validator](./pages/api-reference/main/orm/fields/validators/validator/index.md), [Fields\Validators\IValidator](./pages/api-reference/main/orm/fields/validators/i-validator/index.md).
- Добавили в [справочник API](./pages/api-reference/main/index.md) 20 классов модуля main. Composite — [Data\AbstractStorage](./pages/api-reference/main/composite/data/abstract-storage/index.md), [Data\CacheProvider](./pages/api-reference/main/composite/data/cache-provider/index.md). Data — [CacheEngineInterface](./pages/api-reference/main/data/cache-engine-interface/index.md), [CacheEngineStatInterface](./pages/api-reference/main/data/cache-engine-stat-interface/index.md), [Configurator\ConnectionConfigurator](./pages/api-reference/main/data/configurator/connection-configurator/index.md), [ConnectionPool](./pages/api-reference/main/data/connection-pool/index.md), [LocalStorage\Storage\CacheEngineInterface](./pages/api-reference/main/data/local-storage/storage/cache-engine-interface/index.md), [LocalStorage\Storage\StorageInterface](./pages/api-reference/main/data/local-storage/storage/storage-interface/index.md), [NosqlConnection](./pages/api-reference/main/data/nosql-connection/index.md), [Storage\ConnectionBasedPersistentStorage](./pages/api-reference/main/data/storage/connection-based-persistent-storage/index.md). DB — [ResultIterator](./pages/api-reference/main/db/result-iterator/index.md). Engine — [Contract\RoutableAction](./pages/api-reference/main/engine/contract/routable-action/index.md), [Response\Zip\DirectoryEntry](./pages/api-reference/main/engine/response/zip/directory-entry/index.md), [Response\Zip\EntryInterface](./pages/api-reference/main/engine/response/zip/entry-interface/index.md). UI — [AccessRights\Entity\EntityBase](./pages/api-reference/main/ui/access-rights/entity/entity-base/index.md), [Filter\Field](./pages/api-reference/main/ui/filter/field/index.md), [ReversePageNavigation](./pages/api-reference/main/ui/reverse-page-navigation/index.md), [Viewer\Renderer\Renderer](./pages/api-reference/main/ui/viewer/renderer/renderer/index.md), [Viewer\Transformation\Transformation](./pages/api-reference/main/ui/viewer/transformation/transformation/index.md). UserField — [IDisplay](./pages/api-reference/main/user-field/i-display/index.md).
- Добавили в [справочник API](./pages/api-reference/main/index.md) 11 классов модуля main. Grid — [Column\DataProvider\TabletColumnsProvider](./pages/api-reference/main/grid/column/data-provider/tablet-columns-provider/index.md), [Column\DataProvider\UfColumnsProvider](./pages/api-reference/main/grid/column/data-provider/uf-columns-provider/index.md), [Component\GridComponent](./pages/api-reference/main/grid/component/grid-component/index.md), [Pagination\PageNavigationStorage](./pages/api-reference/main/grid/pagination/page-navigation-storage/index.md), [Panel\Snippet\Checkbox](./pages/api-reference/main/grid/panel/snippet/checkbox/index.md), [Row\Action\MenuAction](./pages/api-reference/main/grid/row/action/menu-action/index.md), [TabletGrid](./pages/api-reference/main/grid/tablet-grid/index.md). SidePanel — [Toolbar](./pages/api-reference/main/side-panel/toolbar/index.md). UI — [Uploader\File](./pages/api-reference/main/ui/uploader/file/index.md), [Uploader\FileRemoved](./pages/api-reference/main/ui/uploader/file-removed/index.md), [Uploader\Storable](./pages/api-reference/main/ui/uploader/storable/index.md).
- Добавили в справочник API страницу [Исключения модуля main](./pages/api-reference/main/exceptions/index.md).
- Уточнили в статье [Загрузка файлов Uploader](./pages/ui/uploader.md), как загрузить файл по ссылке, что возвращает обработчик события файла и на какие копии накладывается водяной знак.

#### 22 декабря

- Добавили в [справочник API](./pages/api-reference/main/index.md) 20 классов модуля main. ORM — [EventManager](./pages/api-reference/main/orm/event-manager/index.md), [Query\Expression](./pages/api-reference/main/orm/query/expression/index.md), [Query\QueryHelper](./pages/api-reference/main/orm/query/query-helper/index.md), [Query\Filter\Condition](./pages/api-reference/main/orm/query/filter/condition/index.md), [Query\Filter\Expressions\ColumnExpression](./pages/api-reference/main/orm/query/filter/expressions/column-expression/index.md), [Data\AddStrategy\Contract\AddStrategy](./pages/api-reference/main/orm/data/add-strategy/contract/add-strategy/index.md), [Data\AddStrategy\Trait\AddInsertIgnoreTrait](./pages/api-reference/main/orm/data/add-strategy/trait/add-insert-ignore-trait/index.md), [Data\AddStrategy\Trait\AddMergeTrait](./pages/api-reference/main/orm/data/add-strategy/trait/add-merge-trait/index.md). Entity — [EntityCollectionInterface](./pages/api-reference/main/entity/entity-collection-interface/index.md). DB — [ArrayResult](./pages/api-reference/main/db/array-result/index.md), [Order](./pages/api-reference/main/db/order/index.md). Data — [Storage\StorageInterface](./pages/api-reference/main/data/storage/storage-interface/index.md), [Storage\PersistentStorageInterface](./pages/api-reference/main/data/storage/persistent-storage-interface/index.md). Diag — [SqlTrackerQuery](./pages/api-reference/main/diag/sql-tracker-query/index.md). Localization — [CultureTable](./pages/api-reference/main/localization/culture-table/index.md). UI — [AccessRights\DataProvider](./pages/api-reference/main/ui/access-rights/data-provider/index.md), [AccessRights\Entity\AccessRightEntityInterface](./pages/api-reference/main/ui/access-rights/entity/access-right-entity-interface/index.md), [EntitySelector\Converter](./pages/api-reference/main/ui/entity-selector/converter/index.md), [EntitySelector\EntityUsageTable](./pages/api-reference/main/ui/entity-selector/entity-usage-table/index.md), [Viewer\FilePreviewTable](./pages/api-reference/main/ui/viewer/file-preview-table/index.md).
- Уточнили в статье [Временное хранение](./pages/framework/storage.md), что параметр `$ttl` обязателен, а агент очистки просроченных записей не запускается сам.
- Добавили в [справочник API](./pages/api-reference/main/index.md) 20 классов модуля main. UrlPreview — [HtmlDocument](./pages/api-reference/main/url-preview/html-document/index.md), [ParserChain](./pages/api-reference/main/url-preview/parser-chain/index.md). UserConsent — [AgreementLink](./pages/api-reference/main/user-consent/agreement-link/index.md), [Consent](./pages/api-reference/main/user-consent/consent/index.md), [Policy](./pages/api-reference/main/user-consent/policy/index.md). Web — [CookiesCrypter](./pages/api-reference/main/web/cookies-crypter/index.md), [CryptoCookie](./pages/api-reference/main/web/crypto-cookie/index.md), [DOM\Element](./pages/api-reference/main/web/dom/element/index.md), [DOM\Node](./pages/api-reference/main/web/dom/node/index.md), [DOM\Parser](./pages/api-reference/main/web/dom/parser/index.md), [Http\Cookie](./pages/api-reference/main/web/http/cookie/index.md), [Http\Message](./pages/api-reference/main/web/http/message/index.md), [Http\Promise](./pages/api-reference/main/web/http/promise/index.md), [Http\Range](./pages/api-reference/main/web/http/range/index.md), [Http\RequestEvent](./pages/api-reference/main/web/http/request-event/index.md), [Http\RequestEventResult](./pages/api-reference/main/web/http/request-event-result/index.md), [JWK](./pages/api-reference/main/web/jwk/index.md), [UserAgent\DetectorInterface](./pages/api-reference/main/web/user-agent/detector-interface/index.md), [WebPacker\Loader](./pages/api-reference/main/web/web-packer/loader/index.md), [WebPacker\Output\File](./pages/api-reference/main/web/web-packer/output/file/index.md).
- Добавили в [справочник API](./pages/api-reference/main/index.md) 18 классов модуля main. Main — [Server](./pages/api-reference/main/server/index.md), [Response](./pages/api-reference/main/response/index.md), [HttpContext](./pages/api-reference/main/http-context/index.md), [XmlWriter](./pages/api-reference/main/xml-writer/index.md), [UuidGenerator](./pages/api-reference/main/uuid-generator/index.md), [OperationTable](./pages/api-reference/main/operation-table/index.md), [GroupTaskTable](./pages/api-reference/main/group-task-table/index.md), [UserCounterTable](./pages/api-reference/main/user-counter-table/index.md), [UserAuthActionTable](./pages/api-reference/main/user-auth-action-table/index.md), [UserPhoneAuthTable](./pages/api-reference/main/user-phone-auth-table/index.md), [UserIndexTable](./pages/api-reference/main/user-index-table/index.md), [FinderDestTable](./pages/api-reference/main/finder-dest-table/index.md), [SiteDomainTable](./pages/api-reference/main/site-domain-table/index.md), [SiteTemplateTable](./pages/api-reference/main/site-template-table/index.md). Data — [ManagedCache](./pages/api-reference/main/data/managed-cache/index.md), [Connection](./pages/api-reference/main/data/connection/index.md), [Cache\KeyValueEngine](./pages/api-reference/main/data/cache/key-value-engine/index.md). Localization — [LocalizableMessage](./pages/api-reference/main/localization/localizable-message/index.md).

#### 21 декабря

- Добавили в [справочник API](./pages/api-reference/main/index.md) 21 класс модуля main. Main — [GroupTable](./pages/api-reference/main/group-table/index.md), [TaskTable](./pages/api-reference/main/task-table/index.md), [TaskOperationTable](./pages/api-reference/main/task-operation-table/index.md). Security — [AsymmetricCipher](./pages/api-reference/main/security/asymmetric-cipher/index.md), [Cipher](./pages/api-reference/main/security/cipher/index.md), [Mfa\OtpAlgorithm](./pages/api-reference/main/security/mfa/otp-algorithm/index.md), [Password](./pages/api-reference/main/security/password/index.md), [Sign\HmacAlgorithm](./pages/api-reference/main/security/sign/hmac-algorithm/index.md), [Sign\SigningAlgorithm](./pages/api-reference/main/security/sign/signing-algorithm/index.md). UserConsent — [Agreement](./pages/api-reference/main/user-consent/agreement/index.md). Web — [Http\Response](./pages/api-reference/main/web/http/response/index.md), [Http\Stream](./pages/api-reference/main/web/http/stream/index.md), [UserAgent\Platform](./pages/api-reference/main/web/user-agent/platform/index.md), [WebPacker\Builder](./pages/api-reference/main/web/web-packer/builder/index.md), [WebPacker\FileController](./pages/api-reference/main/web/web-packer/file-controller/index.md), [WebPacker\Module](./pages/api-reference/main/web/web-packer/module/index.md), [WebPacker\Output\Result](./pages/api-reference/main/web/web-packer/output/result/index.md), [WebPacker\Resource\Asset](./pages/api-reference/main/web/web-packer/resource/asset/index.md), [WebPacker\Resource\LangAsset](./pages/api-reference/main/web/web-packer/resource/lang-asset/index.md), [WebPacker\Resource\Package](./pages/api-reference/main/web/web-packer/resource/package/index.md), [WebPacker\Resource\Profile](./pages/api-reference/main/web/web-packer/resource/profile/index.md).
- Добавили в [справочник API](./pages/api-reference/main/index.md) 20 классов модуля main. Engine — [Response\File](./pages/api-reference/main/engine/response/file/index.md), [Response\ResizedImage](./pages/api-reference/main/engine/response/resized-image/index.md), [Response\Redirect](./pages/api-reference/main/engine/response/redirect/index.md), [Response\Zip\Archive](./pages/api-reference/main/engine/response/zip/archive/index.md), [Response\Zip\EntryBuilder](./pages/api-reference/main/engine/response/zip/entry-builder/index.md), [Response\Zip\FileEntry](./pages/api-reference/main/engine/response/zip/file-entry/index.md), [Response\ContentArea\ContentAreaInterface](./pages/api-reference/main/engine/response/content-area/content-area-interface/index.md), [Response\ContentArea\DataSectionInterface](./pages/api-reference/main/engine/response/content-area/data-section-interface/index.md), [ActionFilter\Attribute\FilterAttributeInterface](./pages/api-reference/main/engine/action-filter/attribute/filter-attribute-interface/index.md), [ActionFilter\Attribute\Access\ActionAccess](./pages/api-reference/main/engine/action-filter/attribute/access/action-access/index.md), [ActionFilter\Access\AccessCheckStrategyInterface](./pages/api-reference/main/engine/action-filter/access/access-check-strategy-interface/index.md), [AutoWire\Binder](./pages/api-reference/main/engine/auto-wire/binder/index.md), [Contract\AccessCheckControllerInterface](./pages/api-reference/main/engine/contract/access-check-controller-interface/index.md), [Contract\FallbackActionInterface](./pages/api-reference/main/engine/contract/fallback-action-interface/index.md). Validation — [Validator\ValidatorInterface](./pages/api-reference/main/validation/validator/validator-interface/index.md), [Rule\PropertyValidationAttributeInterface](./pages/api-reference/main/validation/rule/property-validation-attribute-interface/index.md), [Rule\AbstractPropertyValidationAttribute](./pages/api-reference/main/validation/rule/abstract-property-validation-attribute/index.md), [Rule\ClassValidationAttributeInterface](./pages/api-reference/main/validation/rule/class-validation-attribute-interface/index.md), [Rule\AbstractClassValidationAttribute](./pages/api-reference/main/validation/rule/abstract-class-validation-attribute/index.md), [Rule\ValidateByGroupInterface](./pages/api-reference/main/validation/rule/validate-by-group-interface/index.md).
- Добавили новую статью [Календарь ui.date-picker](./pages/ui/ui-date-picker.md).
- Обновили статью [Установка дистрибутива](./pages/get-started/install-distr.md#requirements) — с версии 26.1300.0 главного модуля мастер установки требует PHP не ниже 8.4.0, MySQL не ниже 8.4 и PostgreSQL не ниже 15. В статье [Как перейти с MySQL на PostgreSQL](./pages/database/postgresql/migration.md) добавили, что система обновлений предупреждает о PostgreSQL ниже 15.
- Обновили статью [Боковая панель main.sidepanel](./pages/ui/main-sidepanel.md) — ссылки по правилам теперь по умолчанию открываются в слайдере и в мобильном браузере, параметр `mobileFriendly` со значением `false` это запрещает. В окне шириной до 480 пикселей слайдер занимает всю ширину.
- Обновили статью [JS-ядро main.core и события](./pages/ui/main-core.md) — описали метод `Type.isCorrectDate()`.
- Обновили статью [Просмотр файлов ui.viewer](./pages/ui/ui-viewer.md) — добавили тип `markdown`, в нем файлы `text/markdown` показываются отформатированными.
- Обновили в справочнике API [MimeType::normalize](./pages/api-reference/main/web/mime-type/normalize.md) — метод больше не заменяет типы Excel и Word, [Controller::forward](./pages/api-reference/main/engine/controller/forward.md) — контроллер по имени класса создается через Service Locator, [EventManager::clearLoadedHandlers](./pages/api-reference/main/event-manager/clear-loaded-handlers.md) — регистрация обработчика сбрасывает кеш только своего модуля.
- Обновили статью [События](./pages/framework/events.md#handler-interface) — с версии 26.1300.0 главного модуля команда `make:eventhandler` создает обработчик с интерфейсом `EventHandlerInterface`. Ядро создает объект такого обработчика и подставляет зависимости конструктора. Обновили примеры обработчиков в статьях [Пользовательские соглашения](./pages/advanced/user-consent.md) и [Консольные команды](./pages/framework/console-commands.md).
- Добавили в справочник API методы [ServiceLocator::make](./pages/api-reference/main/di/service-locator/make.md) и [EventManager::clearHandlerCache](./pages/api-reference/main/event-manager/clear-handler-cache.md).

#### 18 декабря

- Добавили в [справочник API](./pages/api-reference/main/index.md) 14 классов модуля main для отправки почты: [Mail](./pages/api-reference/main/mail/mail/index.md), [Event](./pages/api-reference/main/mail/event/index.md), [EventMessageCompiler](./pages/api-reference/main/mail/event-message-compiler/index.md), [EventMessageThemeCompiler](./pages/api-reference/main/mail/event-message-theme-compiler/index.md), [Sender](./pages/api-reference/main/mail/sender/index.md), [Address](./pages/api-reference/main/mail/address/index.md), [Context](./pages/api-reference/main/mail/context/index.md), [Converter](./pages/api-reference/main/mail/converter/index.md), [Callback\Config](./pages/api-reference/main/mail/callback/config/index.md), [Callback\Result](./pages/api-reference/main/mail/callback/result/index.md), [Tracking](./pages/api-reference/main/mail/tracking/index.md), [Part](./pages/api-reference/main/mail/part/index.md), [Multipart](./pages/api-reference/main/mail/multipart/index.md), [Smtp\Config](./pages/api-reference/main/mail/smtp/config/index.md). В статьях Работа с почтой, Уведомления по заказам и Отличия от других фреймворков поставили ссылки на эти классы.
- Добавили в [справочник API](./pages/api-reference/main/index.md) 20 классов модуля main. Grid — [GridRequest](./pages/api-reference/main/grid/grid-request/index.md), [GridResponse](./pages/api-reference/main/grid/grid-response/index.md), [UI\Request\GridRequestFactory](./pages/api-reference/main/grid/ui/request/grid-request-factory/index.md), [UI\Response\GridResponseFactory](./pages/api-reference/main/grid/ui/response/grid-response-factory/index.md), [Panel\Action\GroupAction](./pages/api-reference/main/grid/panel/action/group-action/index.md), [Panel\Action\Group\GroupChildAction](./pages/api-reference/main/grid/panel/action/group/group-child-action/index.md), [Panel\Action\EditAction](./pages/api-reference/main/grid/panel/action/edit-action/index.md), [Panel\Action\RemoveAction](./pages/api-reference/main/grid/panel/action/remove-action/index.md), [Panel\Snippet\Button](./pages/api-reference/main/grid/panel/snippet/button/index.md), [Row\Action\SeparatorAction](./pages/api-reference/main/grid/row/action/separator-action/index.md), [Column\Column](./pages/api-reference/main/grid/column/column/index.md), [Column\Editable\Config](./pages/api-reference/main/grid/column/editable/config/index.md), [Export\ExcelExporter](./pages/api-reference/main/grid/export/excel-exporter/index.md), [Row\Assembler\Field\NumberFieldAssembler](./pages/api-reference/main/grid/row/assembler/field/number-field-assembler/index.md), [Uf\Base](./pages/api-reference/main/grid/uf/base/index.md), [Uf\User](./pages/api-reference/main/grid/uf/user/index.md). Diag — [Debug](./pages/api-reference/main/diag/debug/index.md), [EventLogger](./pages/api-reference/main/diag/event-logger/index.md), [ExceptionHandler](./pages/api-reference/main/diag/exception-handler/index.md). Validation — [Group\ValidationGroup](./pages/api-reference/main/validation/group/validation-group/index.md).
- Добавили в [справочник API](./pages/api-reference/main/index.md) 8 классов модуля main. UserField — [Dispatcher](./pages/api-reference/main/user-field/dispatcher/index.md), [HtmlBuilder](./pages/api-reference/main/user-field/html-builder/index.md), [Renderer](./pages/api-reference/main/user-field/renderer/index.md), [UserFieldAccess](./pages/api-reference/main/user-field/user-field-access/index.md), [Access\UserAccessibleInterface](./pages/api-reference/main/user-field/access/user-accessible-interface/index.md), [Access\Permission\UserFieldPermissionTable](./pages/api-reference/main/user-field/access/permission/user-field-permission-table/index.md). UrlPreview — [UrlPreview](./pages/api-reference/main/url-preview/url-preview/index.md), [UrlMetadataTable](./pages/api-reference/main/url-preview/url-metadata-table/index.md).
- Добавили в [справочник API](./pages/api-reference/main/index.md) 5 классов модуля main. Command — [CommandInterface](./pages/api-reference/main/command/command-interface/index.md). Config — [Ini](./pages/api-reference/main/config/ini/index.md). Context — [Culture](./pages/api-reference/main/context/culture/index.md). Controller — [Export](./pages/api-reference/main/controller/export/index.md), [Filter\Base](./pages/api-reference/main/controller/filter/base/index.md).
- Обновили статьи [HTTP-клиент](./pages/advanced/http-client.md), [Работа с изображениями](./pages/advanced/images.md), [Локализация](./pages/advanced/localization.md), [Работа с почтой](./pages/cms-basics/mail.md) и [Производительность и частые ошибки](./pages/modules/iblocks/performance.md).

#### 17 декабря

- Добавили новый раздел [Таблица ui.data-grid](./pages/ui/data-grid/index.md) — новая таблица, которая заменяет `main.ui.grid`. Описали, как вывести таблицу, написать [серверный источник данных](./pages/ui/data-grid/server.md), настроить [колонки и ячейки](./pages/ui/data-grid/cells.md) и [управлять таблицей из JavaScript](./pages/ui/data-grid/js.md).
- Обновили статью [Таблица main.ui.grid](./pages/ui/main-ui-grid.md#ui-data-grid) — добавили раздел о переходе на таблицу `ui.data-grid`: новые таблицы рекомендуем делать на ней. Описали, чем новая таблица отличается, как перевести страницу на серверный источник данных и как новая таблица переносит вид, который пользователь настроил в `main.ui.grid`.
- Добавили в [справочник API](./pages/api-reference/main/index.md) 30 классов модуля main. Access — DataManager, Event, EventResult, AbstractAccessFilter, AccessFilter, FilterFactory, PermissionDictionary, AccessiblePermissionDictionary, AccessibleRoleDictionary, RuleFactory, RuleInterface, UserSubordinate. Filter — DataProvider, EntitySettings, EntityUFDataProvider, Factory, Field, Range, Settings, TabletDataProvider, UserDataProvider, Component\ComponentParams. File — Image, Image\Color, Image\ImageWatermark, Image\Info, Image\Mask, Image\Rectangle, Image\TextWatermark, Image\Watermark.
- Обновили статью [Работа с изображениями](./pages/advanced/images.md) — уточнили, что возвращают методы обработки: `autoRotate` возвращает `false` и тогда, когда ориентацию исправлять не нужно, а `getDimensions()` возвращает объект `Rectangle`. Добавили ссылки на справочник API.
- Обновили статьи [Многосайтовость](./pages/advanced/multisite.md), [Хлебные крошки](./pages/cms-basics/breadcrumbs.md), [Работа со стилями](./pages/cms-basics/styles.md), [Создание контроллера](./pages/get-started/create-controller.md) и [Базовые настройки каталога](./pages/modules/catalog/catalog-settings.md) — уточнили параметры, значения по умолчанию и ограничения.
- Обновили статью [Кассы и чеки](./pages/modules/sale/cashbox-checks.md#check-status-polling) — описали, как настроить опрос состояния чека в собственной кассе методами `getCheckStatusPollFilter()` и `isCheckStatusAgentMode()` и как вернуть промежуточный ответ, чтобы чек не перешел в ошибку. Добавили расписание опроса чеков ЮKassa.
- Обновили статью [Контентный слайдер ui.sidepanel.layout](./pages/ui/ui-sidepanel-layout.md#air-buttons) — кнопки панели внизу слайдера теперь выводятся в оформлении Air Design.
- Обновили статью [Менеджер уведомлений](./pages/ui/notification-manager.md#desktop) — описали метод `Notifier.notifyViaDesktopProvider()`, который показывает системное уведомление в десктопном приложении Битрикс24 на macOS, Windows и Linux, и метод `Notifier.unsubscribe()`.
- Обновили статью [Форма обратной связи ui.feedback.form](./pages/ui/ui-feedback-form.md#business) — описали параметр `preserveBusiness` метода `Form.open()`, который передает в форму свою сферу бизнеса вместо значения из настроек.
- Добавили в [справочник API](./pages/api-reference/main/index.md) 3 класса модуля main. Search — [MapBuilder](./pages/api-reference/main/search/map-builder/index.md), [SearchAction](./pages/api-reference/main/search/search-action/index.md), [ResultItem](./pages/api-reference/main/search/result-item/index.md).
- Обновили статью [Поля и данные клиента](./pages/modules/crm/fields-and-client-data.md#check-duplicates) — поиск дублей по телефону и email теперь находит и элементы смарт-процессов. Описали метод `setAllowedEntityTypeIds()`, который ограничивает поиск нужными типами.
- Обновили статью [Товары в элементах CRM](./pages/modules/crm/product-rows.md#set-prices) — ненулевая ставка налога должна совпадать со ставкой НДС торгового каталога. Добавили код ошибки `CRM_PRODUCTROW_TAX_RATE_INVALID` и метод `ProductRow::checkTaxRate()`.
- Обновили статью [Смарт-процессы](./pages/modules/crm/smart-processes.md#delete-type) — уточнили, кто может удалить смарт-процесс, в том числе из автоматизированного решения, и описали право роли «Управление смарт-процессами».

#### 16 декабря

- Добавили в [справочник API](./pages/api-reference/main/index.md) 16 классов модуля main. PhoneNumber — Parser, PhoneNumber, Formatter. Service\GeoIp — Manager, Base, Result, Data, ProvidingData, HandlerTable. Provider — PagerInterface.  Authentication — Application, ApplicationManager, ApplicationPasswordTable, Context, Method, ShortCode.

#### 15 декабря

- Обновили статью [Объявления для скринридера LiveAnnouncer](./pages/ui/a11y/live-announcer.md#repeat-message) — описали третий параметр метода `announce()` с опцией `preserveDuplicates`, которая объявляет каждое повторение одинакового сообщения. Указали, как проверить объявление в браузере с поддержкой `document.ariaNotify()`.
- Обновили статью [Настройки пользовательского поля ui.userfield и ui.userfieldfactory](./pages/ui/ui-userfield.md#show-menu) — тип `rich_text` доступен всегда: он есть в меню типов и не входит в запрещенные типы `getRestrictedTypes()`.
- Обновили статью [Системный диалог](./pages/ui/system-dialog.md#close-confirmation) — описали подтверждение закрытия диалога: параметр `closeConfirmation` и метод `setCloseConfirmation()`. Диалог спрашивает пользователя перед закрытием кнопкой в шапке, клавишей `Esc` или кликом вне окна. Поле `shouldConfirm` открывает окно подтверждения только после правок, метод `requestClose()` закрывает диалог с подтверждением из своей кнопки.
- Обновили статью [Системный чип](./pages/ui/system-chip.md#php) — описали вывод чипа из PHP классом `\Bitrix\UI\Public\System\Chip\Chip` и стопку изображений: параметр `images`, методы `setImages()` и `getImages()`. Указали, что текст чипа выводится как обычный текст без HTML-разметки.
- Обновили статью [Системное поле ввода](./pages/ui/system-input.md#label-and-description) — описали параметры `inputId`, `errorId` и `ariaDescribedBy` для связи поля с внешней подписью и пояснением и атрибут `aria-invalid` при ошибке.
- Обновили статью [Окно сообщения](./pages/ui/dialogs-messagebox.md) — оформление Air Design теперь включено по умолчанию, описали, как его отключить. Метод `MessageBox.show()` возвращает экземпляр окна.
- Добавили в [справочник API](./pages/api-reference/main/index.md) 30 классов модуля main: HttpApplication, UserAccessTable, UserGroupTable, UserFieldTable, UrlRewriter, AbstractCommand, EntityCollection, EntityInterface, Content, TimeSigner, BaseType, ValidationService. Diag — Logger, LoggerFactory, FileLogger. Engine — Parameter, JsonPayload, BFile. Filter — Filter. Grid — Grid, Settings, Columns, DataProvider, Rows, RowAssembler, FieldAssembler. ORM — MergeTrait, Helper. UI — FileInputUtility, ItemAttributes.

#### 14 декабря

- Обновили статью [Агенты и фоновые задачи](./pages/framework/background-jobs.md#find-slow-agents) — описали, как найти медленных агентов через журнал монитора производительности.

#### 11 декабря

- Обновили статью [Поля и данные клиента](./pages/modules/crm/fields-and-client-data.md#required-operation-fields) — описали метод операции `setSubmittedFieldNames()`. С ним операция проверяет обязательные поля из формы, даже если их значения не изменились.
- Обновили статью [Подписки по тегам](./pages/modules/pull/watch-subscriptions.md#add-multi) — описали метод `CPullWatch::AddMulti`, который подписывает пользователя на несколько тегов за один вызов.

#### 10 декабря

- Обновили статью [JS-ядро main.core и события](./pages/ui/main-core.md#http-client-component-action) — описали методы `HttpClient.componentAction` и `componentActionRaw` для вызова действий компонента. Указали, что `Runtime.merge`, `BX.merge` и `BX.mergeEx` не копируют ключ `__proto__`. В статье [Компоненты](./pages/framework/components.md) добавили ссылку на новый способ вызова.
- Обновили статью [Пользовательские поля](./pages/cms-basics/userfields.md#add-errors) — описали проверку типов значений в методах `Add` и `Update` класса `CUserTypeEntity`.
- Обновили статью [Отладка запросов](./pages/database/sql-tracker.md#queries) — добавили метод `SqlTrackerQuery::getQueryStartTime()`.
- Обновили статью [Настройки пользовательского поля ui.userfield и ui.userfieldfactory](./pages/ui/ui-userfield.md) — описали метод `UserFieldAccess::getRestrictedTypesForEntity()` для запрета типов полей у отдельного объекта.
- Обновили в [справочнике API](./pages/api-reference/main/web/uri/index.md) методы `Uri::getAuthority`, `getUri`, `withPort` и `withScheme`. Порт выводится для любой схемы, кроме стандартных портов `http`, `https` и `ftp`. Метод `withScheme` приводит схему к нижнему регистру.
- Добавили в [справочник API](./pages/api-reference/main/index.md) 16 классов модуля main. Text — Base32, Converter, DateConverter, DateConverterResult, Diff, GeoHash, HtmlConverter, StringHelper. Нумератор — DateNumberGenerator, PrefixNumberGenerator, RandomNumberGenerator, Sequenceable, UserConfigurable. Routing — RoutingConfigurator, RoutingConfiguration, PublicPageController.
- Обновили статью [Репликация и кластер](./pages/performance/replication-and-clustering.md) — добавили подготовку серверов с примерами `my.cnf`, привилегии для Master-Master репликации, действия при ошибках репликации и отключение slave-базы. Описали, зачем нужна Master-Master репликация, как разделить серверы кластера по группам константой `BX_CLUSTER_GROUP` и что происходит с сайтом, если главная база недоступна.

#### 9 декабря

- Добавили статью [Разработка с ИИ-агентами](./pages/get-started/ai-agents.md) — описали набор правил Bitrix Best Practice для ИИ-агентов, его установку и связь тем правил со статьями документации.
- Добавили в [справочник API](./pages/api-reference/main/index.md) девять классов модуля main. Messenger — AbstractMessage, ItemIdParam, DelayParam. Нумератор — Numerator, NumberGenerator, SequentNumberGenerator, NumeratorTable, Hashable, DynamicConfigurable.
- Добавили в [справочник API](./pages/api-reference/main/index.md) 27 классов модуля main. Система прав Access — AccessCode, AccessibleController, AccessibleItem, AccessibleUser, BaseAccessController, UserModel, AbstractRule, RuleControllerFactory, AccessPermissionTable, AccessRoleTable, AccessRoleRelationTable, RoleDictionary, RoleUtil. Type — Arrayable, Jsonable, IRequestFilter, ParameterDictionary, RandomSequence. Web — Cookie, IpAddress, JWT, MimeType, Http\Request, DOM\Document, StyleInliner, UserAgent\Browser, DeviceType.

#### 8 декабря

- Добавили в [справочник API](./pages/api-reference/main/index.md) 30 классов модуля main: TaggedCache, HttpRequest, Request, SiteTable, Signer, Errorable, ErrorableImplementation, LanguageTable, Dictionary, Snippet, IO\Directory, UrlManager, HttpMethod, ExactParameter, Response\Json, AjaxJson, Converter, DataType\Page, ORM\Data\Result, AddResult, UpdateResult, DeleteByFilterTrait, ORM\EventResult, ScalarField, FieldError, EnumField, ArrayField, OneToMany, EntityObject, Collection. Сгруппировали меню справочника по пространствам имен.
- Обновили статью [Иконки](./pages/ui/icons.md#php-enums) — описали PHP-перечисления `Bitrix\Ui\Public\Enum\IconSet`, подключение модуля `ui` и выбор между значением `->value` и самим перечислением для параметров API. Добавили новые иконки в списки наборов `Outline` и `Solid`.

#### 4 декабря

- Обновили статью [Нумератор](./pages/advanced/numerator.md#create) — описали получение полей настроек методом `getSettingsFields()`, загрузку нумератора по символьному коду методом `loadByCode()`, поиск по типу, изменение следующего номера, удаление нумератора методом `delete()`. Переработали разделы о создании нумератора, выдаче номера, контексте, хеше и собственном генераторе.
- Обновили статью [Request и Response](./pages/framework/request-response.md#response) — добавили безопасный вывод параметров запроса в HTML, HTTP-заголовки, статус, cookie и содержимое ответа. Описали каждый формат ответа: `Json`, `AjaxJson`, `Component`, `File`, `BFile`, `ResizedImage`, Zip-архив, а также перенаправление.
- Обновили статью [JWT](./pages/security/jwt.md#key-rotation) — добавили хранение секретного ключа в `.settings.php`, прием токена из заголовка `Authorization`, проверку токена несколькими ключами при смене ключа, подпись парой ключей RSA и EC. Расширили раздел об ошибках создания и проверки токена.
- Обновили статью [Защита от фреймов](./pages/security/frame-protection.md#exclusion-masks) — описали маски исключений, их добавление из кода через `CSecurityFrameMask`, включение защиты через `CSecurityFrame`.
- Обновили статью [Транзакции](./pages/database/transactions.md#nested) — описали исключения методов транзакций, порядок вызовов в `try` и `catch`, проверку результата ORM-операций внутри транзакции, транзакции в дополнительном соединении. Переписали раздел о вложенных транзакциях: различия MySQL и PostgreSQL, запись исходной ошибки в лог и полный откат в основной транзакции.
- Обновили статью [Системный диалог](./pages/ui/system-dialog.md#reopen) — добавили таблицу параметров `Dialog`, статический метод `Dialog.show()`, подключение без сборки через `BX.UI.System`, кнопки из `ui.buttons` и свои элементы в нижней панели, настройку закрытия и повторное открытие диалога.
- Обновили статью [Производительность и частые ошибки](./pages/modules/catalog/performance.md#write-optimization) — описали параметры и результат `CCatalogProduct::GetOptimalPrice()` и `CCatalogSKU::getOffersList()`, случаи, когда расчет цены возвращает `false`, получение цен и остатков одним запросом. Вынесли запись и пересчет в отдельный раздел, переработали разбор частых ошибок.

#### 3 декабря

- Обновили статью [Геолокация](./pages/advanced/geolocation.md#custom-handler) — описали встроенные обработчики и их подключение, создание и регистрацию своего обработчика, получение всех данных сразу через `getDataResult()`, изменение данных в событии `onGeoIpGetResult`, определение IP посетителя в консольных скриптах и агентах, кеш ответов и сброс методом `Manager::cleanCache()`. Добавили раздел о причинах, по которым данных нет.
- Обновили статью [Работа с СМС](./pages/cms-basics/sms.md#sms-manager) — добавили создание шаблона из кода, класс `\Bitrix\Main\Sms\Event`, событие `onBeforeSendSms`, класс `SmsManager` со способами отправки, регистрацию своего провайдера, отправку по шаблону, проверку статуса сообщения, нормализацию номеров и таблицу ошибок.
- Обновили статью [Пользовательские поля](./pages/cms-basics/userfields.md#add-field) — описали создание поля и разбор ошибок `Add()`, чтение описания поля, варианты поля типа Список, формат значений для списка и множественного поля, запись значений через ORM, события `OnBeforeUserTypeAdd`, `OnBeforeUserTypeUpdate`, `OnBeforeUserTypeDelete` и передачу своего текста ошибки.
- Обновили статью [Формирование SQL-запросов: SqlHelper и SqlExpression](./pages/database/sql-helper-and-expression.md#upsert) — раньше она называлась «Формирование запросов». Описали конвертацию значений с учетом типа поля, запросы «добавить или обновить» методами `prepareMerge()`, `prepareMergeValues()`, `prepareMergeSelect()` и `prepareMergeMultiple()`, все типы плейсхолдеров `SqlExpression` и различия результата в MySQL и PostgreSQL.
- Обновили статью [Пользовательские соглашения](./pages/advanced/user-consent.md#add-consent-api) — описали несколько соглашений в одной форме, вывод запроса согласия и параметры компонента, сохранение согласия без `AUTO_SAVE`, регистрацию своего источника согласий, добавление и проверку согласия через API методами `addByContext()` и `getByContext()`.
- Обновили статью [Санитайзер](./pages/security/sanitizer.md#behavior) — добавили таблицу методов `CBXSanitizer`, уровни фильтрации, изменение списка разрешенных тегов, разрешение атрибута с проверкой значения и подробное описание того, что санитайзер делает с тегами, атрибутами и текстом.
- Обновили статью [Работа с эмодзи](./pages/ui/emoji.md#orm) — описали, как работает преобразование, обработку эмодзи в ORM и без ORM, расчет длины колонки, сохранение `NULL`, поиск по полю с эмодзи, восстановление эмодзи при выборке и вывод через `CTextParser`.
- Обновили статью [SQL-инъекции](./pages/security/sql-injection.md#d7-connection) — добавили защиту запросов через соединение D7 и `Connection::add()`, белые списки полей для `select` и `filter`, безопасные плейсхолдеры `?@` и `?i`, безопасные выражения `ExpressionField` и приватные поля ORM.
- Обновили статью [Меню](./pages/cms-basics/menu.md#menu-parameters) — описали массив `$aMenuLinks`, параметры компонента `bitrix:menu` и `bitrix:menu.sections`, структуру шаблона меню, скрытие пунктов без доступа, древовидное и выпадающее меню, кеш меню.
- Обновили статью [Защищенные cookie](./pages/security/secure-cookies.md#cookie-parameters) — добавили параметры cookie, запись ключа `crypto_key` консольной командой, деление cookie на части, результаты `getCookie()` и причины ошибок расшифровки.

#### 2 декабря

- Обновили статью [Монитор качества](./pages/advanced/quality-monitor.md#custom-tests) — описали прохождение чек-листа, исправление непройденного и выполнение ручного теста, сохранение отчета. Добавили раздел о своих тестах через событие `OnCheckListGet`: регистрация обработчика, описание раздела и теста, метод автотеста, проверка в несколько шагов и разбор ошибок.
- Обновили статью [Группы пользователей](./pages/cms-basics/user-groups.md#api) — описали вкладки формы группы и уровни политики безопасности. Добавили изменение группы с ограничениями для системных групп, политику безопасности группы через `SECURITY_POLICY` с таблицей кодов параметров, получение политики и поиск группы по символьному идентификатору методом `GetIDByCode()`.
- Обновили статью [Отладка запросов](./pages/database/sql-tracker.md#queries) — описали запуск и остановку трекера, сведения о каждом запросе и общую статистику, настройку глубины стека вызовов, запись лога трекера в файл и лог всех запросов сайта через переменную `$DBDebugToFile`.
- Обновили статью [Поддержка PostgreSQL в модулях](./pages/database/postgresql/module-support.md#prepare-modules) — добавили порядок подготовки модулей к миграции и поведение мастера миграции, если он нашел модули без поддержки PostgreSQL.
- Обновили статью [Сессия в разделенном режиме](./pages/performance/hot-and-cold-session.md#enable) — описали включение разделенного режима в `.settings.php` и консольными командами `main:settings:crypto-set` и `main:settings:session-set`, ключи секции `session`, ошибки конфигурации и работу с hot- и cold-данными из кода.
- Обновили статью [Проактивный фильтр (WAF)](./pages/security/firewall.md#developer) — описали, как фильтр влияет на код: признаки срабатывания, поиск срабатываний в журнале событий, исключение своего обработчика через уровень доступа `[F] Обход проактивного фильтра` и добавление маски исключения из кода через `CSecurityFilterMask`.
- Обновили статью [Права доступа](./pages/security/access-control.md#check-other-user) — добавили проверку и изменение прав на файлы из кода, объявление прав своего модуля, проверку прав на модуль, инфоблок и элемент в компоненте, контроллере и фоновом коде. Обновили скриншоты.
- Обновили статью [Пользователи](./pages/cms-basics/users.md#api) — добавили обработку событий `CUser`, восстановление пароля и правила сочетания прав из нескольких групп. Описали результаты методов `Delete()`, `Add()`, `Update()`, `Register()`, `Login()`, `Logout()`, добавление и удаление групп методами `AppendUserGroup()` и `RemoveUserGroup()`, проверку членства в группе.
- Обновили статью [HandlerSocket](./pages/database/handlersocket.md#orm-queries) — описали, какие ORM-выборки идут через HandlerSocket и что они возвращают, установку плагина в MariaDB и библиотеки HSPHP, ошибки настройки подключения и проверку работы через трекер SQL-запросов.
- Обновили статью [Запросы к таблицам без ORM-класса](./pages/database/query-builder.md) — описали три способа работы с таблицей без ORM-класса: собственный ORM-класс, класс во время выполнения через `Entity::compileEntity()` и SQL-запрос через подключение с `SqlExpression`. Добавили пример изменения записей по условию.
- Обновили статью [Проактивная защита](./pages/security/proactive-security.md#security-scanner) — разобрали сообщения локального и внешнего сканирования с решениями, переработали признаки вредоносного кода, добавили действия после заражения, ошибки сохранения настроек хостов и пример перенаправления из контроллера с пропуском защиты редиректов.
- Обновили статью [Шардинг](./pages/performance/sharding.md#module-connection) — добавили требования и статусы базы, проверку работы шардинга, обращение к данным модуля из своего кода через `CDatabase::GetModuleConnection()`, изменение параметров подключения и восстановление недоступной базы.
- Обновили статью [CSRF, SSRF и загрузка файлов](./pages/security/csrf-ssrf.md#file-upload) — раньше она называлась «CSRF и SSRF». Добавили обработку ошибки `invalid_csrf` в своих запросах через `fetch`. Расширили разделы о загрузке изображения по URL и проверке загружаемых файлов методами `CFile::CheckFile()` и `CFile::CheckImageFile()`, добавили правила Apache, которые запрещают исполнение скриптов в `/upload`.

#### 26 ноября

- Обновили статью [События модуля Задачи](./pages/modules/tasks/events.md) — добавили ключ `MANUAL_DEADLINE` в параметры события `OnTaskAdd`.
- Обновили статью [Поля, участники и статусы задач](./pages/modules/tasks/fields-and-constants.md#crm-items) — добавили раздел «Привязки к CRM»: формат значений `crmItemIds`, запись, чтение, выборка задач по привязке, добавление и удаление одной привязки. Описали параметры задачи `requireResult`, `matchesSubTasksTime`, `autocompleteSubTasks` и `allowsChangeDatePlan`.
- Обновили статью [Создание, изменение и удаление задач](./pages/modules/tasks/tasks.md#create-task-full) — добавили пример создания задачи со всеми основными ключами: участниками, сроками, параметрами, тегами, привязками к CRM и пользовательскими полями.
- Обновили статью [Чтение и выборка задач](./pages/modules/tasks/read-tasks.md) — добавили ключ загрузки `parameters` для параметров задачи.
- Обновили статью [Складской учет](./pages/modules/catalog/inventory-management.md#delete-store) — добавили раздел «Удалить склад»: склад с резервами по заказам удалить нельзя.
- Обновили статью [Резервирование и списание](./pages/modules/sale/reservation-deduct.md) — добавили проверки склада резерва в раздел «Что учитывать при интеграции».
- Добавили новую статью [Реакции ui.reaction.item и ui.reaction.picker](./pages/ui/ui-reaction.md).
- Обновили статью [Загрузчик файлов ui.uploader](./pages/ui/ui-uploader.md) — добавили раздел «Настроить виджет для скринридера»: подпись списка файлов `fieldLabel` и изменение файлов без объявлений методом `runQuietly()`.

#### 25 ноября

- Обновили статью [Двухэтапная авторизация](./pages/security/two-factor-auth.md#otp-by-sms-email) — добавили отправку одноразового пароля по СМС и на резервный email, настройку почтовых шаблонов, работу с резервным email и резервными кодами из кода, обновили скриншот настроек.

#### 24 ноября

- Добавили новую статью [Настройки пользовательского поля ui.userfield и ui.userfieldfactory](./pages/ui/ui-userfield.md).
- Добавили новую статью [Пульсирующая подсказка spotlight](./pages/ui/spotlight.md).
- Добавили новую статью [Контентный слайдер ui.sidepanel.layout](./pages/ui/ui-sidepanel-layout.md).
- Обновили статью [Пре- и постфильтры](./pages/framework/pre-post-filters.md#cache-response) — добавили фильтр кеширования ответа `CacheResponse`, общий набор префильтров и постфильтров `filters`, ключи `+filters` и `-filters`, атрибуты `Rule\Filter`, `Rule\EnableFilter` и `Rule\DisableFilter`, пропуск действия через `ActionEventResult::skipAction()`.
- Обновили статью [Контроллеры](./pages/framework/controllers.md) — описали пропуск действия в событии `onBeforeAction` и параметр `isActionAllowed` события `onAfterAction`.
- Обновили статью [Стандартные провайдеры в ui.entity-selector](./pages/ui/entity-selector/standard-providers.md#project-access-codes) — добавили параметры `siteId` и `closed` провайдера `project` и описание провайдера `project-access-codes`.
- Обновили статью [Консольные команды](./pages/framework/console-commands.md#list-commands) — добавили команды `main:agent:get` и `main:event-handler:list`, описали флаг `readonly` в командах `main:settings:<секция>-set`.
- Обновили статью [Выбор и настройка поискового движка](./pages/modules/search/search-engines.md#opensearch) — указали поддержку OpenSearch 3.x.
- Обновили справочник API контроллеров — добавили ключи `filters`, `+filters` и `-filters` в методы [Controller::configureActions](./pages/api-reference/main/engine/controller/configure-actions.md) и [Controllerable::configureActions](./pages/api-reference/main/engine/contract/controllerable/configure-actions.md), описали пропуск действия в методе [Controller::run](./pages/api-reference/main/engine/controller/run.md).
- Обновили статью [JS-ядро main.core и события](./pages/ui/main-core.md#http-client) — добавили HTTP-клиент `HttpClient` и метод `Runtime.extractAssets`, отметили, что `BX.Promise` устарел.
- Обновили статью [Контроллеры](./pages/framework/controllers.md) — добавили вызов действия через `HttpClient.action()`.
- Обновили статью [Работа с почтой](./pages/cms-basics/mail.md#click-redirect) — описали события `OnMailEventMailClickRedirect` и `OnMailSenderListBuild`, метод `Sender::prepareUserMailboxesWithSignatures()`.
- Обновили статью [Типы и компоненты пользовательских полей в главном модуле](./pages/cms-basics/userfields-main-types.md) — добавили проверку многострочного значения `StringType::isMultilineValue()`.
- Добавили в справочник API класс [Etag](./pages/api-reference/main/web/http/etag/index.md) — тег сущности для заголовков `ETag` и `If-None-Match`.

#### 19 ноября

- Добавили новый раздел [Справочник API](./pages/api-reference/index.md) — описание классов и методов в новом формате прямо в документации. На странице метода есть сигнатура, параметры, возвращаемое значение, исключения и пример кода.

  Первая версия охватывает 73 класса главного модуля `main`, которые другие модули используют чаще всего. Это приложение и контекст, конфигурация, база данных и ORM, события, контроллеры, маршрутизация, HTTP, кеш и даты. Остальные классы `main` и других модулей добавим позже.

  Если не нашли нужный класс, заметили ошибку или хотите предложить, какие классы описать следующими, напишите нам через [обратную связь](./feedback.md).

- Добавили новую статью [Обрезка текста ui.textcrop](./pages/ui/ui-textcrop.md).

#### 18 ноября

- Добавили новую статью [Видеоплеер ui.video-player](./pages/ui/ui-video-player.md).
- Обновили статью [Отличия от других CMS](./pages/about/cms-comparison.md) — добавили, механизмы изменения поведения ядра через события, Service Locator, переработали сравнительную таблицу Bitrix, WordPress и Joomla.
- Обновили статью [Экосистема](./pages/about/ecosystem.md) — добавили выбор API для облачного и коробочного Битрикс24, подключение модулей и зависимости между ними, точки входа и этапы обработки запроса.
- Обновили статью [Объекты](./pages/orm/objects.md#save) — добавили результаты методов `save` и `delete`, политики каскадного удаления связей и параметры метода `collectValues`.
- Добавили новый раздел [Задачи](./pages/modules/tasks/overview.md).
- Обновили статью [Установка окружения](./pages/get-started/install-env.md) — разделили настройку BitrixVM, BitrixEnv и Docker-окружения env-docker, добавили проверку окружения после установки.
- Обновили статью [Установка дистрибутива](./pages/get-started/install-distr.md) — описали все шаги мастера установки, выбор типа базы данных через файл `install.config` и быструю установку через `SHORT_INSTALL` в `dbconn.php`, обновили скриншоты.
- Обновили статью [Выборка данных](./pages/orm/querying-data.md) — расширили описание фильтра ORM, кеширования выборки и предустановленных выборок, исправили неработающий пример `setDefaultScope()`.
- Обновили статью [Архитектура Bitrix Framework](./pages/framework/architecture.md) — описали слои модуля, связи между модулями и порядок обработки запроса, перерисовали схемы.
- Обновили статью [Создание модуля](./pages/get-started/create-module.md) — добавили порядок вызовов при установке, обработку ошибок установки и раздел диагностики.
- Обновили статью [Агенты и фоновые задачи](./pages/framework/background-jobs.md) — добавили таблицу режимов запуска агентов и лимитов, вызов через `Bitrix\Main\Type\Callback`, исправили описание `CHK_EVENT` и `BX_CRONTAB_SUPPORT`.
- Обновили статью [Как правильно и безопасно кастомизировать коробочные продукты](./pages/get-started/how-customize.md) — добавили ссылки на статьи об ORM, кешировании и Мониторе качества, уточнили проверку `B_PROLOG_INCLUDED`.
- Обновили статью [Компоненты](./pages/framework/components.md) — добавили параметры `IncludeComponent()`, префильтры и формат ответа AJAX-действий, раздел диагностики, исправили примеры `.parameters.php` и класса с `Controllerable`.
- Обновили статью [Структура директорий](./pages/get-started/directory-structure.md) — описали порядок загрузки `init.php`, компонентов, шаблонов, модулей и JS-расширений из `/local/` и `/bitrix/`, добавили загрузку файлов через `CFile::SaveFile()`.
- Обновили статью [Создание компонента](./pages/get-started/create-component.md) — исправили кеширование в примере класса, добавили языковой файл класса, ключи `.description.php` и `.parameters.php` и раздел диагностики.
- Обновили статью [Сессии](./pages/framework/sessions.md) — добавили таблицы настроек Redis, Memcache и секции `session`, описание сессионного кеша и блокировок, исправили ключ `readTimeout`.
- Обновили статью [Очереди сообщений](./pages/framework/messenger.md) — добавили таблицы параметров брокера и очереди, поведение при исключениях обработчика и ошибки конфигурации, исправили примеры.
- Обновили статью [Архитектура модулей](./pages/modules/architecture.md) — добавили контракт `DoInstall()` и `DoUninstall()`, каркас административной страницы и модель прав модуля, исправили описание удаления модуля.
- Обновили статью [Консольные команды](./pages/framework/console-commands.md) — добавили таблицу команд `make:*`, пример класса своей команды, служебные константы и коды завершения, исправили описание `orm:annotate` и `update:versions`.
- Обновили статью [Сайты](./pages/cms-basics/sites.md) — добавили раздел о работе с сайтом в коде и алгоритм выбора текущего сайта.
- Обновили статью [Многосайтовость](./pages/advanced/multisite.md) — уточнили, как ядро выбирает сайт по домену и папке и когда открывается сайт по умолчанию, исправили пример настройки второго сайта и виртуальных хостов Apache.
- Обновили статью [Composer](./pages/get-started/composer.md) — добавили обязательную настройку `allow-plugins`, предупреждение о флаге `--no-dev`, с которым не работают консольные команды, и первую установку через `composer update`.
- Обновили статью [Панель администрирования](./pages/cms-basics/admin-panel.md) — описали параметры и результат методов `AddPanelButton`, `AddPanelButtonMenu`, `AddIncludeAreaIcons`, `SetEditArea`, `AddEditAction`, `AddDeleteAction`, `GetPopupLink` и `CIBlock::GetPanelButtons`, заменили фрагменты рабочими примерами, добавили ограничения и проверку прав.
- Обновили статью [Отношения между сущностями](./pages/orm/entity-relations.md#cascade) — добавили раздел о каскадном сохранении и удалении связанных объектов, таблицу выбора полей отношений, согласовали примеры классов с моделью и исправили описание `getPublisher()` и типа соединения посредника.
- Обновили статью [Шаблоны страницы](./pages/cms-basics/page-templates.md) — добавили контракт класса активного шаблона, безопасное чтение ответов формы и условия появления шаблонов в меню, сократили дублирующий код.
- Обновили статью [Работа с почтой](./pages/cms-basics/mail.md#send-event) — описали параметры и результат `Event::send`, `Event::sendImmediate` и `CEvent::Send`, обработку очереди и коды опций главного модуля, исправили описание `ONLY_EMAIL` и якоря ссылок.
- Обновили статью [Композитный сайт](./pages/performance/composite-site.md) — добавили голосование шаблона через `setFrameMode()`, параметры динамических зон и методов `Engine`, включение отладки, перевели примеры на классы `Bitrix\Main\Composite`, исправили несуществующую константу `AssetMode::NO_ASSETS`.
- Обновили статью [Пре- и постфильтры](./pages/framework/pre-post-filters.md#blocked-response) — описали ответ при блокировке и коды ошибок, набор фильтров по умолчанию по областям вызова, работу атрибутов, добавили примеры собственного префильтра и постфильтра.
- Обновили статью [Выполнение запросов](./pages/database/query-execution.md#query-errors) — описали варианты аргументов `query()`, обработку `SqlQueryException` и `DuplicateEntryException`, исправили описание смещения и примеры `fetch()` и `fetchRaw()`.
- Обновили статью [Кеширование](./pages/performance/caching.md#clean-cache) — описали очистку неуправляемого кеша методами `clean` и `cleanDir`, строковую и массивную форму параметра `type`, заменили небезопасный совет `umask(000)`, исправили пример кеширования HTML-вывода.
- Обновили статью [Двухэтапная авторизация](./pages/security/two-factor-auth.md) — добавили подключение компонентов `security.user.otp.init` и `security.user.recovery.codes` с параметрами и работу с классом `Otp` из кода, исправили число резервных кодов и окно проверки TOTP.
- Обновили статью [Создание страницы](./pages/get-started/create-page.md) — описали заголовок страницы и окна браузера, ключи файла `.section.php`, добавили раздел типовых ошибок и описания скриншотов.
- Обновили статью [Отличия от других фреймворков](./pages/about/framework-comparison.md) — уточнили способы создания контроллеров, добавили ссылки на статьи о контроллерах, событиях, очередях, ORM и почте, исправили иерархию заголовков.
- Обновили статью [Установка решения](./pages/get-started/install-solution.md) — объяснили чистую установку и удаление `index.php`, описали шаги мастера Маркетплейс текстом, добавили установку решения позже и следующий шаг.

#### 13 ноября

- Добавили новую статью [Корзина, личный кабинет и оплата на сайте](./pages/modules/sale/components.md).
- Обновили статью [Местоположения и налоги](./pages/modules/sale/locations-taxes.md#location-selector) — добавили поле выбора местоположения в форме на компонентах `sale.location.selector.search` и `sale.location.selector.steps`.

#### 12 ноября

- Добавили новую статью [Пошаговый тур ui.tour](./pages/ui/ui-tour.md).
- Добавили новую статью [Значения свойств элементов инфоблока](./pages/modules/iblocks/property-values.md).
- Добавили новую статью [Создание и настройка инфоблоков](./pages/modules/iblocks/setup.md).
- Добавили новую статью [Работа с разделами инфоблока](./pages/modules/iblocks/sections.md).
- Добавили новую статью [Работа с элементами инфоблока](./pages/modules/iblocks/elements.md).
- Добавили новую статью [Выборка элементов инфоблока](./pages/modules/iblocks/element-queries.md).
- Добавили новую статью [SEO-шаблоны инфоблока](./pages/modules/iblocks/seo.md).
- Добавили новую статью [События инфоблоков](./pages/modules/iblocks/events.md).
- Добавили новую статью [Фасетный индекс и умный фильтр](./pages/modules/iblocks/faceted-index.md).
- Добавили новую статью [Вывод данных инфоблока компонентами](./pages/modules/iblocks/components.md).
- Обновили статью [Как выбрать API инфоблоков](./pages/modules/iblocks/api.md) — теперь это статья о выборе между D7 и классическим API с заменами методов классического API.
- Обновили статьи [Введение и базовые концепции](./pages/modules/iblocks/overview.md), [Схема работы инфоблоков и основные объекты](./pages/modules/iblocks/architecture.md) и [Производительность и частые ошибки](./pages/modules/iblocks/performance.md) модуля Информационные блоки.

#### 6 ноября

- Добавили новую статью [Дизайн-токены ui.design-tokens и Air Design](./pages/ui/ui-design-tokens.md).
- Добавили новую статью [JS-ядро main.core и события](./pages/ui/main-core.md).
- Добавили новую статью [Выпадающий список BX.Main.ui.select](./pages/ui/main-ui-select.md).
- Добавили новую статью [Всплывающие уведомления ui.notification](./pages/ui/ui-notification.md).
- Добавили новую статью [Алерты ui.alerts](./pages/ui/ui-alerts.md).
- Добавили новую статью [Переключатель ui.switcher](./pages/ui/ui-switcher.md).
- Добавили новую статью [Индикатор загрузки main.loader](./pages/ui/main-loader.md).
- Добавили новую статью [Загрузчик файлов ui.uploader](./pages/ui/ui-uploader.md).
- Добавили новую статью [Вкладки ui.tabs](./pages/ui/ui-tabs.md).
- Обновили статью [Всплывающие окна и меню main.popup](./pages/ui/main-popup.md#background-esc) — добавили опцию `blockBackgroundEsc`, которая управляет перехватом клавиши Esc открытым окном.
- Обновили статью [Таблица main.ui.grid](./pages/ui/main-ui-grid.md#server-actions) — добавили обработку действий на сервере, редактирование строк, JavaScript API и события таблицы.
- Обновили статью [Фильтр main.ui.filter](./pages/ui/main-ui-filter.md#upravlyat-filtrom-iz-javascript) — добавили JavaScript API и события фильтра.
- Обновили статью [Боковая панель main.sidepanel](./pages/ui/main-sidepanel.md#slider-page) — добавили страницу для слайдера на компоненте `ui.sidepanel.wrapper` и прием сообщений между слайдерами.

#### 3 ноября

- Добавили новую статью [Как найти причину ошибки «При выполнении скрипта возникла ошибка»](./pages/framework/script-error.md).
- Обновили статью [Конфигурация ядра](./pages/framework/settings.md#error-page) — добавили раздел о своей странице ошибки.

#### 9 октября

- Добавили новый раздел [CRM](./pages/modules/crm/overview.md).

#### 8 октября

- Добавили новую статью [Форма обратной связи ui.feedback.form](./pages/ui/ui-feedback-form.md).
- Добавили новую статью [Диалог с флажками ui.dialogs.checkbox-list](./pages/ui/dialogs-checkbox-list.md).

#### 2 октября

- Добавили новый раздел [Push and Pull](./pages/modules/pull/overview.md).

#### 1 октября

- Добавили новую статью [Поле выбора файлов FileInput](./pages/ui/file-input.md).
- Добавили новую статью [Список шагов ui.stepbystep](./pages/ui/ui-stepbystep.md).
- Добавили новую статью [Пошаговое выполнение ui.stepprocessing](./pages/ui/ui-stepprocessing.md).
- Добавили новую статью [Индикаторы прогресса ui.progressbar и ui.progressround](./pages/ui/ui-progress.md).
- Обновили статью [Загрузка файлов Uploader](./pages/ui/uploader.md).

#### 24 сентября

- Добавили новую статью [Карточка пользователя ui.tooltip](./pages/ui/ui-tooltip.md).
- Добавили новую статью [Счетчик ui.counter](./pages/ui/ui-counter.md).
- Добавили новую статью [Метка ui.label](./pages/ui/ui-label.md).
- Обновили статью [Системная метка](./pages/ui/system-label.md#vybrat-stil).

#### 22 сентября

- Добавили новую статью [Просмотр файлов ui.viewer](./pages/ui/ui-viewer.md).
- Добавили новую статью [Настраиваемое меню ui.menu-configurable](./pages/ui/ui-menu-configurable.md).

#### 18 сентября

- Добавили новый раздел [Поиск](./pages/modules/search/overview.md).

#### 17 сентября

- Добавили новую статью [Каталог объектов ui.entity-catalog](./pages/ui/ui-entity-catalog.md).
- Добавили новую статью [Поток стадий ui.stageflow](./pages/ui/ui-stageflow.md).
- Добавили новую статью [Лента событий ui.timeline](./pages/ui/ui-timeline.md).

#### 16 сентября

- Добавили новую статью [Загрузка файлов Uploader](./pages/ui/uploader.md).
- Обновили статью [Поля форм ui.forms](./pages/ui/ui-forms.md).

#### 15 сентября

- Добавили новую статью [Класс PageNavigation](./pages/cms-basics/page-navigation-class.md).
- Добавили новую статью [Класс ReversePageNavigation](./pages/cms-basics/reverse-page-navigation.md).
- Обновили статью [Постраничная навигация](./pages/cms-basics/page-navigation.md).
- Обновили статью [Иконки](./pages/ui/icons.md).

#### 10 сентября

- Добавили новую статью [Сетка формы ui.layout-form](./pages/ui/ui-layout-form.md).
- Добавили новую статью [Диалог выбора цвета color_picker](./pages/ui/color-picker.md).

#### 7 сентября

- Обновили статью [Операции с сущностями и события](./pages/orm/entity-operations.md).
- Обновили статью [Коллекции](./pages/orm/collections.md).

#### 3 сентября

- Добавили новую статью [Выпадающий список ui.select](./pages/ui/ui-select.md).
- Добавили новую статью [Поля форм ui.forms](./pages/ui/ui-forms.md).
- Добавили новую статью [Панель инструментов ui.toolbar](./pages/ui/ui-toolbar.md).
- Добавили новый раздел [Генератор документов](./pages/modules/documentgenerator/overview.md).

#### 21 августа

- Добавили новую статью [Отрисовка пользовательских полей в главном модуле](./pages/cms-basics/userfields-main-rendering.md).
- Добавили новую статью [Типы и компоненты пользовательских полей в главном модуле](./pages/cms-basics/userfields-main-types.md).
- Обновили статью [Пользовательские поля](./pages/cms-basics/userfields.md).
- Добавили информацию про публичные страницы на контроллерах в статью [Роутинг](./pages/framework/routing.md#controller-public-pages).
- Добавили раздел [Управление персоналом](./pages/modules/humanresources/overview.md).

#### 18 августа

- Добавили новый раздел [Highload-блоки](./pages/modules/highloadblocks/overview.md).

#### 14 августа

- Обновили статью [Анимации Lottie](./pages/ui/lottie.md).
- Добавили новую статью [Фильтр main.ui.filter](./pages/ui/main-ui-filter.md).
- Добавили новую статью [Таблица main.ui.grid](./pages/ui/main-ui-grid.md).

#### 13 августа

- Добавили новый раздел [Интернет-магазин](./pages/modules/sale/overview.md).

#### 10 августа

- Добавили новый раздел [Расширение ui.a11y](./pages/ui/a11y/index.md).

#### 28 июля

- Обновили статью [Контроллеры](./pages/framework/controllers.md).
- Добавили новый раздел [Диалог выбора объектов ui.entity-selector](./pages/ui/entity-selector/index.md).

#### 23 июля

- Добавили новую статью [Работа со стилями](./pages/cms-basics/styles.md).

#### 2 июля

- Добавили новую статью [Кнопки ui.buttons](./pages/ui/ui-buttons.md).

#### 26 июня

- Обновили статью [Экосистема](./pages/about/ecosystem.md)

#### 25 июня

- Добавили новый раздел [Миграция на PostgreSQL](./pages/database/postgresql/migration.md).

#### 22 июня

- Добавили новую статью [Кодировка](./pages/advanced/encoding.md).

#### 19 июня

- Добавили новый раздел [Торговый каталог](./pages/modules/catalog/overview.md).

#### 16 июня

- Добавили новую статью [Окно сообщения](./pages/ui/dialogs-messagebox.md).
- Добавили новую статью [Подсказка](./pages/ui/hint.md).
- Добавили новую статью [Всплывающие окна и меню main.popup](./pages/ui/main-popup.md).
- Добавили новую статью [Боковая панель main.sidepanel](./pages/ui/main-sidepanel.md).
- Добавили новую статью [Менеджер уведомлений](./pages/ui/notification-manager.md).

#### 4 июня

- Добавили новую статью [Иконки](./pages/ui/icons.md).

#### 28 мая

- Добавили новую статью [Системный хайлайтер](./pages/ui/system-highlighter.md).
- Добавили новую статью [Системное поле ввода](./pages/ui/system-input.md).
- Добавили новую статью [Системная метка](./pages/ui/system-label.md).
- Добавили новую статью [Системное меню](./pages/ui/system-menu.md).
- Добавили новую статью [Скелетон загрузки](./pages/ui/system-skeleton.md).
- Добавили новую статью [Типографика](./pages/ui/typography.md).

#### 26 мая

- Добавили новую статью [Монитор качества](./pages/advanced/quality-monitor.md).

#### 15 мая

- Добавили новую статью [Системный алерт](./pages/ui/system-alert.md).
- Добавили новую статью [Системный чип](./pages/ui/system-chip.md).
- Добавили новую статью [Системный диалог](./pages/ui/system-dialog.md).
- Добавили новую статью [Свойства страницы и раздела](./pages/cms-basics/properties.md).
- Добавили новую статью [Заголовки страницы](./pages/cms-basics/titles.md).

#### 30 апреля

- Добавили новую статью [Архитектура модулей](./pages/modules/architecture.md).

#### 29 апреля

- Добавили информацию про файл init.php в статью [Жизненный цикл запроса](./pages/framework/request-lifecycle.md)

#### 27 апреля

- Добавили статью [Как правильно и безопасно кастомизировать коробочные продукты](./pages/get-started/how-customize.md)

#### 23 апреля

- Добавили новый раздел [Пользовательский интерфейс UI](./pages/ui/lottie.md).

#### 16 апреля

- Добавили описание параметров ограничения количества обрабатываемых сообщений в статью [Очереди сообщений](./pages/framework/messenger.md).

#### 3 апреля

- Добавили новую статью [Криптографические поля в ORM](./pages/security/cryptofield.md).

#### 26 марта

- Добавили новую статью [Шифрование данных](./pages/security/cipher.md).

#### 20 марта

- Добавили новую статью [HTTP-клиент](./pages/advanced/http-client.md).

#### 13 марта

- Добавили новую статью [Многосайтовость](./pages/advanced/multisite.md).

#### 4 марта

- Добавили новую статью [Vue.js](./pages/advanced/vue.md).

#### 26 февраля

- Добавили описание подключения key-value хранилищ в статью [Конфигурация](./pages/database/configuration.md#key-value).

#### 19 февраля

- Добавили описание преобразования данных в статью [Request и Response](./pages/framework/request-response.md#converter).
- Описали как обработать элементы коллекции в статье [Коллекции](./pages/orm/collections.md#perebrat-obuekty-kollekcii).

#### 10 февраля

- Добавили новый раздел [Расширенные знания](./pages/advanced/datetime.md).

#### 6 февраля

- Добавили новую статью [Временное хранение](./pages/framework/storage.md).

#### 5 февраля

-  Добавили новую статью [Контрибьюторам: как внести свой вклад в документацию](./CONTRIBUTING.md).

#### 29 января

-  Добавили новый раздел [Информационные блоки](./pages/modules/iblocks/overview.md).
-  Добавили описание новых команд в статье [Консольные команды](./pages/framework/console-commands.md#vstroennye-komandy).
-  Описали рендеринг компонента для AJAX в статье [Контроллеры](./pages/framework/controllers.md#render-component-ajax).
-  Добавили новый раздел Валидация массивов в статью [Валидация](./pages/framework/validation.md#validaciya-massivov).
-  Добавили информацию про мобильные PUSH-уведомления в статью [Двухэтапная авторизация](./pages/security/two-factor-auth.md#mobilnye-push-uvedomleniya)

#### 13 января

-  Добавили новую статью [Аннотации классов](./pages/orm/annotations.md).
-  Полностью обновили статью [Контроллеры](./pages/framework/controllers.md).
-  Описали как подменить ответ через фильтр в статье [Контроллеры](./pages/framework/pre-post-filters.md#podmenit-otvet-cherez-filtr).

### 2025

#### 27 ноября

-  Добавили новый раздел [Основы CMS](./pages/cms-basics/sites.md).

#### 25 ноября

-  Добавили описание типа параметров `CUSTOM` в статью [Компоненты](./pages/framework/components.md#custom-type).
-  Добавили новую статью [Консольные команды](./pages/framework/console-commands.md). Спасибо [bxmaximum](https://github.com/bxmaximum) за [вклад](https://github.com/bitrix-tools/framework-docs/pull/24) в документацию.
-  Полностью обновили статью [Роутинг](./pages/framework/routing.md).
-  Добавили описание режима `Autowire` в статью [Service Locator](./pages/framework/service-locator.md#autowire).
-  Добавили архив с примером компонента в статью [Создание компонента](./pages/get-started/create-component.md#arhiv-s-primerom-komponenta).
-  Добавили архив с примером модуля в статью [Создание модуля](./pages/get-started/create-module.md#ustanovka-i-proverka).

Партнеры и разработчики, которые внесли вклад в развитие нашей документации:

1. [Voral](https://github.com/Voral)
2. [gromdron](https://github.com/gromdron)
3. [bxmaximum](https://github.com/bxmaximum)
4. [el-system](https://github.com/el-system)
5. [artemyaz](https://github.com/artemyaz)
6. [DeLighter1990](https://github.com/DeLighter1990)
7. [ilimurzin](https://github.com/ilimurzin)
8. [Ya11Alfa](https://github.com/Ya11Alfa)
9. [pilezkiy](https://github.com/pilezkiy)
10. [minh244330022](https://github.com/minh244330022)
11. [ExaltedTrou6](https://github.com/ExaltedTrou6)
12. [jabir-sabitov](https://github.com/jabir-sabitov)
