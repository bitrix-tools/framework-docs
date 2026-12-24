---
title: Общие параметры в ui.entity-selector
description: "Общие параметры ui.entity-selector: TextNodeOptions, AvatarOptions, CaptionOptions, BadgesOptions, ItemBadgeOptions, HeaderOptions и FooterOptions."
---

В этой статье описаны общие структуры параметров для диалога, элементов, вкладок и тегов. Эти структуры используют несколько классов `ui.entity-selector`.

Параметры, которые относятся только к `Dialog`, описаны в статье [Dialog](./dialog.md). Параметры, которые относятся только к `TagSelector`, описаны в статье [TagSelector](./tag-selector.md).

Общие структуры используются в параметрах `ItemOptions`, `TagItemOptions`, `TabOptions`, `TagSelectorOptions`, `HeaderOptions` и `FooterOptions`.

Выбирайте уровень настройки по сценарию. Для одного элемента задавайте параметр в самом элементе. Для всех элементов типа объекта используйте параметры из [EntityOptions](./dialog.md#entityoptions).

- `itemOptions.default` — параметры всех элементов типа, например `itemOptions: { default: { avatarOptions: { bgColor: '#e7f5ff' } } }`.
- `tagOptions.default` — параметры всех тегов типа в том же формате.
- `badgeOptions` — массив бейджей. Каждый бейдж содержит поля `ItemBadgeOptions` и условие `conditions`, например `badgeOptions: [{ title: 'Новый', conditions: { status: 'new' } }]`. Бейдж появится у элемента, если значения в его `customData` совпали с `conditions`, например `customData: { status: 'new' }`. Без `conditions` бейдж не выводится.

В примерах ниже классы импортируются из расширения `ui.entity-selector`. Как загрузить его на страницу, описано в статье [Обзор ui.entity-selector](./index.md).

```js
import { Dialog, TagSelector, DefaultFooter } from 'ui.entity-selector';

const button = document.getElementById('project-button');
```

`button` — кнопка, рядом с которой открывается диалог. Чтобы показать диалог из примера, вызовите `dialog.show()`. Элементы в примерах привязаны к вкладке недавних элементов параметром `tabs: 'recents'`. Элемент без вкладки в списке не появится.

Поля общих структур передаются только там, где нужно переопределить стандартное отображение. Обязательные поля сценарных объектов описаны в статьях [Dialog](./dialog.md#dialogoptions) и [TagSelector](./tag-selector.md#tagselectoroptions).

## TextNodeOptions

`TextNodeOptions` задает текстовое или HTML-содержимое для заголовков, подзаголовков, подписей и бейджей. Передайте объект в поле `title`, `subtitle`, `supertitle` или `caption` элемента, а для бейджа — в его поле `title`. Все поля элемента описаны в разделе [ItemOptions](./dialog.md#itemoptions).

| Параметр | Тип | Описание |
| --- | --- | --- |
| `text` | `string` | Текст или HTML-строка |
| `type` | `string` | Тип содержимого, `'text'` или `'html'`. Значение передавайте строчными буквами. Без параметра или с другим значением строка выводится как текст, HTML-теги в ней не обрабатываются |

{% note warning "" %}

Передавайте `type: 'html'` только для доверенной HTML-строки. Для пользовательского ввода используйте `type: 'text'` или строку.

{% endnote %}

**Пример.** Диалог выводит название проекта жирным шрифтом.

```js
const dialog = new Dialog({
    targetNode: button,
    items: [
        {
            id: 1,
            entityId: 'project',
            tabs: 'recents',
            title: {
                text: '<b>Проект внедрения</b>',
                type: 'html',
            },
        },
    ],
});
```

## AvatarOptions

`AvatarOptions` задает визуальные параметры аватара элемента или тега. Передайте их в поле `avatarOptions` элемента или тега.

В поля с CSS-значениями передавайте только значения, которые ожидает соответствующее CSS-свойство. Для изображений используйте только доверенные адреса.

| Параметр | Тип | Описание |
| --- | --- | --- |
| `bgSize` | `string` | CSS-значение размера фонового изображения |
| `bgColor` | `string` | Цвет фона |
| `bgImage` | `string` | CSS-значение фонового изображения, например `url('/upload/project.svg')`. Путь без `url()` не сработает |
| `border` | `string` | CSS-значение рамки |
| `borderRadius` | `string` | CSS-значение скругления |
| `outline` | `string` | CSS-значение внешней рамки |
| `outlineOffset` | `string` | CSS-смещение внешней рамки |
| `icon` | `string` | Имя иконки из набора [ui.icon-set](../icons.md), например `o-folder`. Загрузите расширение набора, в который входит иконка |
| `iconColor` | `string` | Цвет иконки. Действует вместе с `icon` |

**Пример.** Тег проекта выводится с синей иконкой папки на голубом фоне. Для примера загрузите расширение `ui.icon-set.outline`.

```js
const selector = new TagSelector({
    items: [
        {
            id: 1,
            entityId: 'project',
            title: 'Проект внедрения',
            avatarOptions: {
                bgColor: '#e7f5ff',
                icon: 'o-folder',
                iconColor: '#1d6fd6',
            },
        },
    ],
});

selector.renderTo(document.getElementById('project-selector'));
```

## CaptionOptions

`CaptionOptions` задает отображение подписи элемента или DOM-узла элемента.

Текст подписи передайте в поле `caption` элемента, а параметры отображения — в поле `captionOptions`. Чтобы настроить подпись отдельного DOM-узла, передайте `captionOptions` внутри `ItemOptions.nodeOptions`.

| Параметр | Тип | Описание |
| --- | --- | --- |
| `fitContent` | `boolean` | Запрещает подписи растягиваться на свободную ширину |
| `maxWidth` | `number` или `string` | Максимальная ширина подписи |
| `justifyContent` | `'left'`, `'right'` или `'center'` | Выравнивание подписи |

**Пример.** Подпись элемента занимает не больше 120 пикселей.

```js
const dialog = new Dialog({
    targetNode: button,
    items: [
        {
            id: 1,
            entityId: 'project',
            tabs: 'recents',
            title: 'Проект внедрения',
            caption: 'На согласовании',
            captionOptions: {
                maxWidth: 120,
            },
        },
    ],
});
```

## BadgesOptions

`BadgesOptions` задает отображение группы бейджей элемента.

Параметры группы бейджей передавайте в `ItemOptions.badgesOptions`, если нужно настроить расположение всех бейджей элемента.

| Параметр | Тип | Описание |
| --- | --- | --- |
| `fitContent` | `boolean` | Запрещает группе бейджей растягиваться на свободную ширину |
| `maxWidth` | `number` или `string` | Максимальная ширина группы бейджей |
| `justifyContent` | `'left'`, `'right'` или `'center'` | Выравнивание группы бейджей |

## ItemBadgeOptions

`ItemBadgeOptions` задает один бейдж элемента.

Бейджи передаются в `ItemOptions.badges`. Для текста бейджа используйте строку или `TextNodeOptions`; HTML-содержимое передавайте только для доверенной разметки.

| Параметр | Тип | Описание |
| --- | --- | --- |
| `title` | `string` или `TextNodeOptions` | Текст бейджа |
| `textColor` | `string` | Цвет текста бейджа |
| `bgColor` | `string` | Цвет фона бейджа |
| `border` | `string` | CSS-значение рамки бейджа |

```js
const dialog = new Dialog({
    targetNode: button,
    items: [
        {
            id: 1,
            entityId: 'project',
            tabs: 'recents',
            title: 'Проект внедрения',
            badges: [
                {
                    title: 'Новый',
                    bgColor: '#e7f5ff',
                    textColor: '#1d6fd6',
                },
            ],
        },
    ],
});
```

## HeaderOptions и FooterOptions

`HeaderOptions` и `FooterOptions` — объекты с параметрами, которые получает класс заголовка или футера.

Строку в `content`, `header` или `footer` используйте для доверенной статической разметки. Если содержимое зависит от пользовательского ввода, создавайте DOM-узел и передавайте пользовательский текст как текстовое содержимое, а не как HTML-строку.

Для `DefaultHeader` и `DefaultFooter` доступны параметры:

| Параметр | Тип | Описание |
| --- | --- | --- |
| `content` | `string`, `HTMLElement` или `HTMLElement[]` | Содержимое заголовка или футера |
| `containerClass` | `string` | CSS-класс контейнера |
| `containerStyles` | `Object` | CSS-стили контейнера |

Пользовательский класс заголовка или футера наследуйте от `DefaultHeader`, `DefaultFooter`, `BaseHeader` или `BaseFooter`. В классе на основе `DefaultHeader` или `DefaultFooter` переопределите `getContent()`. В классе на основе `BaseHeader` или `BaseFooter` переопределите `render()`, метод должен вернуть DOM-узел. Собственные параметры читайте через `getOption()`.

`header` и `footer` принимают строку, DOM-узел, массив DOM-узлов или класс. Если передан класс, параметры из `headerOptions` или `footerOptions` доступны через метод `getOption()`.

```js
class ProjectFooter extends DefaultFooter
{
    getContent()
    {
        return this.getOption('label', 'Создать проект');
    }
}

const dialog = new Dialog({
    targetNode: button,
    footer: ProjectFooter,
    footerOptions: {
        label: 'Добавить проект',
    },
});
```
