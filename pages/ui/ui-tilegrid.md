---
title: Сетка плиток ui.tilegrid
description: 'Сетка плиток ui.tilegrid. UI Bitrix Framework: классы BX.TileGrid.Grid и BX.TileGrid.Item, размер плиток и CSS-раскладка cssLayout, методы appendItems, removeItem, restoreItem и redraw, выбор мышью и клавиатурой, перетаскивание, события и вывод плиток компонентом main.ui.grid.'
---

Расширение `ui.tilegrid` выводит объекты плитками. Сетка рассчитывает число плиток в ряду, обрабатывает выбор мышью и клавиатурой, добавляет и удаляет плитки, поддерживает перетаскивание одних плиток на другие. Содержимое плитки собирает ваш JavaScript-класс.

Используйте плитки, когда объект узнают по изображению или короткой карточке, например в списке документов или шаблонов. Если значения нужно сравнивать по колонкам, выведите [таблицу ui.data-grid](./data-grid/index.md).

Плитки выводят двумя способами:

-  классом `BX.TileGrid.Grid`, если список целиком готовит страница,

-  компонентом `main.ui.grid` в режиме плиток, если нужна постраничная подгрузка.

Режим плиток описан в разделе [Вывести плитки компонентом main.ui.grid](#component).

## Подключить расширение {#load}

Загрузите расширение в PHP до вывода страницы.

```php
\Bitrix\Main\UI\Extension::load('ui.tilegrid');
```

Классы сетки доступны в глобальном объекте `BX.TileGrid`. В собственном JS-расширении напишите `import 'ui.tilegrid';` без имен классов и обращайтесь к ним так же, через `BX.TileGrid`. Подробнее о сборке — в статье [Расширения](../framework/extensions.md).

Часть возможностей требует дополнительных расширений:

-  `dnd` — для перетаскивания и метода `restoreItem()`,

-  `main.loader` — для индикатора загрузки.

**Пример.** Код загружает сетку со всеми возможностями.

```php
\Bitrix\Main\UI\Extension::load(['ui.tilegrid', 'dnd', 'main.loader']);
```

{% note warning "" %}

Для перетаскивания загружайте расширение `dnd`, а не `dd`. Расширение `dd` подключает другой скрипт. Если в сетке есть плитки для перетаскивания, без `dnd` она не выведется, а метод `draw()` завершится ошибкой `jsDD is not defined`.

{% endnote %}

## Вывести плитки {#render}

Чтобы вывести сетку, выполните три действия:

1. Создайте класс плитки, который наследует `BX.TileGrid.Item`. В методе `getContent()` верните DOM-элемент с содержимым.

2. Создайте объект `BX.TileGrid.Grid` и передайте ему контейнер, данные и полное имя класса плитки.

3. Вызовите метод `draw()` один раз. Второй вызов продублирует плитки.

**Пример.** Страница выводит три документа плитками высотой 120 пикселей и шириной от 200 пикселей.

```php
<?php
\Bitrix\Main\UI\Extension::load('ui.tilegrid');

$documents = [
    ['id' => 1, 'title' => 'Инструкция', 'status' => 'Черновик'],
    ['id' => 2, 'title' => 'Регламент', 'status' => 'На согласовании'],
    ['id' => 3, 'title' => 'Отчет', 'status' => 'Утвержден'],
];
?>
<style>
.document-tile {
    box-sizing: border-box;
    height: 100%;
    padding: 16px;
    border: 1px solid #dfe0e3;
    border-radius: 8px;
    background: #fff;
}
</style>

<div id="documents"></div>

<script>
BX.ready(() => {
    class DocumentTile extends BX.TileGrid.Item
    {
        constructor(options)
        {
            super(options);

            this.title = options.title;
            this.status = options.status;
        }

        getContent()
        {
            return BX.Tag.render`
                <div class="document-tile">
                    <div>${BX.Text.encode(this.title)}</div>
                    <div>${BX.Text.encode(this.status)}</div>
                </div>
            `;
        }
    }

    BX.namespace('BX.MyModule');
    BX.MyModule.DocumentTile = DocumentTile;

    const grid = new BX.TileGrid.Grid({
        id: 'documents-grid',
        container: document.getElementById('documents'),
        itemType: 'BX.MyModule.DocumentTile',
        items: <?= \Bitrix\Main\Web\Json::encode($documents) ?>,
        itemHeight: 120,
        itemMinWidth: 200,
    });

    grid.draw();
});
</script>
```

В следующих примерах `grid` — объект этой сетки. Размещайте их код в том же обработчике `BX.ready()` после вызова `draw()`, в другом скрипте переменная `grid` недоступна. Если пример сам создает сетку или объявляет класс `DocumentTile`, замените им соответствующую часть этого кода.

Базовый класс не сохраняет дополнительные данные, например `title` и `status`. Сохраните их в конструкторе своего класса.

У плитки нет фона, рамки и внутренних отступов, поэтому задайте их в своих стилях. Элемент из `getContent()` по умолчанию занимает высоту своего содержимого. Чтобы он заполнил плитку, укажите для него `height: 100%`.

Сетка вызывает `getContent()` до того, как плитка появится на странице. Если коду нужны размеры элемента, переопределите в классе метод `afterRender()`, он срабатывает после вставки плитки.

{% note warning "" %}

Метод `BX.Tag.render` вставляет строки как HTML. Пропускайте данные через `BX.Text.encode()`, иначе разметка из названия документа попадет на страницу.

{% endnote %}

### Параметры сетки {#options}

*Обязательные параметры обозначены \*.*

| Параметр | Тип | Описание |
|---|---|---|
| `id`\* | `string` | Идентификатор сетки. Сетка присваивает его как `id` своему элементу, поэтому он должен быть уникальным на странице и не совпадать с `id` контейнера. Начните его с латинской буквы и используйте буквы, цифры, дефис и подчеркивание |
| `container`\* | `HTMLElement` | Элемент, в который сетка добавляет плитки |
| `items`\* | `object[]` | Данные плиток. Для пустого списка передайте `[]` |
| `itemType` | `string` | Полное имя класса плитки в глобальной области, например `BX.MyModule.DocumentTile`. Если класс не найден или передан не строкой, сетка выводит пустые плитки |
| `itemMinWidth` | `number` | Минимальная ширина плитки в пикселях. По ней сетка рассчитывает число плиток в ряду |
| `itemHeight` | `number` | Высота плитки в пикселях. Без параметра плитка квадратная |
| `sizeRatio` | `string` | Высота плитки в процентах от ширины, например `'55%'`. Не действует вместе с `itemHeight` |
| `tileSize` | `string` | Значение `xl` включает крупные плитки. Параметр `itemMinWidth` при этом не учитывается |
| `tileMargin` | `number` | Отступ с каждой стороны плитки в пикселях, между соседними плитками он удваивается. По умолчанию `9`. Значение `0` сетка заменяет на `9` |
| `cssLayout` | `boolean` | Значение `true` включает раскладку на CSS Grid. По умолчанию `false`. Подробнее — в разделе [Включить CSS-раскладку](#css-layout) |
| `checkBoxing` | `boolean` | Значение `true` добавляет на плитки флажки. По умолчанию флажков нет |
| `generatorEmptyBlock` | `function` | Возвращает элемент, который сетка показывает вместо пустого списка. Подробнее — в разделе [Оформить пустой список](#empty) |

### Поля плитки {#item-options}

В элементе массива `items` передайте поля сетки и любые данные, которые нужны вашему классу.

*Обязательные поля обозначены \*.*

| Поле | Тип | Описание |
|---|---|---|
| `id`\* | `string` или `number` | Идентификатор объекта. Сетка не проверяет уникальность, поэтому не передавайте два объекта с одним `id` |
| `itemType` | `string` | Имя класса для этой плитки. Позволяет вывести в одной сетке плитки разного вида, например папки и документы |
| `isDraggable` | `boolean` | Значение `true` разрешает перетаскивать плитку. По умолчанию `false` |
| `isDroppable` | `boolean` | Значение `true` разрешает перетаскивать другие плитки на эту. По умолчанию `false` |

## Настроить размер плиток {#size}

Число плиток в ряду зависит от ширины контейнера. С параметром `itemMinWidth` сетка размещает столько плиток, сколько помещается с учетом отступов, и растягивает их на всю ширину. Без него число плиток определяют размер плиток и ширина контейнера.

| Размер | Ширина контейнера и число плиток в ряду |
|---|---|
| Обычный | До 720 пикселей — 3, до 990 — 4, до 1100 — 5, больше 1100 — 6 |
| Крупный, `tileSize: 'xl'` | До 990 пикселей — 2, до 1200 — 3, больше 1200 — 4 |

![Четыре документа в контейнере одной ширины: обычные плитки стоят по три в ряду, крупные — по две](./_images/ui-tilegrid.png){width=640px height=695px}

Чтобы переключить размер после вывода, вызовите метод `changeTileSize()`. Значение `xl` включает крупные плитки, любое другое возвращает обычный размер.

**Пример.** Код переключает сетку `grid` на крупные плитки.

```js
grid.changeTileSize('xl');
```

### Включить CSS-раскладку {#css-layout}

Параметр `cssLayout: true` размещает плитки средствами CSS Grid. Он доступен с версии 26.800.0 модуля `ui`.

| Условие | Обычная раскладка | CSS-раскладка |
|---|---|---|
| Меняется только ширина контейнера, например открылась боковая колонка | Оставляет прежнее число плиток, пока не изменится размер окна или код не вызовет `redraw()` | Пересчитывает число плиток в ряду |
| Ширина контейнера не больше `itemMinWidth` вместе с отступами плитки | Сжимает плитки до нулевой ширины, и содержимое не помещается | Выводит одну плитку в ряду на ширину контейнера |

Включайте CSS-раскладку, если страницу открывают на узких экранах или контейнер меняет ширину без изменения окна.

**Пример.** Сетка с минимальной шириной плитки 300 пикселей помещает плитки и в контейнер шириной 250 пикселей. Массив `documents` содержит данные плиток.

```js
const grid = new BX.TileGrid.Grid({
    id: 'documents-grid',
    container: document.getElementById('documents'),
    itemType: 'BX.MyModule.DocumentTile',
    items: documents,
    itemHeight: 120,
    itemMinWidth: 300,
    cssLayout: true,
});

grid.draw();
```

## Изменить состав плиток {#update}

Методы меняют уже выведенную сетку, поэтому вызывайте их после `draw()`.

| Метод | Что делает |
|---|---|
| `appendItem(item)` | Добавляет одну плитку в конец |
| `appendItems(items)` | Добавляет массив плиток в конец за одну операцию. Доступен с версии 26.800.0 модуля `ui` |
| `removeItem(item)` | Удаляет плитку и вызывает событие `TileGrid.Grid:onItemRemove`. Принимает объект плитки, а не идентификатор |
| `restoreItem(item)` | Возвращает удаленную плитку на прежнее место. Доступен с версии 26.800.0 модуля `ui` |
| `redraw(items)` | Заменяет все плитки новыми и сбрасывает выбор |
| `getItem(id)` | Возвращает объект плитки или `undefined`, если плитки с таким `id` нет |
| `countItems()` | Возвращает число плиток |

Методы `appendItem()`, `appendItems()` и `redraw()` принимают данные в том же формате, что и параметр `items`.

**Пример.** Код добавляет в сетку `grid` два документа и удаляет документ с идентификатором `1`.

```js
grid.appendItems([
    { id: 4, title: 'Заявка', status: 'Черновик' },
    { id: 5, title: 'Протокол', status: 'Утвержден' },
]);

const item = grid.getItem(1);
if (item)
{
    grid.removeItem(item);
}
```

Если сетка пуста, методы добавления не убирают заглушку пустого списка. Вместо них вызовите `redraw()`, а затем `unSetHeightContainer()`: он снимает с сетки фиксированную высоту.

**Пример.** Функция добавляет документы и в пустую, и в заполненную сетку.

```js
function addDocuments(grid, documents)
{
    if (grid.countItems() > 0)
    {
        grid.appendItems(documents);

        return;
    }

    grid.redraw(documents);
    grid.unSetHeightContainer();
}
```

### Обновить одну плитку {#update-item}

Чтобы обновить одну плитку, добавьте метод в свой класс и меняйте в нем элемент плитки, который возвращает `getContainer()`. Готового метода у сетки нет.

**Пример.** Методы `getContent()` и `rename()` класса `DocumentTile` выводят и меняют название документа.

```js
getContent()
{
    return BX.Tag.render`
        <div class="document-tile">
            <div class="document-tile-title">${BX.Text.encode(this.title)}</div>
            <div>${BX.Text.encode(this.status)}</div>
        </div>
    `;
}

rename(title)
{
    this.title = title;
    this.getContainer().querySelector('.document-tile-title').textContent = title;
}
```

После сохранения на сервере найдите плитку методом `getItem()` и вызовите у нее `rename()`.

### Удалить объект на сервере и вернуть плитку при ошибке {#restore}

Сетка удаляет плитку только со страницы. Объект на сервере удалите в обработчике события `TileGrid.Grid:onItemRemove`. Оно срабатывает и при вызове `removeItem()`, и при нажатии клавиши `Delete`.

Если сервер вернул ошибку, верните плитку методом `restoreItem()`. Для него загрузите расширение `dnd`, даже если плитки не перетаскивают. Метод собирает плитку заново через `getContent()`, снимает с нее выбор и не вызывает событий.

После `restoreItem()` вызовите `unSetHeightContainer()`, чтобы снять с сетки фиксированную высоту.

**Пример.** Код удаляет документ действием контроллера модуля. При ошибке он возвращает плитку и показывает [уведомление](./ui-notification.md). Для примера загрузите расширения `ui.tilegrid`, `dnd` и `ui.notification`.

```js
BX.addCustomEvent(grid, 'TileGrid.Grid:onItemRemove', (item) => {
    BX.ajax.runAction('my:module.Document.delete', {
        data: {
            id: item.getId(),
        },
    }).catch(() => {
        grid.restoreItem(item);
        grid.unSetHeightContainer();

        BX.UI.Notification.Center.notify({
            content: 'Не удалось удалить документ',
        });
    });
});
```

Событие срабатывает до того, как сетка исключит плитку из списка. Поэтому вызывайте `restoreItem()` после ответа сервера, а не сразу в обработчике.

Замените `my:module.Document.delete` действием своего контроллера и проверяйте в нем права на удаление. Как создать действие, описано в разделе [Настроить AJAX-контроллер](../framework/controllers.md#http-ajax).

Чтобы перед удалением клавишей появлялся запрос, добавьте код из раздела [Подтвердить или отключить удаление клавишей](#disable-delete).

Метод `restoreItem()` возвращает `true`, если плитка вернулась в сетку, и `false` в трех случаях:

-  плитку не удаляли или уже вернули,

-  после удаления сетку перерисовали методом `redraw()`,

-  в сетке уже есть плитка с таким же `id`.

### Оформить пустой список {#empty}

Когда в сетке нет плиток, она показывает значок пустого документа. Чтобы вывести свое сообщение, верните элемент из функции `generatorEmptyBlock`.

**Пример.** Сетка без данных выводит текст «Нет документов».

```js
const grid = new BX.TileGrid.Grid({
    id: 'documents-grid',
    container: document.getElementById('documents'),
    itemType: 'BX.MyModule.DocumentTile',
    items: [],
    generatorEmptyBlock: () => BX.Tag.render`<div>Нет документов</div>`,
});

grid.draw();
```

### Показать загрузку {#loader}

Пока страница получает новые данные, затемните плитки и покажите индикатор. Загрузите для него расширение [main.loader](./main-loader.md).

**Пример.** Функция запрашивает документы у контроллера и обновляет сетку. Действие `my:module.Document.list` возвращает в ключе `items` массив в формате параметра `items`.

```js
function reloadDocuments(grid)
{
    const loader = grid.getLoader();
    const stopLoading = () => {
        loader.hide();
        grid.unSetFadeContainer();
    };

    grid.setFadeContainer();
    grid.showLoader();

    BX.ajax.runAction('my:module.Document.list').then(
        (response) => {
            stopLoading();
            grid.redraw(response.data.items);
            grid.unSetHeightContainer();
        },
        stopLoading,
    );
}
```

Метод `getLoader()` создает индикатор, поэтому вызовите его до `showLoader()`. Метод `setFadeContainer()` делает плитки полупрозрачными и отключает на них клики, а `unSetFadeContainer()` возвращает обычный вид.

## Обработать выбор плиток {#select}

Пользователь выбирает плитки мышью и клавиатурой, дополнительный код для этого не нужен.

| Действие | Результат |
|---|---|
| Клик по плитке | Выбирает плитку и снимает выбор с остальных. Если включен множественный выбор, работает как клик с `Ctrl` |
| Клик с `Ctrl` или `Cmd` | Включает множественный выбор и добавляет плитку к выбранным. Повторный клик снимает с нее выбор |
| Клик с `Shift` | Включает множественный выбор и выбирает плитки от последней, выбранной кликом, до указанной |
| Клик по флажку | Отмечает плитку и включает множественный выбор. Нужен параметр `checkBoxing: true` |
| Стрелки | Переносят выбор на соседнюю плитку |
| Стрелки с `Shift` | Расширяют выбор от последней плитки, выбранной кликом. Если клика не было, ничего не выбирают |
| `Ctrl+A` или `Cmd+A` | Включает множественный выбор и выбирает все плитки |
| `Delete` | Удаляет выбранные плитки со страницы и выбирает соседнюю |
| `Escape` или клик вне плиток | Снимает выбор и выключает множественный выбор |

Сетка обрабатывает клавиши, если фокус находится на плитке или ни один элемент страницы его не получил. В полях ввода клавиши работают как обычно. Исключение — `Escape`, он снимает выбор при любом фокусе.

{% note warning "" %}

Если на странице несколько сеток, каждая хранит свой выбор и обрабатывает клавиши. Клик в одной сетке не снимает выбор в другой, поэтому `Delete` удалит выбранные плитки в обеих. При выборе плитки снимайте выбор в остальных сетках методом `resetSelection()`.

{% endnote %}

Выбранная плитка получает CSS-класс `ui-grid-tile-item-selected`. Стилей для него в расширении нет, поэтому оформите выбор сами.

**Пример.** Правило выделяет выбранную плитку синей рамкой.

```css
.ui-grid-tile-item-selected .document-tile {
    border-color: #2fc6f6;
}
```

На снимке выбран второй документ. Флажки включает параметр `checkBoxing: true`.

![Три плитки с флажками: у выбранной плитки «Регламент» синяя рамка и отмеченный флажок](./_images/ui-tilegrid-2.png){width=640px height=160px}

### Получить выбранные плитки и управлять выбором {#selection-api}

Чтобы получить выбранные плитки, вызовите метод `getSelectedItems()`. Он возвращает массив объектов плиток.

**Пример.** Разметка добавляет на страницу кнопку для работы с выбранными плитками.

```html
<div data-tile-grid="tile-grid-stop-close">
    <button type="button" id="show-selected">Показать выбранные</button>
</div>
```

Атрибут `data-tile-grid="tile-grid-stop-close"` сохраняет выбор при клике по элементам внутри блока. Без него клик по кнопке считается кликом вне плиток и сбрасывает выбор.

**Пример.** Клик по кнопке выводит в консоль идентификаторы выбранных документов.

```js
document.getElementById('show-selected').addEventListener('click', () => {
    console.log(grid.getSelectedItems().map((item) => item.getId()));
});
```

Выбором управляют и из кода:

-  `selectItem(item)` — выбирает плитку,

-  `unSelectItem(item)` — снимает выбор с плитки,

-  `selectAllItems()` — выбирает все плитки,

-  `resetSelection()` — снимает выбор со всех плиток.

Методы `selectItem()` и `unSelectItem()` не меняют флажок. Для него вызовите `checkItem(item)` или `unCheckItem(item)`.

### Подтвердить или отключить удаление клавишей {#disable-delete}

Клавиша `Delete` удаляет выбранные плитки без подтверждения. Если удерживать клавишу, сетка удалит несколько плиток подряд. Чтобы изменить это поведение, замените метод `removeSelectedItems()` у объекта сетки.

**Пример.** Код запрашивает подтверждение в [окне сообщения](./dialogs-messagebox.md) и удаляет выбранные плитки. Для него загрузите расширение `ui.dialogs.messagebox`.

```js
let confirmBox = null;

grid.removeSelectedItems = () => {
    const items = grid.getSelectedItems();
    if (items.length === 0 || confirmBox?.getPopupWindow().isShown())
    {
        return;
    }

    confirmBox = BX.UI.Dialogs.MessageBox.confirm(
        'Удалить выбранные документы?',
        () => {
            items.forEach((item) => grid.removeItem(item));

            return true;
        },
        'Удалить',
    );
};
```

Список плиток получите до открытия окна, потому что клик в окне или `Escape` сбрасывает выбор. Проверка `isShown()` не дает открыть второе окно, если пользователь нажмет `Delete` еще раз.

После подтверждения метод `removeItem()` вызывает событие `TileGrid.Grid:onItemRemove`. Запрос на сервер отправляет обработчик из раздела [Удалить объект на сервере и вернуть плитку при ошибке](#restore).

Если пользователь не может удалять объекты, отключите клавишу.

**Пример.** Код отключает удаление клавишей в сетке `grid`.

```js
grid.removeSelectedItems = () => {};
```

### Открыть объект двойным кликом или клавишей Enter {#open}

По умолчанию двойной клик и клавиша `Enter` не открывают объект. Чтобы задать действие, переопределите в классе плитки методы `handleDblClick()` и `handleEnter()`. Если ни одна плитка не выбрана, `Enter` срабатывает на первой плитке сетки, поэтому проверяйте в методе поле `selected`.

Чтобы отличить двойной клик от обычного, сетка выбирает плитку через 180 миллисекунд после клика. Чтобы изменить задержку, задайте в конструкторе своего класса после `super(options)` поле `this.dblClickDelay` в миллисекундах. В данных `items` это поле не действует.

**Пример.** Класс плитки открывает страницу документа, адрес которой приходит в поле `url`. Зарегистрируйте класс в `BX.MyModule`, как в разделе [Вывести плитки](#render).

```js
class DocumentTile extends BX.TileGrid.Item
{
    constructor(options)
    {
        super(options);

        this.title = options.title;
        this.url = options.url;
    }

    getContent()
    {
        return BX.Tag.render`
            <div class="document-tile">${BX.Text.encode(this.title)}</div>
        `;
    }

    handleDblClick()
    {
        this.open();
    }

    handleEnter()
    {
        if (this.selected)
        {
            this.open();
        }
    }

    open()
    {
        window.location.href = this.url;
    }
}
```

Адрес страницы формируйте на сервере. Не берите его из данных пользователя, потому что адрес вида `javascript:` выполнится как код.

### Добавить кнопку в плитку {#tile-button}

Клик по кнопке или ссылке внутри плитки одновременно выбирает плитку. Чтобы выбор не менялся, остановите всплытие события методом `stopPropagation()`.

**Пример.** Метод `getContent()` класса плитки с полями `title` и `url` выводит название и кнопку, которая открывает документ.

```js
getContent()
{
    const open = (event) => {
        event.stopPropagation();
        window.location.href = this.url;
    };

    return BX.Tag.render`
        <div class="document-tile">
            <div>${BX.Text.encode(this.title)}</div>
            <button type="button" onclick="${open}">Открыть</button>
        </div>
    `;
}
```

Чтобы документ открывался одним кликом по всей плитке, добавьте такой же обработчик корневому элементу `document-tile`. Выбрать плитку кликом в этом случае нельзя.

## Настроить перетаскивание {#drag-and-drop}

Пользователь может перетащить плитку на другую плитку, например документ на папку. Сортировать плитки перетаскиванием сетка не умеет.

Чтобы включить перетаскивание, загрузите расширение `dnd` и передайте в данных плиток `isDraggable: true` для документов и `isDroppable: true` для папок.

Если пользователь тянет одну из выбранных плиток, вместе с ней перемещаются все выбранные. Если тянуть невыбранную плитку, переместится только она.

Когда пользователь отпускает плитку над папкой, сетка убирает перетащенную плитку со страницы и вызывает событие `TileGrid.Grid:onItemMove`. В обработчике отправьте запрос на сервер, а там проверьте, можно ли переместить объект.

**Пример.** Код выводит папку и документ, а после перетаскивания отправляет запрос контроллеру. При ошибке плитка возвращается на место.

```js
const grid = new BX.TileGrid.Grid({
    id: 'documents-grid',
    container: document.getElementById('documents'),
    itemType: 'BX.MyModule.DocumentTile',
    items: [
        { id: 'folder-1', title: 'Архив', status: 'Папка', isDroppable: true },
        { id: 'document-1', title: 'Отчет', status: 'Утвержден', isDraggable: true },
    ],
    itemHeight: 120,
    itemMinWidth: 200,
});

BX.addCustomEvent(grid, 'TileGrid.Grid:onItemMove', (item, folder) => {
    BX.ajax.runAction('my:module.Document.move', {
        data: {
            id: item.getId(),
            folderId: folder.getId(),
        },
    }).catch(() => {
        grid.restoreItem(item);
    });
});

grid.draw();
```

Папка под курсором получает CSS-класс `ui-grid-tile-item-droppable`. Стилей для него в расширении нет, поэтому подсветите папку в своих стилях. Чтобы папки и документы выглядели по-разному, задайте им разные классы в поле [`itemType`](#item-options).

## Подписаться на события {#events}

Подписывайтесь функцией `BX.addCustomEvent()`. Обработчик получает аргументы отдельными параметрами. Подробнее о механизме — в разделе [Работать с событиями](./main-core.md#rabotat-s-sobytiyami).

События удаления и перетаскивания относятся к конкретной сетке. Передайте ее объект первым аргументом, как в примерах [удаления](#restore) и [перетаскивания](#drag-and-drop).

| Событие | Когда срабатывает | Аргументы обработчика |
|---|---|---|
| `TileGrid.Grid:onItemRemove` | При удалении плитки методом `removeItem()` или клавишей | Плитка, сетка |
| `TileGrid.Grid:onItemMove` | При перетаскивании плитки на другую. Для нескольких плиток срабатывает на каждую | Перемещенная плитка, плитка-получатель, сетка |
| `TileGrid.Grid:onItemDragStart` | При начале перетаскивания | Объект перетаскивания |
| `TileGrid.Grid:onItemDragStop` | При завершении перетаскивания, в том числе без перемещения | Объект перетаскивания |

События выбора и перерисовки глобальные, их вызывает каждая сетка страницы. Сравните полученную сетку со своей.

| Событие | Когда срабатывает | Аргументы обработчика |
|---|---|---|
| `BX.TileGrid.Grid:selectItem` | При выборе плитки | Плитка, сетка |
| `BX.TileGrid.Grid:unSelectItem` | При снятии выбора с одной плитки | Плитка, сетка |
| `BX.TileGrid.Grid:checkItem` | При отметке плитки во множественном выборе, даже если флажков на плитках нет | Плитка, сетка |
| `BX.TileGrid.Grid:unCheckItem` | При снятии отметки, а также при обычном клике, который выбирает плитку | Плитка, сетка |
| `BX.TileGrid.Grid:afterResetSelectAllItems` | При снятии выбора со всех плиток | Сетка |
| `BX.TileGrid.Grid:beforeRedraw` | При вызове `redraw()`, до замены плиток | Сетка |
| `BX.TileGrid.Grid:redraw` | При вызове `redraw()`, после замены плиток | Сетка |

**Пример.** Код выводит в консоль число выбранных плиток, когда в сетке `grid` выбирают плитку или снимают с нее выбор.

```js
const logSelected = (changedGrid) => {
    if (changedGrid === grid)
    {
        console.log(grid.getSelectedItems().length);
    }
};

BX.addCustomEvent('BX.TileGrid.Grid:selectItem', (item, changedGrid) => logSelected(changedGrid));
BX.addCustomEvent('BX.TileGrid.Grid:unSelectItem', (item, changedGrid) => logSelected(changedGrid));
BX.addCustomEvent('BX.TileGrid.Grid:afterResetSelectAllItems', logSelected);
```

## Вывести плитки компонентом main.ui.grid {#component}

Компонент [`main.ui.grid`](./main-ui-grid.md) в режиме плиток создает сетку сам и подгружает следующую страницу списка при прокрутке. Он загружает `dnd` и `main.loader`, а расширение `ui.tilegrid` загрузите на странице.

**Пример.** Страница выводит документы по 20 плиток. Массив `$documents` содержит все доступные пользователю документы с ключами `id`, `title` и `status`.

```php
<?php

use Bitrix\Main\UI\Extension;
use Bitrix\Main\UI\PageNavigation;

Extension::load('ui.tilegrid');

$nav = new PageNavigation('documents');
$nav
    ->allowAllRecords(false)
    ->setPageSize(20)
    ->initFromUri()
;
$nav->setRecordCount(count($documents));

$APPLICATION->IncludeComponent(
    'bitrix:main.ui.grid',
    '',
    [
        'GRID_ID' => 'documents_grid',
        'COLUMNS' => [
            ['id' => 'ID', 'name' => 'ID'],
        ],
        'TILE_GRID_MODE' => true,
        'TILE_GRID_ITEMS' => array_slice($documents, $nav->getOffset(), $nav->getLimit()),
        'JS_CLASS_TILE_GRID_ITEM' => 'BX.MyModule.DocumentTile',
        'NAV_OBJECT' => $nav,
        'SHOW_ROW_CHECKBOXES' => false,
    ]
);
```

Класс плитки, его регистрацию в `BX.MyModule` и стили возьмите из раздела [Вывести плитки](#render) и разместите до вызова компонента. Объект `BX.TileGrid.Grid` создавать не нужно, это делает компонент.

Как рассчитать границы выборки, описано в разделе [Добавить пагинацию](./main-ui-grid.md#pagination).

Для режима плиток передайте компоненту следующие параметры.

*Обязательные параметры обозначены \*.*

| Параметр | Тип | Описание |
|---|---|---|
| `GRID_ID`\* | `string` | Идентификатор сетки |
| `COLUMNS`\* | `array` | Массив колонок. Плитки его не используют, но без него компонент показывает ошибку |
| `TILE_GRID_MODE`\* | `bool` | Значение `true` включает режим плиток. Строка `'Y'` не подходит, с ней компонент выведет таблицу |
| `NAV_OBJECT`\* | [`Bitrix\Main\UI\PageNavigation`](../api-reference/main/ui/page-navigation/index.md) | Объект постраничной навигации с заданным общим числом записей. Без него страница завершится ошибкой |
| `TILE_GRID_ITEMS`\* | `array` | Данные плиток текущей страницы. Для пустого списка передайте `[]`. Формат описан в разделе [Поля плитки](#item-options) |
| `JS_CLASS_TILE_GRID_ITEM` | `string` | Полное имя класса плитки |
| `TILE_SIZE` | `string` | Значение `xl` включает крупные плитки |
| `SHOW_ROW_CHECKBOXES` | `bool` | Значение `false` убирает флажки. По умолчанию `true` |
| `JS_TILE_GRID_GENERATOR_EMPTY_BLOCK` | `string` | Имя глобальной JavaScript-функции, которая возвращает элемент для пустого списка. Компонент вставляет значение в код страницы без экранирования, поэтому не передавайте в нем данные пользователя |
| `TILE_GRID_CSS_LAYOUT` | `bool` | Значение `true` включает [CSS-раскладку](#css-layout). Доступен с версии 26.1200.0 главного модуля |

Параметров `itemMinWidth` и `itemHeight` у компонента нет, поэтому плитки квадратные, а их число в ряду зависит от `TILE_SIZE` и ширины контейнера.

Чтобы пользователь переключал таблицу и плитки, вычисляйте `TILE_GRID_MODE` по его выбору. Для таблицы передайте настоящие `COLUMNS` и `ROWS`, для плиток — `TILE_GRID_ITEMS`.

{% note warning "" %}

На AJAX-запрос компонент отвечает данными плиток в формате JSON и завершает выполнение страницы. Не размещайте после его вызова код, который должен выполниться при подгрузке.

{% endnote %}

### Обновить плитки из JavaScript {#component-reload}

Метод `BX.Main.tileGridManager.getInstanceById()` возвращает объект сетки по ее `GRID_ID`. Вызывайте метод внутри `BX.ready()` после вызова компонента. Раньше сетка еще не создана.

Методы и события у объекта те же, что у `BX.TileGrid.Grid`. Сохраните объект в переменной `grid`, и к сетке компонента подойдут примеры [удаления](#restore), [выбора](#select) и [перетаскивания](#drag-and-drop).

{% note warning "" %}

В режиме компонента клавиша `Backspace` возвращает пользователя на предыдущую страницу браузера, если фокус находится в сетке или ни один элемент страницы его не получил. Чтобы отключить переход, выполните `grid.handleBackspace = () => {}`.

{% endnote %}

Чтобы заново получить данные с сервера, вызовите метод `reload(url, data)`. Оба аргумента необязательные. Без адреса запрос уходит на текущую страницу, а `data` добавляет параметры к POST-запросу. Метод возвращает `BX.Promise`.

При ошибке запроса сетка остается затемненной, поэтому верните ей обычный вид сами.

**Пример.** Функция обновляет плитки, а при ошибке убирает индикатор загрузки.

```js
function reloadTiles(gridId)
{
    const grid = BX.Main.tileGridManager.getInstanceById(gridId);

    grid.reload().catch(() => {
        grid.getLoader().hide();
        grid.unSetFadeContainer();
        grid.unSetHeightContainer();
    });
}
```

После удаления или перемещения объектов вызывайте `reload()`, когда сервер ответит об успехе. Иначе записи в выборке сдвинутся, и при прокрутке часть объектов не попадет в список.

**Пример.** Код удаляет документ на сервере. После успешного ответа он обновляет плитки функцией `reloadTiles()`, а при ошибке возвращает плитку.

```js
BX.ready(() => {
    const grid = BX.Main.tileGridManager.getInstanceById('documents_grid');

    BX.addCustomEvent(grid, 'TileGrid.Grid:onItemRemove', (item) => {
        BX.ajax.runAction('my:module.Document.delete', {
            data: {
                id: item.getId(),
            },
        }).then(
            () => reloadTiles('documents_grid'),
            () => {
                grid.restoreItem(item);
                grid.unSetHeightContainer();
            },
        );
    });
});
```

### Обновить плитки после применения фильтра {#component-filter}

[Фильтр main.ui.filter](./main-ui-filter.md) сам обновляет таблицу, но не плитки. Если он есть на странице, вызовите `reload()` в обработчике события `BX.Main.Filter:apply`. К этому моменту значения фильтра уже сохранены на сервере.

Передайте фильтру идентификатор сетки в параметрах `FILTER_ID` и `GRID_ID`, как в разделе [Связать с гридом](./main-ui-filter.md#svyazat-s-gridom). На сервере [прочитайте значения фильтра](./main-ui-filter.md#poluchit-znacheniya) и отфильтруйте записи до вызова `setRecordCount()`, иначе `reload()` вернет те же плитки.

**Пример.** Код обновляет плитки, когда пользователь применяет или сбрасывает фильтр с идентификатором `documents_grid`. Функция `reloadTiles()` взята из раздела [Обновить плитки из JavaScript](#component-reload).

```js
BX.addCustomEvent('BX.Main.Filter:apply', (filterId) => {
    if (filterId === 'documents_grid')
    {
        reloadTiles(filterId);
    }
});
```

## Связанные материалы {#related}

-  [Таблица main.ui.grid](./main-ui-grid.md)

-  [Таблица ui.data-grid](./data-grid/index.md)

-  [Фильтр main.ui.filter](./main-ui-filter.md)

-  [Расширения](../framework/extensions.md)

-  [Контроллеры](../framework/controllers.md)
