---
title: TagSelector в ui.entity-selector
description: "TagSelector в ui.entity-selector: сценарии использования, связь с Dialog, конструктор, параметры, JS-классы и события поля с тегами."
---

`TagSelector` показывает выбранные элементы в виде тегов. Виджет можно использовать отдельно или связать с `Dialog`, чтобы пользователь выбирал элементы из диалога.

TagSelector подходит для множественного выбора участников, наблюдателей и связанных объектов, где выбранные значения должны оставаться видимыми в форме.

Параметры селектора описаны в разделе [TagSelectorOptions](#tagselectoroptions), настройки связанного диалога — в статьях [Dialog](./dialog.md) и [DialogOptions](./dialog.md#dialogoptions).

<a id="create-tagselector"></a>

## Создать TagSelector

Как загрузить расширение на страницу, описано в [обзоре раздела](./index.md).

Передайте контейнер в `renderTo()`. Начальные теги можно задать в `items`.

**Пример.** Поле показывает тег, который нельзя удалить, и кнопку «Добавить».

```js
import { TagSelector } from 'ui.entity-selector';

const container = document.getElementById('observers-selector');

if (container)
{
    const selector = new TagSelector({
        multiple: true,
        addButtonCaption: 'Добавить',
        items: [
            {
                id: 1,
                entityId: 'user',
                title: 'Иван Петров',
                deselectable: false,
            },
        ],
        events: {
            onBeforeTagRemove: (event) => {
                const { tag } = event.getData();

                if (!tag.isDeselectable())
                {
                    event.preventDefault();
                }
            },
        },
    });

    selector.renderTo(container);
}
```

Каждый тег показывает заголовок элемента и кнопку удаления, если удаление разрешено. `multiple` по умолчанию `true`, поэтому в поле можно добавить несколько тегов.

По клику на кнопку «Добавить» селектор показывает текстовое поле. Чтобы вместе с ним открывался список для выбора, [свяжите селектор с Dialog](#link-dialog).

![Поле TagSelector с тремя тегами и кнопкой добавления](./_images/tag-selector.png){width=525px height=101px}

На изображении показано поле с тремя тегами, которые можно удалить, и кнопкой добавления.

Тег, как и элемент диалога, определяется парой `entityId` и `id`. В примере удаление запрещено двумя способами:

- `deselectable: false` скрывает кнопку удаления и не дает удалить тег с клавиатуры,
- обработчик `onBeforeTagRemove` отменяет удаление из кода, например вызов `removeTag()`.

<a id="link-dialog"></a>

## Связать TagSelector с Dialog

Если передать `dialogOptions`, `TagSelector` создаст связанный `Dialog`. При выборе элемента в диалоге тег добавится в поле, а при удалении тега выбор снимется в диалоге. Клик по кнопке добавления откроет диалог.

**Пример.** Поле выбора наблюдателей загружает пользователей с сервера и выводит в консоль элемент, с которого сняли выбор.

```js
import { TagSelector } from 'ui.entity-selector';

const container = document.getElementById('observers-selector');

if (container)
{
    const selector = new TagSelector({
        multiple: true,
        addButtonCaption: 'Выбрать',
        dialogOptions: {
            targetNode: container,
            context: 'MY_MODULE_OBSERVERS',
            enableSearch: true,
            entities: [
                {
                    id: 'user',
                    dynamicLoad: true,
                    dynamicSearch: true,
                },
            ],
            preselectedItems: [
                ['user', 1],
            ],
            events: {
                'Item:onDeselect': (event) => {
                    const { item } = event.getData();

                    console.log(item.getEntityId(), item.getId());
                },
            },
        },
    });

    selector.renderTo(container);
}
```

`dialogOptions.targetNode` задает элемент, рядом с которым откроется диалог. В примере это контейнер поля. Без `targetNode` диалог откроется рядом с самим полем тегов.

`context` разделяет историю недавних элементов, поэтому для каждой формы задавайте свое значение. `enableSearch` включает строку поиска. Остальные параметры диалога описаны в разделе [DialogOptions](./dialog.md#dialogoptions), события, например `Item:onDeselect`, — в разделе [События Dialog](./dialog.md#events-dialog).

Для стандартных типов объектов используйте `entityId` из статьи [Стандартные провайдеры](./standard-providers.md). Для собственного типа объекта зарегистрируйте [провайдер данных](./data-providers.md), чтобы `dynamicLoad`, `dynamicSearch` и `preselectedItems` могли получить данные с сервера.

<a id="single-tag"></a>

### Поле с одним тегом

Чтобы пользователь мог выбрать только один элемент, передайте `multiple: false` в `TagSelector`. Связанный диалог получит то же значение. Параметр `dialogOptions.multiple` не действует: селектор заменяет его своим `multiple`.

**Пример.** Поле хранит один проект. Новый выбор заменяет прежний тег.

```js
import { TagSelector } from 'ui.entity-selector';

const container = document.getElementById('project-selector');

if (container)
{
    const selector = new TagSelector({
        multiple: false,
        textBoxAutoHide: true,
        dialogOptions: {
            targetNode: container,
            dropdownMode: true,
            tabs: [
                {
                    id: 'projects',
                    title: 'Проекты',
                },
            ],
            items: [
                {
                    id: 1,
                    entityId: 'project',
                    title: 'Проект внедрения',
                    tabs: 'projects',
                },
                {
                    id: 2,
                    entityId: 'project',
                    title: 'Поддержка сайта',
                    tabs: 'projects',
                },
            ],
        },
    });

    selector.renderTo(container);
}
```

Параметр `tabs` привязывает элемент к вкладке диалога. Без него элемент не появится в списке. `dropdownMode: true` показывает диалог как выпадающий список без вкладки недавних элементов.

После выбора диалог закроется, а кнопка «Добавить» сменится на «Изменить». `textBoxAutoHide: true` скрывает текстовое поле, когда оно теряет фокус, и возвращает кнопку.

## Передать выбранные элементы

Для локальных данных используйте `TagSelector.items` или `dialogOptions.selectedItems`.

| Что нужно сделать | Где передать | Что передавать |
| --- | --- | --- |
| Показать готовые локальные теги | `TagSelector.items` | Объекты с `id`, `entityId`, `title` и параметрами тега |
| Открыть диалог с локально выбранными элементами | `dialogOptions.selectedItems` | Полные локальные элементы [ItemOptions](./dialog.md#itemoptions) |
| Загрузить выбранные элементы с сервера | `dialogOptions.preselectedItems` | Пары `[entityId, id]` и тип объекта в `dialogOptions.entities` |

Если у поля есть связанный диалог, элементы из `TagSelector.items` и `dialogOptions.selectedItems` появятся в поле и будут отмечены в диалоге. Передайте их одним из двух способов.

В примерах ниже класс `TagSelector` импортирован из `ui.entity-selector`, `container` — DOM-элемент, в котором нужно показать поле, `selector` — созданный экземпляр `TagSelector`.

**Пример.** Поле показывает тег из данных, которые уже есть на странице.

```js
const selector = new TagSelector({
    items: [
        {
            id: 1,
            entityId: 'user',
            title: 'Иван Петров',
        },
    ],
});

selector.renderTo(container);
```

Если данные выбранных элементов должен вернуть провайдер, передайте идентификаторы в `dialogOptions.preselectedItems` и подключите тип объекта в `dialogOptions.entities` с параметром `dynamicLoad: true`. Без загрузки с сервера теги не появятся.

**Пример.** Диалог загружает двух пользователей по идентификаторам, а поле показывает их теги.

```js
const selector = new TagSelector({
    dialogOptions: {
        targetNode: container,
        entities: [
            {
                id: 'user',
                dynamicLoad: true,
            },
        ],
        preselectedItems: [
            ['user', 1],
            ['user', 2],
        ],
    },
});

selector.renderTo(container);
```

`preselectedItems` содержит пары `[entityId, id]`. Провайдер вернет данные элементов в методе `getPreselectedItems()`. Связь `preselectedItems` с PHP-провайдером описана в статье [Провайдеры данных](./data-providers.md#js-php).

<a id="submit-form"></a>

## Отправить выбранные значения с формой

`TagSelector` не создает поля формы, поэтому добавьте выбранные значения в запрос сами. Получите теги методом `getTags()` и передайте `entityId` и `id` каждого тега.

**Пример.** Перед отправкой формы код добавляет в данные запроса все выбранные теги. Элемент `container` расположен внутри формы.

```js
const form = container.closest('form');

form.addEventListener('formdata', (event) => {
    selector.getTags().forEach((tag) => {
        event.formData.append('OBSERVERS[]', `${tag.getEntityId()}:${tag.getId()}`);
    });
});
```

Сервер получит массив `OBSERVERS` со строками вида `user:1`. Событие `formdata` срабатывает при отправке формы и при вызове `new FormData(form)`, поэтому код подходит и для AJAX-запроса.

Если тегов нет, ключа `OBSERVERS` в запросе не будет. Обработайте этот случай на сервере как пустой выбор.

{% note warning "" %}

Пока диалог загружает `preselectedItems`, `getTags()` возвращает пустой массив. Если отправить форму в этот момент, сохраненный выбор потеряется.

{% endnote %}

**Пример.** Поле загружает выбранные элементы через `preselectedItems`. Форма не отправляется, пока загрузка не завершится.

```js
form.addEventListener('submit', (event) => {
    if (!selector.getDialog().isLoaded())
    {
        event.preventDefault();
    }
});
```

На сервере проверьте, что текущий пользователь может выбрать переданные элементы: данные запроса можно подменить.

<a id="text-input"></a>

## Настроить ввод

`showTextBox` показывает текстовое поле. В обработчиках `onInput`, `onEnter` и `onMetaEnter` можно обработать ввод и создать теги программно.

**Пример.** По нажатию Enter введенный текст становится тегом.

```js
const selector = new TagSelector({
    showTextBox: true,
    placeholder: 'Введите название',
    events: {
        onEnter: (event) => {
            const selector = event.getTarget();
            const title = selector.getTextBoxValue().trim();

            if (title !== '')
            {
                selector.addTag({
                    id: Date.now(),
                    entityId: 'manual',
                    title,
                });

                selector.clearTextBox();
            }
        },
    },
});

selector.renderTo(container);
```

В примере `Date.now()` создает временный локальный идентификатор, а `clearTextBox()` очищает поле после добавления тега. Если тег связан с серверным объектом, используйте постоянный `id` этого объекта.

## Ограничить доступность селектора

Выберите параметр и его значение по тому, что должен видеть и делать пользователь.

| Параметр | Что меняется | Когда использовать |
| --- | --- | --- |
| `readonly: true` | Скрывает кнопки добавления, создания и удаления, а также текстовое поле. Видны только теги | Когда форму нужно показать без редактирования выбора |
| `locked: true` | Оставляет кнопки видимыми, но поле не реагирует на клики и клавиатуру | Когда нужно временно заблокировать поле на время внешнего действия |
| `deselectable: false` | Скрывает кнопку удаления у конкретного тега или у всех тегов | Когда часть выбранных значений должна остаться в форме |

Параметры ограничивают действия пользователя. Методы `addTag()` и `removeTag()` продолжают работать. После создания поля блокировкой управляют методы `lock()` и `unlock()`, режимом чтения — `setReadonly()`.

**Пример.** Поле блокируется на время сохранения и снова становится доступным, когда запрос завершится.

```js
selector.lock();

saveObservers(selector.getTags()).finally(() => {
    selector.unlock();
});
```

`saveObservers()` — функция вашего модуля, которая отправляет данные на сервер и возвращает `Promise`.

<a id="constructor"></a>

## Конструктор TagSelector

`new TagSelector(selectorOptions)` принимает объект настроек [TagSelectorOptions](#tagselectoroptions). Пример есть в разделе [Создать TagSelector](#create-tagselector).

<a id="constructor-options"></a>

## Параметры конструктора

В конструктор `TagSelector` передается объект `TagSelectorOptions`. Для начальных тегов внутри него используется структура `TagItemOptions`.

<a id="tagselectoroptions"></a>

### TagSelectorOptions

`TagSelectorOptions` описывает поле с тегами и связь с диалогом.

Все параметры `TagSelectorOptions` необязательны. Для выбора тегов через диалог передайте `dialogOptions`. Для локальных начальных тегов используйте `items`.

| Параметр | Тип | Описание |
| --- | --- | --- |
| `id` | `string` | Идентификатор селектора |
| `items` | `TagItemOptions[]` | Начальные теги |
| `dialogOptions` | [DialogOptions](./dialog.md#dialogoptions) | Параметры связанного `Dialog` |
| `multiple` | `boolean` | Разрешает несколько тегов в поле и несколько выбранных элементов в связанном диалоге. По умолчанию `true` |
| `readonly` | `boolean` | Показывает теги без возможности изменить выбор. По умолчанию `false` |
| `locked` | `boolean` | Блокирует интерактивность селектора. По умолчанию `false` |
| `deselectable` | `boolean` | Разрешает удалять теги. По умолчанию `true` |
| `showAddButton` | `boolean` | Показывает кнопку добавления. По умолчанию `true` |
| `showCreateButton` | `boolean` | Показывает кнопку создания. Действие по клику задайте в обработчике [onCreateButtonClick](#events-tagselector), сама кнопка ничего не создает. По умолчанию `false` |
| `showTextBox` | `boolean` | Показывает текстовое поле. По умолчанию `false` |
| `addButtonCaption` | `string` | Текст кнопки добавления, пока в селекторе нет тегов. По умолчанию «Добавить» |
| `addButtonCaptionMore` | `string` | Текст кнопки добавления, когда в селекторе уже есть теги. По умолчанию «Добавить», при `multiple: false` — «Изменить» |
| `createButtonCaption` | `string` | Текст кнопки создания. По умолчанию «Создать» |
| `placeholder` | `string` | Текст в пустом текстовом поле. По умолчанию пустая строка |
| `maxHeight` | `number` | Максимальная высота селектора в пикселях. По умолчанию не ограничена |
| `textBoxAutoHide` | `boolean` | Скрывает текстовое поле и показывает кнопку добавления, когда поле теряет фокус или пользователь нажимает Enter. По умолчанию `false` |
| `textBoxWidth` | `string` или `number` | Минимальная ширина текстового поля. Число задает пиксели |
| `tagAvatar` | `string` | Путь к аватару тега по умолчанию |
| `tagMaxWidth` | `number` | Максимальная ширина тега в пикселях |
| `tagTextColor` | `string` | Цвет текста тега |
| `tagBgColor` | `string` | Цвет фона тега |
| `tagFontWeight` | `string` | Насыщенность шрифта тега |
| `tagClickable` | `boolean` | Меняет курсор над тегами на указатель. По умолчанию `false` |
| `events` | `Object` | Обработчики событий селектора |

Фон, скругление и другие параметры аватара задайте в `avatarOptions` тега или сразу для всех тегов одного типа объекта — в `tagOptions.default` внутри `dialogOptions.entities`. Структура `entities` описана в разделе [EntityOptions](./dialog.md#entityoptions).

**Пример.** У тегов проектов аватар получает фон и скругление.

```js
const selector = new TagSelector({
    dialogOptions: {
        targetNode: container,
        entities: [
            {
                id: 'project',
                dynamicLoad: true,
                tagOptions: {
                    default: {
                        avatarOptions: {
                            bgColor: '#e8f4ff',
                            borderRadius: '4px',
                        },
                    },
                },
            },
        ],
    },
});

selector.renderTo(container);
```

<a id="tagitemoptions"></a>

### TagItemOptions

`TagItemOptions` описывает один тег в `TagSelector`. Параметры `id` и `entityId` обязательны.

Остальные параметры `TagItemOptions` необязательные. Если не передать `title`, тег не получит текст для отображения. Если не передать параметры внешнего вида, селектор использует настройки тега по умолчанию из `TagSelectorOptions`.

| Параметр | Тип | Описание |
| --- | --- | --- |
| `id` | `string`, `number` | Идентификатор тега внутри типа объекта |
| `entityId` | `string` | Идентификатор типа объекта. Конструктор требует непустую строку |
| `entityType` | `string` | Тип элемента внутри объекта. По умолчанию `default` |
| `title` | `string` или [TextNodeOptions](./options.md#textnodeoptions) | Текст тега |
| `avatar` | `string` | Путь к аватару |
| `avatarOptions` | [AvatarOptions](./options.md#avataroptions) | Параметры аватара |
| `textColor` | `string` | Цвет текста |
| `bgColor` | `string` | Цвет фона |
| `fontWeight` | `string` | Насыщенность шрифта |
| `link` | `string` | Ссылка тега. Открывается в новой вкладке браузера |
| `onclick` | `Function` | Обработчик клика по тегу. Получает экземпляр `TagItem` |
| `clickable` | `boolean` | Меняет курсор над тегом на указатель. Обработчик `onclick` работает и без этого параметра |
| `maxWidth` | `number` | Максимальная ширина тега в пикселях |
| `deselectable` | `boolean` | Разрешает удалить тег. По умолчанию действует значение `deselectable` селектора |
| `animate` | `boolean` | Включает анимацию появления тега при вызове `addTag()`. По умолчанию `true` |
| `customData` | `Object` | Дополнительные данные сценария |

<a id="classes-tagselector"></a>

## JS-классы TagSelector

| Класс | Что делает |
| --- | --- |
| `TagSelector` | Управляет полем с тегами, текстовым вводом, кнопками и связанным диалогом |
| `TagItem` | Представляет один тег внутри `TagSelector` |

<a id="js-tagselector"></a>

### TagSelector

В таблицах ниже аргументы методов указаны в скобках. `node` — DOM-элемент для отрисовки, `tagOptions` — объект `TagItemOptions`, `item` — экземпляр `TagItem` или объект `{ id, entityId }`, `animate` — флаг анимации удаления, по умолчанию `true`. Методы `get*` возвращают текущее значение, методы `set*` изменяют настройку селектора.

**Отображение и связь с Dialog**

| Метод | Что делает |
| --- | --- |
| `renderTo(node)` | Отрисовывает селектор внутри DOM-элемента |
| `isRendered()` | Возвращает `true`, если селектор уже отрисован |
| `getDialog()` | Возвращает связанный диалог или `null`, если селектор создан без диалога |

**Пример.** Код отрисовывает селектор и сразу открывает связанный диалог.

```js
const selector = new TagSelector({
    dialogOptions: {
        targetNode: container,
        entities: [
            {
                id: 'user',
                dynamicLoad: true,
            },
        ],
    },
});

selector.renderTo(container);
selector.getDialog().show();
```

**Теги**

| Метод | Что делает |
| --- | --- |
| `getTags()` | Возвращает все теги селектора |
| `getTag(tagItem)` | Возвращает тег по экземпляру `TagItem` или по объекту `{ id, entityId }`. Если тега нет, возвращает `null` |
| `addTag(tagOptions)` | Добавляет тег и возвращает `TagItem`. Если такой тег уже есть или обработчик отменил добавление, возвращает `null` |
| `removeTag(item, animate)` | Удаляет тег из селектора, если обработчик `onBeforeTagRemove` не отменил удаление |
| `removeTags()` | Удаляет все теги |

`addTag()` добавляет только тег и не отмечает элемент в связанном диалоге. Чтобы изменились и поле, и диалог, выберите элемент диалога.

**Пример.** Код выбирает элемент, который уже добавлен в диалог или загружен с сервера. Если элемента нет, `getItem()` возвращает `null`.

```js
const item = selector.getDialog().getItem(['project', 1]);

if (item)
{
    item.select();
}
```

**Пример.** Код добавляет один тег и удаляет другой.

```js
selector.addTag({
    id: 2,
    entityId: 'user',
    title: 'Мария Иванова',
});

selector.removeTag({
    id: 1,
    entityId: 'user',
});
```

**Состояние и поведение**

| Метод | Что делает |
| --- | --- |
| `isMultiple()` | Возвращает `true`, если разрешено несколько тегов |
| `setReadonly(flag)` | Управляет режимом только для чтения |
| `isReadonly()` | Возвращает `true`, если включен режим только для чтения |
| `setLocked(flag)` | Управляет блокировкой ввода |
| `lock()` | Блокирует ввод |
| `unlock()` | Разблокирует ввод |
| `isLocked()` | Возвращает `true`, если ввод заблокирован |
| `setDeselectable(flag)` | Управляет возможностью удалять теги по умолчанию |
| `isDeselectable()` | Возвращает `true`, если теги можно удалять по умолчанию |

**Текстовое поле**

| Метод | Что делает |
| --- | --- |
| `getTextBox()` | Возвращает DOM-элемент текстового поля |
| `getTextBoxValue()` | Возвращает текущее значение текстового поля |
| `clearTextBox()` | Очищает текстовое поле |
| `showTextBox()` | Показывает текстовое поле |
| `hideTextBox()` | Скрывает текстовое поле |
| `focusTextBox()` | Переводит фокус в текстовое поле |
| `setTextBoxAutoHide(autoHide)` | Включает или выключает автоскрытие текстового поля |
| `getTextBoxWidth()` | Возвращает ширину текстового поля |
| `setTextBoxWidth(width)` | Задает ширину текстового поля |
| `getPlaceholder()` | Возвращает текст в пустом текстовом поле |
| `setPlaceholder(text)` | Задает текст в пустом текстовом поле |

Пример с методами `getTextBoxValue()` и `clearTextBox()` приведен в разделе [Настроить ввод](#text-input).

**Кнопки**

| Метод | Что делает |
| --- | --- |
| `getAddButton()` | Возвращает DOM-элемент кнопки добавления |
| `getAddButtonLink()` | Возвращает DOM-элемент ссылки кнопки добавления |
| `getAddButtonCaption()` | Возвращает текст кнопки добавления |
| `setAddButtonCaption(caption)` | Задает текст кнопки добавления |
| `getAddButtonCaptionMore()` | Возвращает текст кнопки добавления, когда есть теги |
| `setAddButtonCaptionMore(caption)` | Задает текст кнопки добавления, когда есть теги |
| `toggleAddButtonCaption()` | Переключает текущий текст кнопки добавления |
| `getActualButtonCaption()` | Возвращает текущий текст кнопки добавления |
| `showAddButton()` | Показывает кнопку добавления |
| `hideAddButton()` | Скрывает кнопку добавления |
| `getCreateButton()` | Возвращает DOM-элемент кнопки создания |
| `showCreateButton()` | Показывает кнопку создания |
| `hideCreateButton()` | Скрывает кнопку создания |
| `getCreateButtonCaption()` | Возвращает текст кнопки создания |
| `setCreateButtonCaption(caption)` | Задает текст кнопки создания |

**Оформление тегов по умолчанию**

Методы `setTag*` сразу меняют и уже показанные теги, если у тега не задано собственное значение. Исключение — `setTagClickable()`.

| Метод | Что делает |
| --- | --- |
| `getTagAvatar()` | Возвращает аватар тега по умолчанию |
| `setTagAvatar(avatar)` | Задает аватар тега по умолчанию |
| `getTagMaxWidth()` | Возвращает максимальную ширину тега по умолчанию |
| `setTagMaxWidth(width)` | Задает максимальную ширину тега по умолчанию |
| `getTagTextColor()` | Возвращает цвет текста тега по умолчанию |
| `setTagTextColor(color)` | Задает цвет текста тега по умолчанию |
| `getTagBgColor()` | Возвращает цвет фона тега по умолчанию |
| `setTagBgColor(color)` | Задает цвет фона тега по умолчанию |
| `getTagFontWeight()` | Возвращает насыщенность шрифта тега по умолчанию |
| `setTagFontWeight(weight)` | Задает насыщенность шрифта тега по умолчанию |
| `getTagClickable()` | Возвращает значение `tagClickable` |
| `setTagClickable(flag)` | Задает значение `tagClickable` для тегов, которые добавят позже |
| `getMaxHeight()` | Возвращает максимальную высоту селектора |
| `getMinHeight()` | Возвращает минимальную высоту селектора |
| `setMaxHeight(height)` | Задает максимальную высоту селектора |

<a id="js-tagitem"></a>

### TagItem

`TagItem` представляет тег. Экземпляр создает метод `TagSelector.addTag()`, существующий тег возвращают `getTag()` и `getTags()`.

Методы `set*` меняют данные тега. Чтобы изменение появилось на странице, вызовите `render()`.

| Метод | Что делает |
| --- | --- |
| `getId()` | Возвращает идентификатор тега |
| `getEntityId()` | Возвращает идентификатор типа объекта |
| `getEntityType()` | Возвращает тип тега внутри объекта |
| `getSelector()` | Возвращает родительский `TagSelector` |
| `getTitle()` | Возвращает текст тега |
| `setTitle(title)` | Задает текст тега |
| `getAvatar()` | Возвращает аватар тега |
| `setAvatar(avatar)` | Задает аватар тега |
| `getAvatarOption(option)` | Возвращает параметр аватара |
| `setAvatarOption(option, value)` | Задает параметр аватара |
| `setAvatarOptions(options)` | Задает параметры аватара [AvatarOptions](./options.md#avataroptions) |
| `getTextColor()` | Возвращает цвет текста |
| `setTextColor(color)` | Задает цвет текста |
| `getBgColor()` | Возвращает цвет фона |
| `setBgColor(color)` | Задает цвет фона |
| `getFontWeight()` | Возвращает насыщенность шрифта |
| `setFontWeight(weight)` | Задает насыщенность шрифта |
| `getMaxWidth()` | Возвращает максимальную ширину |
| `setMaxWidth(width)` | Задает максимальную ширину |
| `setDeselectable(flag)` | Управляет возможностью удалить тег |
| `isDeselectable()` | Возвращает `true`, если тег можно удалить |
| `setClickable(flag)` | Задает значение `clickable` |
| `isClickable()` | Возвращает `true`, если для тега включен `clickable` |
| `getLink()` | Возвращает ссылку тега |
| `getOnclick()` | Возвращает обработчик клика по тегу |
| `getCustomData()` | Возвращает пользовательские данные тега |
| `render()` | Перерисовывает тег в DOM |
| `remove(animate)` | Убирает DOM-элемент тега, но не удаляет тег из селектора. Возвращает `Promise`. Чтобы удалить тег, используйте `TagSelector.removeTag()` |
| `show()` | Анимирует появление тега. Возвращает `Promise` |
| `getContainer()` | Возвращает DOM-элемент тега |
| `getContentContainer()` | Возвращает DOM-элемент содержимого тега |
| `getAvatarContainer()` | Возвращает DOM-элемент аватара |
| `getTitleContainer()` | Возвращает DOM-элемент текста тега |
| `getRemoveIcon()` | Возвращает DOM-элемент иконки удаления |
| `isRendered()` | Возвращает `true`, если тег отрисован |

<a id="events-tagselector"></a>

## События TagSelector

Передайте обработчики в параметр `events`. События приходят через объект `BaseEvent`, данные доступны через `event.getData()`, экземпляр `TagSelector` — через `event.getTarget()`.

Для начальных тегов из `items` и `dialogOptions.selectedItems` события добавления в обработчики `events` не приходят.

События `onBeforeTagAdd` и `onBeforeTagRemove` можно отменять через `event.preventDefault()`. Остальные события используйте для реакции на действие, а не для отмены. В данных `tag` и `item` передаются объекты `TagItem`, `event` — DOM-событие исходного действия.

**Пример.** Поле принимает не больше трех тегов и выводит в консоль каждый добавленный тег.

```js
const selector = new TagSelector({
    events: {
        onBeforeTagAdd: (event) => {
            if (event.getTarget().getTags().length >= 3)
            {
                event.preventDefault();
            }
        },
        onAfterTagAdd: (event) => {
            const { tag } = event.getData();

            console.log(tag.getEntityId(), tag.getId());
        },
    },
});

selector.renderTo(container);
```

Пример подходит для поля без диалога. Если отменить `onBeforeTagAdd` в поле со связанным диалогом, тег не появится, но элемент останется выбранным в диалоге. В таком поле отменяйте [событие диалога](./dialog.md#events-dialog) `Item:onBeforeSelect` в `dialogOptions.events`.

| Событие | Данные события | Когда происходит |
| --- | --- | --- |
| `onBeforeTagAdd` | `tag` | При добавлении тега, до подтверждения |
| `onTagAdd` | `tag` | Сразу после добавления тега, до анимации появления |
| `onAfterTagAdd` | `tag` | После анимации появления тега |
| `onBeforeTagRemove` | `tag` | При удалении тега, до подтверждения |
| `onTagRemove` | `tag` | Сразу после удаления тега, до анимации исчезновения |
| `onAfterTagRemove` | `tag` | После анимации исчезновения тега |
| `TagItem:onClick` | `item` | При клике по тегу |
| `onContainerClick` | `event` | При клике по контейнеру селектора |
| `onInput` | `event` | При вводе текста |
| `onBlur` | `event` | При потере фокуса текстовым полем |
| `onKeyUp` | `event` | При отпускании клавиши |
| `onEnter` | `event` | При нажатии Enter |
| `onMetaEnter` | `event` | При нажатии Enter с Meta или Ctrl |
| `onKeyDown` | `event` | При нажатии клавиши |
| `onAddButtonClick` | `event` | При клике по кнопке добавления |
| `onCreateButtonClick` | `event` | При клике по кнопке создания |

Полный пример поля с диалогом приведен в разделе [Связать TagSelector с Dialog](#link-dialog).
