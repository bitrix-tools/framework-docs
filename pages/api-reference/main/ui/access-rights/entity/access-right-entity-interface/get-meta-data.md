---
title: Получить данные участника AccessRightEntityInterface::getMetaData
description: Метод AccessRightEntityInterface::getMetaData возвращает данные участника интерфейса настройки прав одним массивом — тип, идентификатор, название, адрес страницы и аватар.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `AccessRightEntityInterface::getMetaData` возвращает данные участника одним массивом. Модули передают такой массив в интерфейс настройки прав, чтобы показать участников роли.

Сигнатура метода в интерфейсе `Bitrix\Main\UI\AccessRights\Entity\AccessRightEntityInterface`:

```php
public function getMetaData(): array;
```

## Возвращаемое значение

Метод возвращает массив с ключами:

| Ключ | Тип | Описание |
| --- | --- | --- |
| `type` | `string` | Тип участника — результат метода [getType](get-type.md) |
| `id` | `int` | Идентификатор участника — результат метода [getId](get-id.md) |
| `name` | `string` | Название участника — результат метода [getName](get-name.md) |
| `url` | `string` | Адрес страницы участника — результат метода [getUrl](get-url.md) |
| `avatar` | `string` или `null` | Адрес аватара — результат метода [getAvatar](get-avatar.md) без аргументов. У большинства реализаций ядра это аватар 58 × 58 пикселей |

## Особенности

Метод класса [EntityBase](../entity-base/index.md) вызывает `getAvatar` без аргументов. Реализации ядра задают у `getAvatar` размер по умолчанию 58 × 58 пикселей, поэтому в массиве — аватар этого размера. Чтобы получить аватар другого размера, вызовите метод [getAvatar](get-avatar.md). Класс `SocnetGroup` не учитывает размер и возвращает исходную картинку группы.

## Примеры

**Пример.** Код создает временную группу `demo_api_group`, получает участника по коду доступа группы и выводит его данные. Код не выводит идентификатор группы, а сравнивает его с ожидаемым. Блок `finally` удаляет группу:

```php
<?php
use Bitrix\Main\Access\AccessCode;
use Bitrix\Main\UI\AccessRights\DataProvider;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$groupId = (int)(new CGroup())->Add([
    'NAME' => 'demo_api_group',
    'ACTIVE' => 'Y',
]);

try
{
    $accessCode = new AccessCode('G' . $groupId);
    $entity = (new DataProvider())->getEntity(
        $accessCode->getEntityType(),
        $accessCode->getEntityId()
    );

    $metaData = $entity->getMetaData();
    $metaData['id'] = $metaData['id'] === $groupId ? 'совпадает' : 'не совпадает';

    var_export($metaData);
}
finally
{
    if ($groupId > 0)
    {
        CGroup::Delete($groupId);
    }
}
```

Код выведет:

```text
array (
  'type' => 'groups',
  'id' => 'совпадает',
  'name' => 'demo_api_group',
  'url' => '',
  'avatar' => '',
)
```

У группы пользователей нет страницы и аватара, поэтому класс `Group` возвращает пустые строки.

## Смотрите также

- [AccessRightEntityInterface::getAvatar](get-avatar.md)
- [DataProvider::getEntity](../../data-provider/get-entity.md)
