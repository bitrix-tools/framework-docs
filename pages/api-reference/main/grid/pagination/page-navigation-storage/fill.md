---
title: Заполнить навигацию из хранилища PageNavigationStorage::fill
description: Метод Grid\Pagination\PageNavigationStorage::fill переносит сохраненное состояние, например номер страницы, из хранилища в объект навигации грида.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `PageNavigationStorage::fill` читает сохраненное состояние и записывает его в переданный объект навигации.

Вызывайте `fill` в методе `createPagination` наследника [Grid](../../grid/index.md) сразу после того, как создали навигацию. Сам грид вызывает `fill` только в устаревшем методе `initPagination`.

Сигнатура метода в интерфейсе `Bitrix\Main\Grid\Pagination\PageNavigationStorage`:

```php
public function fill(PageNavigation $pagination): void;
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| pagination\* | [Bitrix\Main\UI\PageNavigation](../../../ui/page-navigation/index.md) | Задает объект навигации, который нужно заполнить |

## Возвращаемое значение

Метод ничего не возвращает. Он меняет переданный объект.

## Особенности

Готовая реализация `SessionPageNavigationStorage` ведет себя так:

- ищет данные по идентификатору навигации из метода [getId](../../../ui/page-navigation/get-id.md),
- задает только номер страницы и не меняет размер страницы,
- не меняет навигацию, если в хранилище нет данных для ее идентификатора,
- не сравнивает номер с количеством страниц.

После удаления записей или смены фильтра сохраненной страницы может уже не быть. Когда количество записей известно, сравните номер с результатом метода [getPageCount](../../../ui/page-navigation/get-page-count.md) и при необходимости исправьте номер методом [setCurrentPage](../../../ui/page-navigation/set-current-page.md).

## Примеры

**Пример.** Код сохраняет пятую страницу, заполняет из хранилища новый объект навигации и проверяет номер по количеству записей. Записей хватает только на три страницы, поэтому код переходит на последнюю из них. В конце код очищает хранилище:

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
    $storage->save(
        (new PageNavigation('demo_units_nav'))->setCurrentPage(5)
    );

    $pagination = (new PageNavigation('demo_units_nav'))->setPageSize(20);
    $storage->fill($pagination);
    echo $pagination->getCurrentPage() . PHP_EOL;

    $pagination->setRecordCount(45);

    $lastPage = max(1, $pagination->getPageCount());
    if ($pagination->getCurrentPage() > $lastPage)
    {
        $pagination->setCurrentPage($lastPage);
    }
    echo $pagination->getCurrentPage();
}
finally
{
    $session->clear();
}
```

Код выведет:

```text
5
3
```

## Смотрите также

- [PageNavigationStorage::save](save.md)
- [PageNavigation::setCurrentPage](../../../ui/page-navigation/set-current-page.md)
