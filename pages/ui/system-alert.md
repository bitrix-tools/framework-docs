---
title: Системный алерт
description: 'Системный алерт ui.system.alert. UI Bitrix Framework: класс Alert, параметры, кнопка закрытия, изображение, оформление AlertDesign, управление после создания и Vue-компонент.'
---

Системный алерт — это блок для уведомлений, предупреждений и ошибок в интерфейсе. В него можно передать короткий текст или готовый DOM-узел. Компонент оформляет сообщение по правилам дизайн-системы: задает фон и рамку, может показать изображение слева и кнопку закрытия.

В Bitrix Framework за системный алерт отвечает расширение `ui.system.alert`. Оно экспортирует класс `BX.UI.System.Alert.Alert`, объект `AlertDesign` и Vue-компонент.

Выберите расширение под задачу:

-  `ui.system.alert` — блок сообщения на странице по правилам дизайн-системы, который создают из JavaScript или Vue,

-  [ui.alerts](./ui-alerts.md) — блок сообщения, разметку которого можно вывести и на сервере,

-  [ui.dialogs.messagebox](./dialogs-messagebox.md) — окно поверх страницы, если нужен ответ пользователя.

## Подключить расширение

Если вы подключаете компонент из PHP, загрузите расширение `ui.system.alert`.

```php
\Bitrix\Main\UI\Extension::load('ui.system.alert');
```

Если вы работаете в модульном JavaScript, импортируйте класс и константы из `ui.system.alert`.

```js
import { Alert, AlertDesign } from 'ui.system.alert';
```

В скрипте на странице без сборки после `Extension::load()` те же экспорты доступны в глобальном объекте `BX.UI.System.Alert`.

```js
const { Alert, AlertDesign } = BX.UI.System.Alert;
```

## Создать алерт

Чтобы создать алерт, выполните основные действия:

1. Создайте экземпляр `Alert`.

2. Передайте текст или DOM-узел в параметр `content`.

3. Получите DOM-узел через `render()`.

4. Добавьте полученный узел на страницу, в примерах это контейнер `<div id="alert-container"></div>`.

**Пример.** Алерт с оформлением `AlertDesign.tintedSuccess` показывает сообщение о сохранении настроек.

```js
import { Alert, AlertDesign } from 'ui.system.alert';

const alert = new Alert({
    design: AlertDesign.tintedSuccess,
    content: 'Настройки сохранены.',
});

document.getElementById('alert-container').append(alert.render());
```

![](./_images/ui-system-alert.png){width=1232px height=103px}

Строку компонент выводит как текст, HTML-теги в ней не работают. Поэтому в `content` можно передавать данные пользователя без экранирования. Чтобы добавить ссылку или другую разметку, передайте готовый DOM-элемент. Данные пользователя в нем задавайте через `textContent`, а не `innerHTML`.

**Пример.** Алерт предупреждает о незаполненных полях и выводит ссылку на форму.

```js
import { Alert, AlertDesign } from 'ui.system.alert';

const link = document.createElement('a');
link.href = '/documents/edit/';
link.textContent = 'Открыть форму';

const content = document.createElement('div');
content.append('Проверьте обязательные поля. ', link);

const alert = new Alert({
    design: AlertDesign.tintedWarning,
    content,
});

document.getElementById('alert-container').append(alert.render());
```

## Передать параметры

Конструктор `Alert` принимает объект с параметрами.

-  `design` — вариант оформления. По умолчанию компонент использует `AlertDesign.tinted`.

-  `hasCloseButton` — кнопка закрытия. Передайте `true`, чтобы показать кнопку. По умолчанию `false`.

-  `leftImage` — URL изображения слева. По умолчанию `null`. Если передать пустую строку или `null`, изображение не выводится.

-  `content` — содержимое алерта. Можно передать строку или DOM-узел. Если параметр не передан, компонент хранит `null`.

   Новое содержимое заменяет прежнее. Если передать `null`, алерт останется без содержимого.

-  `events.closeButtonClick` — обработчик клика по кнопке закрытия. По умолчанию `null`. У созданного алерта обработчик меняют через свойство `onClose`.

### Добавить кнопку закрытия

Чтобы добавить кнопку закрытия и обработать клик по ней, передайте `hasCloseButton: true` и обработчик в `events.closeButtonClick`.

Компонент сам не удаляет алерт по клику, а только вызывает обработчик закрытия. Чтобы удалить алерт при закрытии, вызовите `destroy()` в `events.closeButtonClick` или в обработчике, который задан свойством `onClose` после создания алерта. В параметрах конструктора ключа `onClose` нет.

```js
import { Alert, AlertDesign } from 'ui.system.alert';

const alert = new Alert({
    design: AlertDesign.tintedAlert,
    content: 'Не удалось сохранить изменения.',
    hasCloseButton: true,
    events: {
        closeButtonClick: () => {
            alert.destroy();
        },
    },
});

document.getElementById('alert-container').append(alert.render());
```

![](./_images/ui-system-alert-2.png){width=1253px height=114px}

### Добавить изображение

Чтобы показать изображение слева, передайте URL в `leftImage`.

```js
import { Alert, AlertDesign } from 'ui.system.alert';

const alert = new Alert({
    design: AlertDesign.tinted,
    content: 'Новая версия документации готова.',
    leftImage: '/images/alert-illustration.svg',
});

document.getElementById('alert-container').append(alert.render());
```

![](./_images/ui-system-alert-3.png){width=1262px height=194px}

## Выбрать оформление

Оформление компонента задается значениями из `AlertDesign`.

-  `AlertDesign.tinted` — синий нейтральный алерт для информационных сообщений.

-  `AlertDesign.tintedSuccess` — зеленый алерт для сообщений об успешном действии.

-  `AlertDesign.tintedWarning` — желтый алерт для предупреждений, которые требуют внимания.

-  `AlertDesign.tintedAlert` — красный алерт для ошибок и критичных сообщений.

## Управлять компонентом

Используйте свойства и методы `Alert`, чтобы управлять состоянием компонента.

-  `render()` возвращает корневой DOM-узел алерта. Повторный вызов возвращает тот же узел.

-  `destroy()` удаляет DOM-узел алерта, его содержимое и обработчик кнопки закрытия. Чтобы снова показать сообщение, создайте новый экземпляр `Alert`.

-  `content` позволяет прочитать или заменить содержимое после создания компонента.

-  `design` позволяет прочитать или заменить вариант оформления. Значение не из `AlertDesign` компонент пропускает и оставляет прежнее оформление.

-  `leftImage` позволяет прочитать или заменить URL изображения слева.

-  `hasCloseButton` позволяет показать или скрыть кнопку закрытия.

-  `onClose` позволяет прочитать или заменить обработчик кнопки закрытия. Чтобы убрать обработчик, присвойте `null`.

-  `container` возвращает корневой DOM-узел алерта или `null`, если компонент еще не отрисован.

**Пример.** Алерт сначала сообщает о проверке, а после нее меняет текст и оформление и получает кнопку закрытия.

```js
import { Alert, AlertDesign } from 'ui.system.alert';

const alert = new Alert({
    content: 'Проверяем настройки.',
});

document.getElementById('alert-container').append(alert.render());

// Вызовите функцию, когда проверка завершится
function showCheckResult()
{
    alert.content = 'Настройки проверены.';
    alert.design = AlertDesign.tintedSuccess;
    alert.onClose = () => alert.destroy();
    alert.hasCloseButton = true;
}
```

## Использовать Vue-компонент

Vue-компонент алерта принимает свойства `design`, `hasCloseButton`, `leftImage` и генерирует событие `closeButtonClick`. Текст алерта передайте в слот компонента. По клику на кнопку закрытия компонент остается на странице, поэтому скрывайте его в обработчике события, например через `v-if`.

Компонент доступен двумя способами, и оба дают один и тот же компонент:

-  через пространство `Vue` расширения `ui.system.alert` — вместе с классом `Alert` для обычного JavaScript,

-  из отдельного расширения `ui.system.alert.vue`, которое экспортирует только Vue-компонент.

Чтобы подключить отдельное расширение из PHP, загрузите `ui.system.alert.vue`. Вместе с ним загрузится и `ui.system.alert`.

```php
\Bitrix\Main\UI\Extension::load('ui.system.alert.vue');
```

**Пример.** Компонент регистрирует Vue-версию алерта из `ui.system.alert` под именем `SystemAlert` и выводит предупреждение с кнопкой закрытия.

```js
import { Vue, AlertDesign } from 'ui.system.alert';

export const ExampleComponent = {
    components: {
        SystemAlert: Vue.Alert,
    },
    data()
    {
        return {
            AlertDesign,
            isVisible: true,
        };
    },
    methods: {
        handleClose()
        {
            this.isVisible = false;
        },
    },
    template: `
        <SystemAlert
            v-if="isVisible"
            :design="AlertDesign.tintedWarning"
            :hasCloseButton="true"
            @closeButtonClick="handleClose"
        >
            Проверьте обязательные поля.
        </SystemAlert>
    `,
};
```

**Пример.** Тот же алерт, но компонент импортирован из расширения `ui.system.alert.vue`. Константы `AlertDesign` по-прежнему импортируйте из `ui.system.alert`.

```js
import { AlertDesign } from 'ui.system.alert';
import { Alert } from 'ui.system.alert.vue';

export const ExampleComponent = {
    components: {
        Alert,
    },
    data()
    {
        return {
            AlertDesign,
            isVisible: true,
        };
    },
    methods: {
        handleClose()
        {
            this.isVisible = false;
        },
    },
    template: `
        <Alert
            v-if="isVisible"
            :design="AlertDesign.tintedWarning"
            :hasCloseButton="true"
            @closeButtonClick="handleClose"
        >
            Проверьте обязательные поля.
        </Alert>
    `,
};
```

{% note tip "" %}

Подробнее о работе с Vue в Bitrix Framework читайте в статье [Vue.js](../advanced/vue.md).

{% endnote %}
