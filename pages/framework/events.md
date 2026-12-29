---
title: События
description: 'События в Bitrix Framework: отправка, классы событий и обработчиков, команды make:event и make:eventhandler, EventResult, регистрация через EventManager и init.php, старые события.'
---

Событие — это действие или изменение состояния системы, например, нажатие кнопки пользователем или завершение загрузки данных. События уведомляют части приложения об изменениях, что позволяет системе реагировать на них.

## Базовое использование

Чтобы создать и отправить событие, используйте класс [`Bitrix\Main\Event`](../api-reference/main/event/index.md) и его метод `send`.

Пример отправки события:

```php
$event = new \Bitrix\Main\Event('my.helpdesk', 'TicketClosed');
$event->send();
```

Пример обработчика для этого события:

```php
class TicketClosedEventHandler
{
    public static function handle(\Bitrix\Main\Event $event)
    {
        // Код для обработки события
    }
}
```

Если нужно передать дополнительные параметры, укажите их третьим аргументом:

```php
$event = new \Bitrix\Main\Event('my.helpdesk', 'TicketClosed', [
    'ticketId' => 123,
    'closeReason' => '...',
]);
$event->send();
```

Чтобы обработчик получил данные, используйте методы `getParameter` и `getParameters`:

```php
class TicketClosedEventHandler
{
    public static function handle(\Bitrix\Main\Event $event)
    {
        // Получить один параметр
        $ticketId = $event->getParameter('ticketId');
        // Получить все параметры
        $params = $event->getParameters();
        $ticketId = $params['ticketId'];

        // Обработка события
    }
}
```

## Консольные команды

Bitrix Framework предоставляет CLI-команды для удобной работы с событиями. Команды доступны с версии 25.900.0 главного модуля. Запускайте их из папки `/bitrix/` в корне сайта, где лежит файл `bitrix.php`. Для работы нужны зависимости Composer, их установка описана в статье [Консольные команды](./console-commands.md).

### Создание события

Чтобы создать событие, используйте команду `make:event`.

Пример создания события:

```bash prompt="$"
$ cd /path/to/document_root/bitrix
$ php bitrix.php make:event TicketClosed -m my.helpdesk --no-interaction
```

Эта команда создаст файл `/local/modules/my.helpdesk/lib/Public/Event/TicketClosedEvent.php` с заготовкой класса. В конструкторе заготовки одно свойство `$param1`. Замените его свойствами своего события.

**Пример.** Класс события после замены свойств:

```php
namespace My\Helpdesk\Public\Event;

use Bitrix\Main\Event;

final class TicketClosedEvent extends Event
{
    public function __construct(
        public readonly int $ticketId,
        public readonly ?string $closeReason,
    )
    {
        parent::__construct(
            'my.helpdesk',
            'TicketClosed',
        );
    }
}
```

Теперь для отправки события можно использовать созданный класс, а не базовый:

```php
use My\Helpdesk\Public\Event\TicketClosedEvent;

$event = new TicketClosedEvent(
    ticketId: 123,
    closeReason: '...',
);
$event->send();
```

{% note info "" %}

Данные передаются как свойства события, а не через массив параметров. Это облегчает работу с данными.

{% endnote %}

### Создание обработчика

Чтобы создать обработчик, используйте команду `make:eventhandler`.

Пример создания обработчика:

```bash prompt="$"
$ cd /path/to/document_root/bitrix
$ php bitrix.php make:eventhandler TicketClosed --event-module my.helpdesk --handler-module my.helpdesk --no-interaction
```

Эта команда создаст файл `/local/modules/my.helpdesk/lib/Internals/Integration/My/Helpdesk/EventHandler/TicketClosedEventHandler.php`:

```php
namespace My\Helpdesk\Internals\Integration\My\Helpdesk\EventHandler;

use Bitrix\Main\Event;
use Bitrix\Main\EventHandlerInterface;
use Bitrix\Main\EventResult;

final class TicketClosedEventHandler implements EventHandlerInterface
{
    /**
     * @param TicketClosedEvent $event
     */
    public function handle(Event $event): ?EventResult
    {
        # process

        return new EventResult(EventResult::SUCCESS);
    }
}
```

Класс реализует интерфейс `Bitrix\Main\EventHandlerInterface`, метод `handle` у него нестатический. Так команда создает обработчик с версии 26.1300.0 модуля `main`. В более ранних версиях команда создает класс без интерфейса со статическим методом `handle`, который принимает аргумент типа события. Как работает обработчик с интерфейсом, описано в разделе [Обработчик с интерфейсом EventHandlerInterface](#handler-interface).

{% note info "" %}

В сгенерированном коде нет полного пути к классу события. Укажите его в аннотации `@param` или используйте конструкцию `use`.

{% endnote %}

Теперь свойства события можно использовать внутри обработчика:

```php
namespace My\Helpdesk\Internals\Integration\My\Helpdesk\EventHandler;

use Bitrix\Main\Event;
use Bitrix\Main\EventHandlerInterface;
use Bitrix\Main\EventResult;
use My\Helpdesk\Public\Event\TicketClosedEvent;

final class TicketClosedEventHandler implements EventHandlerInterface
{
    /**
     * @param TicketClosedEvent $event
     */
    public function handle(Event $event): ?EventResult
    {
        $ticketId = $event->ticketId;
        $closeReason = $event->closeReason;

        // Обработка события

        return new EventResult(EventResult::SUCCESS);
    }
}
```

Метод `handle` из интерфейса принимает аргумент типа `Bitrix\Main\Event`. Указать в нем тип конкретного события нельзя, PHP завершит работу с ошибкой. Тип события задайте в аннотации `@param` или проверьте через `instanceof`.

### Обработчик с интерфейсом EventHandlerInterface {#handler-interface}

С версии 26.1300.0 модуля `main` класс обработчика может реализовать интерфейс `Bitrix\Main\EventHandlerInterface` с методом `handle(Event $event): ?EventResult`. Если такой обработчик зарегистрирован методом `registerEventHandler`, ядро при каждом вызове события создает новый объект класса методом [ServiceLocator::make](../api-reference/main/di/service-locator/make.md) и вызывает `handle` у объекта. Зависимости конструктора ядро подставляет по типам параметров, как [сервис-локатор](service-locator.md#autowire).

**Пример.** Обработчик получает репозиторий тикетов через конструктор:

```php
namespace My\Helpdesk\Internals\Integration\My\Helpdesk\EventHandler;

use Bitrix\Main\Event;
use Bitrix\Main\EventHandlerInterface;
use Bitrix\Main\EventResult;
use My\Helpdesk\Repository\TicketRepository;

final class TicketClosedEventHandler implements EventHandlerInterface
{
    public function __construct(
        private readonly TicketRepository $ticketRepository,
    )
    {
    }

    public function handle(Event $event): ?EventResult
    {
        $this->ticketRepository->markClosed($event->ticketId);

        return new EventResult(EventResult::SUCCESS);
    }
}
```

Обработчики без интерфейса ядро по-прежнему вызывает статически.

Метод `addEventHandler` не создает объект обработчика. Строка `'Класс::handle'` с нестатическим методом вызовет ошибку `TypeError`. Передайте в `callback` массив с объектом. Объект создается сразу при регистрации, поэтому сначала подключите модуль, в котором лежит класс обработчика:

```php
use Bitrix\Main\DI\ServiceLocator;
use Bitrix\Main\EventManager;
use Bitrix\Main\Loader;
use My\Helpdesk\Internals\Integration\My\Helpdesk\EventHandler\TicketClosedEventHandler;

Loader::requireModule('my.helpdesk');

EventManager::getInstance()->addEventHandler(
    fromModuleId: 'my.helpdesk',
    eventType: 'TicketClosed',
    callback: [
        ServiceLocator::getInstance()->make(TicketClosedEventHandler::class),
        'handle',
    ],
);
```

## Результаты событий {#event-results}

Обработчик события может возвращать результат. Это необязательно — можно вернуть `null` или ничего для методов с типом `void`. Если обработчик должен повлиять на дальнейшую логику выполнения, например, запретить операцию или передать дополнительные параметры, используйте [`Bitrix\Main\EventResult`](../api-reference/main/event-result/index.md).

В качестве примера рассмотрим событие `BeforeTicketCloseEvent`. Оно вызывается перед закрытием тикета и позволяет обработчикам проверить, можно ли выполнить операцию. Если любой из обработчиков вернет ошибку, процесс закрытия прервется.

```php
namespace My\Helpdesk\Public\Event;

use Bitrix\Main\Event;

final class BeforeTicketCloseEvent extends Event
{
    public function __construct(
        public readonly int $ticketId,
        public readonly ?string $closeReason,
    )
    {
        parent::__construct(
            'my.helpdesk',
            'BeforeTicketClose',
        );
    }
}
```

Проверка перед закрытием тикета:

```php
use Bitrix\Main\Error;
use Bitrix\Main\EventResult;
use Bitrix\Main\Result;
use My\Helpdesk\Public\Event\BeforeTicketCloseEvent;

final class TicketService
{
    public function close(int $ticketId, string $closeReason): Result
    {
        $result = new Result();

        $error = $this->canClose($ticketId, $closeReason);
        if ($error)
        {
            return $result->addError($error);
        }

        // Код для закрытия тикета

        return $result;
    }

    private function canClose(int $ticketId, string $closeReason): ?Error
    {
        $event = new BeforeTicketCloseEvent($ticketId, $closeReason);
        $event->send();

        foreach ($event->getResults() as $result)
        {
            if ($result->getType() === EventResult::ERROR)
            {
                return new Error(
                    (string)($result->getParameters()['message'] ?? 'Unknown'),
                );
            }
            elseif ($result->getType() === EventResult::SUCCESS)
            {
                // Обработка успешного результата
            }
            elseif ($result->getType() === EventResult::UNDEFINED)
            {
                // Обработка неопределенного результата
            }
        }

        return null;
    }
}
```

Пример обработчика, который возвращает ошибку:

```php
namespace My\Helpdesk\Internals\Integration\My\Helpdesk\EventHandler;

use Bitrix\Main\EventResult;
use My\Helpdesk\Public\Event\BeforeTicketCloseEvent;

final class BeforeTicketCloseEventHandler
{
    public static function handle(BeforeTicketCloseEvent $event): EventResult
    {
        if (self::hasOpenTasks($event->ticketId))
        {
            return new EventResult(
                EventResult::ERROR,
                parameters: [
                    'message' => \Bitrix\Main\Localization\Loc::getMessage('TICKET_HAS_OPEN_TASKS'),
                ],
                moduleId: 'my.helpdesk',
            );
        }

        return new EventResult(EventResult::SUCCESS);
    }

    private static function hasOpenTasks(int $ticketId): bool
    {
        // Код проекта: проверьте, есть ли у тикета открытые задачи
        return false;
    }
}
```

## Регистрация обработчиков {#register-handlers}

Чтобы обработчики `BeforeTicketCloseEventHandler` и `TicketClosedEventHandler` начали работать, их нужно зарегистрировать. Используйте для этого объект [`Bitrix\Main\EventManager`](../api-reference/main/event-manager/index.md) и его метод `registerEventHandler`:

```php
\Bitrix\Main\EventManager::getInstance()->registerEventHandler(
    fromModuleId: 'my.helpdesk',
    eventType: 'BeforeTicketClose',
    toModuleId: 'my.helpdesk',
    toClass: My\Helpdesk\Internals\Integration\My\Helpdesk\EventHandler\BeforeTicketCloseEventHandler::class,
    toMethod: 'handle',
);
```

Регистрируйте обработчики один раз при установке модуля. Они хранятся в базе данных.

При удалении модуля удаляйте обработчики с помощью метода `unRegisterEventHandler`:

```php
\Bitrix\Main\EventManager::getInstance()->unRegisterEventHandler(
    fromModuleId: 'my.helpdesk',
    eventType: 'BeforeTicketClose',
    toModuleId: 'my.helpdesk',
    toClass: My\Helpdesk\Internals\Integration\My\Helpdesk\EventHandler\BeforeTicketCloseEventHandler::class,
    toMethod: 'handle',
);
```

Есть также способ добавить обработчик динамически через метод `addEventHandler`:

```php
\Bitrix\Main\EventManager::getInstance()->addEventHandler(
    fromModuleId: 'my.helpdesk',
    eventType: 'BeforeTicketClose',
    callback: '\My\Helpdesk\Internals\Integration\My\Helpdesk\EventHandler\BeforeTicketCloseEventHandler::handle',
);
```

Метод `addEventHandler` добавляет обработчик только на время текущего запроса и не сохраняет регистрацию в базе данных. Для обработчиков модуля используйте постоянную регистрацию при установке. Для кода конкретного проекта можно регистрировать обработчики в `init.php` при каждом подключении пролога.

### Подключить системное событие в init.php

Добавьте регистрацию в файл `/local/php_interface/init.php`. Ядро подключает его до события `OnPageStart`. Подробнее о назначении файла и порядке подключения — в разделе [Файл init.php](request-lifecycle.md#init-php).

В примере обработчик добавляет HTTP-заголовок `X-Project` к ответу при начале обработки запроса. Событие `OnPageStart` не передает аргументы обработчику:

```php
<?php

use Bitrix\Main\Context;
use Bitrix\Main\EventManager;

if (!defined('B_PROLOG_INCLUDED') || B_PROLOG_INCLUDED !== true)
{
    return;
}

EventManager::getInstance()->addEventHandler(
    'main',
    'OnPageStart',
    static function (): void
    {
        $response = Context::getCurrent()->getResponse();
        $response->addHeader('X-Project', 'helpdesk');
    },
);
```

Для событий классического API с аргументами по ссылке используйте метод `addEventHandlerCompatible`. Например, добавьте в тот же файл обработчик `OnBeforeIBlockElementAdd`, чтобы удалить пробелы по краям названия элемента перед добавлением:

```php
\Bitrix\Main\EventManager::getInstance()->addEventHandlerCompatible(
    'iblock',
    'OnBeforeIBlockElementAdd',
    static function (array &$fields): bool
    {
        $fields['NAME'] = trim((string)($fields['NAME'] ?? ''));

        if ($fields['NAME'] === '')
        {
            global $APPLICATION;

            $APPLICATION->ThrowException('Укажите название элемента.');

            return false;
        }

        return true;
    },
);
```

Параметр `$fields` содержит поля нового элемента. Знак `&` сохраняет изменения в исходном массиве. Если после удаления пробелов название пустое, метод `ThrowException` задает сообщение об ошибке, а возврат `false` отменяет добавление. Этот обработчик действует для всех инфоблоков. Чтобы ограничить его одним инфоблоком, проверяйте поле `IBLOCK_ID` до изменения названия.

## Основные системные события

Выбирайте событие по операции и моменту, когда нужно выполнить код. Для событий классического API используйте режим совместимости, а для событий ORM — класс [`Bitrix\Main\ORM\EventManager`](../api-reference/main/orm/event-manager/index.md) и объект [`Bitrix\Main\ORM\Event`](../api-reference/main/orm/event/index.md).

| Событие | Модуль или источник | Когда срабатывает | Для чего использовать |
| --- | --- | --- | --- |
| [OnPageStart](https://dev.1c-bitrix.ru/api_help/main/events/onpagestart.php) | `main` | При начале выполняемой части пролога после подключения `init.php` | Выполнить код в начале обработки запроса |
| [OnBeforeIBlockElementAdd](https://dev.1c-bitrix.ru/api_help/iblock/events/onbeforeiblockelementadd.php) | `iblock` | При проверке полей перед добавлением элемента через `CIBlockElement::Add` | Изменить поля элемента или запретить добавление |
| [OnAfterUserAdd](https://dev.1c-bitrix.ru/api_help/main/events/onafteruseradd.php) | `main` | При завершении попытки добавления пользователя через `CUser::Add` | Выполнить действие с учетом результата в поле `RESULT`, событие вызывается и при ошибке |
| [OnBeforeAdd, OnBeforeUpdate, OnBeforeDelete](../orm/entity-operations.md#events) | Класс ORM | При подготовке записи к добавлению, обновлению или удалению | Проверить данные или остановить операцию, а перед добавлением и обновлением — изменить поля |
| [OnAdd, OnUpdate, OnDelete](../orm/entity-operations.md#events) | Класс ORM | При выполнении операции перед SQL-запросом | Выполнить сопутствующую логику перед записью в базу данных |
| [OnAfterAdd, OnAfterUpdate, OnAfterDelete](../orm/entity-operations.md#events) | Класс ORM | При завершении успешной операции с записью | Выполнить связанное действие после изменения данных |

События ORM относятся к конкретному классу и операции с его данными. Они не заменяют события классического API, например `OnBeforeIBlockElementAdd`. Примеры регистрации и обработки результатов ORM приведены в разделе [События](../orm/entity-operations.md#events).

## Старые события и режим совместимости {#compatible-events}

В продукте есть события в старом формате, например `OnBeforeUserAdd`. У них нет объекта [`Bitrix\Main\Event`](../api-reference/main/event/index.md), и в обработчик передается произвольный набор аргументов.

Пример обработчика для старого события:

```php
namespace My\Testing\Internals\Integration\Main\EventHandler;

class OnBeforeUserAddEventHandler
{
    public static function handle(array &$fields): mixed
    {
        // Обработка события

        // Результат зависит от конкретного события
        return true;
    }
}
```

Для регистрации используйте метод `registerEventHandlerCompatible`:

```php
\Bitrix\Main\EventManager::getInstance()->registerEventHandlerCompatible(
    fromModuleId: 'main',
    eventType: 'OnBeforeUserAdd',
    toModuleId: 'my.testing',
    toClass: My\Testing\Internals\Integration\Main\EventHandler\OnBeforeUserAddEventHandler::class,
    toMethod: 'handle',
);
```

Для работы со старыми событиями используются функции:

-  `GetModuleEvents`

-  `AddEventHandler`

-  `ExecuteModuleEvent`

-  `ExecuteModuleEventEx`

Если вы видите эти функции в коде, обрабатывайте события в режиме совместимости.
