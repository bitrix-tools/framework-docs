---
title: Системный чип
description: 'Системный чип ui.system.chip. UI Bitrix Framework: класс Chip, параметры, иконка и изображение, очистка и выпадающий список, размеры ChipSize, оформление ChipDesign, управление после создания, вывод из PHP классом Chip и Vue-компонент.'
---

Системный чип — это компактный элемент интерфейса для короткой текстовой метки, выбранного значения или действия.

Чип используют для выбранного значения в фильтре, статуса, участника, категории или действия в ограниченном пространстве.

Основное содержимое чипа — текст, иконка из `ui.icon-set.api.core` или изображение. Дополнительные элементы — иконка очистки, стрелка выпадающего списка и значок блокировки.

В Bitrix Framework за системный чип отвечает расширение `ui.system.chip`. Для Vue используйте отдельное расширение `ui.system.chip.vue`. Разметку чипа можно собрать и на сервере PHP-классом `\Bitrix\UI\Public\System\Chip\Chip`.

## Подключить расширение

Если вы подключаете компонент из PHP, загрузите расширение `ui.system.chip`.

```php
\Bitrix\Main\UI\Extension::load('ui.system.chip');
```

Если вы работаете в модульном JavaScript, импортируйте класс и константы из `ui.system.chip`.

```js
import { Chip, ChipDesign, ChipSize } from 'ui.system.chip';
```

## Создать чип

Чтобы создать чип, выполните основные действия:

1. Создайте экземпляр `Chip`.

2. Передайте текст в параметр `text`.

3. Получите DOM-узел через `render()`.

4. Добавьте полученный узел на страницу.

```js
import { Chip, ChipDesign, ChipSize } from 'ui.system.chip';

const chip = new Chip({
    text: 'Ответственный',
    size: ChipSize.Md,
    design: ChipDesign.Outline,
});

document.getElementById('chip-container').append(chip.render());
```

![](./_images/ui-system-chip.png){width=1234px height=57px}

Повторный вызов `render()` возвращает тот же DOM-узел. Если нужно удалить чип со страницы и отвязать его обработчики, вызовите `destroy()`.

## Передать параметры

Передайте в конструктор `Chip` объект с параметрами, чтобы задать содержимое, оформление и поведение чипа.

### Содержимое и внешний вид

-  `size` — размер чипа. По умолчанию используется `ChipSize.Lg`.

-  `design` — вариант оформления. По умолчанию используется `ChipDesign.Outline`. Выбор значений описан в разделе [Выбрать оформление](#design).

-  `icon` — иконка из `ui.icon-set.api.core`. Используйте ее, чтобы показать тип значения или действие без дополнительного текста.

-  `iconColor` — цвет иконки. Передайте значение, если иконка должна отличаться от цвета выбранного оформления.

-  `iconBackground` — фон области иконки. Используйте его, когда иконку нужно визуально отделить от текста.

-  `image` — изображение слева от текста. Передайте объект с `src` и `alt`, чтобы показать аватар или пользовательское изображение вместо иконки.

-  `images` — стопка изображений слева от текста. Передайте массив объектов с `src` и `alt`, чтобы показать несколько аватаров в одном чипе.

-  `text` — текст чипа. Передайте короткое название значения, фильтра, статуса или действия. Компонент выводит значение как обычный текст и не обрабатывает HTML-теги. По умолчанию пустая строка.

-  `rounded` — скругление до овальной формы. При `true` компонент использует максимальное скругление.

-  `collapsed` — свернутый режим, в котором текст визуально скрыт. Используйте его, когда нужно оставить только иконку или изображение.

По умолчанию `rounded` и `collapsed` выключены: `false`.

### Правая часть и поведение

-  `withClear` — иконка очистки справа. Используйте ее для выбранных значений, очистка которых обрабатывается через `onClear`.

-  `dropdown` — стрелка выпадающего списка справа. Используйте ее, если по клику на чип вы открываете меню или список вариантов.

-  `dropdownActive` — активное состояние стрелки выпадающего списка. Передайте `true`, когда связанное меню открыто: стрелка повернется на 180 градусов.

-  `lock` — значок блокировки справа. Используйте его, чтобы показать ограничение доступа или недоступность изменения.

-  `compact` — ограничение ширины по содержимому. Оставьте `true`, если ширина чипа должна зависеть от содержимого. Передайте `false`, чтобы не ограничивать ширину чипа только содержимым.

-  `trimmable` — обрезка длинного текста. Включайте его, если текст может не поместиться в доступную ширину.

По умолчанию `withClear`, `dropdown`, `dropdownActive`, `lock` и `trimmable` выключены: `false`, а `compact` включен: `true`.

### Обработчики

-  `onClick` — обработчик выбора или открытия действия по чипу. Вызывается при клике по чипу и при нажатии `Enter`, если фокус находится на чипе и не нажаты `Ctrl` или `Cmd`.

-  `onClear` — обработчик очистки выбранного значения. Клик по иконке очистки не всплывает до обработчика `onClick`.

Параметр `lock` и оформление `ChipDesign.Disabled` не блокируют обработчики клика. Если чип не должен реагировать на действия пользователя, не передавайте `onClick` или проверяйте доступность в своем обработчике.

## Добавить иконку или изображение

Чтобы добавить иконку и задать ей отдельные цвета, передайте `icon`, `iconColor` и `iconBackground`.

```js
import { Chip, ChipDesign } from 'ui.system.chip';
import { Outline } from 'ui.icon-set.api.core';

const chip = new Chip({
    text: 'Отменено',
    design: ChipDesign.Tinted,
    icon: Outline.CROSS_M,
    iconColor: '#c21b16',
    iconBackground: '#fde8e8',
});
```

![](./_images/ui-system-chip-4.png){width=209px height=77px}

Изображение используйте, когда слева нужен аватар или готовое изображение. Если переданы `image` и `icon`, компонент покажет изображение вместо иконки. Непустой массив `images` заменяет и `image`, и `icon`.

```js
import { Chip } from 'ui.system.chip';

const chip = new Chip({
    text: 'Иван Иванов',
    image: {
        src: '/upload/avatar.png',
        alt: 'Иван Иванов',
    },
});
```

Чтобы вывести аватар без чипа, используйте расширение [ui.avatar](./ui-avatar.md).

Чтобы показать несколько участников одним чипом, передайте массив `images`. Компонент выводит первые три изображения, остальные не показывает. Если важно количество, укажите его в тексте чипа.

```js
import { Chip } from 'ui.system.chip';

const chip = new Chip({
    text: 'Исполнители +2',
    images: [
        { src: '/upload/avatar-1.png', alt: 'Исполнитель' },
        { src: '/upload/avatar-2.png', alt: 'Исполнитель' },
        { src: '/upload/avatar-3.png', alt: 'Исполнитель' },
        { src: '/upload/avatar-4.png', alt: 'Исполнитель' },
        { src: '/upload/avatar-5.png', alt: 'Исполнитель' },
    ],
});
```

## Добавить очистку и выпадающий список

Иконка очистки появляется при `withClear: true`. Компонент сам не удаляет чип и не очищает выбранное значение: он только вызывает обработчик `onClear`.

```js
import { Chip, ChipDesign } from 'ui.system.chip';

const chip = new Chip({
    text: 'Клиент: ООО Ромашка',
    design: ChipDesign.Filled,
    withClear: true,
    onClear: () => {
        chip.destroy();
    },
});

document.getElementById('chip-container').append(chip.render());
```

![](./_images/ui-system-chip-2.png){width=312px height=86px}

Стрелка выпадающего списка появляется при `dropdown: true`. Используйте `dropdownActive`, если нужно показать открытое состояние меню.

```js
import { Chip, ChipDesign } from 'ui.system.chip';

const chip = new Chip({
    text: 'Стадия',
    design: ChipDesign.TintedSuccess,
    dropdown: true,
    onClick: () => {
        chip.setDropdownActive(!chip.isDropdownActive());
    },
});

document.getElementById('chip-container').append(chip.render());
```

![](./_images/ui-system-chip-3.png){width=157px height=84px}

Режимы `dropdown` и `withClear` можно включить одновременно.

## Выбрать размер

Размер задается значениями из `ChipSize`.

-  `ChipSize.Lg` — большой чип, значение по умолчанию.

-  `ChipSize.Md` — средний чип.

-  `ChipSize.Sm` — маленький чип.

-  `ChipSize.Xs` — самый маленький чип.

Используйте `ChipSize.Md`, `ChipSize.Sm` или `ChipSize.Xs` для плотных списков и панелей.

## Выбрать оформление {#design}

Оформление задается значениями из `ChipDesign`. Семейство определяет визуальный слой чипа: контур, светлую подложку, плотную заливку или тень. Суффикс меняет цветовую схему текста, фона и границы.

### Контур

![](./_images/ui-system-chip-5.png){width=840px height=68px}

| Значение                      | Описание                                                        |
|-------------------------------|-----------------------------------------------------------------|
| `ChipDesign.Outline`          | Базовый контурный чип с нейтральным текстом и светлой границей |
| `ChipDesign.OutlineAccent`    | Контурный чип с основным акцентным цветом                       |
| `ChipDesign.OutlineAccent2`   | Контурный чип со вторым акцентным вариантом палитры             |
| `ChipDesign.OutlineSuccess`   | Контурный чип в палитре успешного состояния                     |
| `ChipDesign.OutlineAlert`     | Контурный чип в палитре ошибки или критичного состояния         |
| `ChipDesign.OutlineWarning`   | Контурный чип в палитре предупреждения                          |
| `ChipDesign.OutlineNoAccent`  | Контурный чип без акцентного цвета                              |
| `ChipDesign.OutlineCopilot`   | Контурный чип с палитрой Copilot                                |
| `ChipDesign.OutlineBitrixGpt` | Контурный чип со специальным градиентным оформлением BitrixGPT |

### Светлая заливка

![](./_images/ui-system-chip-6.png){width=455px height=75px}

| Значение                    | Описание                                                            |
|-----------------------------|---------------------------------------------------------------------|
| `ChipDesign.Tinted`         | Чип со светлой акцентной подложкой и цветным текстом                |
| `ChipDesign.TintedSuccess`  | Чип со светлой подложкой в палитре успешного состояния              |
| `ChipDesign.TintedAlert`    | Чип со светлой подложкой в палитре ошибки или критичного состояния |
| `ChipDesign.TintedWarning`  | Чип со светлой подложкой в палитре предупреждения                   |
| `ChipDesign.TintedNoAccent` | Чип со светлой нейтральной подложкой без акцентного цвета           |

### Плотная заливка

![](./_images/ui-system-chip-9.png){width=670px height=95px}

| Значение                     | Описание                                                          |
|------------------------------|-------------------------------------------------------------------|
| `ChipDesign.Filled`          | Чип с плотной акцентной заливкой и светлым текстом                |
| `ChipDesign.FilledSuccess`   | Чип с плотной заливкой в палитре успешного состояния              |
| `ChipDesign.FilledAlert`     | Чип с плотной заливкой в палитре ошибки или критичного состояния |
| `ChipDesign.FilledWarning`   | Чип с плотной заливкой в палитре предупреждения                   |
| `ChipDesign.FilledNoAccent`  | Чип с плотной нейтральной заливкой без акцентного цвета           |
| `ChipDesign.FilledBitrixGpt` | Чип с плотной градиентной заливкой BitrixGPT                      |

### Инвертированная заливка

![](./_images/ui-system-chip-7.png){width=471px height=73px}

| Значение                            | Описание                                                                |
|-------------------------------------|-------------------------------------------------------------------------|
| `ChipDesign.FilledInverted`         | Инвертированный вариант плотной заливки: светлый фон и акцентный текст |
| `ChipDesign.FilledSuccessInverted`  | Инвертированный чип в палитре успешного состояния                       |
| `ChipDesign.FilledAlertInverted`    | Инвертированный чип в палитре ошибки или критичного состояния           |
| `ChipDesign.FilledWarningInverted`  | Инвертированный чип в палитре предупреждения                            |
| `ChipDesign.FilledNoAccentInverted` | Инвертированный чип в нейтральной палитре без акцентного цвета          |

### Тень

![](./_images/ui-system-chip-10.png){width=539px height=80px}

| Значение                          | Описание                                                     |
|-----------------------------------|--------------------------------------------------------------|
| `ChipDesign.Shadow`               | Чип со светлым фоном и тенью                                 |
| `ChipDesign.ShadowNoAccent`       | Чип с тенью в нейтральной палитре без акцентного цвета       |
| `ChipDesign.ShadowAccent`         | Чип с тенью и акцентным цветом                               |
| `ChipDesign.ShadowDisabled`       | Чип с тенью в визуально неактивном состоянии                 |
| `ChipDesign.ShadowOutlineAccent2` | Чип с тенью и контуром во втором акцентном варианте палитры |
| `ChipDesign.ShadowOutline`        | Чип с тенью и нейтральным контуром                           |

### Неактивное оформление

![](./_images/ui-system-chip-11.png){width=86px height=50px}

| Значение              | Описание                                                             |
|-----------------------|----------------------------------------------------------------------|
| `ChipDesign.Disabled` | Визуально неактивный чип. Оформление не отключает обработчики клика |

## Управлять компонентом

После создания чипа используйте методы, чтобы изменить состояние или получить текущие значения. В методы передают значения тех же типов, что и в одноименные параметры конструктора.

-  Получить DOM-узел — `render()` возвращает корневой DOM-узел чипа. Повторный вызов возвращает тот же узел.

-  Удалить чип — `destroy()` удаляет корневой DOM-узел и отвязывает обработчики. Используйте метод, если чип больше не нужен на странице.

-  Проверить отрисовку — `getWrapper()` возвращает корневой DOM-узел или `null`, если чип еще не отрисован.

-  Изменить размер и оформление — `setSize(size)` меняет размер, `setDesign(design)` меняет оформление.

-  Изменить текст — `setText(text)` заменяет текст без пересоздания чипа.

-  Изменить иконку — `setIcon(icon)`, `setIconColor(color)`, `setIconBackground(background)` меняют иконку, ее цвет и фон.

-  Изменить изображение — `setImage(image)` заменяет изображение слева, `setImages(images)` — стопку изображений. Пустой массив в `setImages()` убирает стопку, и чип снова показывает `image` или `icon`.

-  Изменить форму — `setRounded(rounded)` управляет скруглением, `setCollapsed(collapsed)` — свернутым режимом.

-  Изменить ширину текста — `setCompact(compact)` управляет шириной по содержимому, `setTrimmable(trimmable)` — обрезкой длинного текста.

-  Изменить правую часть — `setWithClear(withClear)` показывает или скрывает иконку очистки, `setLock(lock)` — значок блокировки.

-  Изменить выпадающий список — `setDropdown(dropdown)` показывает или скрывает стрелку, `setDropdownActive(active)` меняет состояние стрелки.

-  Заменить обработчики — `setOnClick(callback)` и `setOnClear(callback)` меняют обработчики клика и очистки без пересоздания чипа.

-  Прочитать основные параметры — `getSize()`, `getDesign()`, `getImage()`, `getImages()`, `getText()` возвращают размер, оформление, изображение, стопку изображений и текст.

-  Прочитать параметры иконки — `getIcon()`, `getIconColor()`, `getIconBackground()` возвращают иконку, ее цвет и фон.

-  Проверить форму и ширину — `isRounded()`, `isCollapsed()`, `isCompact()`, `isTrimmable()` возвращают состояния этих режимов.

-  Проверить правую часть — `isWithClear()`, `isDropdown()`, `isDropdownActive()`, `isLock()` возвращают состояния очистки, стрелки и блокировки.

Например, после создания чипа можно изменить текст, оформление и правую иконку.

```js
import { Chip, ChipDesign } from 'ui.system.chip';

const chip = new Chip({
    text: 'В работе',
});

chip.setText('Готово');
chip.setDesign(ChipDesign.TintedSuccess);
chip.setWithClear(true);
```

Метод `Chip.getByNode(node)` возвращает экземпляр `Chip` по DOM-узлу чипа или вложенному узлу. Если узел не относится к чипу или передан не DOM-узел, метод возвращает `null`.

```js
import { Chip } from 'ui.system.chip';

document.addEventListener('click', (event) => {
    if (!(event.target instanceof HTMLElement))
    {
        return;
    }

    const chip = Chip.getByNode(event.target);

    if (chip)
    {
        console.log(chip.getText());
    }
});
```

## Вывести чип из PHP {#php}

Класс `\Bitrix\UI\Public\System\Chip\Chip` собирает разметку чипа на сервере и возвращает ее строкой. Этот способ подходит для шаблонов компонентов и ячеек грида, где чип выводят вместе с остальным HTML, а не создают из JavaScript.

Метод `render()` сам загружает расширение `ui.system.chip`, поэтому отдельный вызов [`Extension::load()`](../api-reference/main/ui/extension/load.md) не нужен.

**Пример.** Статический метод `create()` создает маленький чип со статусом «Проведен», метод `render()` выводит его разметку.

```php
use Bitrix\UI\Public\System\Chip\Chip;
use Bitrix\UI\Public\System\Chip\Design;
use Bitrix\UI\Public\System\Chip\Size;

echo Chip::create([
    'text' => 'Проведен',
    'design' => Design::TINTED_SUCCESS,
    'size' => Size::SM,
])->render();
```

Конструктор и метод `create()` принимают один и тот же массив параметров.

-  `text` — строка с текстом чипа. Класс экранирует значение и выводит HTML-теги как текст.

-  `design` — оформление, значение перечисления `Design`. По умолчанию используется `Design::OUTLINE`.

-  `size` — размер, значение перечисления `Size`. По умолчанию используется `Size::LG`.

-  `icon` — имя иконки. Передайте свойство `value` значения из перечисления `Bitrix\Ui\Public\Enum\IconSet\Outline`, например `Outline::CROSS_M->value`. Подробнее — в разделе [Использовать иконки в PHP](./icons.md#php-enums).

-  `iconColor` и `iconBackground` — цвет иконки и фон ее области, строки с CSS-значением цвета.

-  `image` — массив с ключами `src` и `alt` для изображения слева от текста.

-  `images` — массив изображений для стопки, каждый элемент — массив с обязательным ключом `src` и необязательным `alt`. Элементы без `src` класс пропускает. Класс выводит в стопке первые три изображения, их число задает константа `Chip::IMAGE_STACK_LIMIT`. Если в `images` есть хотя бы одно изображение с `src`, стопка заменяет `image` и `icon`.

-  `rounded`, `dropdown`, `lock`, `compact`, `trimmable` — логические значения, как у одноименных параметров JS-компонента. По умолчанию включен только `compact`.

-  `onClick` — строка с JavaScript-кодом, который выполняется по клику и по нажатию `Enter`. Класс вставляет код в разметку без изменений, поэтому не передавайте в него данные пользователя.

{% note warning "" %}

Параметры `design` и `size` принимают только значения перечислений. Строку в массиве параметров класс пропускает без ошибки и оставляет значение по умолчанию. Строка в сеттере `setDesign()` или `setSize()` вызывает `TypeError`.

{% endnote %}

Перечисление `Size` повторяет объект `ChipSize` из JavaScript. Имена значений в PHP записаны прописными буквами через подчеркивание, например `ChipSize.Lg` соответствует `Size::LG`, а `ChipDesign.OutlineAccent2` — `Design::OUTLINE_ACCENT_2`. Перечисление `Design` короче `ChipDesign`, в нем нет аналогов `ChipDesign.FilledBitrixGpt`, `ChipDesign.TintedBitrixGpt` и `ChipDesign.OutlineBitrixGpt`.

Сеттеры класса возвращают сам объект, поэтому вызовы можно объединять в цепочку.

-  `setText(text)` меняет текст чипа.

-  `setDesign(design)` и `setSize(size)` меняют оформление и размер. Методы принимают значения перечислений `Design` и `Size`.

-  `setIcon(icon)`, `setIconColor(color)` и `setIconBackground(background)` меняют иконку и ее цвета. Значение `null` убирает настройку.

-  `setImage(src, alt)` задает изображение слева от текста. Аргумент `alt` необязательный.

-  `setImages(images)` задает стопку изображений. Пустой массив убирает стопку, и чип снова показывает изображение из `setImage()` или иконку.

-  `setRounded()`, `setDropdown()`, `setLock()`, `setCompact()`, `setTrimmable()` включают или выключают режим. Без аргумента метод включает режим.

-  `setOnClick(jsExpression)` задает JavaScript-код для клика и нажатия `Enter`.

**Пример.** Цепочка сеттеров создает скругленный чип среднего размера со стопкой из трех изображений.

```php
use Bitrix\UI\Public\System\Chip\Chip;
use Bitrix\UI\Public\System\Chip\Size;

$chip = new Chip();

echo $chip
    ->setText('Исполнители')
    ->setSize(Size::MD)
    ->setImages([
        ['src' => '/upload/avatar-1.png', 'alt' => 'Исполнитель'],
        ['src' => '/upload/avatar-2.png', 'alt' => 'Исполнитель'],
        ['src' => '/upload/avatar-3.png', 'alt' => 'Исполнитель'],
    ])
    ->setRounded()
    ->render()
;
```

## Использовать Vue-компонент

Vue-компонент доступен в расширении `ui.system.chip.vue`. Он принимает те же параметры, что и JS-компонент, кроме `dropdownActive`. Обработчики передаются через события `click` и `clear`.

Событие `clear` возникает только при клике по иконке очистки.

Vue-компонент не поворачивает стрелку по состоянию. Если нужен поворот, добавьте внешний класс и CSS или используйте JS-компонент с `dropdownActive`.

```js
import { Chip, ChipDesign, ChipSize } from 'ui.system.chip.vue';

export const ExampleComponent = {
    components: {
        Chip,
    },
    data()
    {
        return {
            ChipDesign,
            ChipSize,
            selected: true,
        };
    },
    methods: {
        handleClear()
        {
            this.selected = false;
        },
    },
    template: `
        <Chip
            v-if="selected"
            :size="ChipSize.Md"
            :design="ChipDesign.Outline"
            text="Клиент: ООО Ромашка"
            :withClear="true"
            @clear="handleClear"
        />
    `,
};
```

{% note tip "" %}

Подробнее о работе с Vue в Bitrix Framework читайте в статье [Vue.js](../advanced/vue.md).

{% endnote %}
