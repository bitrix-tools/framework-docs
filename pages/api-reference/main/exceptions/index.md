---
title: Исключения модуля main
description: 'Классы исключений главного модуля — базовый класс SystemException, исключения аргументов, базы данных, файлов, прав доступа, контейнера, контроллеров, очередей и HTTP-клиента. Для каждого класса указаны родитель, причина и данные, которые он хранит.'
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main` и вложенные пространства имен

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Исключение прерывает операцию, которую код не может продолжить. Например, аргумент не подходит, база данных отклонила запрос или файла нет. Ядро выбрасывает исключения сразу и не возвращает результат.

Объект [Result](../result/index.md) решает другую задачу. Он возвращает ожидаемые ошибки, например ошибки проверки данных, и может хранить несколько ошибок сразу. Одна операция может использовать оба способа. Например, методы записи ORM возвращают ошибки проверки полей в `Result`, а для ошибки базы данных выбрасывают `SqlQueryException`. Подробнее — в статье [Результаты и ошибки](../../../framework/results-and-errors.md).

Перехватывайте те исключения, после которых код знает, что делать. Остальные перехватит обработчик [ExceptionHandler](../diag/exception-handler/index.md). Он покажет посетителю общее сообщение об ошибке, а в режиме `debug` — текст исключения и стек вызовов.

Ядро пишет в журнал ошибок, только если в секции `exception_handling` файла `.settings.php` есть ключ `log`. Подробнее — в статье [Конфигурация ядра](../../../framework/settings.md#exception-handling).

## Базовый класс SystemException {#system-exception}

Класс `Bitrix\Main\SystemException` наследует `\Exception`. От него происходят почти все исключения модуля, поэтому блок `catch (SystemException $exception)` перехватывает ошибки аргументов, базы данных и файлов.

Два исключения из таблиц ниже не наследуют `SystemException`:

- `Bitrix\Main\LoaderException` наследует `\Exception`,
- `Bitrix\Main\Messenger\Internals\Exception\Receiver\UnprocessableMessageException` наследует `\LogicException` через класс `Bitrix\Main\Messenger\Internals\Exception\LogicException`.

Перехватывайте их отдельно или вместе с остальными через `\Exception`.

Часть методов ядра выбрасывает исключения PHP. Блок `catch (SystemException $exception)` их не перехватит. Например, классы `Bitrix\Main\Session\Session` и `Bitrix\Main\Web\Http\Stream` выбрасывают `\RuntimeException`. Класс `Bitrix\Main\Web\HttpHeaders` выбрасывает `\InvalidArgumentException`, если имя или значение заголовка неверное. Список исключений метода — на его странице.

Схема показывает `LoaderException` и ветви `SystemException`, в которых есть вложенные классы:

```text
\Exception
├── LoaderException
└── SystemException
    ├── ArgumentException
    │   ├── ArgumentNullException
    │   ├── ArgumentOutOfRangeException
    │   ├── ArgumentTypeException
    │   ├── ObjectPropertyException
    │   └── Engine\AutoWire\BinderArgumentException
    ├── ObjectNotFoundException
    │   └── DI\Exception\ServiceNotFoundException
    ├── DB\Exception
    │   ├── DB\ConnectionException
    │   └── DB\SqlException
    │       ├── DB\SqlQueryException
    │       │   └── DB\DuplicateEntryException
    │       └── DB\TransactionException
    ├── IO\IoException
    │   ├── IO\InvalidPathException
    │   ├── IO\FileNotFoundException
    │   ├── IO\FileOpenException
    │   ├── IO\FileNotOpenedException
    │   └── IO\FileDeleteException
    ├── Access\Exception\AccessException
    │   ├── Access\Exception\UnknownActionException
    │   ├── Access\Exception\RoleNotFoundException
    │   ├── Access\Exception\RoleSaveException
    │   ├── Access\Exception\RoleRelationSaveException
    │   └── Access\Exception\PermissionSaveException
    ├── Validation\ValidationException
    │   └── Command\Exception\CommandValidationException
    ├── Engine\Response\Render\Exception\RenderException
    │   ├── Engine\Response\Render\Exception\InvalidConfigExtensionException
    │   └── Engine\Response\Render\Exception\NotFoundPathToViewException
    ├── Messenger\Internals\Exception\RuntimeException
    │   ├── Messenger\Internals\Exception\Broker\BrokerWriteException
    │   │   └── Messenger\Internals\Exception\Broker\SendFailedException
    │   ├── Messenger\Internals\Exception\Receiver\NoLoggableException
    │   ├── Messenger\Internals\Exception\Receiver\ProcessingException
    │   ├── Messenger\Internals\Exception\Receiver\RecoverableMessageException
    │   └── Messenger\Internals\Exception\Receiver\UnrecoverableMessageException
    ├── Security\SecurityException
    │   └── Security\OtpException
    └── Web\Http\ClientException
        ├── Web\Http\NetworkException
        └── Web\Http\RequestException
```

Схема и колонка «Родитель» содержат имена без префикса `Bitrix\Main\`. Имена с обратной косой чертой в начале принадлежат классам PHP.

**Пример.** Функция вызывает операцию и перехватывает исключения от частного класса к общему. PHP выбирает первый подходящий блок `catch`, поэтому `SystemException` стоит после своих наследников:

```php
<?php
use Bitrix\Main\ArgumentException;
use Bitrix\Main\Config\Option;
use Bitrix\Main\IO\File;
use Bitrix\Main\Loader;
use Bitrix\Main\LoaderException;
use Bitrix\Main\SystemException;
use Bitrix\Main\Type\Date;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

function demoRun(callable $operation): string
{
    try
    {
        $operation();

        return 'ok';
    }
    catch (ArgumentException $exception)
    {
        return 'argument ' . $exception->getParameter();
    }
    catch (SystemException $exception)
    {
        return (new \ReflectionClass($exception))->getShortName() . ' ' . $exception->getCode();
    }
    catch (LoaderException $exception)
    {
        return 'loader: ' . $exception->getMessage();
    }
}

echo demoRun(fn() => Option::get('', 'units')) . "\n";
echo demoRun(fn() => new Date('not a date')) . "\n";
echo demoRun(fn() => (new File('/upload/demo-units-missing.txt'))->getContents()) . "\n";
echo demoRun(fn() => Loader::requireModule('demo.units')) . "\n";
```

Код выведет:

```text
argument moduleId
ObjectException 500
FileNotFoundException 120
loader: Required module `demo.units` was not found
```

## Общие исключения {#common}

| Исключение | Родитель | Когда возникает |
| --- | --- | --- |
| `Bitrix\Main\SystemException` | `\Exception` | Ошибка, для которой нет отдельного класса. Например, тело запроса — некорректный JSON или контроллер не найден |
| `Bitrix\Main\InvalidOperationException` | `SystemException` | Метод нельзя вызвать в текущем состоянии объекта. Например, код вызвал метод [saveConfiguration](../config/configuration/save-configuration.md) у конфигурации модуля |
| `Bitrix\Main\NotImplementedException` | `SystemException` | Класс не реализует метод. Например, [UserTable](../user-table/index.md) не реализует методы записи. Для записи используйте класс `CUser`. Базовый класс [SqlHelper](../db/sql-helper/index.md) оставляет часть методов наследникам |
| `Bitrix\Main\NotSupportedException` | `SystemException` | Операция не поддерживается. Например, код меняет [ParameterDictionary](../type/parameter-dictionary/index.md), который доступен только для чтения, или в PHP нет расширения для Redis или Memcached |
| `Bitrix\Main\ObjectException` | `SystemException` | Объект нельзя создать. Например, [Date](../type/date/index.md) или [DateTime](../type/date-time/index.md) получили строку, которая не подходит под формат |
| `Bitrix\Main\ObjectNotFoundException` | `SystemException` | Объекта нет. Например, [BFile](../engine/response/b-file/index.md) или [ResizedImage](../engine/response/resized-image/index.md) не нашли файл по идентификатору |
| `Bitrix\Main\LoaderException` | `\Exception` | [Loader](../loader/index.md) получил пустое или некорректное имя модуля. Метод [requireModule](../loader/require-module.md) выбрасывает исключение и для модуля, который не удалось подключить |
| `Bitrix\Main\Config\ConfigurationException` | `SystemException` | Ошибка в настройках. Например, для соединения в [ConnectionPool](../data/connection-pool/index.md) указан несуществующий класс или очередь не описана в `.settings.php` |
| `Bitrix\Main\DecodingException` | `SystemException` | Метод [Base32::decode](../text/base32/decode.md) встретил символ не из алфавита Base32 |

Другие случаи, в которых ядро выбрасывает сам класс `SystemException`:

- в секции `crypto` нет ключа шифрования,
- ORM-класс описан с ошибкой,
- в запросе ORM указано неизвестное поле,
- действие контроллера не найдено.

## Ошибки аргументов {#arguments}

Блок `catch (ArgumentException $exception)` перехватывает все исключения таблицы. Метод `getParameter` обычно возвращает имя аргумента, который не прошел проверку. Если код не передал имя в конструктор `ArgumentException`, метод возвращает пустую строку.

| Исключение | Родитель | Когда возникает |
| --- | --- | --- |
| `Bitrix\Main\ArgumentException` | `SystemException` | Значение аргумента не подходит. Например, метод [Json::decode](../web/json/decode.md) получил некорректный JSON или метод [getList](../orm/data/data-manager/get-list.md) получил неизвестный ключ параметров |
| `Bitrix\Main\ArgumentNullException` | `ArgumentException` | Обязательный аргумент пустой. Например, метод [Option::get](../config/option/get.md) получил пустое имя модуля |
| `Bitrix\Main\ArgumentOutOfRangeException` | `ArgumentException` | Значение вне допустимого набора или диапазона. Например, [HmacAlgorithm](../security/sign/hmac-algorithm/index.md) получил неизвестный алгоритм хеширования |
| `Bitrix\Main\ArgumentTypeException` | `ArgumentException` | Тип значения не подходит. Например, [Signer](../security/sign/signer/index.md) получил для подписи не строку |
| `Bitrix\Main\ObjectPropertyException` | `ArgumentException` | Свойство объекта не задано. Ядро выбрасывает исключение только в методе [getCount](../db/result/get-count.md) результата запроса, если код не задал общее количество записей |

Исключение `BinderArgumentException` тоже наследует `ArgumentException`. Его описание — в разделе [Контроллеры, команды и маршруты](#controllers).

Конструкторы и дополнительные методы — в разделе [Исключения аргументов](#argument-constructors).

## База данных и хранилища {#database}

Чтобы перехватить любую ошибку соединения, запроса или транзакции, используйте класс `Bitrix\Main\DB\Exception`. Метод `getDatabaseMessage` возвращает сообщение СУБД.

| Исключение | Родитель | Когда возникает |
| --- | --- | --- |
| `Bitrix\Main\DB\Exception` | `SystemException` | Базовый класс ошибок базы данных. Ядро не выбрасывает его напрямую |
| `Bitrix\Main\DB\ConnectionException` | `DB\Exception` | Подключиться к базе данных не удалось |
| `Bitrix\Main\DB\SqlException` | `DB\Exception` | Базовый класс ошибок запроса и транзакции. Ядро не выбрасывает его напрямую. Метод [executeSqlBatch](../db/connection/execute-sql-batch.md) перехватывает этот класс, чтобы собрать ошибки пакета |
| `Bitrix\Main\DB\SqlQueryException` | `DB\SqlException` | База данных вернула ошибку при выполнении запроса |
| `Bitrix\Main\DB\DuplicateEntryException` | `DB\SqlQueryException` | Запрос нарушил уникальность ключа. Соединение MySQL выбирает этот класс для кода ошибки `1062`, соединение PostgreSQL — для кода `23505` |
| `Bitrix\Main\DB\TransactionException` | `DB\SqlException` | Код завершает транзакцию, которую не начал. В MySQL исключение возникает и при откате вложенной транзакции |
| `Bitrix\Main\ORM\Exception\CollectionFilterException` | `SystemException` | Код вызвал метод [Collection::filter](../orm/objectify/collection/filter.md) у коллекции с несохраненными изменениями |
| `Bitrix\Main\Repository\Exception\PersistenceException` | `SystemException` | Репозиторий не сохранил или не удалил объект. Модуль `main` не выбрасывает это исключение. Используйте его в классах-репозиториях своего модуля |
| `Bitrix\Main\Data\Storage\Exception\StorageException` | `SystemException` | Хранилище [ConnectionBasedPersistentStorage](../data/storage/connection-based-persistent-storage/index.md) не записало или не удалило значение |
| `Bitrix\Main\Data\Storage\Exception\InvalidTtlException` | `SystemException` | Код передал в метод [set](../data/storage/connection-based-persistent-storage/set.md) хранилища `ConnectionBasedPersistentStorage` время жизни `null`, ноль, отрицательное число или отрицательный интервал |

Примеры обработки — в статьях [Выполнение запросов](../../../database/query-execution.md#query-errors) и [Транзакции](../../../database/transactions.md). Конструкторы и дополнительные методы — в разделе [Исключения базы данных](#database-constructors).

## Файлы и каталоги {#files}

Чтобы перехватить любую ошибку файловой системы, используйте класс `Bitrix\Main\IO\IoException`. Метод `getPath` всех исключений таблицы возвращает путь, с которым возникла ошибка. Конструкторы — в разделе [Исключения файлов](#io-constructors).

| Исключение | Родитель | Когда возникает |
| --- | --- | --- |
| `Bitrix\Main\IO\IoException` | `SystemException` | Базовый класс ошибок файловой системы. Ядро не выбрасывает его напрямую |
| `Bitrix\Main\IO\InvalidPathException` | `IO\IoException` | Путь пустой, содержит нулевой байт или через `..` поднимается выше начала пути |
| `Bitrix\Main\IO\FileNotFoundException` | `IO\IoException` | Файла или каталога нет, а метод читает его содержимое или свойства |
| `Bitrix\Main\IO\FileOpenException` | `IO\IoException` | Метод [File::open](../io/file/open.md) не открыл файл |
| `Bitrix\Main\IO\FileNotOpenedException` | `IO\IoException` | Код вызвал метод [close](../io/file/close.md) или [seek](../io/file/seek.md) до открытия файла |
| `Bitrix\Main\IO\FileDeleteException` | `IO\IoException` | Объект [Directory](../io/directory/index.md) не удалил каталог или файл в нем. Метод `delete` класса [File](../io/file/index.md) не выбрасывает это исключение |

## Права доступа {#access}

Исключение `AccessDeniedException` означает, что у пользователя нет прав. Остальные исключения возникают при ошибках с ролями, действиями и фильтрами доступа.

| Исключение | Родитель | Когда возникает |
| --- | --- | --- |
| `Bitrix\Main\AccessDeniedException` | `SystemException` | У пользователя нет прав на операцию. Например, ядро выбрасывает исключение при загрузке файла без авторизации. В коде приложения выбрасывайте его, когда проверка прав не прошла |
| `Bitrix\Main\Access\Exception\AccessException` | `SystemException` | Базовый класс ошибок подсистемы доступа. Ядро не выбрасывает его напрямую |
| `Bitrix\Main\Access\Exception\UnknownActionException` | `Access\Exception\AccessException` | Метод [BaseAccessController::check](../access/base-access-controller/check.md) не нашел правило для действия |
| `Bitrix\Main\Access\Exception\RoleNotFoundException` | `Access\Exception\AccessException` | Класс [RoleUtil](../access/role/role-util/index.md) не нашел роль. То же исключение возникает, если не удалось сохранить название роли или список прав не прошел проверку |
| `Bitrix\Main\Access\Exception\RoleSaveException` | `Access\Exception\AccessException` | Метод [RoleUtil::createRole](../access/role/role-util/create-role.md) не создал роль |
| `Bitrix\Main\Access\Exception\RoleRelationSaveException` | `Access\Exception\AccessException` | Метод [RoleUtil::updateRoleRelations](../access/role/role-util/update-role-relations.md) получил некорректный код доступа или не записал привязки роли |
| `Bitrix\Main\Access\Exception\PermissionSaveException` | `Access\Exception\AccessException` | Метод [RoleUtil::updatePermissions](../access/role/role-util/update-permissions.md) не записал права роли |
| `Bitrix\Main\Access\Filter\UnknownEntityException` | `SystemException` | Фильтр доступа получил объект выборки, для которого не строит условия. Модуль `main` не выбрасывает это исключение. Оно предназначено для классов с интерфейсом [AccessFilter](../access/filter/access-filter/index.md) |
| `Bitrix\Main\UI\AccessRights\Exception\UnknownEntityTypeException` | `SystemException` | Метод [DataProvider::getEntity](../ui/access-rights/data-provider/get-entity.md) получил неизвестный тип. Для группы соцсети исключение возникает и тогда, когда модуль `socialnetwork` не удалось подключить |

## Контейнер сервисов {#container}

Сервис-локатор [ServiceLocator](../di/service-locator/index.md) выбрасывает исключения таблицы. Классы исключений реализуют интерфейсы стандарта PSR-11. Для `ServiceNotFoundException` это `Psr\Container\NotFoundExceptionInterface`, для двух других классов — `Psr\Container\ContainerExceptionInterface`.

| Исключение | Родитель | Когда возникает |
| --- | --- | --- |
| `Bitrix\Main\DI\Exception\ServiceNotFoundException` | `ObjectNotFoundException` | Нет ни сервиса с таким кодом, ни класса с таким именем |
| `Bitrix\Main\DI\Exception\CircularDependencyException` | `SystemException` | Классы зависят друг от друга по кругу. Сообщение содержит цепочку классов |
| `Bitrix\Main\DI\Exception\RegistrationException` | `SystemException` | В описании сервиса нет ни `className`, ни `constructor` |

Исключение `ServiceNotFoundException` возникает и когда сервис-локатор не может подобрать аргументы конструктора. Например, у аргумента нет типа или конструктор не публичный.

## Контроллеры, команды и маршруты {#controllers}

| Исключение | Родитель | Когда возникает |
| --- | --- | --- |
| `Bitrix\Main\Engine\AutoWire\BinderArgumentException` | `ArgumentException` | Значение для аргумента действия не найдено, не подходит по типу или не прошло проверку атрибутами валидации. Все причины — в разделе [Исключения подбора](../engine/auto-wire/binder/index.md#binding-exceptions) |
| `Bitrix\Main\Engine\Exception\ActionConfigurationException` | `SystemException` | Действия контроллера настроены неверно. Например, метод [configureActions](../engine/controller/configure-actions.md) вернул фильтр не из наследников [Base](../engine/action-filter/base/index.md) или ключ `filters` вместе с `prefilters` |
| `Bitrix\Main\Validation\ValidationException` | `SystemException` | Данные не прошли проверку. Модуль `main` выбрасывает только наследника `CommandValidationException`. В коде приложения выбрасывайте `ValidationException` из действия, чтобы контроллер вернул все ошибки проверки |
| `Bitrix\Main\Command\Exception\CommandValidationException` | `Validation\ValidationException` | Метод [AbstractCommand::run](../command/abstract-command/run.md) не выполнил команду, потому что ее данные не прошли проверку |
| `Bitrix\Main\Command\Exception\CommandException` | `SystemException` | Действие команды выбросило исключение. Метод `getPrevious` возвращает исходное исключение |
| `Bitrix\Main\Routing\Exceptions\ParameterNotFoundException` | `SystemException` | Метод [Router::route](../routing/router/route.md) строит адрес, но код не передал параметр маршрута, у которого нет значения по умолчанию |

Конструкторы исключений проверки и команд — в разделе [Исключения проверки, команд и репозиториев](#errors-constructors).

### Что контроллер возвращает клиенту {#controller-response}

[Контроллер](../engine/controller/index.md) перехватывает исключения действия и превращает их в ошибки ответа. Текст ошибки зависит от класса исключения.

| Исключение | Ошибка в ответе |
| --- | --- |
| `BinderArgumentException`, если метод `getErrors` возвращает ошибки | Ошибки из `getErrors` |
| `ValidationException`, если метод `getValidationErrors` возвращает ошибки | Ошибки из `getValidationErrors` |
| `ArgumentNullException` | Сообщение исключения и код `MAIN_CONTROLLER_22001` |
| `ArgumentException` и другие его наследники, в том числе `BinderArgumentException` без ошибок, и `ValidationException` без ошибок | Сообщение и код исключения |
| Остальные исключения и ошибки PHP `\Error` | Текст `Internal server error.` и код исключения |

{% note warning "" %}

Если в секции [exception_handling](../../../framework/settings.md#exception-handling) файла `.settings.php` включен режим `debug`, клиент получает сообщение любого исключения и его стек вызовов. Не включайте режим отладки на рабочем сайте.

{% endnote %}

Клиент видит сообщение `ArgumentException` и его наследников, даже если исключение выбросило ядро, а не код приложения. Не добавляйте в такие сообщения внутренние данные. Чтобы скрыть текст такого исключения, перехватите его в действии и добавьте другую ошибку — объект [Error](../error/index.md) — методом `addError` контроллера.

## Представления контроллера {#render}

Исключения возникают, когда действие контроллера возвращает страницу методом `renderView` или `renderExtension`. Подробнее — в статье [Контроллеры](../../../framework/controllers.md#rendering).

| Исключение | Родитель | Когда возникает |
| --- | --- | --- |
| `Bitrix\Main\Engine\View\Exception\InvalidPathOnViewException` | `SystemException` | Файла представления нет в каталоге `views` модуля. Исключение возникает для пути без косой черты в начале |
| `Bitrix\Main\Engine\View\Exception\FileNotExistsException` | `SystemException` | Файла представления нет по пути от корня сайта |
| `Bitrix\Main\Engine\View\Exception\PathOutsideDocumentRootException` | `SystemException` | Файл представления лежит за пределами корня сайта |
| `Bitrix\Main\Engine\Response\Render\Exception\RenderException` | `SystemException` | Абстрактный базовый класс исключений `InvalidConfigExtensionException` и `NotFoundPathToViewException` |
| `Bitrix\Main\Engine\Response\Render\Exception\InvalidConfigExtensionException` | `Engine\Response\Render\Exception\RenderException` | В `config.php` JS-расширения нет ключа `controllerEntrypoint` или его значение — не строка |
| `Bitrix\Main\Engine\Response\Render\Exception\NotFoundPathToViewException` | `Engine\Response\Render\Exception\RenderException` | Файла представления нет по пути от корня сайта. Модуль `main` не выбрасывает это исключение. Метод `renderView` выбрасывает другие исключения таблицы |

## Очереди сообщений {#messenger}

Выбрасывайте исключения таблицы из метода `process` обработчика — наследника `Bitrix\Main\Messenger\Receiver\AbstractReceiver`. Не выбрасывайте только `ProcessingException`, его создает ядро. По классу исключения ядро определяет, что делать с сообщением. Правила повтора — в статье [Очереди сообщений](../../../framework/messenger.md).

| Исключение | Родитель | Когда возникает |
| --- | --- | --- |
| `Bitrix\Main\Messenger\Internals\Exception\Receiver\UnprocessableMessageException` | `Messenger\Internals\Exception\LogicException` | Обработчик получил сообщение не своего класса. Ядро возвращает сообщение в очередь по правилам `retry_strategy` и пишет исключение в журнал ошибок |
| `Bitrix\Main\Messenger\Internals\Exception\Receiver\UnrecoverableMessageException` | `Messenger\Internals\Exception\RuntimeException` | Обработка не удалась, и повтор бесполезен. Ядро удаляет сообщение из очереди |
| `Bitrix\Main\Messenger\Internals\Exception\Receiver\RecoverableMessageException` | `Messenger\Internals\Exception\RuntimeException` | Обработка не удалась, но ее нужно повторить. Ядро возвращает сообщение в очередь и не уменьшает число оставшихся попыток |
| `Bitrix\Main\Messenger\Internals\Exception\Receiver\NoLoggableException` | `Messenger\Internals\Exception\RuntimeException` | Обработка не удалась, но ошибка ожидаемая. Ядро возвращает сообщение в очередь по правилам `retry_strategy` и не пишет исключение в журнал ошибок |
| `Bitrix\Main\Messenger\Internals\Exception\Receiver\ProcessingException` | `Messenger\Internals\Exception\RuntimeException` | Обработчик выбросил другое исключение. Ядро возвращает сообщение в очередь по правилам `retry_strategy`, создает `ProcessingException` и пишет его в журнал ошибок |

В текст `ProcessingException` ядро добавляет класс и идентификатор сообщения. Ядро не выбрасывает исключение дальше, поэтому перехватывать его не нужно.

При отправке сообщения ядро выбрасывает `Bitrix\Main\Messenger\Internals\Exception\Broker\SendFailedException`, если брокер не сохранил сообщение. Класс происходит от `SystemException`, поэтому блок `catch (SystemException $exception)` перехватывает это исключение. Метод `getPrevious` возвращает исходную ошибку сохранения.

Конструкторы и дополнительные методы — в разделе [Исключения очередей](#messenger-constructors).

## Шифрование и подпись {#security}

| Исключение | Родитель | Когда возникает |
| --- | --- | --- |
| `Bitrix\Main\Security\SecurityException` | `SystemException` | Класс [Cipher](../security/cipher/index.md) не может зашифровать или расшифровать данные. Например, ключ неверный, данные повреждены или алгоритм неизвестен |
| `Bitrix\Main\Security\OtpException` | `Security\SecurityException` | Метод [getSyncParameters](../security/mfa/otp-algorithm/get-sync-parameters.md) не синхронизировал ключ с двумя одноразовыми паролями |
| `Bitrix\Main\Security\Sign\BadSignatureException` | `SystemException` | [Signer](../security/sign/signer/index.md) или [TimeSigner](../security/sign/time-signer/index.md) проверили строку, и подпись не совпала, истекла или имеет неверный формат. Исключение возникает и для соли, которая не подходит под формат — от 3 до 50 латинских букв, цифр и символов `_`, `.`, `-` |

## HTTP-клиент {#http}

Метод [sendRequest](../web/http-client/send-request.md) класса [HttpClient](../web/http-client/index.md) выбрасывает `RequestException` и `NetworkException`.

Метод [sendAsyncRequest](../web/http-client/send-async-request.md) выбрасывает `RequestException`, если адрес не подходит. Об ошибке сети асинхронного запроса сообщает метод [wait](../web/http/promise/wait.md) объекта `Promise` — он выбрасывает `NetworkException`.

Методы [get](../web/http-client/get.md), [post](../web/http-client/post.md) и [query](../web/http-client/query.md) сами перехватывают исключения. Чтобы получить ошибки после них, вызовите метод [getError](../web/http-client/get-error.md).

Ответ сервера с кодом 404 или 500 — не исключение. Проверяйте код ответа отдельно. После `sendRequest` его возвращает метод [getStatusCode](../web/http/response/get-status-code.md) объекта ответа, после `get`, `post` и `query` — метод [getStatus](../web/http-client/get-status.md) клиента.

| Исключение | Родитель | Когда возникает |
| --- | --- | --- |
| `Bitrix\Main\Web\Http\ClientException` | `SystemException` | Базовый класс ошибок клиента. Реализует интерфейс `Psr\Http\Client\ClientExceptionInterface`. Ядро не выбрасывает его напрямую |
| `Bitrix\Main\Web\Http\NetworkException` | `Web\Http\ClientException` | Клиент не выполнил запрос из-за ошибки сети. Например, нет соединения, истекло время ожидания, ответ пустой или больше допустимого размера |
| `Bitrix\Main\Web\Http\RequestException` | `Web\Http\ClientException` | Клиент не отправил запрос, потому что адрес не подходит. Например, схема не `http` и не `https`, нет имени хоста или адрес приватный, а клиент запрещает такие адреса |
| `Bitrix\Main\Web\Http\Curl\SkipBodyException` | `SystemException` | Функция, которую код передал в метод [shouldFetchBody](../web/http-client/should-fetch-body.md), вернула `false`. Клиент перехватывает исключение сам и возвращает ответ без тела |

Конструктор и метод `getRequest` — в разделе [Исключения HTTP-клиента](#http-constructors).

## DOM и почта {#other}

| Исключение | Родитель | Когда возникает |
| --- | --- | --- |
| `Bitrix\Main\Web\DOM\DomException` | `SystemException` | Операция с узлом [Node](../web/dom/node/index.md) невозможна. Например, узел создан в другом документе, узла нет среди дочерних или метод не реализован |
| `Bitrix\Main\Mail\StopException` | `SystemException` | Шаблон письма вызвал метод [EventMessageThemeCompiler::stop](../mail/event-message-theme-compiler/stop.md). Ядро перехватывает исключение и не отправляет письмо |

## Конструкторы и дополнительные методы {#constructors}

Порядок аргументов в конструкторах разный. Второй аргумент `SystemException` — код, а второй аргумент `NotSupportedException` — предыдущее исключение. Если вместо предыдущего исключения передать число, PHP выбросит `\TypeError`. Передавайте предыдущее исключение именованным аргументом `previous`:

```php
throw new SystemException('Import failed', previous: $exception);
```

Если сигнатура не объявляет тип, таблица показывает тип, который ожидает код класса.

{% include [Сноска об обязательных параметрах](../../_includes/required.md) %}

### SystemException {#system-exception-constructor}

Сигнатура конструктора `Bitrix\Main\SystemException`:

```php
public function __construct(
    $message = "",
    $code = 0,
    $file = "",
    $line = 0,
    ?\Throwable $previous = null
)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| message | `string` | Текст ошибки |
| code | `int` | Код ошибки |
| file | `string` | Файл, который возвращает метод `getFile`. Конструктор меняет файл, только если заданы и `file`, и `line` |
| line | `int` | Строка, которую возвращает метод `getLine`. Конструктор меняет строку, только если заданы и `file`, и `line` |
| previous | `?\Throwable` | Предыдущее исключение |

Эти исключения не объявляют свой конструктор и принимают аргументы родителя:

- наследники `SystemException` — `AccessException`, `RegistrationException`, `CircularDependencyException`, `StorageException`, `InvalidTtlException`, `DecodingException`, `ActionConfigurationException`, `RenderException`, `ParameterNotFoundException`, `UnknownEntityTypeException` и `SkipBodyException`,
- наследники `AccessException` — `PermissionSaveException`, `RoleNotFoundException`, `RoleRelationSaveException` и `RoleSaveException`,
- наследник `ObjectNotFoundException` — `ServiceNotFoundException`,
- наследник `SqlQueryException` — `DuplicateEntryException`,
- наследник `SecurityException` — `OtpException`,
- наследники базового класса очередей `RuntimeException` — `UnrecoverableMessageException` и `NoLoggableException`,
- наследники `ClientException` — `NetworkException` и `RequestException`.

Исключение `CollectionFilterException` принимает те же пять аргументов, что и `SystemException`, но задает сообщение по умолчанию — `Cannot filter collection because it contains unsaved changes.`.

### Исключения с постоянным кодом {#codes}

Класс каждого из этих исключений сам задает код. Конструктор принимает только сообщение и предыдущее исключение:

```php
public function __construct($message = "", ?\Throwable $previous = null)
```

| Исключение | Код |
| --- | --- |
| `NotImplementedException` | `140` |
| `BadSignatureException` | `140` |
| `NotSupportedException` | `150` |
| `InvalidOperationException` | `160` |
| `ConfigurationException` | `180` |
| `AccessDeniedException` | `403`. Пустое сообщение класс заменяет на `Access denied.` |
| `ObjectException` | `500` |
| `ObjectNotFoundException` | `510` |

Постоянный код есть и у классов с другими конструкторами. У `ArgumentException` и наследников код `100`, у `IoException` и наследников — `120`, у `DB\Exception` и наследников — `400`. Различайте исключения по классу, а не по коду. Коды повторяются, например `140` задают и `NotImplementedException`, и `BadSignatureException`.

### Исключения с сообщением и кодом {#message-code}

Исключения `LoaderException`, `SecurityException`, `StopException` и `DomException` принимают сообщение, код и предыдущее исключение:

```php
public function __construct($message = "", $code = 0, ?\Throwable $previous = null)
```

У `LoaderException` тип третьего аргумента — `?\Exception`, поэтому объект `\Error` передать нельзя.

Код `DomException` зависит от ошибки. Если узла нет, ядро передает константу `DomException::NOT_FOUND_ERR` (`8`). Если узел создан в другом документе — `DomException::WRONG_DOCUMENT_ERR` (`4`). Для остальных ошибок DOM код равен `0`.

### Исключения аргументов {#argument-constructors}

Сигнатуры конструкторов `ArgumentException` и его наследников:

```php
// ArgumentException
public function __construct($message = "", $parameter = "", ?\Throwable $previous = null)

// ArgumentNullException
public function __construct($parameter, ?\Throwable $previous = null)

// ArgumentOutOfRangeException
public function __construct($parameter, $lowerLimit = null, $upperLimit = null, ?\Throwable $previous = null)

// ArgumentTypeException
public function __construct($parameter, $requiredType = "", ?\Throwable $previous = null)

// ObjectPropertyException
public function __construct($parameter = "", ?\Throwable $previous = null)

// BinderArgumentException
public function __construct($message = "", $parameter = "", array $addedErrorsFromClosure = [], ?\Throwable $previous = null)
```

Только `ArgumentException` и `BinderArgumentException` принимают текст сообщения. Остальные классы получают первым аргументом имя аргумента или свойства и составляют сообщение сами.

| Параметр | Тип | Описание |
| --- | --- | --- |
| message | `string` | Текст ошибки |
| parameter | `string` | Имя аргумента или свойства. Обязателен для `ArgumentNullException`, `ArgumentOutOfRangeException` и `ArgumentTypeException` |
| lowerLimit | `mixed` | Нижняя граница или массив допустимых значений |
| upperLimit | `mixed` | Верхняя граница. Если `lowerLimit` — массив, граница не попадает в сообщение |
| requiredType | `string` | Ожидаемый тип |
| addedErrorsFromClosure | `Error[]` | Ошибки [Error](../error/index.md), которые добавила функция-конструктор правила автоподстановки |
| previous | `?\Throwable` | Предыдущее исключение |

Дополнительные методы:

| Метод | Класс | Что возвращает |
| --- | --- | --- |
| `getParameter()` | `ArgumentException` и наследники | Значение `parameter`. У `BinderArgumentException`, которое выбросил [Binder](../engine/auto-wire/binder/index.md), это может быть объект `\ReflectionParameter`, а не строка |
| `getLowerLimitType()` | `ArgumentOutOfRangeException` | Значение `lowerLimit` — саму границу или массив, а не тип |
| `getUpperType()` | `ArgumentOutOfRangeException` | Значение `upperLimit` |
| `getRequiredType()` | `ArgumentTypeException` | Ожидаемый тип |
| `getErrors(): array` | `BinderArgumentException` | Массив объектов `Error` |

### Исключения базы данных {#database-constructors}

Сигнатуры конструкторов `DB\Exception` и его наследников:

```php
// DB\Exception, DB\ConnectionException, DB\SqlException
public function __construct($message = "", $databaseMessage = "", ?\Throwable $previous = null)

// DB\SqlQueryException, DB\DuplicateEntryException
public function __construct($message = "", $databaseMessage = "", $query = "", ?\Throwable $previous = null)

// DB\TransactionException
public function __construct($message = '', ?\Throwable $previous = null)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| message | `string` | Текст ошибки. Метод `getMessage` возвращает этот текст и сообщение СУБД через двоеточие |
| databaseMessage | `string` | Сообщение СУБД |
| query | `string` | Текст SQL-запроса |
| previous | `?\Throwable` | Предыдущее исключение |

Дополнительные методы:

| Метод | Класс | Что возвращает |
| --- | --- | --- |
| `getDatabaseMessage()` | `DB\Exception` и наследники | Сообщение СУБД. У `TransactionException` — пустую строку |
| `getQuery()` | `SqlQueryException` и `DuplicateEntryException` | Текст SQL-запроса |

Не показывайте посетителю текст запроса и сообщение СУБД. В них бывают имена таблиц и данные пользователей. Запишите исключение в журнал методом [writeToLog](../diag/exception-handler/write-to-log.md).

### Исключения файлов {#io-constructors}

Сигнатуры конструкторов `IO\IoException` и его наследников:

```php
// IO\IoException
public function __construct($message = "", $path = "", ?\Throwable $previous = null)

// IO\InvalidPathException, IO\FileNotFoundException, IO\FileOpenException, IO\FileNotOpenedException, IO\FileDeleteException
public function __construct($path, ?\Throwable $previous = null)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| message | `string` | Текст ошибки. Его принимает только `IoException`, у наследников текст постоянный |
| path | `string` | Путь, с которым возникла ошибка. Обязателен для наследников `IoException` |
| previous | `?\Throwable` | Предыдущее исключение |

В тексте сообщения наследников `IoException` пути нет. Получите путь методом `getPath()` и добавьте его в журнал.

### Исключения проверки, команд и репозиториев {#errors-constructors}

Сигнатуры конструкторов исключений проверки, команд и репозиториев:

```php
// Validation\ValidationException
public function __construct(
    private readonly array $validationErrors,
    string $message = 'Data has validation errors',
    ?Throwable $previous = null
)

// Command\Exception\CommandValidationException
public function __construct(
    array $validationErrors,
    string $message = 'Command has validation errors',
    ?Throwable $previous = null
)

// Repository\Exception\PersistenceException
public function __construct(string $message = '', ?\Throwable $previous = null, private readonly array $errors = [])

// Command\Exception\CommandException
public function __construct(
    public readonly CommandInterface $command,
    $message = '',
    ?\Throwable $previous = null
)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| validationErrors\* | `Error[]` | Ошибки проверки |
| errors | `Error[]` | Ошибки сохранения или удаления |
| command\* | [`Bitrix\Main\Command\CommandInterface`](../command/command-interface/index.md) | Команда, которая не выполнилась. Она доступна в публичном свойстве `command` |
| message | `string` | Текст ошибки |
| previous | `?\Throwable` | Предыдущее исключение |

Метод `getValidationErrors(): array` классов `ValidationException` и `CommandValidationException` возвращает ошибки проверки. Метод `getErrors(): array` класса `PersistenceException` возвращает ошибки сохранения или удаления.

### Исключения очередей {#messenger-constructors}

Сигнатуры конструкторов исключений очередей:

```php
// UnprocessableMessageException
public function __construct(
    MessageInterface $messengerMessage,
    string $message = '',
    int $code = 0,
    ?\Throwable $previous = null
)

// UnrecoverableMessageException, NoLoggableException
public function __construct($message = '', $code = 0, ?\Throwable $previous = null)

// RecoverableMessageException
public function __construct(
    string $message = '',
    int $code = 0,
    ?\Throwable $previous = null,
    private readonly ?int $retryDelay = null,
)

// ProcessingException
public function __construct(MessageBox $messageBox, \Throwable $previous)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| messengerMessage\* | `Bitrix\Main\Messenger\Entity\MessageInterface` | Сообщение, которое не подходит обработчику |
| messageBox\* | `Bitrix\Main\Messenger\Entity\MessageBox` | Сообщение вместе с данными очереди |
| message | `string` | Текст ошибки |
| code | `int` | Код ошибки |
| retryDelay | `?int` | Задержка перед повтором в секундах. Для `null` и нуля ядро берет задержку из `retry_strategy`. Передавайте задержку именованным аргументом |
| previous | `?\Throwable` | Предыдущее исключение. Для `ProcessingException` аргумент обязательный |

Дополнительные методы:

| Метод | Класс | Что возвращает |
| --- | --- | --- |
| `getMessengerMessage(): MessageInterface` | `UnprocessableMessageException` | Сообщение очереди |
| `getRetryDelay(): ?int` | `RecoverableMessageException` | Задержку перед повтором |
| `getMessageBox(): MessageBox` | `ProcessingException` | Сообщение вместе с данными очереди |

### Исключения HTTP-клиента {#http-constructors}

`ClientException` и его наследники принимают одни и те же аргументы:

```php
// Web\Http\ClientException, Web\Http\NetworkException, Web\Http\RequestException
public function __construct(RequestInterface $request, $message = '')
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| request\* | `Psr\Http\Message\RequestInterface` | Запрос, который клиент не выполнил |
| message | `string` | Текст ошибки |

Метод `getRequest(): RequestInterface` возвращает запрос. Конструктор не принимает предыдущее исключение.

### Исключения с готовым сообщением {#fixed-message}

Эти исключения составляют сообщение из своих аргументов. Все аргументы обязательные, код равен `0`.

| Исключение | Аргументы | Сообщение |
| --- | --- | --- |
| `UnknownActionException` | `string $actionName` | `Unknown action <действие>` |
| `UnknownEntityException` | `string $entity`, `AccessFilter $accessFilter` | `Unknown entity '<объект>' for access filter '<класс фильтра>'` |
| `InvalidPathOnViewException` | `string $path` | `Invalid path to view file: <путь>` |
| `FileNotExistsException` | `string $path` | ``File `<путь>` not exists`` |
| `PathOutsideDocumentRootException` | `string $path` | ``Path `<путь>` is outside the document root`` |
| `InvalidConfigExtensionException` | `string $extension`, `string $reason` | ``Invalid config format for extension `<расширение>`: <причина>`` |
| `NotFoundPathToViewException` | `string $pathOnDocumentRoot` | ``Path to view `<путь>` not found on document root.`` |

## Прочитать данные исключения {#read-data}

**Пример.** Код читает данные двух исключений. Первое исключение он создает сам. Второе выбрасывает ядро, потому что таблицы из запроса нет в базе данных:

```php
<?php
use Bitrix\Main\Application;
use Bitrix\Main\ArgumentOutOfRangeException;
use Bitrix\Main\DB\SqlQueryException;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

try
{
    throw new ArgumentOutOfRangeException('weight', 1, 1000);
}
catch (ArgumentOutOfRangeException $exception)
{
    echo $exception->getParameter() . ': '
        . $exception->getLowerLimitType() . '-' . $exception->getUpperType() . "\n";
}

try
{
    Application::getConnection()->query('SELECT ID FROM demo_units_missing');
}
catch (SqlQueryException $exception)
{
    echo $exception->getCode() . "\n";
    echo strtok($exception->getDatabaseMessage(), ' ') . "\n";
    echo $exception->getQuery() . "\n";
}
```

Код выведет:

```text
weight: 1-1000
400
(1146)
SELECT ID FROM demo_units_missing
```

Код выводит только первое слово сообщения СУБД. В MySQL это код ошибки, для отсутствующей таблицы — `1146`.

## Объявить свое исключение {#custom}

Наследуйте исключение модуля от `SystemException` или от подходящего по смыслу класса, например `ObjectNotFoundException`. Тогда код, который перехватывает родителя, обработает и ваше исключение.

**Пример.** Исключение `DemoUnitNotFoundException` хранит код единицы измерения. Репозиторий выбрасывает его, а вызывающий код перехватывает родительский класс `ObjectNotFoundException`:

```php
<?php
use Bitrix\Main\ObjectNotFoundException;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

class DemoUnitNotFoundException extends ObjectNotFoundException
{
    public function __construct(
        private readonly string $unitCode,
        ?\Throwable $previous = null
    )
    {
        parent::__construct("Unit '{$unitCode}' not found", $previous);
    }

    public function getUnitCode(): string
    {
        return $this->unitCode;
    }
}

class DemoUnitRepository
{
    private array $units = ['kg' => 1000];

    public function getWeight(string $code): int
    {
        return $this->units[$code] ?? throw new DemoUnitNotFoundException($code);
    }
}

$repository = new DemoUnitRepository();
echo $repository->getWeight('kg') . "\n";

try
{
    $repository->getWeight('lb');
}
catch (ObjectNotFoundException $exception)
{
    echo $exception->getMessage() . "\n";
    echo $exception->getCode() . "\n";

    if ($exception instanceof DemoUnitNotFoundException)
    {
        echo $exception->getUnitCode() . "\n";
    }
}
```

Код выведет:

```text
1000
Unit 'lb' not found
510
lb
```

## Смотрите также

- [Result](../result/index.md)
- [Error](../error/index.md)
- [ExceptionHandler](../diag/exception-handler/index.md)
- [Результаты и ошибки](../../../framework/results-and-errors.md)
- [Как найти причину ошибки](../../../framework/script-error.md)
