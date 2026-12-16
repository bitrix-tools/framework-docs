---
title: Получить список приложений ApplicationManager::getApplications
description: Метод ApplicationManager::getApplications возвращает приложения для паролей приложений, отсортированные по ключу SORT.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `ApplicationManager::getApplications` возвращает приложения, для которых пользователь создает пароли приложений. Модули добавляют приложения обработчиками события `OnApplicationsBuildList` модуля `main`.

Сигнатура метода в классе `Bitrix\Main\Authentication\ApplicationManager`:

```php
public function getApplications()
```

## Возвращаемое значение

Метод возвращает массив `array`. Ключ элемента — идентификатор приложения из ключа `ID`, значение — массив, который вернул обработчик события. Метод сортирует приложения по возрастанию ключа `SORT`. Если приложений нет, метод возвращает пустой массив.

Ядро читает из описания приложения ключи `ID`, `SORT` и `CLASS`. Остальные ключи читает компонент `bitrix:main.app.passwords`, который показывает пользователю его пароли приложений. Ключи `ID` и `CLASS`, отмеченные `*`, обработчик передает обязательно.

#|
|| Ключ | Описание ||
|| ID\*<br>`string` | Идентификатор приложения. Под ним метод хранит приложение в списке, а [ApplicationPasswordTable](../application-password-table/index.md) — пароль в поле `APPLICATION_ID`. Если два обработчика вернули один `ID`, в списке остается описание, которое пришло позже ||
|| CLASS\*<br>`string` | Полное имя класса приложения — наследника [Application](../application/index.md) ||
|| SORT<br>`int` | Индекс сортировки в списке ||
|| NAME<br>`string` | Название приложения в компоненте `bitrix:main.app.passwords` ||
|| DESCRIPTION<br>`string` | Описание приложения в компоненте. Компонент выводит значение без экранирования ||
|| OPTIONS<br>`array` | Варианты выпадающего списка в форме создания пароля. Выбранный вариант компонент сохраняет в поле `SYSCOMMENT` пароля. Компонент добавляет в конец списка вариант «Другое». Без ключа в списке один вариант — значение `NAME` ||
|| OPTIONS_CAPTION<br>`string` | Подпись к выпадающему списку ||
|| VISIBLE<br>`bool` | Значение `false` скрывает приложение в компоненте ||
|#

## Примеры

**Пример.** Код выводит идентификаторы приложений и имена их классов:

```php
<?php
use Bitrix\Main\Authentication\ApplicationManager;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$applications = ApplicationManager::getInstance()->getApplications();

foreach ($applications as $id => $application)
{
    echo $id . ': ' . $application['CLASS'] . "\n";
}
```

Если зарегистрировано приложение `demo_reports` из примера на странице [Application](../application/index.md#extend), в списке будет строка:

```text
demo_reports: DemoReportApplication
```

## Смотрите также

- [ApplicationManager::getInstance](get-instance.md)
- [Application](../application/index.md)
