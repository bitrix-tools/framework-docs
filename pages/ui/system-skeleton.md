---
title: "Скелетон загрузки"
description: 'Скелетон загрузки ui.system.skeleton. UI Bitrix Framework: заготовка содержимого на время загрузки, функции Line и Circle, отрисовка из шаблона renderSkeleton, замена на данные и использование во Vue.'
---

Скелетон загрузки — это визуальная заглушка для области интерфейса, в которой данные еще не готовы к показу. Компонент выводит анимированную линию или круг и помогает сохранить структуру страницы во время загрузки списка, карточки или аватара.

В Bitrix Framework за скелетон отвечает расширение `ui.system.skeleton`. В нем доступны функции `Line`, `Circle` и `renderSkeleton`. Для Vue-компонентов используется отдельное расширение `ui.system.skeleton.vue`.

![](./_images/system-skeleton-2.png){width=389px height=423px}

## Подключить расширение

Если вы подключаете компонент из PHP, загрузите расширение `ui.system.skeleton`.

```php
\Bitrix\Main\UI\Extension::load('ui.system.skeleton');
```

Если вы работаете в модульном JavaScript, импортируйте функции из `ui.system.skeleton`.

```js
import { Line, Circle, renderSkeleton } from 'ui.system.skeleton';
```

В скрипте на странице без сборки после `Extension::load()` те же функции доступны в глобальном объекте `BX.UI.System`.

## Создать скелетон

Функция `Line(width, height, radius)` создает линию скелетона. Функция `Circle(size)` создает круглый скелетон.

![](./_images/system-skeleton.png){width=618px height=175px}

```js
import { Line, Circle } from 'ui.system.skeleton';

const container = document.getElementById('profile-placeholder');

container.append(
    Circle(40),
    Line(180, 14, 8),
    Line(120, 12, 8),
);
```

Элементы, созданные через `Line()` и `Circle()`, можно сразу добавить в контейнер или заменить ими загружаемый блок.

## Настроить линию

Передайте в `Line()` размеры скелетона:

-  `width` — ширина скелетона в пикселях. Если параметр не передан или равен `null`, линия занимает `100%` ширины контейнера.

-  `height` — высота скелетона в пикселях. По умолчанию используется `12px`.

-  `radius` — радиус скругления в пикселях. По умолчанию используется `8px`.

```js
import { Line } from 'ui.system.skeleton';

const titleSkeleton = Line(240, 18, 6);
```

Чтобы оставить значение по умолчанию для одного из параметров, передайте `null`. Например, `Line(null, 16, 8)` создаст линию со стандартной шириной.

## Настроить круг

Передайте в `Circle(size)` размер круга в пикселях.

```js
import { Circle } from 'ui.system.skeleton';

const avatarSkeleton = Circle(48);
```

По умолчанию используется размер `18px`.

## Убрать скелетон после загрузки

Скелетон не хранит состояние загрузки и не заменяет данные автоматически. После получения данных удалите созданные узлы или замените контейнер содержимым. Убирайте скелетон и при ошибке запроса, иначе он останется на странице.

```js
import { Line } from 'ui.system.skeleton';

const container = document.getElementById('task-title');
const skeleton = Line(200, 16, 8);

container.append(skeleton);

fetch('/local/ajax/task-title.php')
    .then((response) => {
        if (!response.ok)
        {
            throw new Error('Task title was not loaded.');
        }

        return response.text();
    })
    .then((title) => {
        container.textContent = title;
    })
    .catch(() => {
        container.textContent = 'Не удалось загрузить название';
    })
    .finally(() => {
        skeleton.remove();
    });
```

## Отрисовать скелетон из шаблона

Функция `renderSkeleton(path, root)` асинхронно загружает HTML-шаблон по адресу `path` и вставляет его в контейнер `root`. В `path` передайте путь к HTML-шаблону, доступный браузеру.

Функция возвращает `Promise`. После отрисовки он передает контейнер `root`, а при ошибке сети отклоняется. Код ответа сервера функция не проверяет. Если файла шаблона нет, `Promise` может отклониться, или в контейнер попадет текст страницы ошибки. Убедитесь, что шаблон открывается в браузере по адресу из `path`.

После вызова `renderSkeleton()` не записывайте содержимое в `root`, на странице оно не появится. Чтобы показать данные или сообщение, замените сам контейнер методом `root.replaceWith()`.

**Пример.** Код отрисовывает скелетон, а если `Promise` отклонен, показывает вместо контейнера текст.

```javascript
import { renderSkeleton } from 'ui.system.skeleton';

const root = document.getElementById('deal-card-skeleton');

renderSkeleton('/local/js/deal-card-skeleton.html?v=1', root).catch(() => {
    root.replaceWith('Загрузка данных');
});
```

**Пример.** Код получает название сделки и показывает его вместо скелетона из шаблона.

```js
import { renderSkeleton } from 'ui.system.skeleton';

const root = document.getElementById('deal-card-skeleton');

const showCard = async () => {
    // Если шаблон не загрузился, данные все равно нужно показать
    renderSkeleton('/local/js/deal-card-skeleton.html?v=1', root).catch(() => {});

    // Обработчик возвращает название сделки обычным текстом
    const response = await fetch('/local/ajax/deal-title.php');
    if (!response.ok)
    {
        throw new Error('Deal title was not loaded.');
    }

    const card = document.createElement('div');
    card.textContent = await response.text();
    root.replaceWith(card);
};

showCard().catch(() => {
    root.replaceWith('Не удалось загрузить данные');
});
```

В шаблоне можно использовать записи `Line()` и `Circle()`. При загрузке шаблона компонент заменит их на HTML соответствующих скелетонов.

```html
<div class="row">
    Circle(40)
    <div>
        Line(180, 14, 8)
        Line(120, 12, 8)
    </div>
</div>
<style>
    .row {
        display: flex;
        align-items: center;
        gap: 12px;
        padding: 16px;
    }
</style>
```

Для каждого шаблона используйте отдельный контейнер. Не вызывайте `renderSkeleton()` повторно для элемента, в который скелетон уже отрисован.

HTML-шаблон кешируется браузером и в памяти приложения до перезагрузки страницы. После правок шаблона добавляйте к пути версию, чтобы сбросить кеш: `renderSkeleton('/local/js/deal-card-skeleton.html?v=2', root);`.

Стили скелетона прописывайте в `<style>` внутри HTML-шаблона. Компонент отрисовывает содержимое в изолированной области, поэтому CSS основной страницы туда не доходит.

Каждое CSS-правило записывайте в несколько строк, как в примере выше. Если правило записано в одну строку, например `.row { gap: 12px; }`, функция примет текст в фигурных скобках за ключ [сохраненных данных](#saved-data), и стиль не применится.

## Подставить сохраненные данные {#saved-data}

В HTML-шаблоне можно указать ключ в фигурных скобках, например `{dealTitle}`. При отрисовке `renderSkeleton()` заменит такую запись значением из `localStorage` модуля `main.core`. Сохраните значение через `localStorage.set(key, value, ttl)` до вызова `renderSkeleton()`. В `ttl` передайте срок хранения в секундах, по умолчанию `60`. Если значения с таким ключом нет или срок истек, в скелетоне появится текст `null`.

{% note warning "" %}

Функция `renderSkeleton()` вставляет значение как HTML-разметку. Перед сохранением обработайте строку методом `Text.encode()`, иначе HTML из пользовательских данных попадет на страницу.

{% endnote %}

**Пример.** Код экранирует название сделки и сохраняет его для шаблона на сутки.

```javascript
import { localStorage, Text } from 'main.core';

const dealTitle = 'Сделка №42';

localStorage.set('dealTitle', Text.encode(dealTitle), 86400);
```

**Пример.** HTML-шаблон выводит вместо `{dealTitle}` значение, сохраненное в предыдущем фрагменте.

```html
<div class="deal-card-skeleton">
    <div class="deal-card-skeleton__title">{dealTitle}</div>
    Line(180, 12, 8)
</div>
```

Такой способ подходит для короткого текста, который нужно показать рядом со скелетоном до загрузки актуальных данных.

## Использовать во Vue

В расширении `ui.system.skeleton.vue` доступны компоненты `BLine` и `BCircle`. Компонент `BCircle` также доступен под именем `Circle`.

```js
import { BLine, BCircle } from 'ui.system.skeleton.vue';

export const UserCardPlaceholder = {
    components: {
        BLine,
        BCircle,
    },
    template: `
        <div class="user-card-placeholder">
            <BCircle :size="40"/>
            <div class="user-card-placeholder__content">
                <BLine :width="180" :height="14" :radius="8"/>
                <BLine :width="120" :height="12" :radius="8"/>
            </div>
        </div>
    `,
};
```

`BLine` принимает свойства `width`, `height` и `radius`. Все свойства необязательные, значения применяются в пикселях. Если `width` не передан, линия занимает `100%` ширины контейнера. По умолчанию `height` равен `12px`, а `radius` — `8px`.

`BCircle` принимает свойство `size` в пикселях. По умолчанию используется `18px`.

{% note tip "" %}

Подробнее о работе с Vue в Bitrix Framework читайте в статье [Vue.js](../advanced/vue.md).

{% endnote %}
