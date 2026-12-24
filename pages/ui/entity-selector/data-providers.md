---
title: Провайдеры данных в ui.entity-selector
description: "Провайдеры данных в ui.entity-selector. Регистрация типа объекта, глобальные настройки типа объекта и методы Bitrix\\UI\\EntitySelector\\BaseProvider."
---

Провайдер данных — PHP-класс, который загружает элементы для [Dialog](./dialog.md) с сервера. Провайдер нужен, когда список нельзя передать локально в `items`: данные зависят от прав пользователя, поисковой строки, выбранного контекста или внешнего хранилища.

Провайдер может заполнить диалог элементами и вкладками, выполнить поиск, вернуть заранее выбранные элементы и загрузить дочерние элементы древовидной структуры.

Для пользователей, отделов, проектов, чатов и чат-ботов провайдер уже зарегистрирован в Bitrix Framework. Эти типы объектов описаны в статье [Стандартные провайдеры](./standard-providers.md). Собственный провайдер нужен для типа объекта, которого нет среди стандартных.

## Зарегистрировать тип объекта {#register-entity}

Добавьте тип объекта в ключ `ui.entity-selector` файла настроек модуля `.settings.php`. Файл лежит в корне каталога модуля — `/local/modules/<модуль>/.settings.php` или `/bitrix/modules/<модуль>/.settings.php`.

Файл возвращает массив настроек. Модуль `ui` собирает ключ `ui.entity-selector` из `.settings.php` всех установленных модулей, поэтому модуль с провайдером должен быть установлен.

**Пример.** Модуль `my.module` регистрирует тип объекта `my-project` с провайдером `ProjectProvider`. Фрагмент показывает только ключ `ui.entity-selector` массива настроек.

```php
<?php

return [
    'ui.entity-selector' => [
        'value' => [
            'entities' => [
                [
                    'entityId' => 'my-project',
                    'provider' => [
                        'moduleId' => 'my.module',
                        'className' => \My\Module\Integration\UI\EntitySelector\ProjectProvider::class,
                    ],
                ],
            ],
            'extensions' => [
                'my.module.entity-selector',
            ],
        ],
        'readonly' => true,
    ],
];
```

`entityId` должен совпадать с `id` в JavaScript-массиве `entities`. По этому значению серверная часть находит провайдер.

При выборе `entityId` учитывайте два условия:

- не используйте заглавные буквы. Для идентификатора с заглавными буквами, например `myProject`, провайдер не найдется,
- не занимайте идентификаторы [стандартных провайдеров](./standard-providers.md): `user`, `department`, `project` и других. Если два модуля регистрируют один и тот же `entityId`, работает только один из провайдеров.

`extensions` подключает JavaScript-расширения, в которых можно определить глобальные настройки типа объекта, классы футеров, заголовков или заглушек.

| Путь в настройках | Тип | Обязательный | Назначение |
| --- | --- | --- | --- |
| `ui.entity-selector.value.entities[].entityId` | `string` | да | Идентификатор типа объекта для серверного поиска провайдера |
| `ui.entity-selector.value.entities[].provider.moduleId` | `string` | да | Модуль, в котором находится класс провайдера |
| `ui.entity-selector.value.entities[].provider.className` | `string` | да | Полное имя PHP-класса провайдера |
| `ui.entity-selector.value.entities[].substitutes` | `string` | нет | Идентификатор типа объекта, вместо провайдера которого можно использовать этот провайдер. Замену включает параметр `substituteEntityId` в [EntityOptions](./dialog.md#entityoptions) |
| `ui.entity-selector.value.filters[]` | `array` | нет | [Фильтры](#nastroit-filtry-tipa-obuekta) типа объекта. У каждого фильтра обязательны ключи `id`, `entityId` и `className` |
| `ui.entity-selector.value.extensions` | `string[]` | нет | JavaScript-расширения с глобальными настройками типа объекта |
| `ui.entity-selector.readonly` | `boolean` | нет | Защищает настройку от изменения после регистрации |

## Задать глобальные настройки типа объекта

Чтобы не повторять настройки типа объекта в каждом диалоге, задайте их в JavaScript-расширении:

1. Создайте расширение, например `my.module.entity-selector`. Как это сделать, описано в статье [Расширения](../../framework/extensions.md).
2. Укажите его в ключе `extensions` при [регистрации типа объекта](#register-entity).
3. Передайте массив настроек в ключе `settings.entities` файла `config.php` этого расширения.

Ключи `dynamicLoad`, `dynamicSearch` и другие параметры из [EntityOptions](./dialog.md#entityoptions) передавайте внутри `options`. Рядом с `id` они не действуют.

**Пример.** Для типа объекта `my-project` включены загрузка и поиск на сервере, поиск по полю `code`, общие аватар, ссылка и цвет тега. Значение `code` провайдер должен записать в `customData` элемента.

```php
<?php

if (!defined('B_PROLOG_INCLUDED') || B_PROLOG_INCLUDED !== true)
{
    die();
}

return [
    'settings' => [
        'entities' => [
            [
                'id' => 'my-project',
                'options' => [
                    'dynamicLoad' => true,
                    'dynamicSearch' => true,
                    'searchFields' => [
                        [
                            'name' => 'code',
                            'type' => 'string',
                        ],
                    ],
                    'itemOptions' => [
                        'default' => [
                            'avatar' => '/local/images/project.svg',
                            'link' => '/projects/#id#/',
                        ],
                    ],
                    'tagOptions' => [
                        'default' => [
                            'textColor' => '#1066bb',
                            'bgColor' => '#bcedfc',
                        ],
                    ],
                ],
            ],
        ],
    ],
];
```

Глобальные настройки применяются к типу объекта во всех диалогах. Если тот же параметр передан в `entities` при создании `Dialog`, в этом диалоге действует значение из `entities`.

## Настроить фильтры типа объекта

Фильтр — PHP-класс, который наследует `Bitrix\UI\EntitySelector\BaseFilter` и изменяет элементы, которые вернул провайдер: при загрузке диалога, при поиске и при загрузке дочерних элементов. Используйте фильтр, когда один и тот же тип объекта нужно ограничивать по дополнительным правилам конкретного сценария.

Зарегистрируйте фильтр в том же файле `.settings.php` модуля, в ключе `ui.entity-selector`. Ключ `entityId` должен совпадать с типом объекта, к которому применяется фильтр, в `className` передайте полное имя класса фильтра. Идентификатор фильтра из ключа `id` передайте в JavaScript-настройках `entities[].filters`.

Идентификатор фильтра начинайте с идентификатора модуля, иначе модуль с классом фильтра не подключится. Если в идентификаторе модуля есть точка, отделите его двоеточием: `my.module:usersByPosition`. Идентификатор модуля без точки отделяйте точкой: `mymodule.usersByPosition`.

**Пример.** Модуль `my.module` регистрирует фильтр пользователей по должности.

```php
<?php

return [
    'ui.entity-selector' => [
        'value' => [
            'filters' => [
                [
                    'entityId' => 'user',
                    'id' => 'my.module:usersByPosition',
                    'className' => \My\Module\Integration\UI\EntitySelector\UsersByPositionFilter::class,
                ],
            ],
        ],
        'readonly' => true,
    ],
];
```

**Пример.** Диалог применяет к типу объекта `user` фильтр `my.module:usersByPosition` и передает ему должность в параметре `position`.

```js
import { Dialog } from 'ui.entity-selector';

const button = document.getElementById('user-selector-button');

if (button)
{
    const dialog = new Dialog({
        targetNode: button,
        entities: [
            {
                id: 'user',
                dynamicLoad: true,
                filters: [
                    {
                        id: 'my.module:usersByPosition',
                        options: {
                            position: 'Инженер',
                        },
                    },
                ],
            },
        ],
    });

    button.addEventListener('click', () => {
        dialog.show();
    });
}
```

Класс фильтра должен содержать:

- публичный конструктор, который принимает массив из `entities[].filters[].options` и сохраняет его в `$this->options`. Без публичного конструктора фильтр не применится, и диалог покажет все элементы,
- метод `isAvailable()`. Если он вернет `false`, фильтр не применится,
- метод `apply(array $items, Dialog $dialog)`. В `$items` передается массив элементов текущего типа объекта, которые уже добавлены в диалог.

**Пример.** Фильтр скрывает пользователей, у которых должность отличается от переданной. Должность стандартный провайдер `user` записывает в `customData` с ключом `position`.

```php
<?php

namespace My\Module\Integration\UI\EntitySelector;

use Bitrix\UI\EntitySelector\BaseFilter;
use Bitrix\UI\EntitySelector\Dialog;

final class UsersByPositionFilter extends BaseFilter
{
    public function __construct(array $options = [])
    {
        parent::__construct();

        $this->options['position'] = (string)($options['position'] ?? '');
    }

    public function isAvailable(): bool
    {
        return true;
    }

    public function apply(array $items, Dialog $dialog): void
    {
        $position = $this->getOption('position');

        foreach ($items as $item)
        {
            if ($item->getCustomData()->get('position') !== $position)
            {
                $item->setHidden();
            }
        }
    }
}
```

{% note warning "" %}

`setHidden()` только скрывает элемент в списке, его данные все равно передаются в браузер. Элементы, к которым у пользователя нет доступа, отбирайте в провайдере.

{% endnote %}

## Создать провайдер

Класс провайдера наследуется от `Bitrix\UI\EntitySelector\BaseProvider`. Минимально он должен реализовать `isAvailable()` и `getItems()`, а также публичный конструктор, который принимает массив из `entities[].options` и сохраняет его в `$this->options`. Без публичного конструктора провайдер не создается, и диалог не покажет элементы.

Разместите класс в папке `lib` модуля, чтобы его нашла автозагрузка: `/local/modules/my.module/lib/Integration/UI/EntitySelector/ProjectProvider.php`. Рядом положите класс фильтра `UsersByPositionFilter.php`. Правила размещения описаны в разделе [Разместить классы в lib/](../../framework/autoloading.md#lib-folder).

**Пример.** Провайдер показывает два проекта и ищет их по названию. Он доступен только авторизованным пользователям. Метод `addRecentItem()` выводит проект и на вкладке «Проекты», и на вкладке «Последние», с которой открывается диалог. Если добавить элементы методом `addItem()`, вкладка «Последние» будет пустой, пока у пользователя нет истории выбора.

```php
<?php

namespace My\Module\Integration\UI\EntitySelector;

use Bitrix\Main\Engine\CurrentUser;
use Bitrix\UI\EntitySelector\BaseProvider;
use Bitrix\UI\EntitySelector\Dialog;
use Bitrix\UI\EntitySelector\Item;
use Bitrix\UI\EntitySelector\SearchQuery;
use Bitrix\UI\EntitySelector\Tab;

final class ProjectProvider extends BaseProvider
{
    private const ITEMS = [
        1 => 'Проект внедрения',
        2 => 'Поддержка сайта',
    ];

    public function __construct(array $options = [])
    {
        parent::__construct();

        $this->options = $options;
    }

    public function isAvailable(): bool
    {
        return (int)CurrentUser::get()->getId() > 0;
    }

    public function getItems(array $ids): array
    {
        $items = [];

        foreach ($ids as $id)
        {
            if (!isset(self::ITEMS[$id]))
            {
                continue;
            }

            $items[] = new Item([
                'id' => $id,
                'entityId' => 'my-project',
                'title' => self::ITEMS[$id],
                'tabs' => 'projects',
            ]);
        }

        return $items;
    }

    public function fillDialog(Dialog $dialog): void
    {
        $dialog->addTab(new Tab([
            'id' => 'projects',
            'title' => 'Проекты',
        ]));

        foreach (self::ITEMS as $id => $title)
        {
            $dialog->addRecentItem(new Item([
                'id' => $id,
                'entityId' => 'my-project',
                'title' => $title,
                'tabs' => 'projects',
            ]));
        }
    }

    public function doSearch(SearchQuery $searchQuery, Dialog $dialog): void
    {
        $query = mb_strtolower($searchQuery->getQuery());

        foreach (self::ITEMS as $id => $title)
        {
            if ($query !== '' && mb_strpos(mb_strtolower($title), $query) === false)
            {
                continue;
            }

            $dialog->addItem(new Item([
                'id' => $id,
                'entityId' => 'my-project',
                'title' => $title,
                'tabs' => 'projects',
            ]));
        }
    }
}
```

`isAvailable()` должен учитывать права текущего пользователя. Если у модуля есть свои права доступа, проверьте их здесь же. Если метод вернет `false`, диалог не получит элементы этого типа.

Права на отдельные элементы проверяйте в `getItems()`, `getPreselectedItems()`, `fillDialog()`, `doSearch()` и `getChildren()`: идентификаторы приходят из браузера, и пользователь может их подменить.

## Как JavaScript связан с PHP {#js-php}

Серверная часть не вызывает все методы провайдера сразу. Нужный метод зависит от настроек, которые переданы в `Dialog`, и от действия пользователя в интерфейсе.

| JavaScript-настройка | PHP API | Что происходит |
| --- | --- | --- |
| `entities[].options` | Конструктор провайдера | Провайдер получает параметры сценария. Сохраненные в `$this->options` параметры возвращают методы `getOption()` и `getOptions()` |
| `entities[].dynamicLoad` | `BaseProvider::fillDialog(Dialog $dialog)` | Провайдер заполняет диалог элементами и вкладками при загрузке |
| `entities[].dynamicSearch` | `BaseProvider::doSearch(SearchQuery $searchQuery, Dialog $dialog)` | Провайдер добавляет найденные элементы в серверное представление диалога |
| `preselectedItems` | `BaseProvider::getPreselectedItems(array $ids)` | Провайдер возвращает данные заранее выбранных элементов по идентификаторам. Нужен хотя бы один тип объекта с `dynamicLoad: true` |
| `nodeOptions.dynamic` у элемента | `BaseProvider::getChildren(Item $parentItem, Dialog $dialog)` | Провайдер загружает дочерние элементы, когда пользователь раскрывает узел. У типа объекта должен быть включен `dynamicLoad` |
| Недавние элементы и `context` | `Dialog::getRecentItems()`, `Dialog::getGlobalRecentItems()` | Провайдер получает локальную и глобальную историю выбора пользователя. Данные недавних элементов диалог запрашивает методом `BaseProvider::getItems(array $ids)` |

По умолчанию диалог показывает только те найденные элементы, в полях которых есть поисковая строка. Если провайдер ищет по данным, которых нет в элементе, передайте в [EntityOptions](./dialog.md#entityoptions) параметр `dynamicSearchMatchMode: 'all'`.

## Методы BaseProvider {#methods}

| Метод | Что делает |
| --- | --- |
| `isAvailable()` | Возвращает `true`, если провайдер доступен текущему пользователю и сценарию |
| `getItems(array $ids)` | Возвращает массив `Item` для переданных идентификаторов |
| `getPreselectedItems(array $ids)` | Возвращает заранее выбранные элементы |
| `getOptions()` | Возвращает параметры провайдера |
| `getOption(string $option, $defaultValue = null)` | Возвращает один параметр провайдера или значение по умолчанию |
| `fillDialog(Dialog $dialog)` | Добавляет вкладки и элементы в диалог при загрузке |
| `getChildren(Item $parentItem, Dialog $dialog)` | Добавляет дочерние элементы для древовидных типов объектов |
| `doSearch(SearchQuery $searchQuery, Dialog $dialog)` | Добавляет найденные элементы при серверном поиске |
| `handleBeforeItemSave(Item $item)` | Вызывается перед сохранением выбранного элемента в недавних. Чтобы не сохранять элемент, вызовите `$item->setSaveable(false)` |

### Показать сохраненные значения {#preselected}

`getPreselectedItems()` возвращает элементы, которые уже сохранены в форме и должны отображаться как выбранные. Идентификаторы сохраненных элементов передайте в параметре `preselectedItems` диалога парами `[entityId, id]`. Условие загрузки указано в разделе [Как JavaScript связан с PHP](#js-php).

Метод используют, когда сохраненное значение нужно показать в интерфейсе, но элемент не должен попадать в обычный список выбора. Например, при редактировании записи можно показать ранее выбранного уволенного сотрудника и не показывать его во вкладке недавних элементов или в структуре компании.

Если в вашем типе объекта нет разной видимости для выбора и для уже сохраненных значений, не переопределяйте `getPreselectedItems()`. По умолчанию он возвращает те же элементы, что и `getItems()`.

**Пример.** `ProjectProvider` показывает архивный проект, только если он уже сохранен в форме. Методы `getItems()`, `fillDialog()` и `doSearch()` архивные проекты не возвращают. Добавьте в класс константу и метод.

```php
private const ARCHIVED_ITEMS = [
    3 => 'Перенос данных',
];

public function getPreselectedItems(array $ids): array
{
    $items = $this->getItems($ids);

    foreach ($ids as $id)
    {
        if (isset(self::ARCHIVED_ITEMS[$id]))
        {
            $items[] = new Item([
                'id' => $id,
                'entityId' => 'my-project',
                'title' => self::ARCHIVED_ITEMS[$id],
            ]);
        }
    }

    return $items;
}
```

### Загрузить дочерние элементы {#children}

Чтобы загружать ветки дерева по мере раскрытия, передайте родительскому элементу `nodeOptions` с ключом `dynamic`. Когда пользователь раскроет узел, диалог вызовет `getChildren()`. Дочерние элементы добавьте в `$dialog` методом `addItem()` или `addItems()`: диалог поместит их внутрь раскрытого узла.

**Пример.** Провайдер показывает на вкладке «Проекты» проект «Проект внедрения» и загружает его этапы, когда пользователь раскрывает проект. Методы заменяют `fillDialog()` в `ProjectProvider` и добавляют `getChildren()`.

```php
public function fillDialog(Dialog $dialog): void
{
    $dialog->addTab(new Tab([
        'id' => 'projects',
        'title' => 'Проекты',
    ]));

    $dialog->addItem(new Item([
        'id' => 1,
        'entityId' => 'my-project',
        'title' => 'Проект внедрения',
        'tabs' => 'projects',
        'nodeOptions' => [
            'dynamic' => true,
        ],
    ]));
}

public function getChildren(Item $parentItem, Dialog $dialog): void
{
    if ((int)$parentItem->getId() !== 1)
    {
        return;
    }

    $dialog->addItems([
        new Item([
            'id' => 11,
            'entityId' => 'my-project',
            'title' => 'Этап 1. Анализ',
        ]),
        new Item([
            'id' => 12,
            'entityId' => 'my-project',
            'title' => 'Этап 2. Настройка',
        ]),
    ]);
}
```

Чтобы этапы загружались и как сохраненные значения или недавние элементы, верните их и из `getItems()`.

### Сообщить об ошибке {#errors}

Если данные загрузить не удалось, добавьте в диалог ошибку `Bitrix\UI\EntitySelector\EntityError`. Конструктор принимает аргументы:

- `$entityId` — идентификатор типа объекта. Обязательный аргумент,
- `$message` — текст ошибки. Обязательный аргумент,
- `$code` — код ошибки: число или строка. По умолчанию `0`,
- `$customData` — дополнительные данные. По умолчанию `null`.

**Пример.** Провайдер сообщает, что хранилище проектов недоступно. `loadProjects()` — собственный метод провайдера, который возвращает массив объектов `Item`, а при сбое бросает исключение `Bitrix\Main\SystemException`. Классы `EntityError` и `SystemException` импортируйте в начале файла.

```php
public function fillDialog(Dialog $dialog): void
{
    try
    {
        $dialog->addItems($this->loadProjects());
    }
    catch (SystemException $exception)
    {
        $dialog->addError(new EntityError(
            'my-project',
            'Не удалось загрузить проекты',
            'PROJECTS_UNAVAILABLE',
        ));
    }
}
```

Диалог не выводит текст ошибки. Обработайте в JavaScript событие `Entity:onError`, оно описано в разделе [События Dialog](./dialog.md#events-dialog).

## SearchQuery {#searchquery}

`SearchQuery` содержит поисковую строку, разобранные слова запроса и флаг кеширования. Диалог создает объект и передает его в `doSearch(SearchQuery $searchQuery, Dialog $dialog)`.

| Метод | Что делает |
| --- | --- |
| `getQuery()` | Возвращает строку из слов запроса, разделенных одним пробелом |
| `getRawQuery()` | Возвращает исходную поисковую строку |
| `getQueryWords()` | Возвращает слова поискового запроса: `string[]` |
| `isCacheable()` | Возвращает `true`, если ответ можно кешировать |
| `setCacheable(bool $flag = true)` | Разрешает или запрещает кеширование текущего ответа |

## PHP Dialog {#php-dialog}

`Bitrix\UI\EntitySelector\Dialog` — серверное представление диалога. Провайдер получает объект в методах `fillDialog()`, `doSearch()` и `getChildren()` и добавляет в него элементы, вкладки, ошибки, заголовок или футер.

| Метод | Что делает |
| --- | --- |
| `getId()` | Возвращает идентификатор диалога: `string` или `null` |
| `getContext()` | Возвращает контекст недавних элементов: `string` или `null` |
| `getCurrentUserId()` | Возвращает идентификатор текущего пользователя: `int` |
| `addItem(Item $item)` | Добавляет один элемент в диалог |
| `addItems(array $items)` | Добавляет массив элементов в диалог |
| `getItemCollection()` | Возвращает коллекцию элементов диалога [ItemCollection](#itemcollection) |
| `addRecentItem(Item $item)` | Добавляет один элемент на вкладку недавних элементов |
| `addRecentItems(array $items)` | Добавляет массив элементов на вкладку недавних элементов |
| `getRecentItems()` | Возвращает недавние элементы текущего `context`: [RecentCollection](#recentcollection) |
| `getGlobalRecentItems()` | Возвращает недавние элементы из других контекстов: [RecentCollection](#recentcollection) |
| `cleanRecentItems()` | Очищает коллекцию недавних элементов диалога |
| `setHeader(string $header, array $options = [])` | Задает заголовок диалога: HTML-строку или полное имя JavaScript-класса, унаследованного от `BaseHeader` |
| `getHeader()` | Возвращает заголовок диалога: `string` или `null` |
| `setFooter(string $footer, array $options = [])` | Задает футер диалога: HTML-строку или полное имя JavaScript-класса, унаследованного от `BaseFooter` |
| `getFooter()` | Возвращает футер диалога: `string` или `null` |
| `addTab(Tab $tab)` | Добавляет вкладку в диалог |
| `getTabs()` | Возвращает вкладки диалога: массив объектов `Tab` |
| `getTab(string $tabId)` | Возвращает вкладку `Tab` по идентификатору или `null` |
| `addEntity(Entity $entity)` | Добавляет тип объекта в диалог |
| `getEntities()` | Возвращает типы объектов диалога: массив объектов `Entity` |
| `getEntity(string $entityId)` | Возвращает тип объекта `Entity` по идентификатору или `null` |
| `setCustomData(array $customData)` | Задает дополнительные данные сценария |
| `getCustomData()` | Возвращает дополнительные данные сценария: объект `Bitrix\Main\Type\Dictionary`. Одно поле читайте методом `get()` |
| `load()` | Загружает данные через провайдеры типов объектов |
| `doSearch(SearchQuery $searchQuery)` | Запускает серверный поиск по зарегистрированным типам объектов |
| `getChildren(Item $parentItem)` | Загружает дочерние элементы для переданного элемента |
| `setPreselectedItems(array $preselectedItems)` | Задает заранее выбранные элементы. Принимает массив пар `[entityId, id]` |
| `loadPreselectedItems()` | Загружает заранее выбранные элементы |
| `shouldClearUnavailableItems()` | Возвращает `true`, если недоступные элементы нужно удалить из недавних |
| `getErrors()` | Возвращает коллекцию ошибок типов объектов `EntityErrorCollection` |
| `addError(EntityError $error)` | Добавляет [ошибку типа объекта](#errors) |
| `saveRecentItems(array $recentItems)` | Сохраняет выбранные элементы в историю недавних. Принимает массив, каждый элемент которого — массив с полями [ItemOptions](./dialog.md#itemoptions) |

**Пример.** Провайдер добавляет в серверный диалог вкладку «Проекты» и один элемент на ней.

```php
public function fillDialog(Dialog $dialog): void
{
    $dialog->addTab(new Tab([
        'id' => 'projects',
        'title' => 'Проекты',
    ]));

    $dialog->addItem(new Item([
        'id' => 1,
        'entityId' => 'my-project',
        'title' => 'Проект внедрения',
        'tabs' => 'projects',
    ]));
}
```

## ItemCollection {#itemcollection}

`Bitrix\UI\EntitySelector\ItemCollection` хранит элементы диалога на сервере. Коллекцию возвращает `Dialog::getItemCollection()`.

| Метод | Что делает |
| --- | --- |
| `add(Item $item)` | Добавляет элемент в коллекцию. Возвращает `false`, если элемент с таким `entityId` и `id` уже есть |
| `get(string $entityId, $itemId)` | Возвращает элемент `Item` по идентификатору типа объекта и идентификатору элемента или `null` |
| `has(Item $item)` | Возвращает `true`, если элемент уже есть в коллекции |
| `getAll()` | Возвращает массив всех элементов |
| `count()` | Возвращает количество элементов |
| `getEntityItems(string $entityId)` | Возвращает массив элементов одного типа объекта |
| `toArray()` | Возвращает элементы как массивы для передачи на клиент |
| `toJsObject()` | Возвращает строку с JavaScript-представлением массива элементов |

## RecentCollection {#recentcollection}

`Bitrix\UI\EntitySelector\RecentCollection` хранит элементы вкладки «Последние». Коллекции создаются автоматически и доступны в провайдере через `Dialog::getRecentItems()` и `Dialog::getGlobalRecentItems()`.

Для добавления элементов во вкладку «Последние» используйте `Dialog::addRecentItem()` или `Dialog::addRecentItems()`.

| Метод | Что делает |
| --- | --- |
| `add(RecentItem $recentItem)` | Добавляет элемент в коллекцию, если такого элемента еще нет |
| `get(string $entityId, $itemId)` | Возвращает элемент `RecentItem` по идентификатору типа объекта и идентификатору элемента или `null` |
| `has(RecentItem $recentItem)` | Возвращает `true`, если элемент уже есть в коллекции |
| `clear()` | Очищает коллекцию |
| `getByItem(Item $item)` | Возвращает недавний элемент `RecentItem` по элементу диалога или `null` |
| `getAll()` | Возвращает массив всех недавних элементов |
| `count()` | Возвращает количество недавних элементов |
| `getEntityItems(string $entityId)` | Возвращает массив недавних элементов одного типа объекта |

Диалог покажет только те недавние элементы, для которых `RecentItem::isLoaded()` и `RecentItem::isAvailable()` возвращают `true`.

## RecentItem {#recentitem}

`Bitrix\UI\EntitySelector\RecentItem` представляет один элемент вкладки «Последние». Обычно объект создается внутри `Dialog::addRecentItem()` или `Dialog::addRecentItems()`.

В конструктор передается массив с полями. Обязательны `id` и `entityId`:

| Поле | Тип | Что делает |
| --- | --- | --- |
| `id` | `string` или `int` | Идентификатор элемента внутри типа объекта |
| `entityId` | `string` | Идентификатор типа объекта. Значение приводится к нижнему регистру |
| `loaded` | `boolean` | Помечает элемент как загруженный. По умолчанию `false` |
| `available` | `boolean` | Помечает элемент как доступный для показа. По умолчанию `true` |
| `lastUseDate` | `int` | Дата последнего выбора элемента — метка времени Unix |

| Метод | Что делает |
| --- | --- |
| `getId()` | Возвращает идентификатор элемента |
| `getEntityId()` | Возвращает идентификатор типа объекта |
| `getLastUseDate()` | Возвращает дату последнего выбора: `int` или `null` |
| `setLastUseDate(int $lastUseDate)` | Задает дату последнего выбора |
| `isLoaded()` | Возвращает `true`, если элемент загружен |
| `setLoaded(bool $flag)` | Задает признак загруженного элемента |
| `isAvailable()` | Возвращает `true`, если элемент доступен для показа |
| `setAvailable(bool $flag)` | Задает доступность элемента для показа |

## PHP Item {#php-item}

`Bitrix\UI\EntitySelector\Item` — серверное представление элемента. Провайдер создает такие объекты и передает их в `Dialog::addItem()` или возвращает из `getItems()` и `getPreselectedItems()`.

В конструктор передайте массив. Поля `id` и `entityId` обязательны, остальные описаны в разделе [ItemOptions](./dialog.md#itemoptions). Сортировку `contextSort` и `globalSort` конструктор не принимает: ее задает диалог по истории выбора. Форматы массивов для аватара, подписи и бейджей описаны в статье [Общие параметры](./options.md), для тега — в разделе [TagItemOptions](./tag-selector.md#tagitemoptions).

Методы `set...()` и `add...()` возвращают тот же объект `Item`, поэтому их можно вызывать цепочкой: `$item->setSubtitle('Архив')->setLocked()`.

Методы `getCaptionOptions()`, `getAvatarOptions()`, `getNodeOptions()` и `getTagOptions()` возвращают объект `Bitrix\Main\Type\Dictionary`.

| Метод | Что делает |
| --- | --- |
| `getId()` | Возвращает идентификатор элемента |
| `getEntityId()` | Возвращает идентификатор типа объекта |
| `getEntityType()` | Возвращает тип элемента внутри объекта: `string` или `null` |
| `setEntityType(string $type)` | Задает тип элемента внутри объекта |
| `getTitle()` | Возвращает заголовок: `string` |
| `setTitle($title)` | Задает заголовок |
| `getSubtitle()` | Возвращает подзаголовок: `string` или `null` |
| `setSubtitle($subtitle)` | Задает подзаголовок |
| `getSupertitle()` | Возвращает текст над заголовком: `string` или `null` |
| `setSupertitle($supertitle)` | Задает текст над заголовком |
| `getCaption()` | Возвращает подпись: `string` или `null` |
| `setCaption($caption)` | Задает подпись |
| `setCaptionOptions(array $captionOptions)` | Задает параметры подписи |
| `getCaptionOptions()` | Возвращает параметры подписи |
| `getAvatar()` | Возвращает аватар: `string` или `null` |
| `setAvatar(?string $avatar)` | Задает аватар |
| `setAvatarOptions(array $avatarOptions)` | Задает параметры аватара |
| `getAvatarOptions()` | Возвращает параметры аватара |
| `getTextColor()` | Возвращает цвет текста: `string` или `null` |
| `setTextColor(?string $textColor)` | Задает цвет текста |
| `getLink()` | Возвращает ссылку элемента: `string` или `null` |
| `setLink(?string $link)` | Задает ссылку элемента |
| `getBadges()` | Возвращает массив бейджей или `null` |
| `addBadges(array $badges)` | Добавляет бейджи |
| `setBadges(array $badges)` | Задает бейджи |
| `getTabs()` | Возвращает массив идентификаторов вкладок элемента |
| `addTab($tabId)` | Добавляет элемент на вкладку. Принимает идентификатор вкладки или массив идентификаторов |
| `getChildren()` | Возвращает дочерние элементы: [ItemCollection](#itemcollection) |
| `addChildren(array $children)` | Добавляет массив дочерних элементов |
| `addChild(Item $item)` | Добавляет дочерний элемент |
| `setNodeOptions(array $nodeOptions)` | Задает параметры DOM-узла |
| `getNodeOptions()` | Возвращает параметры DOM-узла |
| `setTagOptions(array $nodeOptions)` | Задает параметры тега |
| `getTagOptions()` | Возвращает параметры тега |
| `isSelected()` | Возвращает `true`, если элемент выбран |
| `setSelected(bool $flag = true)` | Задает выбранное состояние |
| `isSearchable()` | Возвращает `true`, если элемент участвует в поиске |
| `setSearchable(bool $flag = true)` | Управляет участием элемента в поиске |
| `isSaveable()` | Возвращает `true`, если элемент сохраняется в недавних |
| `setSaveable(bool $flag = true)` | Управляет сохранением элемента в недавних |
| `isDeselectable()` | Возвращает `true`, если с элемента можно снять выбор |
| `setDeselectable(bool $flag = true)` | Управляет возможностью снять выбор |
| `isHidden()` | Возвращает `true`, если элемент скрыт |
| `setHidden(bool $flag = true)` | Управляет видимостью |
| `isLocked()` | Возвращает `true`, если элемент заблокирован |
| `setLocked(bool $flag = true)` | Управляет блокировкой |
| `setCustomData(array $customData)` | Задает пользовательские данные элемента |
| `getCustomData()` | Возвращает пользовательские данные элемента: объект `Bitrix\Main\Type\Dictionary`. Одно поле читайте методом `get()`, например `$item->getCustomData()->get('code')` |
| `setSort(?int $sort)` | Задает сортировку |
| `getSort()` | Возвращает сортировку: `int` или `null` |
| `setDialog(Dialog $dialog)` | Привязывает элемент к серверному диалогу |
| `getDialog()` | Возвращает серверный диалог элемента |
| `toArray()` | Возвращает массив для передачи на клиент |

## PHP Tab {#php-tab}

`Bitrix\UI\EntitySelector\Tab` — серверное представление вкладки. Провайдер создает вкладки в `fillDialog()` и добавляет их в диалог через `Dialog::addTab()`.

В конструктор передайте массив с полями из раздела [TabOptions](./dialog.md#taboptions). Поле `id` обязательно: вкладку без него диалог не добавит. Заголовок, футер и заглушку на сервере можно задать только строкой: HTML-разметкой или полным именем JavaScript-класса, для заглушки — только именем класса.

`setIcon()`, `setTextColor()` и `setBgColor()` принимают массив со значениями для [состояний вкладки](./dialog.md#tab-states), например `['default' => '#525c69', 'selected' => '#2067b0']`. `setItemOrder()` принимает массив, где ключ — поле элемента, а значение — направление сортировки, например `['title' => 'asc']`.

| Метод | Что делает |
| --- | --- |
| `getId()` | Возвращает идентификатор вкладки |
| `getTitle()` | Возвращает название вкладки: `string` |
| `setTitle($title)` | Задает название вкладки |
| `getIcon()` | Возвращает иконку вкладки: `array` |
| `setIcon(array $icon)` | Задает иконку вкладки |
| `getTextColor()` | Возвращает цвет текста: `array` |
| `setTextColor(array $textColor)` | Задает цвет текста |
| `getBgColor()` | Возвращает цвет фона: `array` |
| `setBgColor(array $bgColor)` | Задает цвет фона |
| `setVisible(bool $flag)` | Управляет видимостью вкладки |
| `isVisible()` | Возвращает `true`, если вкладка видима |
| `setItemOrder(array $order)` | Задает сортировку элементов на вкладке |
| `getItemOrder()` | Возвращает сортировку элементов на вкладке: `array` |
| `setItemMaxDepth(int $depth)` | Задает максимальную глубину вложенности |
| `getItemMaxDepth()` | Возвращает максимальную глубину вложенности: `int` или `null` |
| `setStub($stub)` | Задает заглушку вкладки |
| `getStub()` | Возвращает заглушку вкладки: `boolean`, `string` или `null` |
| `setStubOptions(array $options)` | Задает параметры заглушки |
| `getStubOptions()` | Возвращает параметры заглушки: `array` или `null` |
| `setHeader(string $header, array $options = [])` | Задает заголовок вкладки |
| `getHeader()` | Возвращает заголовок вкладки: `string` или `null` |
| `enableDefaultHeader()` | Включает показ стандартного заголовка |
| `disableDefaultHeader()` | Отключает показ стандартного заголовка |
| `canShowDefaultHeader()` | Возвращает `true`, если можно показать стандартный заголовок |
| `setFooter(string $footer, array $options = [])` | Задает футер вкладки |
| `getFooter()` | Возвращает футер вкладки: `string` или `null` |
| `enableDefaultFooter()` | Включает показ стандартного футера |
| `disableDefaultFooter()` | Отключает показ стандартного футера |
| `canShowDefaultFooter()` | Возвращает `true`, если можно показать стандартный футер |
| `setShowAvatars(bool $flag)` | Управляет показом аватаров на вкладке |
| `getShowAvatars()` | Возвращает настройку показа аватаров на вкладке: `boolean` или `null` |

## PHP Entity {#php-entity}

`Bitrix\UI\EntitySelector\Entity` — серверное представление типа объекта. Сервер создает его по настройкам `entities` и связывает с провайдером.

| Метод | Что делает |
| --- | --- |
| `Entity::create(array $entityOptions)` | Создает тип объекта по массиву настроек |
| `getId()` | Возвращает идентификатор типа объекта |
| `getOptions()` | Возвращает параметры провайдера |
| `getProvider()` | Возвращает провайдер типа объекта: `BaseProvider` |
| `setProvider(BaseProvider $provider)` | Задает провайдер типа объекта |
| `getSubstituteEntityId()` | Возвращает идентификатор типа объекта-замены: `string` или `null` |
| `getFilters()` | Возвращает массив фильтров `BaseFilter` |
| `addFilter(BaseFilter $filter)` | Добавляет фильтр |
| `isSearchable()` | Возвращает `true`, если тип объекта участвует в поиске |
| `setSearchable(bool $flag = true)` | Управляет участием типа объекта в поиске |
| `hasDynamicSearch()` | Возвращает `true`, если включен серверный поиск |
| `setDynamicSearch(bool $flag = true)` | Управляет серверным поиском |
| `hasDynamicLoad()` | Возвращает `true`, если включена серверная загрузка |
| `setDynamicLoad(bool $flag = true)` | Управляет серверной загрузкой |
| `shouldFillRecentItems()` | Возвращает `true`, если провайдер может заполнять недавние элементы |

## Подключить провайдер в JavaScript

Загрузите на страницу расширение `ui.entity-selector`, как описано в [обзоре раздела](./index.md). Затем передайте тип объекта в `entities`. Для начальной загрузки используйте `dynamicLoad`, для серверного поиска — `dynamicSearch`. Остальные параметры описаны в разделе [EntityOptions](./dialog.md#entityoptions).

**Пример.** Диалог загружает проекты с сервера, ищет по ним и сразу показывает выбранным проект с идентификатором `1`.

```js
import { Dialog } from 'ui.entity-selector';

const button = document.getElementById('project-selector-button');

if (button)
{
    const dialog = new Dialog({
        targetNode: button,
        context: 'MY_MODULE_PROJECTS',
        enableSearch: true,
        entities: [
            {
                id: 'my-project',
                dynamicLoad: true,
                dynamicSearch: true,
            },
        ],
        preselectedItems: [
            ['my-project', 1],
        ],
    });

    button.addEventListener('click', () => {
        dialog.show();
    });
}
```

При открытии диалога сервер найдет провайдер типа объекта `my-project` и загрузит элементы. При поиске диалог вызовет метод `doSearch()` провайдера.

Если провайдер не подключается, проверьте:

- `entities[].id` в JavaScript совпадает с `entityId` в настройках модуля,
- модуль из `provider.moduleId` установлен, класс провайдера лежит в его папке `lib`,
- в `entityId` нет заглавных букв,
- у класса провайдера публичный конструктор,
- `isAvailable()` возвращает `true` для текущего пользователя и сценария,
- для начальной загрузки включен `dynamicLoad`, для серверного поиска — `dynamicSearch`,
- у элементов есть поле `tabs` с идентификатором существующей вкладки, иначе они не появятся в списке,
- найденные элементы содержат поисковую строку в своих полях или передан `dynamicSearchMatchMode: 'all'`,
- стандартный тип объекта не требует собственного провайдера, используйте `entityId` из статьи [Стандартные провайдеры](./standard-providers.md).
