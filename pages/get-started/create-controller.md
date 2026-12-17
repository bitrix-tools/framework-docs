---
title: Создание контроллера
description: 'Создание контроллера в Bitrix Framework: пространство имен и defaultNamespace, вызов действия через BX.ajax.runAction, автоваринг аргументов и формат ответа.'
---

Контроллер в Bitrix Framework — это PHP-класс, который обрабатывает AJAX-запросы от браузера. Он получает данные, выполняет бизнес-логику и формирует ответ.

В статье приведен пример, как в компонент `my:user.card` добавить функционал лайков. Для этого создадим контроллер, который будет:

-  принимать запросы на добавление и удаление лайков,

-  сохранять отметки в cookie-файлах,

-  возвращать текущее состояние.

{% note tip "" %}

Пример основан на модуле `my.module` и компоненте `my:user.card`, которые описаны в статьях:

-  [Создание модуля](./create-module.md)

-  [Создание компонента](./create-component.md)

{% endnote %}

## Как работает вызов контроллера

Bitrix Framework связывает JavaScript-вызов и PHP-метод по имени действия. Имя действия строится по шаблону `vendor:module.ControllerName.actionName`, например `my:module.User.like`.

Система обрабатывает вызов в три шага:

-  по символьному коду модуля `my.module` автозагрузка строит пространство имен `My\Module` и регистрирует папку `lib/` модуля,

-  класс контроллера ищет по пространству имен `defaultNamespace` из секции `controllers` файла `.settings.php`,

-  имя класса в вызове сверяет с именем файла с учетом регистра.

В примере модуль называется `my.module`. Первая часть `my` становится `My`, вторая `module` — `Module`, итого: `My\Module`.

Создайте файл контроллера, например, `/lib/Controller/User.php` со следующим содержимым:

```php
namespace My\Module\Controller;

class User extends \Bitrix\Main\Engine\Controller
{
    public function likeAction()
    {
        // …
    }
}
```

Теперь можно вызвать метод из JavaScript:

```javascript
BX.ajax.runAction('my:module.User.like', { data: { /* параметры действия */ } });
```

Система разбирает имя действия по частям:

-  `my` — первая часть символьного кода модуля `my.module`,

-  `module` — вторая часть символьного кода,

-  `User` — имя класса контроллера с тем же регистром, что в имени файла,

-  `like` — имя метода `likeAction()` без суффикса `Action`.

В результате система собирает класс из `defaultNamespace` и имени части вызова: `\My\Module\Controller\User`. Затем запускает метод `likeAction()`.

Сохраняйте регистр `Controller/User.php` в пути и `User` в AJAX-вызове. Это нужно для автозагрузки на файловых системах с учетом регистра. Подробнее о соответствии пространства имен и пути читайте в статье [Автозагрузка классов](./../framework/autoloading.md).

Сопоставление работает, если в файле модуля `.settings.php` указан параметр `defaultNamespace`. Без секции `controllers` Bitrix Framework не найдет модуль контроллеров и вернет ошибку, без `defaultNamespace` — не найдет класс.

{% note tip "" %}

Подробнее о правилах читайте в статье [Контроллеры](./../framework/controllers.md).

{% endnote %}

## Структура модуля с контроллером

В структуре модуля `my.module` создайте файлы контроллера:

-  `/lib/Services/LikeService.php` — для класса-сервиса лайков,

-  `/lib/Controller/User.php` — для описания контроллера.

Ниже приведена полная структура модуля после добавления контроллера. Регистр каталогов `Controller` и `Services` соответствует частям пространств имен `My\Module\Controller` и `My\Module\Services`.

```
/local/modules/my.module/
├── install/
│   ├── components/
│   │   └── my/
│   │       └── user.card/          // Компонент карточки пользователя
│   │           ├── .description.php
│   │           ├── .parameters.php
│   │           ├── class.php
│   │           ├── lang/
│   │           │   └── ru/
│   │           │       └── class.php   // Фразы класса компонента
│   │           ├── templates/
│   │           │   └── .default/
│   │           │       ├── template.php
│   │           │       ├── script.js
│   │           │       ├── style.css
│   │           │       └── lang/
│   │           │           └── ru/
│   │           │               └── template.php
│   ├── index.php                   // Файл установки
│   ├── step.php                    // Экран результата установки
│   ├── unstep.php                  // Экран результата удаления
│   └── version.php                 // Версия модуля
├── lib/
│   ├── Controller/
│   │   └── User.php                // Контроллер для обработки лайков
│   └── Services/
│       └── LikeService.php         // Сервис для бизнес-логики
├── lang/
│   └── ru/
│       └── install/
│           └── index.php           // Языковой файл установки
├── include.php                     // Файл подключения модуля
└── .settings.php                   // Настройка пространства имен контроллеров
```

## Сервис для бизнес-логики

В файле `/lib/Services/LikeService.php` опишите класс `LikeService` для реализации логики работы с лайками. Чтобы обрабатывать лайки пользователей, добавьте в класс:

-  константу `COOKIE_NAME` — имя cookie для хранения `ID` пользователей, в чьих карточках поставлены лайки.

-  метод `isLiked` — проверяет, поставлен ли лайк в карточке пользователя с идентификатором `userId`.

-  метод `likeUser` — добавляет идентификатор пользователя в список пользователей, в чьих карточках поставлен лайк. Если пользователь уже в списке, он не будет добавлен повторно.

-  метод `dislikeUser` — удаляет идентификатор пользователя из списка пользователей, которым поставлен лайк.

-  метод `getLikedUsersIds` — извлекает и декодирует список идентификаторов пользователей из cookie.

-  метод `setLikedUsersIds` — кодирует массив идентификаторов пользователей в формат JSON и сохраняет его в cookie, которые будут храниться 30 дней.

```php
<?php

namespace My\Module\Services;

use Bitrix\Main\ArgumentException;
use Bitrix\Main\Context;
use Bitrix\Main\Web\Cookie;
use Bitrix\Main\Web\Json;

class LikeService
{
    public const COOKIE_NAME = 'liked_users';

    public function isLiked(int $userId): bool
    {
        return in_array($userId, $this->getLikedUsersIds(), true);
    }

    public function likeUser(int $userId): void
    {
        $likedUsers = $this->getLikedUsersIds();
        $likedUsers[] = $userId;

        $this->setLikedUsersIds(
            array_values(array_unique($likedUsers))
        );
    }

    public function dislikeUser(int $userId): void
    {
        $likedUsers = array_filter($this->getLikedUsersIds(), static fn($i) => (int)$i !== $userId);

        $this->setLikedUsersIds(
            array_values(array_unique($likedUsers))
        );
    }

    private function getLikedUsersIds(): array
    {
        try
        {
            $cookieValue = Context::getCurrent()->getRequest()->getCookie(self::COOKIE_NAME);
            if (empty($cookieValue))
            {
                return [];
            }

            $value = Json::decode($cookieValue);
            if (!is_array($value))
            {
                return [];
            }

            return array_map('intval', $value);
        }
        catch (ArgumentException)
        {
            return [];
        }
    }

    private function setLikedUsersIds(array $likedUsers): void
    {
        Context::getCurrent()->getResponse()->addCookie(
            new Cookie(
                self::COOKIE_NAME,
                Json::encode($likedUsers),
                time() + 60 * 60 * 24 * 30 // 30 дней
            )
        );
    }
}
```

Срок хранения задан в `setLikedUsersIds()`. Если на сайте включена настройка `ask_to_store_cookies` и посетитель не дал согласие на постоянные cookie, ядро записывает cookie как сессионную и удаляет ее при закрытии браузера.

## Контроллер обработки лайков

В файле `/lib/Controller/User.php` опишите контроллер `User`, который управляет действиями для обработки лайков.

Контроллер наследуется от [`\Bitrix\Main\Engine\Controller`](../api-reference/main/engine/controller/index.md). Он не содержит бизнес-логику — только маршрутизацию, валидацию и вызов сервиса.

Добавьте два метода:

-  `getDefaultPreFilters` — определяет стандартные фильтры для всех действий,

-  `likeAction` — обрабатывает действие лайка пользователя.

Аргументы `likeAction()` система заполняет сама. Скалярный параметр `int $likedUserId` она берет из данных запроса по имени параметра, поэтому ключ в `data` вызова `runAction` должен называться так же. Параметр-объект `LikeService $service` создается автоматически: по типу класса ядро получает объект через `ServiceLocator`. Если значение скалярного параметра не найдено, система возвращает ошибку. Подробнее об этом — в разделе [Автоваринг](./../framework/controllers.md#autowiring).

Фильтры из `getDefaultPreFilters()` согласованы с поведением `BX.ajax.runAction`: библиотека отправляет POST-запрос и передает CSRF-токен в заголовке `X-Bitrix-Csrf-Token`. Поэтому `likeAction()` работает без дополнительных настроек вызова.

```php
<?php

namespace My\Module\Controller;

use Bitrix\Main\Engine\Controller;
use Bitrix\Main\Engine\ActionFilter;
use Bitrix\Main\Error;
use My\Module\Services\LikeService;

class User extends Controller
{
    /**
     * Настройка фильтров для действий
     *
     * @return array
     */
    protected function getDefaultPreFilters()
    {
        return [
            // Разрешает запросы только авторизованным пользователям
            new ActionFilter\Authentication(),

            // Принимает только POST-запросы
            new ActionFilter\HttpMethod([
                ActionFilter\HttpMethod::METHOD_POST,
            ]),

            // Проверяет CSRF-токен — защищает от подделки запроса
            new ActionFilter\Csrf(),
        ];
    }

    /**
     * Действие для обработки лайков
     *
     * @param LikeService $service
     * @param int $likedUserId
     *
     * @return array|null
     */
    public function likeAction(LikeService $service, int $likedUserId)
    {
        // Базовая валидация: ID должен быть положительным целым
        if ($likedUserId < 1)
        {
            $this->addError(new Error('Неверный ID пользователя'));

            return null;
        }

        // Если лайка нет — добавляем, иначе удаляем
        $isLikeAction = !$service->isLiked($likedUserId);
        if ($isLikeAction)
        {
            $service->likeUser($likedUserId);
        }
        else
        {
            $service->dislikeUser($likedUserId);
        }

        // Возвращаем состояние после изменения
        return [
            'liked' => $isLikeAction,
        ];
    }
}
```

### Формат ответа

Массив, который вернул `likeAction()`, ядро кладет в поле `data` JSON-ответа:

```json
{
    "status": "success",
    "data": {
        "liked": true
    },
    "errors": []
}
```

Поэтому в JavaScript состояние лайка читают как `response.data.liked`. Если действие добавило ошибку через `addError()`, ответ получает статус `error`, а описание ошибки попадает в массив `errors`.

### Если лайк не ставится

Ошибку контроллера JavaScript получает в `.catch()`. Возможные причины:

-  посетитель не авторизован — сработал фильтр `Authentication`,

-  CSRF-токен не прошел проверку даже после повторной попытки — сработал фильтр `Csrf` с кодом ошибки `invalid_csrf`, а устаревший токен `runAction` обновляет сам и один раз повторяет запрос,

-  `likedUserId` меньше единицы — действие вернуло ошибку «Неверный ID пользователя»,

-  модуль `my.module` не установлен или в его `.settings.php` нет секции `controllers` — ядро не нашло модуль контроллеров,

-  в `.settings.php` нет `defaultNamespace` или он не совпадает с пространством имен класса — ядро не нашло класс контроллера,

-  регистр имени класса в вызове не совпадает с именем файла — на файловых системах с учетом регистра класс не загрузился.

Во всех случаях ответ приходит со статусом `error`, и промис `runAction` переходит в состояние отклонения.

## Интеграция с компонентом

Компонент `my:user.card` был создан [ранее](./create-component.md). Чтобы показывать информацию о лайках, внесите изменения в файлы компонента.

Пути ниже указаны относительно папки модуля `/local/modules/my.module/`. Если модуль уже установлен, после правок обновите рабочую копию компонента по инструкции [Как разместить компонент на сайте](#kak-razmestit-komponent-na-sajte).

### Шаблон template.php

Сначала добавьте языковую фразу. В файле `/install/components/my/user.card/templates/.default/lang/ru/template.php` к существующему переводу подписи email добавьте текст лайка:

```php
<?php

$MESS['USER_CARD_EMAIL_LABEL'] = 'E-mail:';
$MESS['USER_CARD_LIKE_BUTTON'] = 'Нравится';
```

В файле `/install/components/my/user.card/templates/.default/template.php` добавьте блок лайка. В нем:

-  `js-my-user-card-like` — класс, по которому `script.js` находит элемент и вешает обработчик клика,

-  `data-user-id` — идентификатор пользователя, карточку которого лайкают, значение нужно JavaScript,

-  условие `$arResult['IS_AUTHORIZED']` — блок лайка видят только авторизованные пользователи,

-  `$arResult['HAS_LIKE']` добавляет класс `my-user-card__like-text--liked`, поэтому активный лайк отличается по внешнему виду.

```php
<?php
use Bitrix\Main\Localization\Loc;

if (!defined('B_PROLOG_INCLUDED') || B_PROLOG_INCLUDED !== true)
{
    die();
}

/**
 * @var array $arParams
 * @var array $arResult
 * @var CMain $APPLICATION
 * @var CBitrixComponent $component
 * @var CBitrixComponentTemplate $this
 */

$additionalUserCardContainers = $arResult['HAS_LIKE']
    ? 'my-user-card__like-text--liked'
    : '';
?>

<div class="my-user-card">
    <?php if (isset($arResult['PERSONAL_PHOTO_SRC'])): ?>
    <div class="my-user-card__avatar">
        <img
            class="js-my-user-card-avatar-show-in-new-page"
            src="<?= htmlspecialcharsbx($arResult['PERSONAL_PHOTO_SRC']) ?>"
            alt="<?= htmlspecialcharsbx($arResult['NAME']) ?>"
        >
    </div>
    <?php endif; ?>

    <div class="my-user-card__info">
        <h2 class="my-user-card__name">
            <?= htmlspecialcharsbx($arResult['NAME']) ?>
        </h2>

        <?php if ($arParams['SHOW_EMAIL'] === 'Y'): ?>
        <p class="my-user-card__email">
            <span><?= Loc::getMessage('USER_CARD_EMAIL_LABEL') ?></span>
            <span><?= htmlspecialcharsbx($arResult['EMAIL']) ?></span>
        </p>
        <?php endif; ?>
    </div>
    <?php if ($arResult['IS_AUTHORIZED']): ?>
    <div class="my-user-card__like-container">
        <span
            class="my-user-card__like-text js-my-user-card-like <?= $additionalUserCardContainers ?>"
            data-user-id="<?= (int)$arParams['USER_ID'] ?>"
        >
            <?= Loc::getMessage('USER_CARD_LIKE_BUTTON') ?>
        </span>
    </div>
    <?php endif; ?>
</div>
```

### Скрипт script.js

В файл `/install/components/my/user.card/templates/.default/script.js` добавьте обработку клика на текст Нравится.

```javascript
BX.ready(() => {
    // Обработка клика на аватар
    document.querySelectorAll('.js-my-user-card-avatar-show-in-new-page').forEach((item) => {
        BX.Event.bind(item, 'click', () => {
            window.open(item.src, '_blank');
        });
    });

    // Обработка клика на текст "Нравится"
    document.querySelectorAll('.js-my-user-card-like').forEach((element) => {
        BX.Event.bind(element, 'click', () => {
            const userId = element.dataset.userId;

            // Отправляем AJAX-запрос к контроллеру
            BX.ajax.runAction(
                'my:module.User.like',
                {
                    data: { likedUserId: userId },
                }
            ).then((response) => {
                // Успешный ответ: обновляем внешний вид
                if (response.data.liked)
                {
                    element.classList.add('my-user-card__like-text--liked');
                }
                else
                {
                    element.classList.remove('my-user-card__like-text--liked');
                }
            }).catch((response) => {
                // Ошибка: ответ со статусом error
                console.error('Error:', response.errors);
            });
        });
    });
});
```

Промис `runAction` переходит в `.then()` только при статусе `success`, поэтому проверять статус внутри обработчика не нужно. Ответ со статусом `error` попадает в `.catch()`.

### Стили style.css

В файл `/install/components/my/user.card/templates/.default/style.css` добавьте стили для текста лайка.

```css
.my-user-card {
    background: #cff9f2;
    padding: 15px;
    width: 230px;
}

.my-user-card__avatar {
    margin: 0 0 15px 0;
}

.my-user-card__avatar img {
    cursor: pointer;
    max-width: 200px;
}

.my-user-card__info {
    text-align: left;
}

.my-user-card__name {
    font-size: 1.5rem;
    margin: 0 0 10px 0;
}

.my-user-card__email {
    font-size: 1rem;
}

.my-user-card__like-container {
    margin-top: 10px;
}

.my-user-card__like-text {
    cursor: pointer;
    transition: color 0.3s ease, font-weight 0.3s ease;
    user-select: none;
    color: #999;
    font-weight: normal;
}

.my-user-card__like-text:hover {
    text-decoration: underline;
}

/* Активный лайк — синий и жирный */
.my-user-card__like-text--liked {
    color: #0066cc;
    font-weight: bold;
}
```

### Класс компонента class.php

Внесите изменения в основной класс компонента `/install/components/my/user.card/class.php` из статьи [Создание компонента](./create-component.md):

-  в начале `executeComponent()` подключите модуль вызовом `Loader::includeModule('my.module')`. Если модуль не установлен, выведите ошибку `USER_CARD_MODULE_NOT_INSTALLED` и завершите метод. Без подключения модуля пространство имен `My\Module` не зарегистрировано и класс `LikeService` не загрузится,

-  подключите [`ServiceLocator`](../api-reference/main/di/service-locator/index.md) и `LikeService`,

-  в выборку пользователя добавьте поле `ID`,

-  в `arResult` добавьте признак авторизации `IS_AUTHORIZED` и проверку лайков `HAS_LIKE`,

-  в дополнительный идентификатор кеша добавьте признак авторизации и cookie с лайками,

-  добавьте метод `isUserLiked()`, который проверяет лайк через `LikeService`,

-  в языковой файл `/install/components/my/user.card/lang/ru/class.php` добавьте фразу `USER_CARD_MODULE_NOT_INSTALLED`, а ключ `USER_CARD_NOT_FOUND` переименуйте в `USER_CARD_USER_NOT_FOUND`.

Вызов `Extension::load('main.core')` до `startResultCache()`, время кеширования `CACHE_TIME` по умолчанию и тексты ошибок через `Loc::getMessage()` уже есть в компоненте, их сохраните.

Персональные данные должны влиять на идентификатор кеша. Иначе в кеш попадут состояние лайка и признак авторизации первого посетителя, а остальные посетители увидят тот же результат.

JS-ядро подключайте до `startResultCache()`. При выводе из кеша шаблон не выполняется, поэтому вызов из шаблона оставит страницу без `main.core` и `BX.ajax.runAction` не сработает. Так же это сделано в компоненте из статьи [Создание компонента](./create-component.md).

Без значения `CACHE_TIME` по умолчанию время кеша равно нулю, и `startResultCache()` не кеширует результат, хотя комментарий в коде обещает кеширование.

Класс `LikeService` не нужно регистрировать в настройках сервисов. В метод `get()` передается полное имя существующего класса, поэтому Service Locator создает его объект в режиме Autowire и при следующем вызове возвращает уже созданный. Состояние лайков между запросами сохраняет cookie, а не Service Locator.

```php
<?php

if (!defined('B_PROLOG_INCLUDED') || B_PROLOG_INCLUDED !== true)
{
    die();
}

use Bitrix\Main\Context;
use Bitrix\Main\DI\ServiceLocator;
use Bitrix\Main\Loader;
use Bitrix\Main\Localization\Loc;
use Bitrix\Main\UI\Extension;
use Bitrix\Main\UserTable;
use My\Module\Services\LikeService;

Loc::loadMessages(__FILE__);

class UserCardComponent extends CBitrixComponent
{
    /**
     * Подготавливаем входные параметры
     *
     * @param array $arParams
     *
     * @return array
     */
    public function onPrepareComponentParams($arParams)
    {
        $arParams['USER_ID'] ??= 0;
        $arParams['SHOW_EMAIL'] ??= 'Y';
        $arParams['CACHE_TIME'] ??= 3600;

        return $arParams;
    }

    /**
     * Основной метод выполнения компонента
     *
     * @return void
     */
    public function executeComponent()
    {
        /** @global CUser $USER */
        global $USER;

        // JS-ядро нужно подключить шаблону, в том числе при выводе из кеша
        Extension::load('main.core');

        if (!Loader::includeModule('my.module'))
        {
            ShowError(Loc::getMessage('USER_CARD_MODULE_NOT_INSTALLED'));

            return;
        }

        $additionalCacheId = [
            'isAuthorized' => $USER->IsAuthorized(),
            'likedUsers' => Context::getCurrent()
                ->getRequest()
                ->getCookie(LikeService::COOKIE_NAME),
        ];

        // Кешируем результат, чтобы не делать постоянные запросы к базе
        if ($this->startResultCache(false, $additionalCacheId))
        {
            $this->initResult($additionalCacheId['isAuthorized']);

            // Если ничего не найдено, отменяем кеширование
            if (empty($this->arResult))
            {
                $this->abortResultCache();
                ShowError(Loc::getMessage('USER_CARD_USER_NOT_FOUND'));

                return;
            }

            $this->includeComponentTemplate();
        }
    }

    /**
     * Инициализируем результат
     *
     * @param bool $isAuthorized
     *
     * @return void
     */
    private function initResult(bool $isAuthorized): void
    {
        $userId = (int)$this->arParams['USER_ID'];
        if ($userId < 1)
        {
            return;
        }

        $user = UserTable::query()
            ->setSelect([
                'ID',
                'NAME',
                'EMAIL',
                'PERSONAL_PHOTO',
            ])
            ->where('ID', $userId)
            ->fetch()
        ;

        if (empty($user))
        {
            return;
        }

        $this->arResult = [
            'NAME' => $user['NAME'],
            'EMAIL' => $user['EMAIL'],
            'IS_AUTHORIZED' => $isAuthorized,
            'HAS_LIKE' => $this->isUserLiked((int)$user['ID']),
        ];

        // Получаем путь до аватара, если он указан
        if (!empty($user['PERSONAL_PHOTO']))
        {
            $this->arResult['PERSONAL_PHOTO_SRC'] = \CFile::GetPath($user['PERSONAL_PHOTO']);
        }
    }

    /**
     * Проверяем, поставил ли текущий пользователь лайк
     *
     * @return bool
     */
    private function isUserLiked(int $userId): bool
    {
        /**
         * @var LikeService $service
         */

        // Service Locator автоматически создает объект по имени класса
        $service = ServiceLocator::getInstance()->get(LikeService::class);

        return $service->isLiked($userId);
    }
}
```

Фразы `USER_CARD_MODULE_NOT_INSTALLED` и `USER_CARD_USER_NOT_FOUND` добавьте в языковой файл `/install/components/my/user.card/lang/ru/class.php`. Перевод подписи email и текста лайка лежит в языковом файле шаблона.

## Настройка .settings.php

Файл `/local/modules/my.module/.settings.php` обязателен для работы контроллеров. Секция `controllers` уже создана в статье [Создание модуля](./create-module.md). Проверьте, что в файле есть настройка контроллера: без нее вызов `my:module.User.like` не работает.

-  `defaultNamespace` должен соответствовать пространству имен контроллера.

-  Двойные обратные слеши `\\` — экранирование в PHP-строках.

-  `readonly: true` защищает секцию от изменения через API — класс [`Configuration`](./../framework/settings.md#readonly).

```php
<?php
return [
    'controllers' => [
        'value' => [
            'defaultNamespace' => '\\My\\Module\\Controller',
        ],
        'readonly' => true,
    ]
];
```

## Архив модуля с контроллером

Готовый модуль с контроллером можно [скачать в архиве](https://dev.1c-bitrix.ru/docs/chm_files/my.module.v3.zip). Для работы распакуйте архив в папку `/local/modules/`. После распаковки в ней появится папка `my.module`, как на рисунке.

![Папка my.module в файловом менеджере /local/modules](./_images/create-controller.png){width=700px height=409px}

### Как разместить компонент на сайте {#kak-razmestit-komponent-na-sajte}

1. В административном разделе откройте страницу *Marketplace > Установленные решения*.

2. Установите модуль *Мой модуль (my.module)*.

   Если модуль уже установлен после предыдущей статьи, скопируйте содержимое папки `/local/modules/my.module/install/components/my/user.card/` в `/local/components/my/user.card/` с заменой файлов. Так вы обновите рабочую копию компонента без переустановки модуля. Распаковка архива или изменение файлов в папке установки модуля сами по себе рабочую копию не обновляют.

3. Откройте страницу с компонентом из предыдущей статьи или создайте страницу и разместите на ней компонент *Карточка пользователя*.

После настройки компонента авторизованные пользователи увидят текст «Нравится» в карточке. Изначально текст будет серым, но, если поставить лайк, цвет изменится на синий.

![Две карточки пользователя: без лайка и с активным лайком](./_images/create-controller-3.png){width=548px height=424px}

## Что дальше

-  [Контроллеры](./../framework/controllers.md) — фильтры, рендеринг и другие возможности контроллеров,

-  [Валидация](./../framework/validation.md) — правила проверки входных параметров действия,

-  [Автозагрузка классов](./../framework/autoloading.md) — как пространство имен связано с папками модуля.
