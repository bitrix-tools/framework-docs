---
title: Роутинг
description: 'Роутинг в Bitrix Framework: включение через routing_index.php, файлы маршрутов и RoutingConfigurator, типы обработчиков, HTTP-методы, параметры и группы маршрутов, генерация URL, публичные страницы на контроллерах, миграция с urlrewrite.php.'
---

Роутинг связывает URL-адреса с обработчиками — функциями или контроллерами. Маршруты описывают в PHP-файлах папки `/local/routes/`, например `/local/routes/web.php`. Имена файлов перечисляют в [настройках](#configuration). Точкой входа для запросов служит файл `/bitrix/routing_index.php`.

Используйте роутинг в двух случаях:

-  новые страницы и API проекта на контроллерах — маршрут сразу передает запрос действию контроллера без файла в публичной части,

-  перенос страниц со старого механизма `urlrewrite.php` — правила переносятся в файл маршрутов, а страницы постепенно переводятся на контроллеры.

{% note info "" %}

Главный модуль main поддерживает роутинг с версии 21.400.0.

{% endnote %}

## Как включить роутинг {#enable-routing}

Запросы к несуществующим файлам веб-сервер передает в одну из двух точек входа:

-  `/bitrix/urlrewrite.php` — сначала применяет правила из файла `/urlrewrite.php` в корне сайта, а маршруты проверяет, только если ни одно правило не подошло,

-  `/bitrix/routing_index.php` — сначала проверяет маршруты, а правила из `/urlrewrite.php` применяет, только если ни один маршрут не подошел.

Маршруты работают с любой точкой входа, если [настроена секция `routing`](#configuration). Чтобы старые правила не перехватывали адреса маршрутов, перенаправьте обработку несуществующих файлов на `routing_index.php`.

Для Apache измените файл `.htaccess` в корне сайта. Замените только две строки с `urlrewrite.php`, условия `!-f`, `!-l` и `!-d` для существующих файлов, ссылок и папок оставьте.

```apache
RewriteCond %{REQUEST_FILENAME} !-f
RewriteCond %{REQUEST_FILENAME} !-l
RewriteCond %{REQUEST_FILENAME} !-d

# закомментированные строки — старая конфигурация через urlrewrite.php
#RewriteCond %{REQUEST_FILENAME} !/bitrix/urlrewrite.php$
#RewriteRule ^(.*)$ /bitrix/urlrewrite.php [L]

# новые правила для роутинга
RewriteCond %{REQUEST_FILENAME} !/bitrix/routing_index.php$
RewriteRule ^(.*)$ /bitrix/routing_index.php [L]
```

Для Nginx измените блок `location /` в конфигурации сайта. Замените в директиве `try_files` файл `urlrewrite.php` на `routing_index.php`. Вторую директиву `try_files` в тот же блок не добавляйте: Nginx не примет такую конфигурацию.

```nginx
location / {
    # закомментированная строка — старая конфигурация через urlrewrite.php
    #try_files $uri $uri/ /bitrix/urlrewrite.php;

    # новое правило для роутинга
    try_files $uri $uri/ /bitrix/routing_index.php;
}
```

Если `try_files` передает запрос в именованный блок, например `@bitrix`, замените `urlrewrite.php` на `routing_index.php` в параметре `SCRIPT_FILENAME` этого блока. Проверьте конфигурацию командой `nginx -t` и перезагрузите Nginx.

{% note info "" %}

В [Docker-окружении](./../get-started/install-env.md#docker-images) запросы по умолчанию обрабатывает `urlrewrite.php`. Чтобы переключить их на `routing_index.php` до первого запуска, закомментируйте строки с `urlrewrite.php` и раскомментируйте строки с `routing_index.php` в файле `confs/nginx/conf.d/default.conf` репозитория `env-docker`. Для запущенного сайта внесите те же изменения в файл `/etc/nginx/conf.d/default.conf` контейнера `nginx` и перезапустите контейнер.

Пошаговая инструкция — в [разделе Роутинг README env-docker](https://github.com/bitrix-tools/env-docker#phproutingbeforestart).

{% endnote %}

## Конфигурация {#configuration}

Чтобы система начала обрабатывать маршруты, добавьте секцию `routing` в файл конфигурации [/bitrix/.settings.php](./settings.md).

```php
'routing' => [
    'value' => [
        'config' => ['web.php'], // Можно добавить другие файлы: 'api.php', 'admin.php'
    ],
    'readonly' => true, // Защищает настройки от изменений
],
```

{% note info "" %}

С версии 24.100.0 главного модуля можно не изменять `/bitrix/.settings.php`: добавьте секцию `routing` в файл `/local/.settings_extra.php`. Файл должен возвращать PHP-массив с настройками через `return`.

Система отдельно выбирает основной и дополнительный файлы: сначала ищет каждый из них в `/local/`, затем в `/bitrix/` и подключает только первый найденный. Например, `/local/.settings_extra.php` дополняет `/bitrix/.settings.php`, если основного файла в `/local/` нет. Если существуют оба файла `.settings_extra.php`, система использует только файл из `/local/`.

Дополнительный файл загружается после основного и целиком заменяет одноименные секции. Поэтому в секции `routing` дополнительного файла укажите весь список файлов маршрутов, который нужно сохранить. Файл `/local/.settings.php` используется вместо `/bitrix/.settings.php` и должен содержать полную обязательную конфигурацию, включая секцию `connections`.

{% endnote %}

При такой конфигурации система будет искать маршруты в файлах в следующем порядке:

-  `/local/routes/web.php`,

-  `/bitrix/routes/web.php`.

Если есть оба файла, система подключит каждый из них: сначала `/local/routes/web.php`, затем `/bitrix/routes/web.php`. В отличие от файлов настроек, файл маршрутов из `/local/` не заменяет одноименный файл из `/bitrix/`. Для нескольких имен в `routing.value.config` система повторяет этот порядок для каждого имени по очереди.

{% note warning "" %}

Размещайте свои маршруты только в директории `/local/routes/`. Маршруты `/bitrix/routes/` зарезервированы для системы.

{% endnote %}

Файл маршрутов возвращает функцию, которая получает конфигуратор маршрутов [`RoutingConfigurator`](../api-reference/main/routing/routing-configurator/index.md). Создайте файл `/local/routes/web.php` с маршрутами, например:

```php
<?php

use Bitrix\Main\Routing\RoutingConfigurator;

return static function (RoutingConfigurator $routes) {
    $routes->any('/blog', static fn() => 'my blog'); // использует замыкание
};
```

При переходе по URL `/blog` вы увидите сообщение `my blog`. Путь сравнивается целиком, поэтому `/blog` и `/blog/` — разные маршруты. Объявите маршрут с тем вариантом адреса, который используют ссылки сайта.

Система проверяет маршруты в порядке объявления и выполняет первый, у которого совпали путь и HTTP-метод. Поэтому маршрут с конкретным путем, например `/blog/post/new`, объявляйте раньше маршрута с параметром `/blog/post/{code}`. Если ни один маршрут не подошел, `routing_index.php` передает запрос правилам `urlrewrite.php`.

Примеры в следующих разделах — фрагменты тела функции из файла `/local/routes/web.php`. Классы контроллеров в них относятся к модулю `my.blog` и подключаются в начале файла директивами `use`:

```php
<?php

use Bitrix\Main\Routing\Controllers\PublicPageController;
use Bitrix\Main\Routing\RoutingConfigurator;
use My\Blog\Controller\Action\BlogIndexAction;
use My\Blog\Controller\Action\PostViewAction;
use My\Blog\Controller\BlogController;
use My\Blog\Controller\PostController;

return static function (RoutingConfigurator $routes)
{
    // маршруты из примеров
};
```

## Типы обработчиков маршрутов {#route-handlers}

В качестве обработчика маршрута можно использовать разные подходы.

1. Замыкание — анонимная функция.

   ```php
   $routes->any('/blog', static fn() => 'my blog');
   ```

   Ответ зависит от значения, которое возвращает замыкание:

   -  строка — система отправляет ее как содержимое ответа,

   -  массив — система отправляет его как JSON,

   -  объект [`Bitrix\Main\HttpResponse`](../api-reference/main/http-response/index.md) — система отправляет его без изменений,

   -  `null` — система не формирует ответ и завершает работу приложения.

   Кроме параметров маршрута, замыкание может получить объекты `Bitrix\Main\Routing\Route` и `Bitrix\Main\HttpRequest`. Для этого укажите класс в типе аргумента.

2. Контроллер — класс, который обрабатывает запросы.

   ```php
   $routes->any('/blog', [BlogController::class, 'index']);
   ```

   Метод контроллера может выглядеть так:

   ```php
   class BlogController extends \Bitrix\Main\Engine\Controller
   {
       public function indexAction()
       {
           // ...
       }
   }
   ```

3. Отдельное действие контроллера — класс, который реализует конкретное действие.

   ```php
   $routes->any('/blog', BlogIndexAction::class);
   ```

   В этом случае класс-действия должен реализовывать интерфейс `\Bitrix\Main\Engine\Contract\RoutableAction`. Интерфейс требует два статических метода. Метод `getControllerClass()` возвращает класс контроллера, а `getDefaultName()` — имя действия из `configureActions()` контроллера, в примере это `index`.

   Подключите класс действия в контроллере `/local/modules/my.blog/lib/Controller/BlogController.php`. Не создавайте в этом контроллере метод `indexAction()`: система выполнит его вместо класса действия.

   ```php
   <?php

   namespace My\Blog\Controller;

   use My\Blog\Controller\Action\BlogIndexAction;

   class BlogController extends \Bitrix\Main\Engine\Controller
   {
       public function configureActions()
       {
           return [
               'index' => [
                   'class' => BlogIndexAction::class,
               ],
           ];
       }
   }
   ```

   Создайте класс действия в файле `/local/modules/my.blog/lib/Controller/Action/BlogIndexAction.php`.

   ```php
   <?php

   namespace My\Blog\Controller\Action;

   use My\Blog\Controller\BlogController;

   class BlogIndexAction extends \Bitrix\Main\Engine\Action implements \Bitrix\Main\Engine\Contract\RoutableAction
   {
       public static function getControllerClass()
       {
           return BlogController::class;
       }

       public static function getDefaultName()
       {
           return 'index';
       }

       public function run()
       {
           // ...
       }
   }
   ```

   Действия контроллера, в том числе отдельные классы действий, по умолчанию принимают запросы только от авторизованных пользователей и с CSRF-токеном. Как открыть действие гостям, показано в шаге 2 раздела [Как перенести страницу на контроллер](#migrate-page-to-controller).

4. Статический файл — физический файл для подключения.

   ```php
   $routes->any('/blog/{ELEMENT_ID}/', new PublicPageController('/blog/detail.php'));
   ```

   Файл `/blog/detail.php` получит значение параметра в `$_GET['ELEMENT_ID']`.

   Адрес маршрута не должен совпадать с папкой на диске. Например, маршрут `/blog/` не сработает, пока есть папка `/blog/`: веб-сервер обработает такой запрос сам и не передаст его в роутинг.

   {% note warning "" %}

   Используйте [`PublicPageController`](../api-reference/main/routing/controllers/public-page-controller/index.md) только для миграции со старого движка маршрутизации [urlrewrite.php](#urlrewrite-migration). В остальных случаях применяйте контроллеры. Как перенести существующую страницу на контроллер, описано в разделе [Публичные страницы на контроллерах](#controller-public-pages).

   {% endnote %}

### Маршрут на контроллер своего модуля {#custom-module-controller}

Для маршрута на контроллер установленного модуля отдельно вызывать [`Loader::includeModule()`](../api-reference/main/loader/include-module.md) в файле маршрутов не нужно. При обработке запроса система вызывает [`Loader::requireClass()`](../api-reference/main/loader/require-class.md): он определяет модуль по пространству имен контроллера, подключает модуль и загружает класс. Например, пространство имен `My\Blog` соответствует модулю `my.blog`.

**Пример.** Маршрут `/blog/` вызывает действие `indexAction()` контроллера `My\Blog\Controller\BlogController` из модуля `my.blog`. Опишите маршрут в файле `/local/routes/web.php`:

```php
<?php

use Bitrix\Main\Routing\RoutingConfigurator;
use My\Blog\Controller\BlogController;

return static function (RoutingConfigurator $routes)
{
    $routes->get('/blog/', [BlogController::class, 'index']);
};
```

Модуль `my.blog` должен быть установлен, а класс контроллера — находиться в файле `/local/modules/my.blog/lib/Controller/BlogController.php`. Директива `use` и выражение `BlogController::class` задают имя класса, но сами не подключают модуль. Если код файла маршрутов обращается к API модуля до обработки запроса, подключите модуль через `Loader::includeModule('my.blog')` перед таким обращением. Полный пример контроллера и представления приведен в разделе [Как перенести страницу на контроллер](#migrate-page-to-controller).

## HTTP-методы {#http-methods}

Метод [`$routes->any()`](../api-reference/main/routing/routing-configuration/any.md) означает, что любой HTTP-метод будет обрабатывать маршрут. При необходимости укажите конкретный метод.

```php
$routes->post('/blog/post/', [PostController::class, 'create']);
$routes->get('/blog/post/{code}', [PostController::class, 'view']);
$routes->put('/blog/post/{code}', [PostController::class, 'update']);
$routes->patch('/blog/post/{code}', [PostController::class, 'update']);
$routes->delete('/blog/post/{code}', [PostController::class, 'delete']);
$routes->options('/blog/post/{code}', [PostController::class, 'options']);
```

В этом примере пять правил используют один маршрут `/blog/post/{code}`, но обработчик зависит от HTTP-метода запроса.

{% note info "" %}

При использовании `$routes->get` система добавляет обработчик для HTTP-методов `GET` и `HEAD`. Отдельного метода `head` у конфигуратора нет, вызов `$routes->head()` выбрасывает исключение `Bitrix\Main\SystemException`.

{% endnote %}

Роутер сопоставляет маршрут с любым из перечисленных методов, но действия контроллера по умолчанию принимают только `GET` и `POST`. Это ограничение задает фильтр `HttpMethod` из [набора фильтров по умолчанию](./pre-post-filters.md#default-filters). Запросы `PUT`, `PATCH`, `DELETE`, `OPTIONS` и `HEAD` к действию без изменения фильтров вернут ошибку фильтра. Для маршрутов на замыкание это ограничение не действует: замыкание выполняется без фильтров.

**Пример.** Действие `update` принимает запросы `PUT` и `PATCH`. Контроллер удаляет фильтр `HttpMethod` по умолчанию и добавляет фильтр с нужными методами. Фильтры `Authentication` и [`Csrf`](../api-reference/main/engine/action-filter/csrf/index.md) остаются в наборе, поэтому пользователь должен быть авторизован, а запрос — передавать [CSRF-токен](../security/csrf-ssrf.md) в заголовке `X-Bitrix-Csrf-Token` или в параметре адреса `sessid`. Из тела запросов `PUT` и `PATCH` фильтр токен не читает.

```php
namespace My\Blog\Controller;

use Bitrix\Main\Engine\ActionFilter\HttpMethod;
use Bitrix\Main\Engine\Controller;

final class PostController extends Controller
{
    public function configureActions(): array
    {
        return [
            'update' => [
                '-prefilters' => [
                    HttpMethod::class,
                ],
                '+prefilters' => [
                    new HttpMethod([
                        HttpMethod::METHOD_PUT,
                        HttpMethod::METHOD_PATCH,
                    ]),
                ],
            ],
        ];
    }

    public function updateAction(string $code): array
    {
        return ['code' => $code];
    }
}
```

Чтобы один маршрут принимал несколько HTTP-методов, задайте их методом `methods`. Методы указывайте в верхнем регистре.

```php
$routes
    ->any('/blog/post/{code}', [PostController::class, 'update'])
    ->methods(['PUT', 'PATCH'])
;
```

## Параметры маршрута {#route-parameters}

Параметры маршрута — это динамические части URL, которые принимают различные значения. Заключайте параметры в фигурные скобки `{}`, например, `/blog/post/{code}`. Имя параметра составляйте из латинских букв, цифр и знака `_`. Фрагмент с другими символами, например `{post-id}`, параметром не станет.

```php
$routes->get('/blog/post/{code}', static function(string $code) {
    return 'Post for code ' . htmlspecialcharsbx($code);
});
```

При переходе по адресу `/blog/post/my-first-article` в переменной `$code` будет строка `my-first-article`.

Значение параметра приходит из адреса, поэтому в нем может быть HTML-код. Строку из замыкания система отправляет как HTML. Экранируйте в ней параметры функцией `htmlspecialcharsbx()`, подробнее в статье [XSS](../security/xss.md).

В контроллерах параметры передаются в аргументы метода действия с теми же именами.

```php
<?php

namespace My\Blog\Controller;

class PostController extends \Bitrix\Main\Engine\Controller
{
    public function viewAction(string $code)
    {
        return 'Post with code ' . $code;
    }
}
```

В отдельных классах действий параметры передаются в метод `run`. Такой класс используйте вместо метода `viewAction()`, а не вместе с ним: если в контроллере есть метод с тем же именем действия, система выполнит метод.

Укажите класс действия в маршруте.

```php
$routes->get('/blog/post/{code}', PostViewAction::class);
```

Подключите класс в методе `configureActions()` контроллера `/local/modules/my.blog/lib/Controller/PostController.php`.

```php
<?php

namespace My\Blog\Controller;

use My\Blog\Controller\Action\PostViewAction;

class PostController extends \Bitrix\Main\Engine\Controller
{
    public function configureActions()
    {
        return [
            'view' => [
                'class' => PostViewAction::class,
            ],
        ];
    }
}
```

Создайте класс действия в файле `/local/modules/my.blog/lib/Controller/Action/PostViewAction.php`.

```php
<?php

namespace My\Blog\Controller\Action;

use My\Blog\Controller\PostController;

class PostViewAction extends \Bitrix\Main\Engine\Action implements \Bitrix\Main\Engine\Contract\RoutableAction
{
    public static function getControllerClass()
    {
        return PostController::class;
    }

    public static function getDefaultName()
    {
        return 'view';
    }

    public function run(string $code)
    {
        return 'Post with code ' . $code;
    }
}
```

Действие контроллера, которое возвращает строку или массив, отвечает JSON вида `{"status":"success","data":...,"errors":[]}`. В примерах выше строка `Post with code ...` придет в поле `data`, если запрос пройдет [фильтры по умолчанию](./pre-post-filters.md#default-filters): пользователь авторизован и в запросе есть CSRF-токен. Если просто открыть адрес в браузере, токена в запросе не будет, и контроллер вернет ответ со статусом `error`. Чтобы действие, которое только читает данные, отвечало без авторизации и токена, удалите для него фильтры `Authentication` и `Csrf`, как в шаге 2 раздела [Как перенести страницу на контроллер](#migrate-page-to-controller).

Чтобы отдать HTML, верните из действия результат `renderView()` или `renderComponent()` либо объект `Bitrix\Main\HttpResponse`, подробнее в разделе [Публичные страницы на контроллерах](#controller-public-pages).

Для любого найденного маршрута система записывает параметры в глобальные переменные `$_GET` и `$_REQUEST`. Через них параметры получает физический файл, который подключает [`PublicPageController`](../api-reference/main/routing/controllers/public-page-controller/index.md).

Доступ к значениям параметров также можно получить через объект текущего маршрута.

```php
$app = \Bitrix\Main\Application::getInstance();
if ($app->hasCurrentRoute())
{
    $code = $app->getCurrentRoute()->getParameterValue('code');
}
```

{% note warning "" %}

Такой подход к получению параметров не рекомендуется. Параметры запроса должны обрабатываться только в контроллерах и обработчиках маршрутов.

{% endnote %}

### Паттерны для параметров {#parameter-patterns}

По умолчанию параметры используют паттерн `[^/]+`. Шаблон `/blog/post/{code}` преобразуется в строку с регулярным выражением `/blog/post/(?<code>[^/]+)`.

Если нужно свое регулярное выражение, укажите его методом `where`.

```php
$routes
    ->get('/blog/post/{code}', [PostController::class, 'view'])
    ->where('code', '[\w\d\-]+')
;
```

Теперь маршрут будет сопоставляться по регулярному выражению `/blog/post/(?<code>[\w\d\-]+)`.

### Значения по умолчанию {#default-values}

Параметры могут иметь значения по умолчанию. Это нужно для параметров, которые не всегда присутствуют в URL. Параметр с `default()` может быть пустым, его паттерн по умолчанию — `[^/]*`. Если для параметра задан `where()`, действует только этот паттерн, и пустое значение допускается, только если паттерн его разрешает, например `(?:[a-z]{2})?`.

```php
$routes
    ->get('/blog/post/{code}/translate/{lang}', [PostController::class, 'translate'])
    ->default('lang', 'en')
;
```

-  При переходе на `/blog/post/my-first-article/translate/` параметр `lang` получит значение `en`.

-  При переходе на `/blog/post/my-first-article/translate/de` параметр `lang` будет `de`.

Также можно задать параметры, которые не участвуют в формировании адреса, но доступны в обработчике.

```php
$routes
    ->get('/blog/post/{code}', static function(string $code, string $lang) {
        // ...
    })
    ->default('lang', 'en')
;
```

### Именованные маршруты {#named-routes}

Присвоение имен маршрутам помогает организовать и систематизировать их. Имена выступают в роли уникальных идентификаторов. Их можно использовать для генерации ссылок и упрощения навигации.

Чтобы задать имя маршруту, используйте метод `name`.

```php
$routes
    ->get('/blog/post/{code}', [PostController::class, 'view'])
    ->name('blog.post.view')
;
```

### Группировка маршрутов {#route-groups}

Группы маршрутов объединяют несколько маршрутов с общими характеристиками. Группу объявляет метод [`group`](../api-reference/main/routing/routing-configuration/group.md) в конце цепочки настроек. Это помогает избежать дублирования кода. Общие настройки можно изменить в одном месте.

В случае с блогом у нас есть маршруты без группировки.

```php
$routes->get('/blog/', [BlogController::class, 'index']);
$routes->post('/blog/post/', [PostController::class, 'create']);
$routes->get('/blog/post/{code}', [PostController::class, 'view']);
$routes->put('/blog/post/{code}', [PostController::class, 'update']);
$routes->patch('/blog/post/{code}', [PostController::class, 'update']);
$routes->delete('/blog/post/{code}', [PostController::class, 'delete']);
```

При использовании группировки маршруты могут выглядеть так:

```php
$routes
    ->group(function(RoutingConfigurator $routes) {
        $routes->get('/blog/', [BlogController::class, 'index']);

        // допустима вложенная группировка
        $routes->group(function(RoutingConfigurator $routes) {
            $routes->post('/blog/post/', [PostController::class, 'create']);
            $routes->get('/blog/post/{code}', [PostController::class, 'view']);
            $routes->put('/blog/post/{code}', [PostController::class, 'update']);
            $routes->patch('/blog/post/{code}', [PostController::class, 'update']);
            $routes->delete('/blog/post/{code}', [PostController::class, 'delete']);
        });
    });
```

С точки зрения логики ничего не изменилось, но теперь можно выносить на уровень группы общие настройки. Маршруты группы наследуют такие настройки:

-  префикс адреса — метод `prefix()`,

-  паттерны параметров — метод `where()`,

-  начало имени — метод `name()`,

-  промежуточные обработчики — метод [`middleware()`](../api-reference/main/routing/options/middleware.md). В него передают функцию или массив функций, которые система вызовет перед обработчиком маршрута. Функция получает объект `Bitrix\Main\HttpRequest`.

Методы `default()` и `methods()`, вызванные перед `group()`, на маршруты группы не действуют. Задавайте их у каждого маршрута отдельно.

#### Префикс группы {#group-prefix}

Для уменьшения шаблонов URL добавляйте префиксы методом `prefix`.

```php
$routes
    ->prefix('blog')
    ->group(static function(RoutingConfigurator $routes) {
        $routes->get('', [BlogController::class, 'index']); // будет /blog/

        $routes
            ->prefix('post')
            ->group(static function(RoutingConfigurator $routes) {
                $routes->post('', [PostController::class, 'create']); // будет /blog/post/
                $routes->get('{code}', [PostController::class, 'view']);
                $routes->put('{code}', [PostController::class, 'update']);
                $routes->patch('{code}', [PostController::class, 'update']);
                $routes->delete('{code}', [PostController::class, 'delete']);
            })
        ;
    });
```

Указывайте префиксы без ведущих и конечных слешей `/`. Система добавит их автоматически. Корневые маршруты внутри группы указывайте пустой строкой, например `$routes->get('', ...)`. Пути остальных маршрутов группы тоже указывайте без ведущего слеша — `{code}`, а не `/{code}`. Система соединяет префикс и путь через `/`.

#### Параметры группы {#group-parameters}

Выносите однотипные параметры на уровень группы методом `where`. В обоих примерах паттерн `[\w\d\-]+` принимает непустой код из латинских букв, цифр, знаков подчеркивания и дефисов. Знак `+` после квадратных скобок означает один или более символов.

-  Без группировки. У маршрута `/blog/post/` нет параметра `{code}`, поэтому `where()` ему не нужен.

```php
$routes->post('/blog/post/', [PostController::class, 'create']);
$routes->get('/blog/post/{code}', [PostController::class, 'view'])->where('code', '[\w\d\-]+');
$routes->put('/blog/post/{code}', [PostController::class, 'update'])->where('code', '[\w\d\-]+');
$routes->patch('/blog/post/{code}', [PostController::class, 'update'])->where('code', '[\w\d\-]+');
$routes->delete('/blog/post/{code}', [PostController::class, 'delete'])->where('code', '[\w\d\-]+');
```

-  С группировкой. Паттерн группы применяется только к маршрутам, в адресе которых есть `{code}`. Маршрут `/blog/post/` паттерн не затрагивает.

```php
$routes
    ->where('code', '[\w\d\-]+')
    ->group(static function (RoutingConfigurator $routes) {
        $routes->post('/blog/post/', [PostController::class, 'create']);
        $routes->get('/blog/post/{code}', [PostController::class, 'view']);
        $routes->put('/blog/post/{code}', [PostController::class, 'update']);
        $routes->patch('/blog/post/{code}', [PostController::class, 'update']);
        $routes->delete('/blog/post/{code}', [PostController::class, 'delete']);
    });
```

#### Имена группы {#group-names}

Имена маршрутов формируются иерархично, аналогично префиксам. Чтобы задать имя, используйте метод `name`.

-  Без имени группы — каждый маршрут получает полное имя.

```php
$routes
    ->group(function(RoutingConfigurator $routes) {
        $routes->get('/blog/', [BlogController::class, 'index'])->name('blog.index');

        $routes->group(function(RoutingConfigurator $routes) {
            $routes->post('/blog/post/', [PostController::class, 'create'])->name('blog.post.create');
            $routes->get('/blog/post/{code}', [PostController::class, 'view'])->name('blog.post.view');
            $routes->put('/blog/post/{code}', [PostController::class, 'update'])->name('blog.post.update');
            $routes->patch('/blog/post/{code}', [PostController::class, 'update'])->name('blog.post.patch');
            $routes->delete('/blog/post/{code}', [PostController::class, 'delete'])->name('blog.post.delete');
        });
    });
```

-  С именем группы — маршрут получает имя группы и свое имя.

```php
$routes
    ->name('blog.')
    ->group(function(RoutingConfigurator $routes) {
        $routes->get('/blog/', [BlogController::class, 'index'])->name('index');

        $routes
            ->name('post.')
            ->group(function(RoutingConfigurator $routes) {
                $routes->post('/blog/post/', [PostController::class, 'create'])->name('create');
                $routes->get('/blog/post/{code}', [PostController::class, 'view'])->name('view');
                $routes->put('/blog/post/{code}', [PostController::class, 'update'])->name('update');
                $routes->patch('/blog/post/{code}', [PostController::class, 'update'])->name('patch');
                $routes->delete('/blog/post/{code}', [PostController::class, 'delete'])->name('delete');
            })
        ;
    });
```

{% note info "" %}

Имена маршрутов конкатенируются без добавления разделителя. Указывайте разделитель в конце имени группы, например, точку `.`

{% endnote %}

## Генерация URL {#url-generation}

Используйте объект роутера для создания ссылок по именам маршрутов.

{% note info "" %}

Генерация URL работает только для именованных маршрутов — при формировании ссылки нужно указать имя маршрута.

{% endnote %}

Пример формирования URL для маршрута:

```php
$url = \Bitrix\Main\Application::getInstance()->getRouter()->route(
    'blog.post.view', // имя маршрута
    [
        // параметры для подстановки
        'code' => 'my-first-article',
    ]
);
```

Переменная `$url` будет содержать `/blog/post/my-first-article`.

Метод [`route()`](../api-reference/main/routing/router/route.md) возвращает разные результаты в зависимости от данных:

-  маршрут найден и все параметры известны — строку URL. Значения параметров метод кодирует функцией `urlencode()` и не проверяет паттерном `where()`,

-  параметр не передан, но для него задано `default()` — строку URL со значением по умолчанию,

-  маршрута с таким именем нет — `null`,

-  параметр маршрута не передан и не имеет значения по умолчанию — исключение `Bitrix\Main\Routing\Exceptions\ParameterNotFoundException`.

Дополнительные параметры, которые не входят в маршрут, можно добавить в строку запроса.

```php
$url = \Bitrix\Main\Application::getInstance()->getRouter()->route('blog.post.view', [
    'code' => 'my-first-article',
    'utm_source' => 'ads123',
]);
```

Результат: `/blog/post/my-first-article?utm_source=ads123`.

Генерация URL дает возможность менять маршрут без переписывания логики приложения. Например, если изменить конфигурацию маршрута:

```php
$routes
    ->get('/blog/post-{code}/', [PostController::class, 'view'])
    ->name('blog.post.view')
;
```

Тот же код генерации будет создавать новый URL автоматически.

```php
$url = \Bitrix\Main\Application::getInstance()->getRouter()->route('blog.post.view', [
    'code' => 'my-first-article',
]);
```

Переменная `$url` будет содержать `/blog/post-my-first-article/`.

## Публичные страницы на контроллерах {#controller-public-pages}

Маршрут передает обработку публичной страницы действию контроллера. Контроллер возвращает представление модуля с версткой и вызовами компонентов. Отдельный файл страницы в публичной части не нужен.

Ответ формируют методы рендеринга, описанные в статье [Контроллеры](./controllers.md#rendering):

-  `renderView()` возвращает [HTML из файла представления](./controllers.md#render-view),

-  `renderComponent()` возвращает [результат работы одного компонента](./controllers.md#render-component),

-  `renderExtension()` возвращает [страницу с подключенным JS-расширением](./controllers.md#render-extension).

{% note info "" %}

Рендеринг из контроллеров доступен с версии 25.700.0 главного модуля.

{% endnote %}

### Как перенести страницу на контроллер {#migrate-page-to-controller}

Исходная страница `/blog/index.php` содержит верстку и компонент.

```php
<?php

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/header.php';

$APPLICATION->SetTitle('Блог');
?>
<h1>Блог</h1>
<?php
$APPLICATION->IncludeComponent('bitrix:news.list', '', [
    'IBLOCK_ID' => 1,
    'SET_TITLE' => 'N',
]);

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/footer.php';
```

Чтобы отдать ту же страницу через роутинг, выполните четыре шага.

1. Опишите маршрут в файле `/local/routes/web.php`.

   ```php
   <?php

   use Bitrix\Main\Routing\RoutingConfigurator;
   use My\Blog\Controller\BlogController;

   return static function (RoutingConfigurator $routes)
   {
       $routes
           ->get('/blog/', [BlogController::class, 'index'])
           ->name('blog.index')
       ;
   };
   ```

2. Создайте действие контроллера в установленном модуле, например, в файле `/local/modules/my.blog/lib/Controller/BlogController.php`.

   ```php
   <?php

   namespace My\Blog\Controller;

   use Bitrix\Main\Engine\ActionFilter\Authentication;
   use Bitrix\Main\Engine\ActionFilter\Csrf;
   use Bitrix\Main\Engine\Controller;
   use Bitrix\Main\Engine\Response\Render\View;

   final class BlogController extends Controller
   {
       public function configureActions(): array
       {
           return [
               'index' => [
                   '-prefilters' => [
                       Authentication::class,
                       Csrf::class,
                   ],
               ],
           ];
       }

       public function indexAction(): View
       {
           return $this->renderView('blog/index');
       }
   }
   ```

   Действия контроллера используют [фильтры по умолчанию](./pre-post-filters.md#default-filters) `Authentication`, `HttpMethod` и [`Csrf`](../api-reference/main/engine/action-filter/csrf/index.md). Фильтр `Authentication` требует авторизации, а `Csrf` проверяет CSRF-токен `sessid`. Поэтому без изменения конфигурации гость не получит публичную страницу. В примере оба фильтра удалены для действия `index`, а фильтр `HttpMethod` сохранен. Отключайте `Csrf` только для действий, которые не изменяют данные.

   {% note warning "Проверьте права доступа" %}

   Для маршрута на контроллер система не проверяет права доступа к файлам и папкам. Если раздел `/blog/` был закрыт такими правами, после переноса они перестанут действовать, а без фильтра `Authentication` страницу увидят гости. Проверяйте доступ в действии или в [собственном префильтре](./pre-post-filters.md#custom-prefilter).

   {% endnote %}

   {% note info "" %}

   Класс контроллера должен относиться к установленному модулю. Иначе загрузчик вернет ошибку о недоступном модуле. При относительном пути `renderView('blog/index')` система определяет модуль по расположению файла контроллера. Для контроллера `/local/modules/my.blog/lib/Controller/BlogController.php` представление ищется по пути `/local/modules/my.blog/views/blog/index.php`. Как подготовить и установить модуль, описано в статье [Создать модуль](./../get-started/create-module.md).

   {% endnote %}

3. Перенесите содержимое страницы в представление `/local/modules/my.blog/views/blog/index.php`. Не переносите код подключения `header.php` и `footer.php`: метод `renderView()` выводит представление внутри шаблона сайта.

   ```php
   <?php

   global $APPLICATION;

   $APPLICATION->SetTitle('Блог');
   ?>
   <h1>Блог</h1>
   <?php
   $APPLICATION->IncludeComponent('bitrix:news.list', '', [
       'IBLOCK_ID' => 1,
       'SET_TITLE' => 'N',
   ]);
   ```

   Параметр `SET_TITLE` отключает автоматическую установку заголовка компонентом. Без него `bitrix:news.list` заменит заголовок «Блог» названием инфоблока. Замените значение `IBLOCK_ID` на идентификатор инфоблока своего проекта.

4. Временно переименуйте папку `/blog/` и проверьте страницу по адресу `/blog/`. Если маршрут работает корректно, удалите старую папку.

   Переименовать только файл `/blog/index.php` недостаточно. Пока папка `/blog/` есть на диске, веб-сервер не передает запрос `/blog/` в роутинг: если в папке есть `index.php`, он выполнит этот файл, а если нет — вернет ошибку 403.

   Если в папке есть другие страницы, сначала перенесите их на маршруты или выберите для новой страницы адрес, которому не соответствует папка на диске.

Если страница состоит из одного компонента, представление не нужно. Верните компонент прямо из действия. Метод `configureActions()` из шага 2 оставьте в контроллере, иначе гость вместо страницы получит ошибку фильтра.

```php
public function indexAction(): \Bitrix\Main\Engine\Response\Render\Component
{
    return $this->renderComponent('bitrix:news.list', '', [
        'IBLOCK_ID' => 1,
    ]);
}
```

Система передает параметры маршрута в действие контроллера как аргументы метода, поэтому разбирать URL внутри страницы не нужно.

### Работа в режиме правки {#edit-mode-features}

Страницу маршрута формирует контроллер, а не физический файл по адресу запроса. Поэтому доступные команды [режима правки](./../cms-basics/admin-panel.md#edit-mode) зависят от способа формирования ответа.

-  Верхняя панель может показывать виртуальное имя файла, например `/blog/index.php` или `/blog/component/index.php`. Система формирует его по адресу маршрута, физического файла по этому пути нет.

-  Метод `renderView()` выводит представление через `$APPLICATION->IncludeFile()`. Область редактирования связана с PHP-файлом представления внутри модуля. Если файл содержит PHP-код, открывайте его в режиме исходного кода: визуальный режим предназначен для редактирования HTML. Команды компонентов могут быть доступны в меню области представления. Их набор зависит от компонента.

-  Метод `renderComponent()` подключает компонент напрямую. Его параметры задают в действии контроллера. Область вокруг результата относится к странице маршрута и может открывать системный файл `/bitrix/routing_index.php`, а не настройки компонента.

{% note warning "Не изменяйте системный обработчик" %}

Не изменяйте `/bitrix/routing_index.php` в режиме правки: это общий системный обработчик маршрутов. Если параметры компонента или физический файл страницы нужно редактировать стандартными средствами, оставьте страницу в публичной части или используйте [`PublicPageController`](../api-reference/main/routing/controllers/public-page-controller/index.md) как переходный вариант.

{% endnote %}

### Как выбрать обработчик для страницы {#choose-page-handler}

| Задача | Обработчик |
|---|---|
| Страница с редактируемым файлом представления | Маршрут на действие контроллера с `renderView()` |
| Страница из одного компонента с параметрами в коде контроллера | Маршрут на действие контроллера с `renderComponent()` |
| Страница с настройкой параметров компонента и областями редактирования элементов стандартными средствами | Публичная страница или [`PublicPageController`](../api-reference/main/routing/controllers/public-page-controller/index.md) |
| Редактирование физического файла публичной страницы | Публичная страница или `PublicPageController` |
| Постепенный перенос существующего сайта на роутинг | `PublicPageController` на время миграции |

## Миграция с устаревшего urlrewrite.php {#urlrewrite-migration}

До появления роутинга в Bitrix Framework использовался файл `urlrewrite.php` для маршрутизации запросов до исполняемых файлов.

{% note warning "В новых проектах используйте роутинг" %}

Старые проекты могут продолжать использовать `urlrewrite.php`, но рекомендуется мигрировать на роутинг.

{% endnote %}

### Пример миграции {#migration-example}

Старое правило в `urlrewrite.php`.

```php
array(
    "CONDITION" => "#^/blog/(\d+)/(\d+)/#",
    "RULE" => "SECTION_ID=$1&ELEMENT_ID=$2",
    "PATH" => "/blog/detail.php",
)
```

Его эквивалент в роутинге.

```php
$routes
    ->any('/blog/{SECTION_ID}/{ELEMENT_ID}/', new PublicPageController('/blog/detail.php'))
    ->where('SECTION_ID', '\d+')
    ->where('ELEMENT_ID', '\d+')
;
```

Правило `urlrewrite.php` в примере проверяет только начало адреса, а маршрут — адрес целиком. Поэтому адрес с продолжением, например `/blog/1/2/comments/`, под маршрут не подойдет. Для таких адресов объявите отдельные маршруты.

Контроллер [`Bitrix\Main\Routing\Controllers\PublicPageController`](../api-reference/main/routing/controllers/public-page-controller/index.md) подключит нужный физический файл. Это переходный вариант: после миграции правил переведите страницы на контроллеры по сценарию из раздела [Публичные страницы на контроллерах](#controller-public-pages).

**Пример.** Тот же маршрут с контроллером в качестве обработчика:

```php
$routes
    ->any('/blog/{sectionId}/{elementId}/', [BlogController::class, 'detail'])
    ->where('sectionId', '\d+')
    ->where('elementId', '\d+')
;
```

Параметры `sectionId` и `elementId` придут в аргументы метода `detailAction(int $sectionId, int $elementId)` контроллера `BlogController`. Чтобы страница открывалась гостям, удалите у действия `detail` фильтры `Authentication` и `Csrf`, как у действия `index` в шаге 2 раздела [Как перенести страницу на контроллер](#migrate-page-to-controller).

## Частые ошибки и решения {#troubleshooting}

1. **Ошибка 404 или 403 после настройки роутинга**. Убедитесь, что изменения в `.htaccess` или в конфигурации Nginx применены и файл `routing_index.php` доступен. Сверьте завершающий слеш в адресе запроса и в маршруте. Проверьте, что файл маршрутов указан в секции `routing` настроек. Если ни один маршрут не подошел, запрос обрабатывают правила `urlrewrite.php`.

   Если вместо страницы маршрута веб-сервер возвращает ошибку 403, проверьте, нет ли на диске папки с таким же адресом. Запросы к существующим папкам не попадают в роутинг.

2. **Некорректная работа параметров маршрута**. Проверьте, что паттерны в методе `where` соответствуют ожидаемым значениям. Если запрос перехватывает другой маршрут, проверьте порядок объявления. Срабатывает первый подходящий маршрут.

3. **Проблемы с генерацией ссылок**. Убедитесь, что маршруты имеют уникальные имена. Метод `route()` возвращает `null` для неизвестного имени и выбрасывает `ParameterNotFoundException`, если не передан параметр без значения по умолчанию.

4. **Запрос PUT, PATCH или DELETE к контроллеру возвращает ошибку фильтра**. Действия контроллера по умолчанию принимают только `GET` и `POST`. Настройте фильтр `HttpMethod` для действия, как в разделе [HTTP-методы](#http-methods).

5. **На странице маршрута отсутствуют ожидаемые команды режима правки**. Страница, которую собирает контроллер, не связана с собственным файлом публичной части. Проверьте [особенности режима правки](#edit-mode-features) и способ подключения компонентов.

6. **Публичная страница по маршруту возвращает JSON с ошибкой фильтра**. У действий контроллера включены [фильтры по умолчанию](./pre-post-filters.md#default-filters). Для публичного GET-действия удалите фильтры `Authentication` и [`Csrf`](../api-reference/main/engine/action-filter/csrf/index.md) в методе `configureActions()`. Не отключайте `Csrf` для действий, которые изменяют данные.
