---
title: Участники и роли
description: "Поиск подразделений и команд пользователя, выборка участников и их идентификаторов, отбор по ORM-запросу и добавление данных узлов в запросы пользователей."
---

Объект `Bitrix\HumanResources\Item\NodeMember` связывает пользователя с подразделением или командой. Для каждого узла объект хранит отдельный набор ролей пользователя.

Сервис `Bitrix\HumanResources\Public\Service\NodeMemberService` находит связи пользователей с узлами и участников с заданной ролью. С его помощью можно дополнить ORM-запрос [`Bitrix\Main\UserTable`](../../api-reference/main/user-table/index.md) и получить данные пользователей вместе со сведениями об их подразделениях или командах.

## Выбрать метод

Выбирайте метод сервиса `Bitrix\HumanResources\Public\Service\NodeMemberService` по исходным данным и ожидаемому результату.

#|
|| **Задача** | **Метод** | **Результат** ||
|| Найти подразделения или команды известных пользователей | `findAllByEntityIds()` | Коллекция связей пользователей с узлами ||
|| Получить участников узла с заданным числовым идентификатором роли | `findAllByRoleIdAndNodeId()` | Коллекция участников узла ||
|| Получить идентификаторы участников узлов или всей ветки | `getEmployeeIdsByNodeIds()` | Массив идентификаторов пользователей ||
|| Получить идентификаторы участников вместе с ролями | `getEmployeeIdsWithRolesByNodeIds()` | Массив пар «пользователь — роль» ||
|| Найти узлы пользователя по стандартным ролям | `findByUserIdAndRoleXmlIds()` или `findAllByUserIdAndRoleXmlIds()` сервиса пользователей | Одна связь, `null` или коллекция связей ||
|| Получить подразделения, которыми управляет пользователь | `getManagedDepartmentNodes()` | Коллекция связей с подразделениями ||
|| Добавить сведения об узлах в запрос к [`Bitrix\Main\UserTable`](../../api-reference/main/user-table/index.md) | `injectUserNodeSubquery()` | Дополненный ORM-запрос пользователей ||
|| Сначала расположить пользователей из тех же подразделений, а руководителей — выше сотрудников | `injectUserNodeSort()` | ORM-запрос с добавленной сортировкой ||
|| Найти узлы, в которых состоят пользователи из ORM-запроса | `findNodeIdsByEntityQuery()` | Массив идентификаторов узлов ||
|| Постранично получить участников узла из ORM-запроса | `findEntityIdsPageInNodeByEntityQuery()` | Массив идентификаторов пользователей ||
|| Добавить в свой ORM-запрос условие «состоит в структуре или узле» | `getMembershipCondition()` | Условие для фильтра ORM-запроса ||
|#

## Получить сервис участников {#get-node-member-service}

Сервис `Bitrix\HumanResources\Public\Service\NodeMemberService` работает со связями участников подразделений и команд. Перед вызовом [подключите модуль `humanresources`](./overview.md#connect-module). Получите сервис через контейнер `Bitrix\HumanResources\Public\Service\Container`.

```php
use Bitrix\HumanResources\Public\Service\Container;
use Bitrix\Main\Loader;

if (!Loader::includeModule('humanresources'))
{
    throw new \RuntimeException('Требуется модуль humanresources');
}

$memberService = Container::getNodeMemberService();
```

Все следующие примеры используют переменную `$memberService` из этого блока.

Для работы с руководителями и подчиненными получите сервис `Bitrix\HumanResources\Public\Service\Node\UserService` с помощью метода `Bitrix\HumanResources\Public\Service\Container::getUserService()`. Сценарии работы с этим сервисом смотрите в статье [Пользователи и управленческая иерархия](./users-and-hierarchy.md).

## Данные участника узла

Пользователь и участник узла — разные объекты. Для каждого узла сервис возвращает отдельный объект `Bitrix\HumanResources\Item\NodeMember`.

Объект `Bitrix\HumanResources\Item\NodeMember` содержит свойства связи. Обращайтесь к ним через объект, например `$member->nodeId`. Это не параметры метода: сервис заполняет свойства в возвращенном объекте. Знак `?` перед типом означает, что свойство может содержать `null`.

#|
|| **Свойство** | **Тип** | **Назначение** ||
|| `id` | `?int` | Идентификатор связи или `null` для несохраненного объекта ||
|| `entityType` | `Bitrix\HumanResources\Type\MemberEntityType` | Тип объекта участника ||
|| `entityId` | `int` | Идентификатор объекта, для пользователя это его ID ||
|| `nodeId` | `int` | Идентификатор узла ||
|| `active` | `?bool` | Признак активности участника или `null` ||
|| `roles` | `?array<int>` | Идентификаторы ролей в результатах чтения ||
|| `role` | `?int` | Идентификатор роли для создания или изменения связи либо `null` ||
|| `icon` | `?string` | Строковое значение значка, по умолчанию пустая строка ||
|| `addedBy` | `?int` | Идентификатор пользователя, который добавил участника, или `null` ||
|| `createdAt` | `?Bitrix\Main\Type\DateTime` | Дата создания связи или `null` ||
|| `updatedAt` | `?Bitrix\Main\Type\DateTime` | Дата изменения связи или `null` ||
|| `node` | `?Bitrix\HumanResources\Item\Node` | Объект связанного узла или `null`, если узел отсутствует ||
|#

Свойство `node` использует отложенную загрузку. Сервис загружает объект узла при первом обращении к свойству. Если достаточно идентификатора узла, используйте `nodeId`: обращение к нему не загружает связанный объект.

### Найти связи пользователей с узлами

Для поиска связей участников с узлами используйте методы сервиса `findAllByEntityIds()` и `findAllByRoleIdAndNodeId()`. Они возвращают коллекцию `Bitrix\HumanResources\Item\Collection\NodeMemberCollection`. Она позволяет перебрать найденные связи и получить идентификатор узла и роли участника для каждой связи. Элемент коллекции — это объект `Bitrix\HumanResources\Item\NodeMember`. Пустая коллекция означает, что подходящих связей нет.

Используйте метод `findAllByEntityIds()`, чтобы определить, в каких подразделениях или командах состоят известные пользователи. Передайте их идентификаторы в `entityIds` и укажите нужные типы узлов в `nodeTypes`. По умолчанию метод ищет пользователей только в активных подразделениях.

**Пример.** Получить связи пользователей с подразделениями и командами.

```php
use Bitrix\HumanResources\Type\NodeEntityType;

$userIds = [25, 31, 42];

// Сервис участников получен в первом примере
$members = $memberService->findAllByEntityIds(
    entityIds: $userIds, // ID пользователей, связи которых нужно найти
    nodeTypes: [
        NodeEntityType::DEPARTMENT, // подразделения
        NodeEntityType::TEAM, // команды
    ],
);

foreach ($members as $member)
{
    echo "Пользователь {$member->entityId}, узел {$member->nodeId}\n";
}
```

Метод возвращает все найденные связи. Один пользователь может встретиться в коллекции несколько раз, если состоит в нескольких узлах или имеет несколько ролей в одном узле. Каждой роли соответствует отдельный элемент коллекции.

### Ограничить поиск узлами и структурой

Передайте идентификаторы известных узлов в параметр `nodeIds`, чтобы найти связи только в этих узлах. Параметр `structureId` ограничивает поиск одной структурой, а `structureAction` — узлами, для которых текущему пользователю доступно указанное действие. Значение `Bitrix\HumanResources\Enum\NodeActiveFilter::ONLY_GLOBAL_ACTIVE` используется для параметра `nodeActiveFilter` по умолчанию.

```php
use Bitrix\HumanResources\Enum\NodeActiveFilter;
use Bitrix\HumanResources\Type\NodeEntityType;
use Bitrix\HumanResources\Type\StructureAction;

$userId = 25;
$structureId = 1;

// Сервис участников получен в первом примере
$members = $memberService->findAllByEntityIds(
    entityIds: [$userId], // ID пользователя
    nodeIds: [10, 20, 30], // узлы, в которых нужно искать связь
    nodeTypes: [NodeEntityType::DEPARTMENT], // только подразделения
    structureId: $structureId, // структура, которой принадлежат узлы
    structureAction: StructureAction::ViewAction, // доступные для просмотра узлы
    nodeActiveFilter: NodeActiveFilter::ONLY_GLOBAL_ACTIVE, // стандартный фильтр активности
);
```

### Учесть неактивные связи {#member-active}

По умолчанию метод `findAllByEntityIds()` возвращает только активные связи пользователей с узлами. С версии `humanresources` 26.800.0 состояние связей задает параметр `memberActive`:

-  `true` — только активные связи, значение по умолчанию,

-  `false` — только неактивные связи,

-  `null` — все связи.

Параметр `memberActive` проверяет активность связи, а `nodeActiveFilter` — активность самого узла. Условия действуют одновременно: при `memberActive: null` связи с неактивными узлами по-прежнему не попадут в результат, пока в `nodeActiveFilter` не передано значение `NodeActiveFilter::ALL`.

**Пример.** Получить активные и неактивные связи пользователя с активными подразделениями.

```php
// Сервис участников получен в первом примере
$members = $memberService->findAllByEntityIds(
    entityIds: [25], // ID пользователя
    memberActive: null, // активные и неактивные связи
);

foreach ($members as $member)
{
    $state = $member->active ? 'активна' : 'неактивна';
    echo "Узел {$member->nodeId}, связь {$state}\n";
}
```

## Получить идентификаторы участников узлов {#get-employee-ids}

Если нужны только идентификаторы пользователей, не загружайте коллекцию `NodeMemberCollection`. Методы `getEmployeeIdsByNodeIds()` и `getEmployeeIdsWithRolesByNodeIds()` получают данные одним запросом и не создают объекты участников. Методы доступны с версии `humanresources` 26.900.0.

Оба метода принимают параметры:

-  `nodeIds` — идентификаторы подразделений и команд. Для пустого массива методы возвращают пустой массив,

-  `withAllChildNodes` — глубина выборки: `false` — только указанные узлы, `true` — указанные узлы и все вложенные. По умолчанию `false`,

-  `onlyActive` — состояние связей: `true` — только активные, `false` — активные и неактивные. По умолчанию `true`.

При обходе вложенных узлов методы сохраняют тип исходного узла. Для подразделения они вернут участников вложенных подразделений, но не участников вложенных команд. Чтобы получить участников команд, передайте идентификаторы команд в `nodeIds`.

Методы не проверяют активность узлов и права текущего пользователя. Отберите доступные активные узлы заранее, например методами [сервиса узлов](./nodes.md). Служебных пользователей методы не возвращают.

### Получить только идентификаторы

Метод `getEmployeeIdsByNodeIds()` возвращает массив уникальных идентификаторов пользователей. Сначала идут участники указанных узлов, затем участники вложенных.

**Пример.** Получить сотрудников подразделения и всех вложенных подразделений.

```php
$departmentId = 10;

// Сервис участников получен в первом примере
$userIds = $memberService->getEmployeeIdsByNodeIds(
    nodeIds: [$departmentId],
    withAllChildNodes: true, // вместе с вложенными подразделениями
);
```

### Получить идентификаторы вместе с ролями

Метод `getEmployeeIdsWithRolesByNodeIds()` возвращает массив уникальных пар. В каждой паре ключ `entityId` содержит идентификатор пользователя, а `roleId` — числовой идентификатор роли. Пользователь с несколькими ролями встречается в массиве по одному разу для каждой роли. Участников без роли метод не возвращает. Порядок пар не определен.

Чтобы выбрать только нужные роли, передайте их числовые идентификаторы в параметр `roleIds`. Пустой массив, значение по умолчанию, включает все роли.

**Пример.** Сгруппировать роли участников двух подразделений по пользователям.

```php
// Сервис участников получен в первом примере
$pairs = $memberService->getEmployeeIdsWithRolesByNodeIds(
    nodeIds: [10, 20],
);

$roleIdsByUser = [];
foreach ($pairs as $pair)
{
    $roleIdsByUser[$pair['entityId']][] = $pair['roleId'];
}
```

Пара не содержит идентификатор узла. Если нужно знать, в каком узле назначена роль, используйте метод `findAllByEntityIds()`.

## Найти участников узла по роли

Используйте метод `findAllByRoleIdAndNodeId()`, чтобы получить участников одного узла с заданной ролью. Передайте параметры:

-  `roleId` — числовой идентификатор роли из массива `roles` объекта `Bitrix\HumanResources\Item\NodeMember`,

-  `nodeId` — идентификатор узла,

-  `limit` — максимальное количество участников в результате,

-  `offset` — смещение от начала результата,

-  `ascendingSort` — порядок сортировки по идентификатору связи: `true` — по возрастанию, `false` — по убыванию.

```php
// Сервис участников получен в первом примере
$roleId = null;
$nodeId = null;

foreach ($memberService->findAllByEntityIds(entityIds: [25]) as $member)
{
    $roleId = $member->roles[0] ?? null;
    if ($roleId !== null)
    {
        $nodeId = $member->nodeId;
        break;
    }
}

if ($roleId === null || $nodeId === null)
{
    throw new \RuntimeException('У пользователя нет связи с ролью');
}

$members = $memberService->findAllByRoleIdAndNodeId(
    roleId: $roleId, // ID роли из массива roles объекта NodeMember
    nodeId: $nodeId, // узел, в котором нужно найти участников
    limit: 50, // максимум 50 участников
    offset: 0, // начать с первого участника
    ascendingSort: true, // сортировать по возрастанию
);
```

Метод возвращает коллекцию `Bitrix\HumanResources\Item\Collection\NodeMemberCollection`. Пустая коллекция означает, что совпадений нет. Пустую коллекцию метод также возвращает, если `roleId` или `nodeId` равен `0`, узел не найден либо роль не связана с указанным узлом.

## Выбрать стандартную роль {#select-standard-role}

Чтобы найти узлы пользователя по стандартным ролям, выберите метод сервиса `Bitrix\HumanResources\Public\Service\Node\UserService`:

-  `findByUserIdAndRoleXmlIds()` — возвращает одну связь или `null`,

-  `findAllByUserIdAndRoleXmlIds()` — возвращает все подходящие связи в коллекции `Bitrix\HumanResources\Item\Collection\NodeMemberCollection`.

Передайте идентификатор пользователя в `userId`, а внешние идентификаторы ролей — в `roleXmlIds`. Перечисление `Bitrix\HumanResources\Type\NodeMemberRole` содержит внешние идентификаторы стандартных ролей подразделений и команд.

Роли подразделений:

-  `NodeMemberRole::Head` — руководитель, внешний идентификатор `MEMBER_HEAD`,

-  `NodeMemberRole::DeputyHead` — заместитель, внешний идентификатор `MEMBER_DEPUTY_HEAD`,

-  `NodeMemberRole::Employee` — сотрудник, внешний идентификатор `MEMBER_EMPLOYEE`.

Роли команд:

-  `NodeMemberRole::TeamHead` — руководитель команды, внешний идентификатор `MEMBER_TEAM_HEAD`,

-  `NodeMemberRole::TeamDeputyHead` — заместитель руководителя команды, внешний идентификатор `MEMBER_TEAM_DEPUTY_HEAD`,

-  `NodeMemberRole::TeamEmployee` — участник команды, внешний идентификатор `MEMBER_TEAM_EMPLOYEE`.

**Пример.** Найти подразделения и команды, где пользователь назначен руководителем.

```php
use Bitrix\HumanResources\Public\Service\Container;
use Bitrix\HumanResources\Type\NodeMemberRole;

$userId = 25;
$userService = Container::getUserService();
$managedNodes = $userService->findAllByUserIdAndRoleXmlIds(
    userId: $userId,
    roleXmlIds: [
        NodeMemberRole::Head->value, // руководитель подразделения
        NodeMemberRole::TeamHead->value, // руководитель команды
    ],
);
```

Коллекция `$managedNodes` содержит связи пользователя с подразделениями и командами, где он назначен руководителем. Чтобы получить только первую подходящую связь, вызовите `findByUserIdAndRoleXmlIds()` с теми же аргументами. Пустой массив или массив без допустимых внешних идентификаторов ролей дает `null` для одиночного поиска и пустую коллекцию для множественного.

Дополнительные сценарии смотрите в статье [Пользователи и управленческая иерархия](./users-and-hierarchy.md).

## Получить управляемые подразделения

Используйте метод `getManagedDepartmentNodes()`, чтобы получить подразделения, где пользователь назначен руководителем или заместителем. Метод работает только с узлами типа `Bitrix\HumanResources\Type\NodeEntityType::DEPARTMENT` и возвращает коллекцию `Bitrix\HumanResources\Item\Collection\NodeMemberCollection`.

Передайте идентификатор пользователя в `userId`. Параметр `structureId` ограничивает поиск одной структурой. Если передать `null`, сервис использует структуру по умолчанию.

**Пример.** Получить управляемые подразделения одной структуры.

```php
$structureId = 1;

// Сервис участников получен в первом примере
$managedDepartments = $memberService->getManagedDepartmentNodes(
    userId: 25,
    structureId: $structureId, // ID нужной структуры
);
```

По свойству `nodeId` определите подразделение, а по массиву `roles` — роль пользователя в нем.

## Добавить данные узлов в запрос пользователей

Чтобы получить пользователей из определенных подразделений или команд одним ORM-запросом, используйте `injectUserNodeSubquery()`. Метод дополняет запрос [`Bitrix\Main\UserTable`](../../api-reference/main/user-table/index.md) связями с узлами и возвращает измененный объект [`Bitrix\Main\ORM\Query\Query`](../../api-reference/main/orm/query/query/index.md).

Настройте выборку с помощью параметров:

-  `query` — запрос к `Bitrix\Main\UserTable`, который нужно дополнить.

-  `nodeTypes` — типы узлов. По умолчанию метод выбирает подразделения, значение `null` включает все типы узлов.

-  `active` — состояние связей: `true` — активные, `false` — неактивные, `null` — все связи. По умолчанию метод выбирает активные связи.

-  `nodeIds` — идентификаторы узлов. Значение `null` или пустой массив включает все узлы выбранных типов.

**Пример.** Получить пользователей из двух активных подразделений.

```php
use Bitrix\HumanResources\Type\NodeEntityType;
use Bitrix\Main\UserTable;

$query = UserTable::query()
    ->setSelect(['ID', 'NAME', 'LAST_NAME'])
;

// Сервис участников получен в первом примере
$query = $memberService->injectUserNodeSubquery(
    query: $query,
    nodeTypes: [NodeEntityType::DEPARTMENT], // только подразделения
    active: true, // только активные связи участников
    nodeIds: [10, 20], // подразделения, из которых нужны пользователи
);

$users = $query->exec();
```

После вызова продолжите настройку запроса или выполните его через `exec()`.

## Отсортировать пользователей по узлам и ролям {#sort-users-by-nodes-and-roles}

Используйте метод `injectUserNodeSort()`, чтобы сначала расположить пользователей из тех же подразделений, что и выбранный пользователь, а затем остальных. В каждой части результата руководители располагаются выше сотрудников.

Сначала вызовите `injectUserNodeSubquery()`. Он регистрирует поле `USER_NODE_MEMBER`, которое использует сортировка. Затем передайте дополненный запрос в `query`, а идентификатор выбранного пользователя — в `userId`.

Связи с несколькими узлами или ролями могут создать несколько строк для одного пользователя. Метод `setDistinct()` формирует результат с уникальными строками. Вызывайте его до выполнения или подсчета запроса, если результат должен содержать по одной строке на пользователя.

```php
use Bitrix\Main\UserTable;

$currentUserId = 25;
$query = UserTable::query()
    ->setSelect(['ID', 'NAME', 'LAST_NAME'])
;

// Сервис участников получен в первом примере
$query = $memberService->injectUserNodeSubquery($query); // добавить связи с узлами
$query = $memberService->injectUserNodeSort(
    query: $query,
    userId: $currentUserId, // пользователь, чьи подразделения должны быть первыми
);

$query->setDistinct(); // по одной строке на пользователя
$users = $query->exec();
```

## Отобрать участников по ORM-запросу {#member-entity-query}

Если состав пользователей задает ваш ORM-запрос, например сотрудники проекта или активные пользователи, не выгружайте их идентификаторы в PHP. С версии `humanresources` 26.800.0 запрос можно передать сервису участников, и сервис встроит его в свою выборку.

Методы раздела учитывают только активные связи. По умолчанию они работают с глобально активными подразделениями. Чтобы изменить отбор, передайте параметры:

-  `nodeTypes` — типы узлов, по умолчанию `[NodeEntityType::DEPARTMENT]`,

-  `nodeActiveFilter` — фильтр узлов по активности, по умолчанию `NodeActiveFilter::ONLY_GLOBAL_ACTIVE`.

Идентификатор структуры `structureId` обязателен. Структура по умолчанию не подставляется. Ее идентификатор содержит свойство `structureId` корневого узла, который возвращает метод [`getRootNode()`](./nodes.md).

Методы не проверяют права на просмотр структуры и не исключают служебных пользователей. Проверьте права до вызова, а служебных пользователей исключите в своем запросе условием по полю `REAL_USER`.

### Найти узлы пользователей из запроса

Метод `findNodeIdsByEntityQuery()` возвращает идентификаторы узлов, в которых состоит хотя бы один пользователь из запроса. Идентификаторы уникальны и отсортированы по возрастанию.

Передайте в параметр `entityIdQuery` запрос, который выбирает ровно одно поле — идентификатор пользователя. Не задавайте в нем сортировку и `setLimit()`: MySQL не поддерживает `LIMIT` в таком подзапросе.

**Пример.** Найти подразделения, в которых состоят активные пользователи.

```php
use Bitrix\HumanResources\Public\Service\Container;
use Bitrix\Main\UserTable;

$rootNode = Container::getNodeService()->getRootNode();
if ($rootNode === null)
{
    throw new \RuntimeException('Структура компании не найдена');
}

$structureId = $rootNode->structureId;

$userIdQuery = UserTable::query()
    ->setSelect(['ID']) // ровно одно поле
    ->where('ACTIVE', true)
    ->where('REAL_USER', 'expr', true) // без служебных пользователей
;

// Сервис участников получен в первом примере
$departmentIds = $memberService->findNodeIdsByEntityQuery(
    entityIdQuery: $userIdQuery,
    structureId: $structureId,
);
```

### Получить участников узла постранично

Метод `findEntityIdsPageInNodeByEntityQuery()` возвращает пользователей из запроса, которые состоят в узле `nodeId`. Идентификаторы отсортированы по возрастанию.

Страницу задают два обязательных параметра:

-  `afterEntityId` — последний идентификатор предыдущей страницы, для первой страницы `0`,

-  `limit` — максимальное количество идентификаторов на странице.

Метод не сообщает, есть ли следующая страница. Чтобы узнать это, запросите на один идентификатор больше.

**Пример.** Получить первую страницу из 20 пользователей подразделения и проверить, есть ли следующая. Переменные `$userIdQuery` и `$structureId` взяты из предыдущего примера.

```php
$pageSize = 20;

// Сервис участников получен в первом примере
$userIds = $memberService->findEntityIdsPageInNodeByEntityQuery(
    entityIdQuery: $userIdQuery,
    nodeId: 10, // подразделение
    structureId: $structureId,
    afterEntityId: 0, // первая страница
    limit: $pageSize + 1,
);

$hasNextPage = count($userIds) > $pageSize;
$userIds = array_slice($userIds, 0, $pageSize);
```

Метод вернет пустой массив, если узел относится к другой структуре, не подходит по типу или активности. Такой же результат дает значение меньше `1` в `nodeId`, `structureId` или `limit`.

### Добавить условие членства в свой запрос

Метод `getMembershipCondition()` возвращает условие [`ConditionTree`](../../api-reference/main/orm/query/filter/condition-tree/index.md). Оно истинно для строк, в которых пользователь состоит в структуре. Добавьте условие в запрос методом `where()`.

Передайте параметры:

-  `ownerQuery` — запрос, в который вы добавите условие. Для другого запроса условие нужно построить заново,

-  `entityIdField` — поле с идентификатором пользователя в основном ORM-классе запроса, например `ID` для `UserTable`. Поля связанных таблиц не подходят: для них метод выбросит `Bitrix\Main\ArgumentException`,

-  `structureId` — идентификатор структуры,

-  `nodeIds` — идентификаторы узлов. Значение `null`, заданное по умолчанию, включает все узлы структуры. Для пустого массива условие ложно для всех строк.

Чтобы найти пользователей, которые не состоят в структуре, вызовите у условия метод `negative()`.

**Пример.** Получить активных пользователей, которые не состоят ни в одном активном подразделении. Переменная `$structureId` взята из первого примера раздела.

```php
use Bitrix\Main\UserTable;

$query = UserTable::query()
    ->setSelect(['ID', 'NAME', 'LAST_NAME'])
    ->where('ACTIVE', true)
    ->where('REAL_USER', 'expr', true) // без служебных пользователей
;

// Сервис участников получен в первом примере
$condition = $memberService->getMembershipCondition(
    ownerQuery: $query,
    entityIdField: 'ID', // поле UserTable с ID пользователя
    structureId: $structureId,
);

$query->where($condition->negative()); // не состоит в подразделениях
$users = $query->fetchAll();
```

## Обработать пустой результат и ошибки

Если метод вернул пустой результат, проверьте условия поиска:

-  модуль `humanresources` подключен,

-  идентификаторы пользователей, узлов, структуры и роли существуют,

-  `nodeTypes` содержит `Bitrix\HumanResources\Type\NodeEntityType::TEAM` для выборки участников команд,

-  фильтр активности включает целевые узлы или связи,

-  параметры `nodeIds` и `structureId` включают целевые узлы, а `limit` и `offset` не исключают нужные связи,

-  текущему пользователю доступно действие из `structureAction`.

Пустая коллекция `Bitrix\HumanResources\Item\Collection\NodeMemberCollection` — корректный результат поиска. Проверяйте количество элементов перед обработкой. Для результата одиночного поиска отдельно проверяйте значение `null`.

При работе с сервисом учитывайте следующие исключения:

#|
|| **Исключение** | **На каком этапе возможно** ||
|| `Bitrix\Main\ArgumentException` | Подготовка поискового запроса и его аргументов, в том числе неподходящее поле `entityIdField` в методе `getMembershipCondition()` ||
|| `Bitrix\Main\ObjectPropertyException` | Подготовка и чтение данных ORM ||
|| `Bitrix\Main\SystemException` | Подготовка или выполнение операции сервиса ||
|| `Bitrix\HumanResources\Exception\WrongStructureItemException` | Обработка элемента структуры компании ||
|| `Bitrix\Main\DB\SqlQueryException` | Выполнение ORM-запроса через `exec()` ||
|#

Обрабатывайте исключения на уровне приложения, где доступен контекст запроса и можно выбрать дальнейшее действие.

При поиске с `structureAction` ошибка построения фильтра доступа преобразуется в пустую коллекцию `Bitrix\HumanResources\Item\Collection\NodeMemberCollection`. Поиск без совпадений возвращает такой же результат. Для диагностики сохраняйте исходные идентификаторы и выбранное действие. Права пользователя проверяйте отдельно от содержимого коллекции.

## Выбрать сервис или билдер

Выбирайте сервис `Bitrix\HumanResources\Public\Service\NodeMemberService` для типового поиска связей, выборки по одной роли и расширения запросов [`Bitrix\Main\UserTable`](../../api-reference/main/user-table/index.md). Используйте [`Bitrix\HumanResources\Builder\Structure\NodeMemberDataBuilder`](./data-builders.md#build-member-query), когда один запрос должен объединить несколько фильтров по узлам, пользователям, ролям, иерархии или доступу.

Методы поиска и `getManagedDepartmentNodes()` читают существующие связи. Методы `injectUserNodeSubquery()` и `injectUserNodeSort()` изменяют только настройки переданного объекта [`Bitrix\Main\ORM\Query\Query`](../../api-reference/main/orm/query/query/index.md). Запрос загружает данные после вызова `exec()`. Метод `getMembershipCondition()` только строит условие и не изменяет переданный запрос.

Сервис `Bitrix\HumanResources\Public\Service\NodeMemberService` не изменяет роли участников. Для поиска и обхода подразделений и команд используйте [сервис узлов](./nodes.md). Для получения руководителей и подчиненных, проверки управленческих отношений и назначения пользователей в подразделения используйте [сервисы управленческой иерархии](./users-and-hierarchy.md).
