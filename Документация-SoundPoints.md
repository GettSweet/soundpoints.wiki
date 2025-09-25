# SoundPoints

**SoundPoints** — это плагин для Minecraft серверов разработанный под ядро Paper(для других ядер не было проверок), который позволяет создавать точки в мире, где с заданной периодичностью воспроизводятся звуки и появляются мобы. Поддерживает настройку случайного срабатывания, спавн нескольких типов мобов (включая кастомных мобов из плагина MythicMobs), управление их поведением (AI, всплытие) и многое другое.

## Основные возможности
- Создание точек с координатами, звуками и спавном мобов.
- Настраиваемые звуки с регулируемой громкостью, тональностью и радиусом слышимости.
- Поддержка спавна нескольких типов мобов, включая стандартных из Minecraft и кастомных из MythicMobs.
- Режим случайного срабатывания с минимальным и максимальным временем задержки.
- Управление поведением мобов: включение/выключение AI, всплытие к поверхности.
- Удобные команды для управления точками и перезагрузки конфигурации.
- Поддержка цветных сообщений и кликабельных координат в чате.

## Установка
1. Скачайте последнюю версию плагина (`SoundPoints.jar`) из раздела [Releases](https://github.com/GettSweet/soundpoints/releases).
2. Поместите файл `SoundPoints-1.20.jar` в папку `plugins` вашего сервера.
3. Запустите или перезапустите сервер. Плагин автоматически создаст файл конфигурации `config.yml` в папке `plugins/SoundPoints`.
4. Настройте `config.yml` под свои нужды (см. раздел [Конфигурация](#конфигурация)).

## Зависимости
- **Minecraft**: Версия 1.21 (или совместимая).
- **Ядро Paper**: Требуется API версии 1.21.
- **MythicMobs** (опционально): Для спавна кастомных мобов. Если установлен, можно указывать имена мобов из MythicMobs в настройках `type_mob`.

## Конфигурация
Файл `config.yml` содержит все настройки плагина. Вот структура с пояснениями:

### Основные разделы
- **`messages`**: Тексты сообщений, отправляемых игрокам. Поддерживают цветовые коды (`&a`, `&c` и т.д.).
- **`type_sounds`**: Определение типов звуков с их параметрами.
- **`points`**: Список точек с координатами, звуками и настройками мобов.

### Пример `config.yml`
```yaml
messages:
  point_saved: "&aТочка сохранена!"
  no_permission: "&cУ вас нет прав для использования этой команды!"
  only_players: "&cТолько игроки могут использовать эту команду!"
  points_list_empty: "&cСписок точек пуст!"
  points_list_title: "&aСписок точек (&e{size}&a):"
  point_not_found: "&cТочка &e{key}&c не найдена!"
  point_info_usage: "&cИспользование: /pointslist [номер точки]"
  point_info:
    - "&eИнформация о точке &6{key}&e:"
    - "&f{coords_label}&a{coords}"
    - "&fМир: &7{world}"
    - "&fТип звука: &7{sound_type}"
    - "&fЗадержка: &7{cooldown} сек"
    - "&fСлучайность: &7{random}{random_extra}"
    - "&fСпавн моба: &7{spawn_mob}"
    - "&fТип моба: &7{mob_type}"
    - "&fВсплытие: &7{updraft}{updraft_extra}"
    - "&fСкорость всплытия: &7{speed}"
    - "&fИИ: &7{ai}"
  enabled: "вкл"
  disabled: "выкл"
  random_extra: " (§7мин. время: {min_time} сек§f)"
  updraft_extra: " (§7скорость: {speed}§f)"
  coords_label: "Координаты: "
  teleported: "&aВы телепортированы к точке &e{key}&a!"
  forceactivate_usage: "&cИспользование: /forceactivate <номер_точки>"
  forceactivate_success: "&aТочка {key} принудительно активирована и сработает в ближайший тик!"
  use_pointslist: "&cИспользуйте /pointslist для просмотра доступных точек"
  delpoint_usage: "&cИспользование: /delpoint <номер_точки>"
  delpoint_success: "&aТочка {key} успешно удалена!"

type_sounds:
  scream:
    sounds:
      - sound: ENTITY_GHAST_SCREAM
        tonality: 1.0
        volume: 100
        hear_blocks: 100
      - sound: ENTITY_ALLAY_DEATH
        tonality: 0.4
        volume: 100
        hear_blocks: 100
  scream1:
    sounds:
      - sound: ENTITY_GHAST_SCREAM
        tonality: 0.2
        volume: 100
        hear_blocks: 100
      - sound: ENTITY_ALLAY_DEATH
        tonality: 0.4
        volume: 100
        hear_blocks: 100

points:
  '01':
    cords: 0, 0, 0, world
    type: scream
    cooldown: 60
    random: true
    min_timeing: 30
    spawn_mob: true
    type_mob:
      - salmon
      - cod
      - MYTHIC_MOB_NAME # Имя моба из MythicMobs, например, "SkeletonKing"
    updraft_to_air: true
    speed_updraft: 1.0
    ai: true
```

#### Пояснения к настройкам точки
- **`cords`**: Координаты точки в формате `x, y, z, world`.
- **`type`**: Тип звука из раздела `type_sounds`.
- **`cooldown`**: Задержка между срабатываниями (в секундах).
- **`random`**: Включение случайного срабатывания (`true`/`false`).
- **`min_timeing`**: Минимальное время задержки для случайного режима (в секундах).
- **`spawn_mob`**: Включение спавна мобов (`true`/`false`).
- **`type_mob`**: Список типов мобов (например, `salmon`, `cod`). Один из них выбирается случайно при спавне. Можно указывать имена кастомных мобов из плагина MythicMobs (например, `SkeletonKing`), если MythicMobs установлен на сервере.
- **`updraft_to_air`**: Включение всплытия мобов к поверхности (`true`/`false`).
- **`speed_updraft`**: Скорость всплытия (например, `1.0` — медленная).
- **`ai`**: Включение искусственного интеллекта для мобов (`true`/`false`).

## Команды
| Команда               | Описание                            | Право доступа         |
|-----------------------|-------------------------------------|-----------------------|
| `/setsoundpoint`      | Сохраняет текущую позицию как точку | `soundpoints.admin`   |
| `/pointslist`         | Показывает список всех точек        | `soundpoints.admin`   |
| `/pointslist <id>`    | Показывает информацию о точке       | `soundpoints.admin`   |
| `/pointslist teleport <id>` | Телепортирует к точке         | `soundpoints.admin`   |
| `/reloadsoundpoints`  | Перезагружает конфигурацию плагина  | `soundpoints.admin`   |
| `/forceactivate <id>`  | Принудительно активирует указанную звуковую точку  | `soundpoints.admin`   |
| `/delpoint <id>`  | Удаляет указанную звуковую точку  | `soundpoints.admin`   |

### Примеры использования
- Создать новую точку:  
  ```
  /setsoundpoint
  ```
- Посмотреть список точек:  
  ```
  /pointslist
  ```
- Узнать информацию о точке `01`:  
  ```
  /pointslist 01
  ```
- Телепортироваться к точке `01`:  
  ```
  /pointslist teleport 01
  ```
- Перезагрузить конфигурацию:  
  ```
  /reloadsoundpoints
  ```
- Принудительно активировать точку `01`:  
  ```
  /forceactivate 01
  ```
- Удалить точку `01`:  
  ```
  /delpoint 01
  ```

## Права доступа
- **`soundpoints.admin`**:  
  - Описание: Доступ ко всем командам плагина.  
  - По умолчанию: Только для операторов (`op`).

Для назначения прав используйте плагин управления правами (например, LuckPerms):
```
/lp user <игрок> permission set soundpoints.admin true
```

## Примеры конфигурации
### Точка с одним мобом
```yaml
points:
  '02':
    cords: 100, 64, 100, world
    type: scream
    cooldown: 30
    random: false
    spawn_mob: true
    type_mob:
      - zombie
    updraft_to_air: false
    ai: true
```

### Точка с несколькими мобами и случайным спавном
```yaml
points:
  '03':
    cords: -50, 10, -50, world
    type: scream
    cooldown: 120
    random: true
    min_timeing: 60
    spawn_mob: true
    type_mob:
      - salmon
      - cod
      - tropical_fish
    updraft_to_air: true
    speed_updraft: 2.0
    ai: false
```

### Точка с мобом из MythicMobs
```yaml
points:
  '04':
    cords: 200, 70, 200, world
    type: scream1
    cooldown: 90
    random: true
    min_timeing: 45
    spawn_mob: true
    type_mob:
      - SkeletonKing # Кастомный моб из MythicMobs
    updraft_to_air: false
    ai: true
```

## Лицензия
Все права мои.

## Контакты
Если у вас есть вопросы или предложения, создайте issue на GitHub или свяжитесь с автором:
- **Discord**: [GetSweet developer](https://discord.gg/BqUYJ3KGFd)