---
title: Vue.js
description: 'Vue.js в Bitrix Framework: расширение BitrixVue 3, структура приложения, мутация и клонирование компонентов, объект $Bitrix, события, Vue Router, Pinia, Vuex и Dexie.'
---

Vue.js — это JavaScript-фреймворк для создания пользовательских интерфейсов. Он предназначен для разработки динамических веб-приложений. В основе фреймворка — реактивность и компонентный подход.

Bitrix Framework предоставляет специальное расширение библиотеки Vue.js — BitrixVue.

## Расширение BitrixVue

BitrixVue 3 — расширение библиотеки Vue.js 3. Оно содержит оригинальный Vue 3 и добавляет инструменты для работы с Bitrix Framework.

{% note warning "" %}

Vue 2 устарел и больше не поддерживается. Используйте BitrixVue 3.

-  [Переход с BitrixVue 2 на BitrixVue 3](https://dev.1c-bitrix.ru/learning/course/index.php?COURSE_ID=176&CHAPTER_ID=024460)

-  [BitrixVue 2](https://dev.1c-bitrix.ru/learning/course/index.php?COURSE_ID=176&CHAPTER_ID=024504)

{% endnote %}

Преимущества BitrixVue 3:

-  **Интеграция с Bitrix Framework**. Позволяет легко работать с локализациями, событиями, Rest API и другими системными сервисами.

-  **Единая версия Vue**. Все модули и приложения в рамках Bitrix используют одну и ту же версию библиотеки без конфликтов.

-  **Возможность кастомизации**. Разработчики могут изменять встроенные компоненты и не затрагивать исходный код продукта.

-  **Изоляция**. Библиотека Vue из BitrixVue не попадает в глобальную область видимости `window.Vue`. Сторонние приложения могут безопасно использовать свою версию Vue.

{% note info "" %}

Решение не подходит для проектов, которые используют:

-  рендеринг на стороне сервера (SSR) — когда HTML генерируется сервером,

-  серверную компиляцию компонентов — например, работу с однофайловыми компонентами `.vue`, требующими сборки.

{% endnote %}

## Подсказки в IDE

Для автокомплита в модуле `UI` есть файл определений типов `ui.vue3.d.ts`.

```
/bitrix/modules/ui/install/js/ui/vue3/ui.vue3.d.ts
```

Файл содержит:

-  все методы для создания и управления приложением,

-  классы для интеграции с Bitrix Framework.

Если среда разработки не определит этот файл автоматически, добавьте его в проект вручную как внешнюю библиотеку.

## Подключить BitrixVue 3

BitrixVue 3 можно подключить двумя способами, в зависимости от того, работаете ли вы с расширениями extensions или пишете js-код прямо на PHP-странице.

**Extensions.** Предпочтительный способ организации JavaScript-кода в Bitrix Framework. Расширения позволяют использовать современный синтаксис ES6+ и модульную структуру. Система сборки `@bitrix/cli` автоматически транспилирует код для обеспечения браузерной совместимости, подключает необходимые зависимости и изолирует логику, предотвращая конфликты с другими расширениями.

{% note tip "" %}

Подробнее в статье [Расширения](./../framework/extensions.md)

{% endnote %}

```javascript
import {BitrixVue} from 'ui.vue3';

BitrixVue.createApp({
    template: '<div>Hello World</div>'
}).mount('#application');
```

**На обычной PHP-странице.** Если вы не используете расширения и добавляете код прямо в шаблон или PHP-файл, BitrixVue доступен через глобальный объект `BX`.

1. Подключите расширение `ui.vue3` с помощью PHP-кода.

2. Используйте `BX.Vue3.BitrixVue` для создания приложения.

```php
<?php
\Bitrix\Main\UI\Extension::load('ui.vue3');
?>
<div id="application"></div>
<script>
    BX.Vue3.BitrixVue.createApp({
        // опции компонента
        template: '<div>Hello World</div>'
    }).mount('#application');
</script>
```

## Создать Vue-приложение

Метод `BitrixVue.createApp(rootComponent, rootProps?)` создает экземпляр Vue-приложения.

-  `rootComponent` — объект, обязательный. Конфигурация корневого компонента: `data`, `methods`, `template` и так далее.

-  `rootProps` — объект, необязательный. Входные данные `props` для корневого компонента.

Метод возвращает экземпляр приложения Vue, к которому уже подключен объект [`$Bitrix`](#bitrix-integration). Смонтируйте приложение в DOM-элемент с помощью `.mount()`. Контейнер должен существовать на странице до вызова, его прежнее содержимое Vue удалит.

1. Добавьте в HTML контейнер для приложения.

   ```html
   <div id="my-app"></div>
   ```

2. Создайте и смонтируйте приложение.

   ```javascript
   import {BitrixVue} from 'ui.vue3';

   const app = BitrixVue.createApp({
       name: 'MyApp', // Имя для отладки в Vue DevTools
       data() {
           return { message: 'Hello from BitrixVue!' };
       },
       template: `
           <div>{{ message }}</div>
       `
   });

   app.mount('#my-app');
   ```

Можно передать начальные данные в корневой компонент через второй аргумент `rootProps`. Это полезно, когда нужно инициализировать приложение с данными из PHP.

```javascript
import {BitrixVue} from 'ui.vue3';

const app = BitrixVue.createApp({
    name: 'GreetingApp',
    props: ['userName'], // Объявляем входной параметр
    template: `<h1>Hello, {{ userName }}!</h1>`
}, {
    userName: 'Alex' // Передаем значение параметра
});

app.mount('#my-app');
```

## Структура приложения {#app-structure}

В реальном проекте используйте контроллер — специальный класс для управления Vue-приложением. Он связывает страницу с компонентами. Контроллер хранит бизнес-логику и управляет жизненным циклом приложения. Компоненты отвечают только за отображение данных и обработку пользовательских действий.

1. Контроллер создает, монтирует и демонтирует Vue-приложение.

2. Компонент вызывает методы контроллера через `$Bitrix.Application`.

**Пример.** Расширение `local.taskmanager` выводит кнопку, по клику запускает Vue-приложение, а по кнопке закрытия удаляет его. Файлы расширения лежат в папке `/local/js/local/taskmanager/`:

-  `bundle.config.js` — настройки сборки,

-  `src/task-manager.js` — контроллер,

-  `src/component/task-manager.js` — компонент,

-  `lang/ru/config.php` — языковые фразы.

Укажите в `bundle.config.js` точку входа, путь к бандлу и пространство имен. Класс `TaskManager` из точки входа станет доступен на странице как `BX.Local.TaskManager`.

```javascript
module.exports = {
    input: './src/task-manager.js',
    output: './dist/task-manager.bundle.js',
    namespace: 'BX.Local',
};
```

Добавьте фразы в файл `lang/ru/config.php`. Они загрузятся вместе с расширением.

```php
<?php
$MESS['TASK_MANAGER_OPEN'] = 'Открыть задачи';
$MESS['TASK_MANAGER_CLOSE'] = 'Закрыть';
```

Создайте контроллер в файле `src/task-manager.js`:

```javascript
import {BitrixVue} from 'ui.vue3';
import {Dom, Loc} from 'main.core';
import {TaskManagerComponent} from './component/task-manager';

export class TaskManager {
    #application = null; // Приватное поле для экземпляра Vue

    constructor(selector) {
        this.rootNode = document.querySelector(selector);
        if (!this.rootNode) {
            throw new Error(`TaskManager: элемент ${selector} не найден`);
        }
    }

    // Выводит кнопку, которая запускает Vue-приложение
    start() {
        const button = Dom.create('button', {
            text: Loc.getMessage('TASK_MANAGER_OPEN'),
            events: {
                click: () => this.attachTemplate()
            },
        });
        Dom.append(button, this.rootNode);
    }

    // Создает и монтирует Vue-приложение
    attachTemplate() {
        const context = this;

        this.#application = BitrixVue.createApp({
            name: 'TaskManager',
            components: {
                TaskManagerComponent
            },
            // В хуке beforeCreate используем $bitrix с маленькой b
            beforeCreate() {
                this.$bitrix.Application.set(context);
            },
            template: '<TaskManagerComponent/>'
        });

        // Кнопка исчезнет: mount() очищает контейнер
        this.#application.mount(this.rootNode);
    }

    // Демонтирует приложение и возвращает кнопку
    detachTemplate() {
        if (!this.#application) {
            return;
        }

        this.#application.unmount();
        this.#application = null;
        this.start();
    }
}
```

{% note info "" %}

В хуке `beforeCreate` обращайтесь к интеграционным методам через `this.$bitrix`, а не через `this.$Bitrix`. Причина описана в разделе [Интеграция с Bitrix Framework](#bitrix-integration).

{% endnote %}

В файле `src/component/task-manager.js` создайте компонент, который вызывает метод контроллера:

```javascript
export const TaskManagerComponent = {
    methods: {
        close() {
            // Получаем контроллер и вызываем его метод
            this.$Bitrix.Application.get().detachTemplate();
        }
    },
    template: `
        <div>
            <!-- ... интерфейс компонента ... -->
            <button @click="close">{{ $Bitrix.Loc.getMessage('TASK_MANAGER_CLOSE') }}</button>
        </div>
    `
};
```

[Соберите расширение](../framework/extensions.md#build-extension) командой `bitrix build`. Сборщик создаст `dist/task-manager.bundle.js` и `config.php` с зависимостями `main.core` и `ui.vue3`. Затем подключите расширение на PHP-странице:

```php
<?php
\Bitrix\Main\UI\Extension::load('local.taskmanager');
?>
<div id="app-container"></div>
<script>
    BX.ready(() => {
        const manager = new BX.Local.TaskManager('#app-container');
        manager.start();
    });
</script>
```

## Компоненты

BitrixVue поддерживает два типа компонентов.

1. Классические компоненты Vue — на основе простых объектов без специальной обработки.

   ```javascript
   export const MyComponent = {
       template: '<div>Classic</div>'
   };
   ```

2. Мутабельные компоненты BitrixVue — специальный тип компонентов, который предназначен для кастомизации стандартных компонентов продукта без изменения исходного кода. Это позволяет разработчикам-партнерам адаптировать поведение и внешний вид встроенных компонентов под свои проекты.

   ```javascript
   import {BitrixVue} from 'ui.vue3';

   // Имя задавайте в формате 'модуль-компонент': оно должно быть уникальным на странице
   export const MyWidget = BitrixVue.mutableComponent('mymodule-widget', {
       name: 'MyWidget',
       data() {
           return { visible: true };
       },
       template: `<div v-if="visible">Стандартный виджет</div>`
   });
   ```

   Метод `BitrixVue.mutableComponent(name, definition)` регистрирует компонент под именем `name` и возвращает объект компонента. Подключайте его в `components`, как классический.

Выбор типа зависит от того, будете ли вы предоставлять доступ к мутации компонентов другим разработчикам. Если нет — выберите классические компоненты, если да — мутабельные.

### Порядок свойств в компоненте

В сообществе Vue используют [единый порядок свойств](https://vuejs.org/style-guide/rules-recommended.html#component-instance-options-order) в компонентах. Этот порядок помогает быстро понимать код.

Следуйте ему и в компонентах для BitrixVue 3: сначала объявляйте `props` и `emits`, затем `data` и `computed`, после них `watch` и хуки, в конце — `methods` и `template`. Так любой разработчик с первого взгляда поймет, какие данные принимает компонент и как работает.

### Пример классического компонента

Пример показывает классический Vue-компонент. Он использует:

-  локальные события `emits`,

-  события приложения `$Bitrix.eventEmitter`,

-  локализацию `$Bitrix.Loc.getMessage`.

Фразу `MYMODULE_HELLO` добавьте в файл `lang/<язык>/config.php` расширения.

```javascript
export const MyComponent = {

    props: {
        title: String
    },

    emits: ['buttonClicked'], // Локальные события Vue

    data() {
        return {
            count: 0
        };
    },

    created() {
        // Подписка на событие приложения
        this.$Bitrix.eventEmitter.subscribe('mymodule:mycomponent:action', this.handleAction);
    },

    beforeUnmount() {
        // Важно отписаться при удалении компонента
        this.$Bitrix.eventEmitter.unsubscribe('mymodule:mycomponent:action', this.handleAction);
    },

    methods: {
        handleAction(event) {
            const data = event.getData();
            console.log('Данные события:', data);
        },
        onClick() {
            this.count++;
            this.$emit('buttonClicked', this.count);
        }
    },

    // language=Vue — директива для подсветки синтаксиса в PhpStorm
    template: `
        <div>
            <h3>{{ title }}</h3>
            <p>Локальная фраза: {{ $Bitrix.Loc.getMessage('MYMODULE_HELLO') }}</p>
            <p>Значение счетчика: {{ count }}</p>
            <button @click="onClick">Нажать</button>
        </div>
    `
};
```

### Мутация компонента

Поведение существующего мутабельного компонента можно изменить методом `BitrixVue.mutateComponent`.

```javascript
BitrixVue.mutateComponent(source, mutations): boolean
```

-  `source` — имя компонента или ссылка на объект компонента. Имя компонента — первый аргумент `mutableComponent` в его исходном коде, например, `ui-audioplayer`.

-  `mutations` — объект с изменениями: новые методы, вычисляемые свойства, шаблон.

Метод возвращает `true`, если мутация зарегистрирована. Если передать объект обычного Vue-компонента, метод выведет ошибку в консоль и вернет `false`. Для имени результат всегда `true`, даже если такого компонента нет: мутация применится, когда компонент зарегистрируют.

Регистрируйте мутацию до первого рендеринга компонента. Порядок относительно `mutableComponent` не важен. После первого рендеринга Vue использует уже скомпилированный шаблон, поэтому новый `template` не применится.

```javascript
import {BitrixVue} from 'ui.vue3';

// Заменяем шаблон компонента 'mymodule-widget' из примера выше
BitrixVue.mutateComponent('mymodule-widget', {
    template: `
        <div v-if="visible" style="color: red; padding: 10px;">
            Внимание: важное сообщение!
        </div>
    `
});
```

#### Плейсхолдеры для шаблонов

Чтобы расширить, а не заменить исходный шаблон, используйте плейсхолдер `#PARENT_TEMPLATE#`. BitrixVue подставит исходный шаблон только вместо первого плейсхолдера.

```javascript
import {BitrixVue} from 'ui.vue3';

// Добавим красную рамку вокруг исходного содержимого компонента
BitrixVue.mutateComponent('mymodule-widget', {
    template: `
        <div style="border: 1px solid red;">
            #PARENT_TEMPLATE#
        </div>
    `
});
```

#### Доступ к исходным методам и свойствам

При мутации можно обратиться к оригинальной логике компонента через префикс `parent`. Первую букву из названия свойства или метода после префикса нужно перевести в верхний регистр.

Исходные методы и вычисляемые свойства доступны под именами `parentИмя`. Функции верхнего уровня, например `data` и хук `created`, мутация заменяет целиком. Чтобы сохранить исходную логику, вызовите `this.parentData()` или `this.parentCreated()`. Для хука `beforeCreate` такой вызов недоступен: Vue создает методы компонента позже.

{% note warning "" %}

К одному компоненту можно применить несколько мутаций, они выполняются в порядке регистрации, а шаблоны с `#PARENT_TEMPLATE#` вкладываются друг в друга. Но если две мутации заменяют один и тот же метод, `data` или хук и обе вызывают исходный через `parent`, вызов уйдет в бесконечную рекурсию с ошибкой `Maximum call stack size exceeded`. Меняйте такой метод в одной мутации.

{% endnote %}

Допустим, в продукте есть компонент `mymodule-chat`:

```javascript
import {BitrixVue} from 'ui.vue3';

export const Chat = BitrixVue.mutableComponent('mymodule-chat', {
    data() {
        return { counter: 0, lastText: '' };
    },
    watch: {
        counter(current, previous) {
            console.log(`Счетчик: ${previous} → ${current}`);
        }
    },
    methods: {
        sendText(text) {
            this.lastText = text;
            this.counter++;
        }
    },
    template: `
        <div>
            <button @click="sendText('Привет')">Отправить</button>
            <span>{{ lastText }}</span>
        </div>
    `
});
```

Расширьте его метод `sendText`:

```javascript
import {BitrixVue} from 'ui.vue3';

BitrixVue.mutateComponent('mymodule-chat', {
    methods: {
        sendText(text) {
            const modifiedText = `[${text}]`;
            // Вызываем исходный метод с новым текстом
            this.parentSendText(modifiedText);
        }
    }
});
```

#### Мутация свойств props и watch

Свойство `props` может быть массивом или объектом. Если типы не совпали, BitrixVue сконвертирует `props` в объект. Если у исходного компонента нет `props`, передавайте объект: массив вызовет ошибку JavaScript.

В `watch` используйте префикс `parentWatch`, а не `parent`. Это правило помогает BitrixVue избежать путаницы между наблюдением за изменением свойства `watch` и другими мутациями.

```javascript
import {BitrixVue} from 'ui.vue3';

BitrixVue.mutateComponent('mymodule-chat', {
    data() {
        return {
            ...this.parentData(), // Сохраняем исходные counter и lastText
            watcherText: ''
        };
    },
    watch: {
        counter(current, previous) {
            // Вызываем исходный наблюдатель
            this.parentWatchCounter(current, previous);

            if (current === 10) {
                this.watcherText = `Отправлено сообщений: ${current}`;
            }
        }
    },
    template: `
        <div>
            #PARENT_TEMPLATE#
            <p>{{ watcherText }}</p>
        </div>
    `
});
```

Префикс `parentWatch` работает для ключей без точки. Для ключа вида `user.name` исходный наблюдатель недоступен.

#### Полная замена свойств

Если нужно не расширить, а полностью заменить свойство, используйте префикс `replace`. Свойство после префикса нужно указать с заглавной буквы, например, `replaceMixins`.

```javascript
import {BitrixVue} from 'ui.vue3';

const loggerMixin = {
    methods: {
        log(text) {
            console.log(text);
        }
    }
};

BitrixVue.mutateComponent('mymodule-chat', {
    replaceMixins: [loggerMixin] // Полностью заменит свойство mixins исходного компонента
});
```

Префикс поддерживают свойства `mixins`, `inject`, `emits` и `expose`. Значение передавайте массивом, для `replaceEmits` подходит и объект.

Без префикса BitrixVue добавляет элементы массива к исходным. Если исходного свойства нет, мутация завершится ошибкой JavaScript, поэтому в таком случае тоже используйте `replace`.

### Клонирование компонентов

Клонирование создает новый компонент на основе существующего с внесенными изменениями. В отличие от мутации, клон — это отдельный компонент. Клонировать можно и BitrixVue, и обычные Vue-компоненты. В BitrixVue 3 клон всегда создается из оригинального компонента, даже если к оригиналу уже применили мутации.

Для клонирования используйте метод `BitrixVue.cloneComponent`.

```javascript
BitrixVue.cloneComponent(source, mutations): BitrixVueComponentProxy
```

-  `source` — имя, объект BitrixVue или обычный Vue-компонент.

-  `mutations` — объект с изменениями для клона. Плейсхолдеры и префиксы `parent`, `parentWatch` и `replace` работают так же, как в мутации.

Метод возвращает объект нового компонента. Если `source` — не строка и не объект компонента, метод вернет `null`. Если компонента с переданным именем еще нет, клон обратится к нему при рендеринге. Когда компонент не появится и к этому моменту, клон выведет ошибку в консоль, а вместо содержимого — пустой HTML-комментарий.

{% note warning "" %}

BitrixVue старается соблюдать обратную совместимость мутабельных компонентов, но после обновлений продукта необходимо проверять, что ваши мутации работают корректно.

Если вы клонируете классические Vue-компоненты, обратная совместимость не гарантируется. Таким клонам требуется особое внимание при обновлениях.

{% endnote %}

В примере расширение `mymodule.widget` экспортирует мутабельный компонент `MyWidget`, код которого приведен выше.

```javascript
import {BitrixVue} from 'ui.vue3';
import {MyWidget} from 'mymodule.widget';

// Создаем клон с другим шаблоном
const MyClone = BitrixVue.cloneComponent(MyWidget, {
    template: `<div>Клон! #PARENT_TEMPLATE#</div>`
});

// Используем клон как обычный компонент
BitrixVue.createApp({
    components: { MyClone },
    template: `<MyClone />`
}).mount('#app');
```

### Отложенная загрузка компонентов

Чтобы ускорить загрузку приложения, подключайте тяжелые компоненты по необходимости. Используйте метод `BitrixVue.defineAsyncComponent`.

```javascript
BitrixVue.defineAsyncComponent(extension, componentExportName, options?)
```

-  `extension` — имя Bitrix JS-расширения, где лежит компонент. Строка, обязательный параметр.

-  `componentExportName` — имя переменной, которую экспортирует это расширение. Строка, обязательный параметр.

-  `options` — объект с дополнительными опциями, необязательный параметр.

   -  `loadingComponent` — объект компонента-заглушки на время загрузки. Обязателен, если передан `options`: без него вместо компонента появится блок с текстом об ошибке настройки.

   -  `errorComponent` — объект компонента для показа ошибки. Появляется, когда истекает `timeout`.

   -  `delay` — задержка перед показом заглушки в миллисекундах, целое число. По умолчанию — `200`.

   -  `timeout` — максимальное время загрузки в миллисекундах, целое число. По умолчанию не ограничено.

   -  `delayLoadExtension` — искусственная задержка загрузки для отладки в миллисекундах, целое число. По умолчанию задержки нет.

Метод возвращает компонент-обертку, который загружает расширение при первом рендеринге. Если в расширении нет экспорта с именем `componentExportName`, на его месте появится блок с текстом `Extension ... or export variable ... is not found!`.

{% note warning "" %}

Если расширение не загрузилось, например из-за сетевой ошибки, BitrixVue не передает ошибку в Vue. Без `timeout` пользователь продолжит видеть заглушку, а `errorComponent` не появится. Задавайте `timeout` вместе с `errorComponent`.

{% endnote %}

```javascript
import {BitrixVue} from 'ui.vue3';

// Компоненты-заглушки
const LoadingBlock = { template: `<div>Загрузка...</div>` };
const ErrorBlock = { template: `<div>Не удалось загрузить компонент</div>` };

const app = BitrixVue.createApp({
    components: {
        // Компонент загрузится только когда потребуется
        HeavyComponent: BitrixVue.defineAsyncComponent(
            'some.module.heavycomponent', // Расширение
            'HeavyComponent',             // Имя экспорта
            {
                loadingComponent: LoadingBlock,
                errorComponent: ErrorBlock,
                delay: 200,
                timeout: 10000
            }
        )
    },
    data() {
        return { showHeavy: false };
    },
    template: `
        <button @click="showHeavy = true">Загрузить</button>
        <HeavyComponent v-if="showHeavy" />
    `
});

app.mount('#application');
```

## Директивы

Директивы — это специальные атрибуты Vue, которые позволяют напрямую работать с DOM. Используйте их для простых задач, например, для установки фокуса или добавления поведения при наведении. Для сложного переиспользуемого интерфейса лучше подходят компоненты.

Локальную директиву можно определить как обычный объект с хуками жизненного цикла (например, `mounted`).

```javascript
export const focus = {
    // Элемент получит фокус после вставки в DOM
    mounted: (el) => el.focus()
};
```

Импортируйте директиву и зарегистрируйте ее в компоненте. Имя директивы в коде пишется в нижнем регистре — тогда в шаблоне можно будет использовать `v-focus` без дополнительного переименования.

```javascript
import {focus} from './directives/focus';

const Component = {
    directives: {
        focus // Регистрируем локальную директиву
    },
    template: `<input v-focus>` // Используем в шаблоне
}
```

{% note warning "" %}

Не используйте директивы автофокуса для элементов, которые появляются с анимацией. Браузер переместит фокус на невидимый элемент и нарушит анимацию.

{% endnote %}

Директивы, как и компоненты, нужно оформлять как [Bitrix Core.js Extension](./../framework/extensions.md). Размещайте их в папке `directives`. Файл директивы должен содержать JSDoc-комментарий с примером использования и экспортировать объект директивы.

```javascript
/**
 * Директива для автоматического фокуса на элементе.
 * @example <input v-focus>
 */
export const focus = {
    mounted: (el) => el.focus()
};
```

## Интеграция с Bitrix Framework {#bitrix-integration}

Все интеграционные методы Bitrix Framework доступны в компонентах через глобальную переменную `$Bitrix`. Это единая точка доступа к локализациям, событиям, данным и системным клиентам.

-  В шаблоне используйте `$Bitrix`.

-  В вычисляемых свойствах, методах и хуках используйте `this.$Bitrix`.

-  В хуке `beforeCreate` и функции `data()` используйте `this.$bitrix` с маленькой буквы. Имя `$Bitrix` — вычисляемое свойство, а Vue создает такие свойства позже.

### Основные классы

-  `$Bitrix.Loc` — работа с языковыми фразами

-  `$Bitrix.eventEmitter` — события внутри приложения

-  `$Bitrix.Application` — связь с контроллером

-  `$Bitrix.Data` — общие данные приложения

-  `$Bitrix.RestClient` — REST-клиент

-  `$Bitrix.PullClient` — Pull-клиент

### Локализация \$Bitrix.Loc

Используйте `$Bitrix.Loc.getMessage(messageId, replacements)` для вывода языковых фраз. Метод возвращает строку, а если фразы нет — пустую строку. В параметре `replacements` передайте объект с заменами. Когда значение замены меняется, Vue обновляет текст.

```javascript
export const UserCounter = {
    data() {
        return { userCount: 5 };
    },
    methods: {
        showMessage() {
            const text = this.$Bitrix.Loc.getMessage('MYMODULE_SUCCESS');
            alert(text);
        }
    },
    template: `
        <div>{{ $Bitrix.Loc.getMessage('MYMODULE_HELLO') }}</div>
        <div>{{ $Bitrix.Loc.getMessage('MYMODULE_USER_COUNT', {'#COUNT#': userCount}) }}</div>
        <button @click="showMessage">OK</button>
    `
};
```

Метод не экранирует значения замен. Выводите фразы через `{{ }}`: Vue экранирует такой текст. Не передавайте в `v-html` фразы с данными пользователя.

Используйте `BitrixVue.getFilteredPhrases(vueInstance, phrasePrefix, phrases = null)`, если компонент работает с большим количеством фраз. Первым аргументом передайте экземпляр компонента `this`, вторым — префикс или массив префиксов. Метод возвращает замороженный объект, где ключи — коды фраз.

```javascript
import {BitrixVue} from 'ui.vue3';

export const Greeting = {
    computed: {
        phrases() {
            return BitrixVue.getFilteredPhrases(this, 'MYMODULE_');
        }
    },
    template: `<div>{{ phrases.MYMODULE_HELLO }}</div>`
};
```

{% note tip "" %}

Подробнее в статье Локализация: [методы `$Bitrix.Loc`](./localization.md#vue-js) и [параметры `getFilteredPhrases`](./localization.md#filtered-phrases).

{% endnote %}

### События приложения \$Bitrix.eventEmitter

Обменивайтесь событиями между любыми компонентами одного приложения. Обработчик получает объект события, данные из него возвращает метод `getData()`.

```javascript
// Компонент отправляет событие
export const Sender = {
    methods: {
        send() {
            this.$Bitrix.eventEmitter.emit('mymodule:sender:send', { foo: 'bar' });
        }
    },
    template: `<button @click="send">Отправить</button>`
};

// Компонент получает событие
export const Receiver = {
    data() {
        return { foo: '' };
    },
    created() {
        this.$Bitrix.eventEmitter.subscribe('mymodule:sender:send', this.handleSend);
    },
    beforeUnmount() {
        this.$Bitrix.eventEmitter.unsubscribe('mymodule:sender:send', this.handleSend);
    },
    methods: {
        handleSend(event) {
            const { foo } = event.getData();
            this.foo = foo;
        }
    },
    template: `<div>Получены данные: {{ foo }}</div>`
};
```

Формат имени события — `модуль:компонент:действие`. Например, `ui:button:click`.

### Контекст приложения \$Bitrix.Application

Связывайте компоненты с контроллером приложения.

-  `$Bitrix.Application.set(instance)` — сохраняет ссылку на контроллер. Вызывайте метод в хуке `beforeCreate` корневого компонента.

-  `$Bitrix.Application.get()` — возвращает сохраненный контроллер. Если его не передали, метод возвращает `null`.

Набор методов задает сам контроллер. В примере из раздела [Структура приложения](#app-structure) контроллер передает себя в приложение, а компонент вызывает его метод `detachTemplate`:

```javascript
// Корневой компонент, controller — экземпляр TaskManager
const createRootComponent = (controller) => ({
    components: { CloseButton },
    beforeCreate() {
        this.$bitrix.Application.set(controller);
    },
    template: `<CloseButton/>`
});

// Дочерний компонент
const CloseButton = {
    methods: {
        close() {
            this.$Bitrix.Application.get().detachTemplate();
        }
    },
    template: `<button @click="close">Закрыть</button>`
};
```

### Общие данные \$Bitrix.Data

Класс сохраняет произвольные данные в контексте Vue-приложения и получает их из компонента любого уровня вложенности. Позволяет организовать взаимодействие между компонентами без сложной системы синхронизации.

{% note info "" %}

Класс `$Bitrix.Data` не заменяет реактивные переменные из `props` и `data`: когда значение меняется, Vue не перерисовывает компоненты.

{% endnote %}

-  `$Bitrix.Data.set(name, value)` — сохраняет значение любого типа под строковым ключом `name`. Ничего не возвращает.

-  `$Bitrix.Data.get(name, defaultValue)` — возвращает сохраненное значение. Если ключа нет или в нем лежит `null` или `undefined`, метод возвращает `defaultValue`. Без второго аргумента результат в этом случае — `undefined`.

```javascript
// Сохранить данные
this.$Bitrix.Data.set('currentUser', { id: 1, name: 'Alex' });

// Получить данные
const user = this.$Bitrix.Data.get('currentUser');
const items = this.$Bitrix.Data.get('items', []); // Значение по умолчанию
```

### REST и Push-клиенты

Для внешних виджетов, например онлайн-форм или виджетов чата, которые работают за пределами продуктов Bitrix Framework, используйте классы `$Bitrix.RestClient` и `$Bitrix.PullClient`.

Во всех остальных случаях используйте стандартные импорты:

```javascript
import {rest as Rest} from 'rest.client';
import {PULL as Pull} from 'pull.client';
```

Классы `$Bitrix.RestClient` и `$Bitrix.PullClient` имеют одинаковый набор методов.

-  `.get()` — возвращает текущий клиент. Если клиент не установлен, возвращает `BX.rest` или `BX.PULL` соответственно, которые не подходят для внешних ресурсов.

-  `.set(instance)` — устанавливает кастомный клиент.

-  `.isCustom()` — возвращает `true`, если был установлен кастомный клиент.

Чтобы настроить клиенты, создайте их экземпляры и передайте в хуке `beforeCreate` корневого компонента. Параметры `RestClient` в примере:

-  `endpoint` — адрес REST на сайте с Bitrix Framework,

-  `queryParams` — данные авторизации, которые клиент добавит к каждому запросу,

-  `cors` — разрешает запросы с другого домена.

Токен `accessToken` и идентификатор пользователя `userId` виджет получает при авторизации. Pull-клиенту передайте тот же REST-клиент в `restClient`: через него он получает настройки подключения. Значение `serverEnabled: true` включает работу с сервером, без него внешняя страница оставит клиент выключенным. Собственный Pull-клиент подключается к серверу только после вызова `start()`.

```javascript
import {BitrixVue} from 'ui.vue3';
import {RestClient} from 'rest.client';
import {PullClient} from 'pull.client';

export const startWidget = (accessToken, userId) => {
    const restClient = new RestClient({
        endpoint: 'https://portal.example.com/rest',
        queryParams: { auth: accessToken },
        cors: true
    });
    const pullClient = new PullClient({
        restClient,
        userId,
        serverEnabled: true
    });

    pullClient.start().catch((error) => {
        console.error('Не удалось подключиться к Pull-серверу', error);
    });

    BitrixVue.createApp({
        beforeCreate() {
            this.$bitrix.RestClient.set(restClient);
            this.$bitrix.PullClient.set(pullClient);
        },
        template: '<div>Виджет</div>'
    }).mount('#application');
};
```

После настройки используйте клиенты в компонентах. Получите клиент методом `.get()` и работайте с ним. Метод `subscribe` Pull-клиента возвращает функцию, которая отменяет подписку. Вызовите ее при удалении компонента. Компонент из примера зарегистрируйте в `components` корневого компонента.

```javascript
export const UserCard = {
    data() {
        return { userName: '', error: '' };
    },
    created() {
        const rest = this.$Bitrix.RestClient.get();
        rest.callMethod('user.get', { ID: 1 }).then(
            (result) => {
                this.userName = result.data()[0]?.NAME ?? '';
            },
            (result) => {
                this.error = String(result.error());
            }
        );

        const pull = this.$Bitrix.PullClient.get();
        this.unsubscribePull = pull.subscribe({
            moduleId: 'mymodule',
            command: 'userUpdated',
            callback: (params) => {
                this.userName = params.name;
            }
        });
    },
    beforeUnmount() {
        this.unsubscribePull();
    },
    template: `<div>{{ error || userName }}</div>`
};
```

Команду `userUpdated` с параметром `name` отправляет ваш модуль `mymodule` на сервере. Как это сделать, описано в статье [Отправка команд из PHP](../modules/pull/sending-events.md).

Если нужно реагировать на смену клиента, подпишитесь на события.

```javascript
import {BitrixVue} from 'ui.vue3';

export const ClientObserver = {
    created() {
        this.$Bitrix.eventEmitter.subscribe(BitrixVue.events.restClientChange, this.onRestChange);
        this.$Bitrix.eventEmitter.subscribe(BitrixVue.events.pullClientChange, this.onPullChange);
    },
    beforeUnmount() {
        this.$Bitrix.eventEmitter.unsubscribe(BitrixVue.events.restClientChange, this.onRestChange);
        this.$Bitrix.eventEmitter.unsubscribe(BitrixVue.events.pullClientChange, this.onPullChange);
    },
    methods: {
        onRestChange() {
            console.log('REST-клиент изменен');
        },
        onPullChange() {
            console.log('Pull-клиент изменен');
        }
    },
    template: `<div></div>`
};
```

## Работа с событиями в BitrixVue

В рамках приложений BitrixVue 3 можно работать с тремя уровнями событийной модели.

1. Уровень компонентов — стандартные события Vue. Используйте для связи между родителем и прямым потомком.

   В методе дочернего компонента отправьте событие:

   ```javascript
   this.$emit('update', data);
   ```

   В шаблоне родительского компонента назначьте обработчик:

   ```html
   <ChildComponent @update="handleUpdate" />
   ```

2. Уровень приложения — класс `$Bitrix.eventEmitter`. Используйте, чтобы не пробрасывать события через несколько уровней дерева компонентов.

   ```javascript
   // Отправка
   this.$Bitrix.eventEmitter.emit('module:component:action', data);

   // Подписка
   this.$Bitrix.eventEmitter.subscribe('module:component:action', handler);
   ```

3. Уровень сайта — глобальный `EventEmitter`. Используйте для связи между разными приложениями на странице.

   ```javascript
   import {EventEmitter} from 'main.core.events';

   // Отправка
   EventEmitter.emit('global:event', data);

   // Подписка
   EventEmitter.subscribe('global:event', handler);
   ```

В примерах `data` — данные события, а `handler` — функция-обработчик. Для второго и третьего уровней отменяйте подписку методом `unsubscribe` с тем же именем события и той же функцией, например, в хуке `beforeUnmount`.

## Роутинг для внешних сайтов VueRouter

Для создания одностраничных приложений (SPA) с маршрутизацией используйте [официальную библиотеку Vue Router](https://router.vuejs.org/introduction.html). Подключите расширение `ui.vue3.router`.

```javascript
import {BitrixVue} from 'ui.vue3';
import {createRouter, createWebHashHistory} from 'ui.vue3.router';

// 1. Определяем компоненты для маршрутов.
// В реальном проекте они будут импортированы из отдельных файлов.
const Foo = { template: '<div>Страница 1</div>' };
const Bar = { template: '<div>Страница 2</div>' };

// 2. Определяем маршруты.
const routes = [
  { path: '/foo', component: Foo },
  { path: '/bar', component: Bar }
];

// 3. Создаем экземпляр маршрутизатора.
const router = createRouter({
    history: createWebHashHistory(), // Используем хеш-режим для простоты
    routes,
});

// 4. Создаем корневой компонент приложения и подключаем роутер.
const application = BitrixVue.createApp({
    template: `
        <div>
            <h3>Мое SPA на Vue Router</h3>
            <div>
                <router-link to="/foo">Страница 1</router-link> |
                <router-link to="/bar">Страница 2</router-link>
            </div>
            <hr>
            <!-- Здесь будет отображаться компонент текущего маршрута -->
            <router-view></router-view>
        </div>
    `
});

application.use(router);
application.mount('#application');
```

Для кода без транспиляции используйте глобальный объект `BX.Vue3.VueRouter`.

## Централизованное хранение данных

В небольших приложениях данные можно хранить внутри компонентов. Когда приложение разрастается, управлять состоянием становится сложнее: данные дублируются, синхронизация требует передачи событий через цепочку компонентов.

Централизованное хранилище решает эту задачу. Компоненты получают доступ к общему состоянию и обновляются при его изменении. BitrixVue поддерживает два решения: [Pinia](https://pinia.vuejs.org/introduction.html) и [Vuex](https://vuex.vuejs.org/). Pinia — рекомендуемое хранилище с версии Vue 3.

### Pinia

Для работы с Pinia подключите расширение `ui.vue3.pinia`. В примере код разделен на три файла в папке `src` расширения.

1. Определите хранилище через `defineStore` в файле `stores/counter.js`. Задайте уникальное имя, опишите состояние, геттеры и действия.

   ```javascript
   import {defineStore} from 'ui.vue3.pinia';

   export const useCounterStore = defineStore('counter', {
       state: () => ({ count: 0 }),
       getters: { double: (state) => state.count * 2 },
       actions: { increment() { this.count++; } }
   });
   ```

2. Создайте в файле `component/counter.js` компонент, который использует хранилище. Функции `mapState` и `mapActions` добавляют в компонент данные и методы хранилища.

   ```javascript
   import {mapState, mapActions} from 'ui.vue3.pinia';
   import {useCounterStore} from '../stores/counter';

   export const Counter = {
       computed: {
           ...mapState(useCounterStore, ['count', 'double'])
       },
       methods: {
           ...mapActions(useCounterStore, ['increment'])
       },
       template: `
           <div>{{ count }} x 2 = {{ double }}</div>
           <button @click="increment">+1</button>
       `
   };
   ```

3. В точке входа расширения создайте экземпляр Pinia методом `createPinia` и подключите его к приложению через `app.use(pinia)` до монтирования.

   ```javascript
   import {BitrixVue} from 'ui.vue3';
   import {createPinia} from 'ui.vue3.pinia';
   import {Counter} from './component/counter';

   const pinia = createPinia();
   const app = BitrixVue.createApp({
       components: { Counter },
       template: '<Counter/>'
   });

   app.use(pinia);
   app.mount('#application');
   ```

Имя хранилища в `defineStore` должно быть уникальным в пределах экземпляра Pinia. Чтобы несколько приложений на странице работали с общими данными, подключите к ним один и тот же экземпляр `pinia`. У каждого экземпляра свои данные, даже если имена хранилищ совпадают.

Для кода без транспиляции используйте глобальный объект `BX.Vue3.Pinia`.

### Vuex

Для работы с Vuex подключите расширение `ui.vue3.vuex`. Создайте хранилище с помощью `createStore`, определите состояние, мутации и действия. Подключите хранилище к приложению через `app.use(store)` до монтирования. В компонентах обращайтесь к хранилищу через `this.$store`.

```javascript
import {BitrixVue} from 'ui.vue3';
import {createStore} from 'ui.vue3.vuex';

const store = createStore({
    state: () => ({ count: 0 }),
    mutations: { increment(state) { state.count++; } },
    actions: { increment(context) { context.commit('increment'); } }
});

const Counter = {
    computed: {
        count() { return this.$store.state.count; }
    },
    methods: {
        increment() { this.$store.dispatch('increment'); }
    },
    template: `
        <div>{{ count }}</div>
        <button @click="increment">+1</button>
    `
};

const app = BitrixVue.createApp({
    components: { Counter },
    template: '<Counter/>'
});

app.use(store);
app.mount('#application');
```

Чтобы разделить логику на модули, используйте опцию `modules`. Укажите в модуле `namespaced: true`, тогда его действия, мутации и геттеры получат префикс с именем модуля. В компонентах вызывайте действия с этим префиксом, а состояние читайте из `this.$store.state.<имя модуля>`.

```javascript
import {BitrixVue} from 'ui.vue3';
import {createStore} from 'ui.vue3.vuex';

const tasks = {
    namespaced: true,
    state: () => ({ items: [] }),
    mutations: {
        add(state, title) { state.items.push(title); }
    },
    actions: {
        addTask(context, title) { context.commit('add', title); }
    }
};

const store = createStore({
    modules: { tasks }
});

const app = BitrixVue.createApp({
    computed: {
        items() { return this.$store.state.tasks.items; }
    },
    methods: {
        addTask() {
            this.$store.dispatch('tasks/addTask', 'Новая задача');
        }
    },
    template: `
        <button @click="addTask">Добавить</button>
        <div v-for="(title, index) in items" :key="index">{{ title }}</div>
    `
});

app.use(store);
app.mount('#application');
```

Для кода без транспиляции используйте глобальный объект `BX.Vue3.Vuex`.

## Интеграция с Dexie (IndexedDB)

Для работы с локальной базой данных IndexedDB в BitrixVue используйте расширение `ui.dexie`. Оно содержит библиотеку Dexie.

Подключите расширения `ui.dexie` и `ui.vue3`. Для реактивной работы с данными импортируйте `liveQuery` из `ui.dexie` и `useObservable` из `ui.vue3`.

Сначала создайте базу данных и определите схему. Затем используйте `liveQuery` для создания реактивного запроса. Функция `useObservable` превращает результат запроса в реактивные данные, которые Vue сможет автоматически обновлять.

```javascript
import {BitrixVue, useObservable} from 'ui.vue3';
import {Dexie, liveQuery} from 'ui.dexie';

// Создание и настройка базы данных
const db = new Dexie('vuedbsample');
db.version(1).stores({
    items: '++id, name' // Поле id автоинкрементное, поле name индексируется
});

const DBItems = {
    data() {
        return {
            error: '',
            // Реактивный запрос: выбираем элементы, имена которых начинаются на 'A'
            items: useObservable(
                liveQuery(() =>
                    db.items
                        .where('name')
                        .startsWithAnyOf('A', 'a')
                        .sortBy('id')
                )
            ),
        };
    },
    methods: {
        async addItem() {
            const name = prompt('Укажите элемент, название которого начинается на латинскую букву "A":');
            if (!name) {
                return;
            }

            try {
                await db.items.add({ name });
                this.error = '';
            } catch (error) {
                this.error = error.message;
            }
        },
        async clearItems() {
            try {
                await db.items.clear();
                this.error = '';
            } catch (error) {
                this.error = error.message;
            }
        }
    },
    template: `
        <h2>Интеграция с Dexie (IndexedDB)</h2>
        <p v-if="error">{{ error }}</p>
        <button @click="addItem">Добавить элемент</button>
        <button @click="clearItems">Очистить список</button>
        <ul>
            <li v-for="item in items" :key="item.id">
                {{ item.id }}, {{ item.name }}
            </li>
        </ul>
    `
};

const application = BitrixVue.createApp({
    components: { DBItems },
    template: `<DBItems/>`
});
application.mount('#application');
```

В этом примере список `items` реактивно связан с результатом запроса к IndexedDB. При добавлении или удалении элементов из базы данных интерфейс автоматически обновится.

Для работы в скриптах без транспиляции используйте глобальные пространства имен:

-  `BX.DexieExport` — для доступа к `Dexie` и `liveQuery`,

-  `BX.Vue3` — для доступа к функциям Vue, `BitrixVue` и `useObservable`.

Пространство имен `BX.Dexie3` содержит те же функции и сохранено для обратной совместимости.

## Teleport: Перемещение части шаблона

Компонент `<teleport>` позволяет отрисовать часть шаблона компонента в другом месте DOM-дерева, вне текущего Vue-приложения. Это полезно для создания модальных окон, всплывающих подсказок или уведомлений, которые должны быть отрисованы в `body` или другом корневом элементе.

Укажите целевой DOM-элемент через атрибут `to`. Передайте селектор, например, `#modal-container`, или сам элемент. Целевой элемент должен существовать на странице до монтирования `<teleport>`. Чтобы показывать и скрывать содержимое, используйте `v-if`.

```javascript
import {BitrixVue} from 'ui.vue3';

BitrixVue.createApp({
    data: () => ({
        showModal: false,
    }),
    template: `
        <div style="border: 1px solid green; padding: 10px;">
            <div>Контент внутри Vue-приложения</div>
            <button @click="showModal = true">Открыть модальное окно</button>

            <teleport to="#modal-container">
                <div v-if="showModal" class="modal" style="border: 2px solid blue; padding: 20px;">
                    <p>Содержимое модального окна, отрендеренное через teleport</p>
                    <button @click="showModal = false">Закрыть</button>
                </div>
            </teleport>
        </div>
    `
}).mount('#application');
```

В HTML-коде страницы создайте целевой контейнер:

```html
<div id="application"></div>
<!-- Контейнер для телепортируемого контента -->
<div id="modal-container"></div>
```

Когда `showModal` становится `true`, Vue отрисовывает содержимое элемента `<teleport>` в контейнере `#modal-container`. При этом логическая связь компонента с его содержимым сохраняется: события и данные продолжают работать.

Атрибут `:disabled` отключает перенос, но не скрывает содержимое. Если передать `:disabled="true"`, Vue отрисует содержимое там, где оно объявлено в шаблоне.

## Внешние библиотеки

Чтобы использовать внешнюю библиотеку, соберите ее как Bitrix JS Extension.

1. Найдите ESM-версию библиотеки.

2. Удалите лишние импорты и добавьте зависимости от модулей Bitrix, например, `import {...} from 'ui.vue3'`.

3. Экспортируйте нужные функции.

4. В комментарии укажите ссылку на исходник `@source` и список изменений `Modify list`.

Пример готового расширения для `vue-router` лежит в `/bitrix/modules/ui/install/js/ui/vue3/router/`.

## Отладка

По умолчанию BitrixVue запускается в режиме production. На сайте для разработки включите режим разработчика: BitrixVue подключит отладочную сборку Vue и начнет выводить предупреждения в консоль.

Добавьте в файл `/local/php_interface/init.php`:

```php
define('VUEJS_DEBUG', true);
```

Чтобы вместо текста фраз выводились их коды, добавьте вторую константу. Она работает только вместе с `VUEJS_DEBUG`:

```php
define('VUEJS_LOCALIZATION_DEBUG', true);
```

Также установите расширение Vue.js Devtools для вашего браузера. Оно позволит инспектировать дерево компонентов, состояния, события и производительность.