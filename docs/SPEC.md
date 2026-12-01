# AETHERION — Техническое задание v2

## 1. Продукт
Движок-платформа для отыгрыша за ЛЮБОГО героя в ЛЮБОМ придуманном мире.
Не игра с фиксированным сеттингом. Стиль повествования: ранобэ / манхва / манга.
Мир живёт независимо от игрока. Исход действий выводится из логики, а не из кубиков.
Механики создаются пользователем и могут стыковаться друг с другом.

## 2. Инварианты (нерушимые)
I1  Единственный источник истины — world.db сейва. LLM ничего не хранит.
I2  Числа меняет только движок. LLM присылает намерения и факты, движок считает.
I3  Один ход = одна транзакция. Провал валидации = полный откат.
I4  Вся случайность через engine/rng.py, seed = hash(save_seed, turn, subsystem).
I5  Ни одного запроса к БД без save_id. Отдельный файл БД на сейв.
I6  Кнопка UI выполняет только действие из списка легальных. Подписанный action_token.
I7  Всё от LLM — недоверенные данные: схема, валидация, экранирование. Никогда eval.
I8  Сеттинг-агностичность: статы/ресурсы/навыки/шкалы — данные, не код.
I9  Zero hardcoded content. В engine/, llm/, ui/ нет ни одной строки контента.
I10 Пакет мира — единственный источник онтологии.
I11 Лист персонажа валидируется по схеме мира, не по хардкоду.
I12 Старт сессии — визард с ФОРМАМИ как основным путём. Везде опция "Своё…".
    Плюс вкладка "JSON (эксперт)" с двусторонней синхронизацией форм.
I13 Механики, созданные в рантайме, принадлежат сейву, а не приложению.
I14 UI целиком генерируется из данных. Ни одного экрана, привязанного к миру.
I15 Свободный текст НЕ меняет онтологию напрямую.
    Путь A: поле "Заметки" -> лорбук -> контекст рассказчика (только нарратив).
    Путь B: текст -> LLM предлагает дельту -> валидация -> карточка предпросмотра
            -> явное "Принять" пользователем. Молчаливое применение запрещено.

Проверочный критерий: один и тот же код без изменений запускает 4 радикально
разных мира (сянься, космоопера, школьная повседневность, тёмное фэнтези).
Нужно править код ради нового мира = архитектура провалена.

## 3. Стек
Backend: Python 3.12, uv, FastAPI, Pydantic v2, SQLAlchemy/aiosqlite, httpx,
         tenacity, structlog, jsonschema. Тесты: pytest, pytest-asyncio. Линт: ruff, mypy.
Frontend: React + TypeScript + Vite, zustand. Стили —手写 CSS, без UI-китов.
LLM: OpenRouter (OpenAI-совместимый endpoint). Слаги моделей только в .env.
Опционально позже: Ollama (локально), sqlite-vec (память), Tauri (десктоп).

## 4. Структура репозитория
app/
  main.py config.py
  api/        HTTP-слой, тонкий
  packs/      схема Пакета мира, валидатор, загрузчик
  engine/     state, entities, actions, resolution, modifiers, mechanics/, simulation/, time, rng
  llm/        client, schemas, context, prompts/, roles/
  memory/     события, суммаризация, лорбук, поиск
  ui/         генератор UiSpec
  storage/    сейвы, миграции, экспорт
web/src/      виджеты, экраны, визард, api-клиент
docs/         SPEC.md, CONTRACTS.md, tickets/
packs/        примеры пакетов (НЕ основа движка)
saves/<id>/   world.db, mechanics.json, meta.json
tests/

Правило зависимостей: api -> llm -> engine. engine НЕ импортирует llm.
Проверяется тестом на импорты.

## 5. Модель данных (ядро)
```sql
CREATE TABLE meta (key TEXT PRIMARY KEY, value TEXT);
CREATE TABLE entities (id TEXT PRIMARY KEY, kind TEXT, name TEXT, archetype TEXT,
                       created_turn INTEGER, archived INTEGER DEFAULT 0);
CREATE TABLE components (entity_id TEXT, ctype TEXT, data TEXT,
                         PRIMARY KEY (entity_id, ctype));
CREATE TABLE relations (src TEXT, dst TEXT, scales TEXT, tags TEXT,
                        PRIMARY KEY (src, dst));
CREATE TABLE events (id INTEGER PRIMARY KEY AUTOINCREMENT, turn INTEGER,
                     t_minutes INTEGER, type TEXT, actor TEXT, target TEXT,
                     payload TEXT, visibility TEXT);
CREATE TABLE memories (id INTEGER PRIMARY KEY AUTOINCREMENT, owner TEXT, kind TEXT,
                       text TEXT, salience REAL, t_minutes INTEGER, embedding BLOB);
CREATE TABLE mechanics (id TEXT PRIMARY KEY, spec TEXT, status TEXT,
                        created_turn INTEGER, origin TEXT);
CREATE TABLE modifiers (id TEXT PRIMARY KEY, target TEXT, channel TEXT, op TEXT,
                        value REAL, payload TEXT, source_mechanic TEXT, priority INTEGER,
                        stack_group TEXT, stack_policy TEXT, condition TEXT, expires_t INTEGER);
CREATE TABLE sim_state (entity_id TEXT PRIMARY KEY, lod TEXT,
                        last_sim_t INTEGER, next_tick_t INTEGER);
CREATE TABLE action_log (turn INTEGER PRIMARY KEY, intent TEXT, outcome TEXT, state_hash TEXT);
```
Типы компонентов: identity, position, stats, resources, skills, inventory, equipment,
status_effects, personality, needs, schedule, ai_control, location, enhancements, flags, notes.
Наборы полей внутри компонентов определяются Пакетом мира.

## 6. Пакет мира (World Pack)
```json
{
  "meta": {"id":"","title":"","genre":[],"author":"","description":""},
  "ontology": {
    "stats": [{"id":"","label":"","range":[0,100],"default":0,"custom":false}],
    "resources": [{"id":"","label":"","max_expr":"","regen_per_hour":0}],
    "skills": [{"id":"","label":"","ranks":[],"tags":[]}],
    "relation_scales": [{"id":"","label":"","range":[-100,100]}],
    "statuses": [{"id":"","label":"","effects":[]}]
  },
  "rules": {
    "resolution_profile": {"bands":[-10,-1,9,24],"noise":0,"forecast_visible":true},
    "time": {"tick_minutes":15,"day_minutes":1440},
    "death_policy": "permadeath|incapacitated|reincarnation|custom"
  },
  "world": {"regions":[],"locations":[],"factions":[],"npcs":[],"items":[]},
  "mechanics": [],
  "bridges": [],
  "lorebook": [{"keys":[],"text":"","source":"form|freeform"}],
  "narration": {"pov":"","tense":"","length_words":[250,450],"dialogue_ratio":0.5,"taboos":[]}
}
```
Каждая сущность несёт `notes` (свободный текст) и `custom` (bool).
Локация: id, name, region, desc, tags, exits[{to,kind,minutes,lock}], features[], discovered.
NPC: id, name, role, loc, personality{traits,values,goals,fears,speech}, needs{}, schedule[],
     stats{}, resources{}, skills{}, relations{}, memory[].

## 7. Лист персонажа
Собирается по ontology мира: point-buy или свободные значения (правило из пакета).
Поля: имя, концепция, внешность, предыстория (notes), статы, ресурсы, навыки,
стартовый инвентарь, стартовая локация, привязанные механики.
Валидация: только id, существующие в пакете; диапазоны из пакета; бюджет очков из пакета.

## 8. Разрешение действий
score = Σ(stat[id] * weight[id]) + skill_rank * skill_weight
        + situational_mods + resource_spent_bonus − difficulty − complexity_offset
Полосы исхода берутся из rules.resolution_profile.bands:
critical_fail / fail / partial / success / great.
Шум по умолчанию 0; опционально seeded ±N.
Игрок видит прогноз ДО подтверждения. difficulty предлагает интерпретатор LLM,
движок клампит по таблице пакета.

## 9. Шина модификаторов и мосты
Modifier{target, channel, op: add|mul|set|min|max|grant|deny, value, payload,
         source_mechanic, priority, stack_group, stack_policy, condition, expires_t}
Порядок агрегации канала: base -> add -> mul -> set/override -> min/max clamp -> grant/deny.
stack_policy: stack | unique | highest | diminishing (v * 0.5^n внутри stack_group).
Bridge{from_channel, to_channel, transform, cap} — данные, не код.
Именно мосты позволяют разным системам усиления работать вместе, не зная друг о друге.

## 10. DSL механик
MechanicSpec{id, name, desc, scope, requires{tags,slots}, triggers[{on,filter}],
  params[], cost[], effects[], unlocks[], ui{menu_id,label,widget,filter,preview},
  balance{power_budget,rarity}}
Разрешённые effects.op (закрытый список): emit, grant, revoke, modify_resource,
add_status, remove_status, teleport, create_entity, link_relation, set_flag,
unlock_mechanic, roll_check, log.
Expr — безопасный мини-язык: арифметика, сравнения, and/or/not, ${