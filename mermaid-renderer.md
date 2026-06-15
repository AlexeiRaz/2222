# Mermaid-рендерер

Mermaid — язык описания диаграмм. Позволяет хранить Карту гипотез как код в репозитории, рендерить на GitHub/GitLab/Notion/Confluence и в любом mermaid-совместимом просмотрщике.

Источник официального формата: <https://github.com/Byndyusoft/hypothesismapping/blob/main/strategyascode.md>

## Базовая структура

Карта гипотез в Mermaid — это `flowchart RL` (right-to-left), где стрелки идут от задач к цели:

```mermaid
---
title: <название карты>
---
flowchart RL
    %% Описание узлов
    goal["Цель: <название>"]
    subject1["Субъект1: <название>"]
    hypothesis1["...формулировка гипотезы..."]
    task1["Задача: <название>"]
    
    %% Классы стилей
    classDef goalClass fill:#cadf58,color:#000,stroke:#333
    classDef subjectClass fill:#ffc831,color:#000,stroke:#333
    classDef negSubjectClass fill:#ffb373,color:#000,stroke:#333
    classDef hypothesisClass fill:#ffef73,color:#000,stroke:#333
    classDef taskClass fill:#a6cdff,color:#000,stroke:#333
    classDef blockerClass fill:#FFA391,color:#000,stroke:#333
    classDef noteClass fill:#f1f1f1,color:#000,stroke:#333
    
    %% Применение классов
    class goal goalClass
    class subject1 subjectClass
    class hypothesis1 hypothesisClass
    class task1 taskClass
    
    %% Связи (от задач к цели)
    subject1 --> goal
    hypothesis1 --> subject1
    task1 --> hypothesis1
```

## Правила формирования mermaid-кода

### 1. Идентификаторы узлов

Используй короткие латинские идентификаторы:
- `goal`, `goal2`, `goal3` — для целей
- `subject1`, `subject2`, `subjectNeg1` — для субъектов (Neg для негативных)
- `hypothesis1`, `hypothesis2`, ... — для гипотез
- `task1_1`, `task1_2`, `task2_1` — для задач (формат `task<гипотеза>_<номер>`)
- `blocker1`, `note1` — для блокеров и заметок

### 2. Содержимое узлов

В квадратных скобках `["..."]` — текст узла. Для многострочного текста используй `\n` или backtick-формат:

```mermaid
hypothesis1["`**Если** ...,
**то** ...,
**потому что** ...,
**тогда** ...`"]
```

Backtick-формат (` `` `) поддерживает markdown внутри узла — жирный текст и переносы строк.

### 3. Цветовая кодировка (стандарт 1.2)

Обязательный набор `classDef`:

```mermaid
classDef goalClass fill:#cadf58,color:#000,stroke:#333
classDef subjectClass fill:#ffc831,color:#000,stroke:#333
classDef negSubjectClass fill:#ffb373,color:#000,stroke:#333
classDef hypothesisClass fill:#ffef73,color:#000,stroke:#333
classDef taskClass fill:#a6cdff,color:#000,stroke:#333
classDef blockerClass fill:#FFA391,color:#000,stroke:#333
classDef noteClass fill:#f1f1f1,color:#000,stroke:#333
```

### 4. Приоритеты на стрелках

Mermaid поддерживает разные стили стрелок. Используй так:

```mermaid
%% Высокий приоритет (красная толстая стрелка)
hypothesis1 ==> subject1
linkStyle 0 stroke:#FF7373,stroke-width:3px

%% Средний приоритет (жёлтая стрелка)
hypothesis2 --> subject1
linkStyle 1 stroke:#FFC831,stroke-width:2px

%% Низкий приоритет (зелёная тонкая)
hypothesis3 -.-> subject2
linkStyle 2 stroke:#8FD14F,stroke-width:1px
```

`linkStyle <номер>` применяется к связи по порядковому номеру (нумерация с 0). Громоздко при большом числе связей, но это единственный способ задать индивидуальный цвет каждой стрелке в Mermaid.

### 5. Группировка через subgraph

Для топологии «Метрики на отдельном уровне» или «Мотивация на отдельном уровне» используй `subgraph`:

```mermaid
flowchart RL
    subgraph "Метрики цели"
        metric1["Метрика 1: 5% → 60%"]
        metric2["Метрика 2: 0.3 → 8"]
    end
    
    goal["Цель"]
    metric1 --> goal
    metric2 --> goal
    
    %% Дальше субъекты, гипотезы, связанные с метриками напрямую
    hypothesis1 --> metric1
```

## Полный шаблон карты

```mermaid
---
title: Карта гипотез — <название>
---
flowchart RL
    %% ========================================
    %% ЦЕЛЬ
    %% ========================================
    goal["`**Цель:** <название>
    📊 <метрика 1>
    📊 <метрика 2>
    ⚖️ <балансирующая>`"]
    
    %% ========================================
    %% СУБЪЕКТЫ
    %% ========================================
    subject1["`**Субъект:** <название>
    😣 <боль 1>
    💭 <желание 1>`"]
    
    subject2["`**Субъект:** <название>
    😣 <боль>
    💭 <желание>`"]
    
    %% ========================================
    %% ГИПОТЕЗЫ
    %% ========================================
    hypothesis1["`**H1.** 
    **Если** <воздействие>,
    **то** <изменение поведения>,
    **потому что** <идея>,
    **тогда** <метрика>`"]
    
    hypothesis2["`**H2.**
    **Если** ...,
    **то** ...,
    **потому что** ...,
    **тогда** ...`"]
    
    hypothesis3["`**H3.**
    **Если** ...,
    **то** ...,
    **потому что** ...,
    **тогда** ...`"]
    
    %% ========================================
    %% ЗАДАЧИ
    %% ========================================
    task1_1["T-1.1: <название>"]
    task1_2["T-1.2: <название>"]
    task2_1["T-2.1: <название>"]
    task3_1["T-3.1: <название>"]
    
    %% ========================================
    %% СТИЛИ
    %% ========================================
    classDef goalClass fill:#cadf58,color:#000,stroke:#333,stroke-width:2px
    classDef subjectClass fill:#ffc831,color:#000,stroke:#333
    classDef hypothesisClass fill:#ffef73,color:#000,stroke:#333
    classDef taskClass fill:#a6cdff,color:#000,stroke:#333
    
    class goal goalClass
    class subject1,subject2 subjectClass
    class hypothesis1,hypothesis2,hypothesis3 hypothesisClass
    class task1_1,task1_2,task2_1,task3_1 taskClass
    
    %% ========================================
    %% СВЯЗИ
    %% ========================================
    subject1 ==> goal
    subject2 --> goal
    hypothesis1 ==> subject1
    hypothesis2 --> subject1
    hypothesis3 --> subject2
    task1_1 --> hypothesis1
    task1_2 --> hypothesis1
    task2_1 --> hypothesis2
    task3_1 --> hypothesis3
    
    %% Приоритеты на стрелках
    linkStyle 0 stroke:#FF7373,stroke-width:3px
    linkStyle 2 stroke:#FF7373,stroke-width:3px
```

## Как использовать сгенерированный код

1. **Просмотр на GitHub/GitLab:**
   - Сохранить как `.md` файл с блоком ` ```mermaid `
   - GitHub автоматически отрендерит при просмотре

2. **Просмотр в Notion:**
   - Создать блок «Code» с языком mermaid
   - Notion рендерит автоматически

3. **Mermaid Live Editor:**
   - Открыть <https://mermaid.live/>
   - Вставить код в редактор
   - Скачать SVG/PNG для презентаций

4. **Mermaid Chart:**
   - Открыть <https://www.mermaidchart.com/>
   - Создать новый flowchart, вставить код
   - Получить публичную ссылку для шаринга

## Типовые проблемы

### Текст не вмещается в узлы

Mermaid плохо переносит длинный текст. Решения:
- Использовать `\n` для переносов строк в обычных узлах
- Использовать backtick-формат для богатого текста
- Сократить формулировки гипотез: вынести подробности в отдельный документ, в карте оставить только ключевую идею

### Слишком много стрелок — каша

Применить топологию **Тэги вместо стрелок** (см. `references/topologies.md`):
- Не рисовать стрелки от субъектов к метрикам
- Вместо этого добавлять метку метрики в текст гипотезы

### Mermaid не поддерживает многоуровневые карты в одном flowchart

Решения:
- Сделать два отдельных mermaid-блока в одном markdown-документе
- Использовать `subgraph` для каждого уровня (читается хуже, но компактно)

```mermaid
flowchart RL
    subgraph upper [ВЕРХНЯЯ КАРТА]
        goalUp["Цель: <смысл>"]
        subjectUp["Субъект"]
        hypothesisUp["Гипотеза"]
        taskUp["Задача = Цель нижней"]
    end
    
    subgraph lower [НИЖНЯЯ КАРТА]
        goalDown["Цель: <инструмент>"]
        subjectDown["Субъект"]
    end
    
    taskUp --> goalDown
```

## Альтернатива: Mermaid Chart MCP

Если у пользователя подключён MCP-коннектор Mermaid Chart, после генерации mermaid-кода можно сразу использовать инструмент `Mermaid Chart:validate_and_render_mermaid_diagram` для рендеринга и валидации синтаксиса. Это даст пользователю готовый рендер инлайн.

## Как сохранять файл

Имя файла: `hypothesis-map_<краткое-название>_<YYYY-MM-DD>.md` (с mermaid-блоком внутри).

Альтернатива — отдельный файл `.mmd` с чистым mermaid-кодом без markdown-обёртки.

При работе через Computer Use — сохрани в `/mnt/user-data/outputs/` и используй `present_files`.
