---
title: Сохранить состояние навигации PageNavigationStorage::save
description: Метод Grid\Pagination\PageNavigationStorage::save записывает состояние навигации грида, например номер текущей страницы, в хранилище.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `PageNavigationStorage::save` записывает состояние переданной навигации в хранилище. Чтобы прочитать состояние, вызовите метод [fill](fill.md).

Грид сам вызывает метод, когда обрабатывает переход на другую страницу — запрос с параметром `grid_action=pagination`. Если номер страницы в запросе совпадает с текущим, грид ничего не сохраняет.

Сигнатура метода в интерфейсе `Bitrix\Main\Grid\Pagination\PageNavigationStorage`:

```php
public function save(PageNavigation $pagination): void;
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| pagination\* | [Bitrix\Main\UI\PageNavigation](../../../ui/page-navigation/index.md) | Задает объект навигации, состояние которого нужно сохранить |

## Возвращаемое значение

Метод ничего не возвращает.

## Особенности

Готовая реализация `SessionPageNavigationStorage` записывает массив, в котором ключ `current` содержит номер текущей страницы. Ключ самого массива в хранилище — идентификатор навигации. Повторный вызов заменяет прежний номер.

## Примеры

**Пример.** Код сохраняет номер страницы и выводит данные хранилища. Размер страницы в них не попадает. В конце код очищает хранилище:

```php
<?php
use Bitrix\Main\Application;
use Bitrix\Main\Grid\Pagination\Storage\SessionPageNavigationStorage;
use Bitrix\Main\UI\PageNavigation;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$session = Application::getInstance()->getLocalSession('demo_grid_pages');
$storage = new SessionPageNavigationStorage($session);

try
{
    $pagination = new PageNavigation('demo_units_nav');
    $pagination->setCurrentPage(4)->setPageSize(50);

    $storage->save($pagination);

    echo json_encode($session->getData());
}
finally
{
    $session->clear();
}
```

Код выведет `{"demo_units_nav":{"current":4}}`.

## Смотрите также

- [PageNavigationStorage::fill](fill.md)
- [Grid::processRequest](../../grid/process-request.md)
