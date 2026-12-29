---
title: "Системное меню"
description: 'Системное меню ui.system.menu. UI Bitrix Framework: класс Menu, параметры меню и пунктов, оформление MenuItemDesign, секции, заголовок, вложенное меню, дополнительная иконка, кнопка как пункт, управление меню и Vue-компонент.'
---

Системное меню — это всплывающий список пунктов, который открывается рядом с кнопкой или другим элементом страницы. В меню можно добавить секции, заголовок с иконкой и вложенные меню. Пункты поддерживают счетчики, дополнительные иконки и разные варианты оформления.

Компонент используют для контекстных действий над объектом или выбора одного варианта из короткого списка. Меню закрывается по клику вне области, по `Esc` и после клика по пункту, если это не [отключено в параметрах](#menu-parameters).

В Bitrix Framework за системное меню отвечает расширение `ui.system.menu`. В нем доступны класс `Menu` и константы для оформления пунктов, секций и заголовка. Для Vue-компонента используется отдельное расширение `ui.system.menu.vue`.

## Подключить расширение

Если вы подключаете класс `Menu` из PHP, загрузите расширение `ui.system.menu`.

```php
\Bitrix\Main\UI\Extension::load('ui.system.menu');
```

Если вы работаете в модульном JavaScript [своего расширения](../framework/extensions.md), импортируйте класс и константы из `ui.system.menu`.

```js
import { Menu, MenuItemDesign } from 'ui.system.menu';
```

В скрипте на странице без сборки после `Extension::load()` те же экспорты доступны в глобальном объекте `BX.UI.System`.

```js
const { Menu, MenuItemDesign } = BX.UI.System;
```

Для иконок в пунктах меню используйте значения `Outline` из `ui.icon-set.api.core`. Стили набора `Outline` меню подключает само. Другие наборы описаны в статье [Иконки](./icons.md).

```js
import { Outline } from 'ui.icon-set.api.core';
```

На странице без сборки `Outline` доступен после загрузки `ui.system.menu`.

```js
const { Outline } = BX.UI.IconSet;
```

## Создать меню

Чтобы создать меню, выполните основные действия:

1. Создайте экземпляр `Menu`.

2. Передайте массив `items` с пунктами меню.

3. Вызовите `show(bindElement)`, чтобы открыть меню рядом с элементом страницы.

**Пример.** Меню с двумя действиями открывается по клику на кнопку.

```js
import { Menu, MenuItemDesign } from 'ui.system.menu';

const button = document.getElementById('actions-button');

const menu = new Menu({
    items: [
        {
            id: 'edit',
            title: 'Редактировать',
            onClick: () => {
                console.log('Редактировать объект');
            },
        },
        {
            id: 'delete',
            title: 'Удалить',
            design: MenuItemDesign.Alert,
            onClick: () => {
                console.log('Удалить объект');
            },
        },
    ],
});

button.addEventListener('click', () => menu.show(button));
```

## Передать параметры меню {#menu-parameters}

Конструктор `Menu` принимает объект с параметрами меню. Все параметры необязательны.

| Параметр | Тип | Описание |
|---|---|---|
| `items` | `MenuItemOptions[]` | Массив [пунктов меню](#menu-item) |
| `bindElement` | `HTMLElement` | Элемент, рядом с которым нужно открыть меню, например кнопка. Меню использует его, если вызвать `show()` без аргумента |
| `sections` | `MenuSectionOptions[]` | Массив [секций](#menu-sections). Секция группирует пункты по значению `sectionCode` |
| `richHeader` | `object` | [Крупный заголовок](#menu-header) в верхней части меню. Объект может содержать `design`, `title`, `subtitle`, `icon` и `onClick` |
| `closeOnItemClick` | `boolean` | Закрывать меню после клика по пункту без вложенного меню. На [пункт-кнопку](#button-item) параметр не действует. По умолчанию `true` |
| `autoHide` | `boolean` | Закрывать меню по клику вне его области. По умолчанию `true` |
| `closeByEsc` | `boolean` | Закрывать меню по `Esc`. По умолчанию `true` |

Элемент для `bindElement` обычно получают из страницы через `document.getElementById()` или из Vue-шаблона через `ref`.

## Настроить пункт меню {#menu-item}

Пункт меню задается объектом внутри массива `items`.

| Параметр | Тип | Описание |
|---|---|---|
| `id` | `string` | Идентификатор пункта. Используется, чтобы отличать пункты при обновлении списка |
| `title` | `string` | Основной текст пункта. HTML-теги выводятся как текст |
| `subtitle` | `string` | Дополнительный текст под названием. HTML-теги выводятся как текст |
| `onClick` | `Function` | Обработчик клика по пункту. Вызывается без аргументов |
| `design` | `string` | Оформление пункта, значение из [MenuItemDesign](#menu-item-design) |
| `sectionCode` | `string` | Код секции, в которой нужно вывести пункт |
| `icon` | `string` | Иконка справа, например значение `Outline` из набора [иконок](./icons.md) |
| `svg` | `SVGElement` | SVG-элемент справа. Используется, если не передан `icon` |
| `badgeText` | `object` | Короткий текстовый бейдж рядом с названием. Объект содержит `title` и необязательный `color` с цветом в формате CSS |
| `isSelected` | `boolean` | Состояние выбора. Значение `true` показывает галочку, `false` оставляет место под галочку пустым. Если параметр не передан, места под галочку нет |
| `isLocked` | `boolean` | Значок замка перед названием. По умолчанию замка нет |
| `counter` | `object` | Параметры [счетчика ui.cnt](./ui-counter.md). Для простого счетчика передайте `value`. Без `value` или с нулевым значением счетчик не показывается. По умолчанию счетчик красный, `CounterColor.DANGER` |
| `extraIcon` | `object` | [Дополнительная иконка](#extra-icon) справа. Объект содержит `icon`, `onClick` и необязательный `isSelected` |
| `subMenu` | `object` | Параметры [вложенного меню](#submenu). Объект принимает те же параметры, что и `Menu` |
| `closeOnSubItemClick` | `boolean` | Закрывать родительское меню после клика по пункту вложенного меню. По умолчанию `true` |
| `uiButtonOptions` | `object` | Параметры [кнопки ui.buttons](./ui-buttons.md), если [пункт выводится кнопкой](#button-item). Для простой кнопки передайте `text` и `onclick` |

**Пример.** Меню показывает пункты с разным оформлением, бейджами, счетчиками, иконками и вложенным меню. Первые два пункта стоят вне секций, остальные распределены по трем секциям.

```js
import { Menu, MenuItemDesign, MenuSectionDesign } from 'ui.system.menu';
import { Outline } from 'ui.icon-set.api.core';

const targetElement = document.getElementById('menu-button');

const subMenu = {
    items: [
        { id: 'nested', title: 'Вложенный пункт' },
    ],
};

const createItem = ({ id, sectionCode, subtitle, design, extraIconSelected = true }) => ({
    id,
    sectionCode,
    title: 'Название',
    subtitle,
    design,
    badgeText: {
        title: 'новое',
    },
    isLocked: true,
    isSelected: true,
    extraIcon: {
        icon: Outline.BOOKMARK,
        isSelected: extraIconSelected,
        onClick: () => {
            console.log('Дополнительная иконка', id);
        },
    },
    counter: {
        value: 1,
    },
    icon: Outline.PERSON,
    subMenu,
});

const menu = new Menu({
    sections: [
        {
            code: 'accent',
            title: 'Секция с акцентом',
            design: MenuSectionDesign.Accent,
        },
        {
            code: 'default',
            title: 'Обычная секция',
        },
        {
            code: 'other',
        },
    ],
    items: [
        createItem({
            id: 'default',
            subtitle: 'Подназвание (Default)',
            extraIconSelected: false,
        }),
        createItem({
            id: 'accent-1',
            subtitle: 'Подназвание (Accent1)',
            design: MenuItemDesign.Accent1,
        }),
        createItem({
            id: 'accent-2',
            sectionCode: 'accent',
            subtitle: 'Подназвание (Accent2)',
            design: MenuItemDesign.Accent2,
        }),
        createItem({
            id: 'alert',
            sectionCode: 'accent',
            subtitle: 'Подназвание (Alert)',
            design: MenuItemDesign.Alert,
        }),
        createItem({
            id: 'bitrix-gpt',
            sectionCode: 'default',
            subtitle: 'Подназвание (BitrixGPT)',
            design: MenuItemDesign.Copilot,
        }),
        createItem({
            id: 'disabled',
            sectionCode: 'default',
            subtitle: 'Подназвание (Disabled)',
            design: MenuItemDesign.Disabled,
            extraIconSelected: false,
        }),
        {
            id: 'recommended',
            sectionCode: 'other',
            subMenu,
            title: 'Название',
            subtitle: 'Подназвание',
            badgeText: {
                title: 'рекомендуется',
                color: '#0B66FF',
            },
        },
        {
            id: 'delete',
            sectionCode: 'other',
            title: 'Удалить',
            icon: Outline.TRASHCAN,
            design: MenuItemDesign.Alert,
        },
    ],
});

menu.show(targetElement);
```

![](./_images/system-menu-2.png){width=427px height=644px}

## Выбрать оформление пункта {#menu-item-design}

Оформление меняет цвет текста и служебных иконок пункта. Используйте константы `MenuItemDesign`, а не строковые значения.

-  `MenuItemDesign.Default` — обычный пункт без цветового акцента: темный текст и нейтральные служебные иконки. Используется для нейтральных действий.

-  `MenuItemDesign.Accent1` — окрашивает служебные иконки в основной акцентный цвет, но оставляет текст нейтральным. Подходит для действия, которое нужно выделить без усиления текста.

-  `MenuItemDesign.Accent2` — окрашивает текст и служебные иконки в основной акцентный цвет. Подходит для основного или рекомендуемого действия в меню.

-  `MenuItemDesign.Alert` — окрашивает текст и служебные иконки в красный цвет. Используется для опасного или критичного действия, например удаления.

-  `MenuItemDesign.Copilot` — окрашивает текст и служебные иконки в цвета BitrixGPT. Используйте для действий, связанных с BitrixGPT.

-  `MenuItemDesign.Disabled` — окрашивает текст и служебные иконки в приглушенный серый цвет, чтобы показать недоступный пункт.

`MenuItemDesign.Disabled` меняет оформление пункта и не открывает вложенное меню при наведении. Этот режим не отменяет обработчик `onClick`. Если пункт не должен выполнять действие, не передавайте ему обработчик или обработайте блокировку в своем коде.

## Добавить секции {#menu-sections}

Секции помогают разделить пункты по группам. У секции должен быть `code`, а у пункта — такой же `sectionCode`.

```js
import { Menu, MenuSectionDesign } from 'ui.system.menu';

const menu = new Menu({
    sections: [
        {
            code: 'main',
            title: 'Основные действия',
            design: MenuSectionDesign.Accent,
        },
        {
            code: 'service',
            title: 'Служебные действия',
        },
    ],
    items: [
        {
            id: 'open',
            sectionCode: 'main',
            title: 'Открыть',
            onClick: () => {},
        },
        {
            id: 'copy-link',
            sectionCode: 'service',
            title: 'Скопировать ссылку',
            onClick: () => {},
        },
    ],
});
```

Секция без `title` отделяется от предыдущих пунктов линией. Пункты без `sectionCode` выводятся до секций. Если секция указана, но в ней нет пунктов, компонент ее не выводит.

Оформление секции задает параметр `design`. Доступные варианты:

-  `MenuSectionDesign.Default` — обычный заголовок секции: небольшой серый текст и разделитель.

-  `MenuSectionDesign.Accent` — акцентный заголовок секции: текст крупнее и плотнее, разделитель остается нейтральным.

## Добавить заголовок меню {#menu-header}

Параметр `richHeader` добавляет верхний блок с крупной иконкой, заголовком, подзаголовком и необязательной иконкой справа. Крупную иконку задает `design` (`MenuRichHeaderDesign.Copilot` и другие значения), а `icon` — это иконка справа, рядом с заголовком: в примере ниже там стрелка `Outline.CHEVRON_RIGHT_L`.

```js
import { Menu, MenuRichHeaderDesign } from 'ui.system.menu';
import { Outline } from 'ui.icon-set.api.core';

const menu = new Menu({
    richHeader: {
        design: MenuRichHeaderDesign.Copilot,
        title: 'BitrixGPT',
        subtitle: 'Помощник',
        icon: Outline.CHEVRON_RIGHT_L, // Иконка справа; крупную задает design
        onClick: () => {
            console.log('Открыть раздел BitrixGPT');
        },
    },
    items: [
        {
            id: 'create-text',
            title: 'Создать текст',
            onClick: () => {},
        },
    ],
});
```

Доступные варианты оформления:

-  `MenuRichHeaderDesign.Default` — обычный заголовок с мягким синим фоном, синей иконкой и акцентным цветом текста.

-  `MenuRichHeaderDesign.Copilot` — заголовок в цветах BitrixGPT: фиолетовый фон, фиолетовая иконка и акцентный цвет текста. Используйте для сценариев BitrixGPT.

Если `subtitle`, `icon` или `onClick` не переданы, соответствующая часть заголовка не используется.

## Добавить вложенное меню {#submenu}

Чтобы открыть вложенное меню при наведении, передайте в пункт параметр `subMenu`.

```js
import { Menu } from 'ui.system.menu';

const menu = new Menu({
    items: [
        {
            id: 'move',
            title: 'Переместить',
            subMenu: {
                items: [
                    {
                        id: 'move-to-active',
                        title: 'В активные',
                        onClick: () => {},
                    },
                    {
                        id: 'move-to-archive',
                        title: 'В архив',
                        onClick: () => {},
                    },
                ],
            },
        },
    ],
});
```

Если у пункта есть `subMenu`, клик по нему не закрывает родительское меню — параметр `closeOnItemClick` его не затрагивает. Закрытие при клике по пункту вложенного меню управляется отдельным параметром `closeOnSubItemClick` у родительского пункта.

## Добавить дополнительную иконку {#extra-icon}

Клик по `extraIcon` вызывает только обработчик этой иконки и не вызывает `onClick` основного пункта. Всегда передавайте `extraIcon.onClick`, без него клик по иконке завершится ошибкой JavaScript. Меню после клика по дополнительной иконке остается открытым.

```js
import { Menu } from 'ui.system.menu';
import { Outline } from 'ui.icon-set.api.core';

const menu = new Menu({
    items: [
        {
            id: 'filter',
            title: 'Фильтр',
            extraIcon: {
                icon: Outline.CHEVRON_RIGHT_L,
                isSelected: true,
                onClick: () => {
                    console.log('Настроить фильтр');
                },
            },
            onClick: () => {
                console.log('Выбрать фильтр');
            },
        },
    ],
});
```

По умолчанию дополнительная иконка появляется при наведении на пункт. Чтобы показывать ее постоянно, передайте `extraIcon.isSelected: true`.

## Использовать кнопку как пункт меню {#button-item}

Если нужно встроить кнопку из `ui.buttons`, передайте параметры кнопки в `uiButtonOptions`.

В этом режиме компонент не использует стандартные параметры пункта `title`, `subtitle`, `icon`, `counter` и `onClick`.

Параметры кнопки задают текст и обработчик клика. Меню после клика по кнопке остается открытым, поэтому закройте его в обработчике методом `close()`.

```js
import { Menu } from 'ui.system.menu';

const menu = new Menu({
    items: [
        {
            id: 'create',
            uiButtonOptions: {
                text: 'Создать',
                onclick: () => {
                    console.log('Создать объект');
                    menu.close();
                },
            },
        },
    ],
});
```

## Управлять меню

Используйте методы `Menu`, чтобы обновлять пункты, пересчитывать положение и закрывать уже созданное меню.

-  `show(bindElement)` — показывает меню рядом с переданным элементом или рядом с `bindElement` из параметров.

-  `close()` — закрывает текущее меню.

-  `destroy()` — удаляет меню и вложенные меню. Чтобы снова показать меню после `destroy()`, создайте новый экземпляр `Menu`.

-  `updateItems(itemsOptions)` — заменяет список пунктов в уже созданном меню. Метод не пересчитывает положение меню.

-  `adjustPositionTree()` — пересчитывает положение открытого меню и всех его открытых вложенных меню. Вызывайте метод после `updateItems()` у открытого меню и после того, как элемент, к которому привязано меню, сдвинулся на странице. Если меню не открыто или удалено, метод ничего не делает.

**Пример.** Меню статусов остается открытым после выбора пункта, переносит галочку на выбранный статус и пересчитывает положение.

```js
import { Menu } from 'ui.system.menu';

const statuses = [
    { id: 'draft', title: 'Черновик' },
    { id: 'published', title: 'Опубликовано' },
];

const createItems = (selectedId) => statuses.map(({ id, title }) => ({
    id,
    title,
    isSelected: id === selectedId,
    onClick: () => {
        menu.updateItems(createItems(id));
        menu.adjustPositionTree();
    },
}));

const menu = new Menu({
    closeOnItemClick: false,
    items: createItems('draft'),
});

const button = document.getElementById('status-button');
button.addEventListener('click', () => menu.show(button));
```

## Использовать Vue-компонент

В расширении `ui.system.menu.vue` доступен Vue-компонент `BMenu`. Он принимает `options` с теми же параметрами, что и класс `Menu`. Меню открывается, когда компонент появляется на странице, поэтому управляйте им через `v-if`.

Когда меню закрывается, `BMenu` вызывает событие `close`.

Если Vue-компонент используется на странице, загрузите расширение `ui.system.menu.vue` из PHP.

```php
\Bitrix\Main\UI\Extension::load('ui.system.menu.vue');
```

В скрипте на странице без сборки компонент доступен как `BX.UI.System.Menu.BMenu`. В модульном JavaScript импортируйте компонент `BMenu`.

```js
import { BMenu } from 'ui.system.menu.vue';

export const ActionsMenu = {
    components: { BMenu },
    data()
    {
        return {
            isMenuShown: false,
        };
    },
    computed: {
        menuOptions()
        {
            return {
                bindElement: this.$refs.actionsButton,
                items: [
                    {
                        id: 'edit',
                        title: 'Редактировать',
                        onClick: () => {},
                    },
                ],
            };
        },
    },
    template: `
        <button ref="actionsButton" @click="isMenuShown = true">
            Действия
        </button>
        <BMenu
            v-if="isMenuShown"
            :options="menuOptions"
            @close="isMenuShown = false"
        />
    `,
};
```

{% note tip "" %}

Подробнее о работе с Vue в Bitrix Framework читайте в статье [Vue.js](../advanced/vue.md).

{% endnote %}

## Связанные материалы

-  [Счетчики](./ui-counter.md)

-  [Кнопки](./ui-buttons.md)

-  [Иконки](./icons.md)

-  [Всплывающие окна и меню main.popup](./main-popup.md)
