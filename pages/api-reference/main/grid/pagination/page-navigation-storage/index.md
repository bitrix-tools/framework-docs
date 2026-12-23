---
title: Grid\Pagination\PageNavigationStorage — хранилище состояния навигации грида
description: Интерфейс Bitrix\Main\Grid\Pagination\PageNavigationStorage описывает хранилище, в котором грид сохраняет номер страницы между запросами пользователя.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\Grid\Pagination`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Интерфейс `PageNavigationStorage` описывает хранилище состояния навигации. В нем грид [Grid](../../grid/index.md) сохраняет номер страницы, чтобы вернуть пользователя на эту страницу при следующем запросе. Класс, который реализует интерфейс, определяет место и срок хранения данных.

Обычно своя реализация не нужна. Грид по умолчанию использует готовый класс `SessionPageNavigationStorage`. Создайте свою реализацию, чтобы хранить номер страницы в другом месте или сохранять вместе с ним другие данные, например размер страницы.

## Методы интерфейса {#methods}

| Метод | Описание | С версии |
| --- | --- | --- |
| [fill](fill.md) | Заполняет объект навигации данными из хранилища | |
| [save](save.md) | Сохраняет состояние навигации в хранилище | |

## Готовая реализация {#implementations}

Класс `Bitrix\Main\Grid\Pagination\Storage\SessionPageNavigationStorage` хранит данные в [локальном хранилище сессии](../../../data/local-storage/session-local-storage/index.md) с именем `grid-pagination-storage`. Класс финальный (`final`) — наследовать его нельзя.

Конструктор `__construct(?SessionLocalStorage $storage = null)` принимает другое локальное хранилище. Без аргумента класс берет хранилище `grid-pagination-storage`.

Класс сохраняет только номер текущей страницы. Размер страницы и количество записей не попадают в хранилище.

Ключ в хранилище — идентификатор навигации. У навигаций с одинаковыми идентификаторами общий номер страницы.

## Как грид получает хранилище {#storage-supporter}

Трейт `Bitrix\Main\Grid\Pagination\Storage\StorageSupporter` подключает хранилище к гриду. Класс [Grid](../../grid/index.md) уже использует этот трейт.

Трейт объявляет два защищенных метода.

| Метод | Что делает |
| --- | --- |
| `createStorage(): ?PageNavigationStorage` | Создает хранилище. По умолчанию возвращает `SessionPageNavigationStorage`. Переопределите метод, чтобы вернуть свое хранилище. Если сохранять номер страницы не нужно, верните `null` |
| `getPaginationStorage(): ?PageNavigationStorage` | Возвращает хранилище. При первом вызове создает его методом `createStorage` и запоминает. Метод финальный — переопределить его нельзя |

Грид сам сохраняет номер страницы, когда пользователь переходит на другую страницу. Код наследника должен сам прочитать номер из хранилища. Для этого вызовите метод [fill](fill.md) в методе `createPagination`. Фабрика `Bitrix\Main\Grid\Pagination\PaginationFactory` принимает хранилище в конструкторе, но не читает из него номер страницы.

## Примеры

**Пример.** Хранилище сохраняет номер и размер страницы в локальном хранилище сессии. Оно восстанавливает номер, только если размер страницы не изменился. При другом размере на странице с тем же номером будут другие записи. Хранилище не восстанавливает сам размер — фабрика берет его из настроек пользователя.

Грид возвращает хранилище из `createStorage` и заполняет навигацию в `createPagination`. Код сохраняет третью страницу с размером 20, а затем с размером 50 и каждый раз выводит номер страницы нового грида. В конце код очищает хранилище:

```php
<?php
use Bitrix\Main\Application;
use Bitrix\Main\Data\LocalStorage\SessionLocalStorage;
use Bitrix\Main\Grid\Column\Columns;
use Bitrix\Main\Grid\Grid;
use Bitrix\Main\Grid\Pagination\PageNavigationStorage;
use Bitrix\Main\Grid\Pagination\PaginationFactory;
use Bitrix\Main\Grid\Settings;
use Bitrix\Main\UI\PageNavigation;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

final class DemoPageStorage implements PageNavigationStorage
{
    public function __construct(private SessionLocalStorage $storage)
    {
    }

    public function fill(PageNavigation $pagination): void
    {
        $data = $this->storage->get($pagination->getId());
        if (is_array($data) && $data['size'] === $pagination->getPageSize())
        {
            $pagination->setCurrentPage($data['page']);
        }
    }

    public function save(PageNavigation $pagination): void
    {
        $this->storage->set($pagination->getId(), [
            'page' => $pagination->getCurrentPage(),
            'size' => $pagination->getPageSize(),
        ]);
    }
}

final class DemoUnitGrid extends Grid
{
    protected function createColumns(): Columns
    {
        return new Columns();
    }

    protected function createStorage(): ?PageNavigationStorage
    {
        return new DemoPageStorage(
            Application::getInstance()->getLocalSession('demo_grid_pages')
        );
    }

    protected function createPagination(): ?PageNavigation
    {
        $storage = $this->getPaginationStorage();

        $pagination = (new PaginationFactory($this, $storage))->create();
        $storage->fill($pagination);

        return $pagination;
    }
}

$session = Application::getInstance()->getLocalSession('demo_grid_pages');

try
{
    $storage = new DemoPageStorage($session);
    $changed = (new PageNavigation('demo_units_grid_nav'))->setCurrentPage(3);

    foreach ([20, 50] as $pageSize)
    {
        $storage->save($changed->setPageSize($pageSize));

        $grid = new DemoUnitGrid(new Settings(['ID' => 'demo_units_grid']));
        echo $grid->getPagination()->getCurrentPage() . PHP_EOL;
    }
}
finally
{
    $session->clear();
}
```

Если пользователь не менял размер страницы грида, код выведет:

```text
3
1
```

## Смотрите также

- [Навигация в классе Grid](../../grid/index.md#pagination)
- [Grid::getPagination](../../grid/get-pagination.md)
- [UI\PageNavigation](../../../ui/page-navigation/index.md)
- [SessionLocalStorage](../../../data/local-storage/session-local-storage/index.md)
