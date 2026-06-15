# HTML-рендерер

Самостоятельный визуальный артефакт с цветовой кодировкой стандарта 1.2 в виде HTML-файла. Подходит для презентаций, встраивания в документы, отправки клиенту, печати.

## Когда выбирать HTML

- Нужен визуальный артефакт, а не код для встраивания
- Карту будут показывать на встрече без mermaid-просмотрщика
- Нужен PDF на выходе (HTML легко печатается в PDF)
- Markdown недостаточно нагляден для целевой аудитории

## Базовая стратегия

**Не пытаемся** делать сложный SVG-движок с автоматическим раскладыванием графа — Mermaid это делает лучше. Вместо этого делаем **HTML-страницу с CSS-карточками элементов**, упорядоченными по уровням слева направо (от задач к цели). Стрелки между элементами рисуем через SVG-overlay или через CSS `border` псевдоэлементов.

Для простых карт (1 цель, 1–3 субъекта, до 8 гипотез) достаточно flexbox-разметки. Для сложных лучше использовать Mermaid и конвертировать в SVG через mermaid.live.

## Структура HTML-документа

```html
<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <title>Карта гипотез: <название></title>
    <style>
        /* CSS см. ниже */
    </style>
</head>
<body>
    <header>
        <h1>Карта гипотез: <название></h1>
        <div class="meta">
            <span>Тип: <тип></span>
            <span>Топология: <топология></span>
            <span>Дата: <дата></span>
        </div>
    </header>

    <main class="map" data-topology="classic">
        <!-- Колонка задач -->
        <section class="column tasks-column">
            <h2 class="column-title">Задачи</h2>
            <article class="card task" data-priority="high">
                <span class="card-id">T-1.1</span>
                <h3>Название задачи</h3>
                <p>Описание</p>
                <div class="meta-line">
                    <span class="deadline">📅 31.05.2026</span>
                    <span class="status backlog">Backlog</span>
                </div>
            </article>
            <!-- больше задач -->
        </section>

        <!-- Колонка гипотез -->
        <section class="column hypotheses-column">
            <h2 class="column-title">Гипотезы</h2>
            <article class="card hypothesis" data-priority="high" id="h1">
                <span class="card-id">H1</span>
                <h3>Название гипотезы</h3>
                <div class="hypothesis-body">
                    <p><strong>Если</strong> воздействие,</p>
                    <p><strong>то</strong> изменение поведения субъекта,</p>
                    <p><strong>потому что</strong> идея,</p>
                    <p><strong>тогда</strong> метрика цели.</p>
                </div>
            </article>
        </section>

        <!-- Колонка субъектов -->
        <section class="column subjects-column">
            <h2 class="column-title">Субъекты</h2>
            <article class="card subject" data-priority="high">
                <h3>Название субъекта</h3>
                <div class="motivation">
                    <h4>Боли:</h4>
                    <ul>
                        <li>боль 1</li>
                    </ul>
                    <h4>Желания:</h4>
                    <ul>
                        <li>желание 1</li>
                    </ul>
                </div>
            </article>
        </section>

        <!-- Колонка цели -->
        <section class="column goal-column">
            <h2 class="column-title">Цель</h2>
            <article class="card goal" data-priority="high">
                <h3>Название цели</h3>
                <p class="goal-description">Описание</p>
                <div class="metrics">
                    <h4>Метрики:</h4>
                    <ul>
                        <li>Метрика 1: 5% → 60%</li>
                    </ul>
                    <h4>Балансирующие:</h4>
                    <ul>
                        <li>CAC ≤ 15000₽</li>
                    </ul>
                </div>
            </article>
        </section>

        <!-- SVG-overlay для стрелок -->
        <svg class="connections-layer">
            <!-- стрелки между элементами по координатам -->
        </svg>
    </main>

    <footer>
        <p>Создано по методологии Карты гипотез (Byndyusoft, стандарт 1.2)</p>
        <p><a href="https://github.com/Byndyusoft/hypothesismapping">github.com/Byndyusoft/hypothesismapping</a></p>
    </footer>
</body>
</html>
```

## CSS со стандартными цветами

Используй цвета стандарта 1.2 как CSS-переменные:

```css
:root {
    /* Стандартная цветовая палитра */
    --color-goal: #cadf58;
    --color-goal-bg: #F6FAE1;
    --color-subject: #ffc831;
    --color-subject-bg: #FFF7D9;
    --color-subject-neg: #ffb373;
    --color-hypothesis: #ffef73;
    --color-hypothesis-bg: #FFFAD4;
    --color-task: #a6cdff;
    --color-task-bg: #F2F6FF;
    --color-blocker: #FFA391;
    --color-note: #f1f1f1;
    
    /* Приоритеты */
    --priority-high: #FF7373;
    --priority-medium: #FFD723;
    --priority-low: #9EE25B;
    --priority-none: #70736D;
    
    /* Прочее */
    --text-primary: #1a1a1a;
    --text-secondary: #555;
    --border-default: #333;
    --border-radius: 12px;
    --shadow-card: 0 2px 8px rgba(0, 0, 0, 0.08);
    --font-base: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
}

* { box-sizing: border-box; margin: 0; padding: 0; }

body {
    font-family: var(--font-base);
    background: #fafafa;
    color: var(--text-primary);
    padding: 24px;
    line-height: 1.4;
}

header {
    margin-bottom: 32px;
}

header h1 {
    font-size: 28px;
    margin-bottom: 8px;
}

.meta {
    display: flex;
    gap: 16px;
    color: var(--text-secondary);
    font-size: 14px;
}

/* Раскладка карты */
.map {
    display: flex;
    gap: 24px;
    align-items: flex-start;
    overflow-x: auto;
    padding-bottom: 24px;
    position: relative;
}

.column {
    min-width: 280px;
    flex-shrink: 0;
}

.column-title {
    font-size: 16px;
    text-transform: uppercase;
    letter-spacing: 0.5px;
    color: var(--text-secondary);
    margin-bottom: 12px;
    padding-bottom: 6px;
    border-bottom: 2px solid var(--text-secondary);
}

/* Базовая карточка */
.card {
    background: white;
    border-radius: var(--border-radius);
    padding: 16px;
    margin-bottom: 16px;
    box-shadow: var(--shadow-card);
    border-left: 6px solid var(--priority-none);
    position: relative;
}

.card[data-priority="high"]   { border-left-color: var(--priority-high); }
.card[data-priority="medium"] { border-left-color: var(--priority-medium); }
.card[data-priority="low"]    { border-left-color: var(--priority-low); }

.card h3 {
    font-size: 15px;
    margin-bottom: 8px;
}

.card-id {
    display: inline-block;
    background: rgba(0, 0, 0, 0.06);
    padding: 2px 8px;
    border-radius: 4px;
    font-size: 11px;
    font-family: 'SFMono-Regular', Consolas, monospace;
    margin-bottom: 8px;
}

/* Цветовая кодировка по типу */
.card.goal       { background: var(--color-goal); }
.card.subject    { background: var(--color-subject); }
.card.subject.negative { background: var(--color-subject-neg); }
.card.hypothesis { background: var(--color-hypothesis); }
.card.task       { background: var(--color-task); }
.card.blocker    { background: var(--color-blocker); }
.card.note       { background: var(--color-note); }

/* Подложка колонок */
.goal-column       { background: var(--color-goal-bg); }
.subjects-column   { background: var(--color-subject-bg); }
.hypotheses-column { background: var(--color-hypothesis-bg); }
.tasks-column      { background: var(--color-task-bg); }

.column { padding: 16px; border-radius: var(--border-radius); }

/* Гипотезы — особое оформление */
.hypothesis-body p {
    margin-bottom: 6px;
    font-size: 13px;
}
.hypothesis-body strong {
    text-transform: uppercase;
    font-size: 11px;
    letter-spacing: 0.5px;
    color: var(--text-secondary);
}

/* Мотивация субъектов */
.motivation h4 {
    font-size: 12px;
    margin-top: 8px;
    margin-bottom: 4px;
    text-transform: uppercase;
    color: var(--text-secondary);
}
.motivation ul {
    padding-left: 20px;
    font-size: 13px;
}

/* Метрики */
.metrics ul {
    padding-left: 20px;
    font-size: 13px;
}
.metrics h4 {
    font-size: 12px;
    margin-top: 8px;
    margin-bottom: 4px;
    text-transform: uppercase;
    color: var(--text-secondary);
}

/* Метаданные на карточке */
.meta-line {
    margin-top: 8px;
    display: flex;
    gap: 8px;
    font-size: 11px;
    color: var(--text-secondary);
}

.status {
    padding: 2px 6px;
    border-radius: 4px;
    background: rgba(0, 0, 0, 0.08);
}

/* SVG-стрелки */
.connections-layer {
    position: absolute;
    top: 0;
    left: 0;
    width: 100%;
    height: 100%;
    pointer-events: none;
    z-index: -1;
}

.connection {
    fill: none;
    stroke-width: 2;
}
.connection[data-priority="high"]   { stroke: var(--priority-high); stroke-width: 3; }
.connection[data-priority="medium"] { stroke: var(--priority-medium); stroke-width: 2; }
.connection[data-priority="low"]    { stroke: var(--priority-low); stroke-width: 1.5; }
.connection[data-priority="none"]   { stroke: var(--priority-none); stroke-width: 1.5; }

/* Печать */
@media print {
    body { padding: 0; background: white; }
    .map { overflow: visible; flex-wrap: wrap; }
    .column { min-width: auto; flex: 1 1 200px; }
}

/* Адаптивность */
@media (max-width: 900px) {
    .map { flex-direction: column-reverse; }
    .column { width: 100%; min-width: auto; }
}

footer {
    margin-top: 48px;
    padding-top: 24px;
    border-top: 1px solid #ddd;
    color: var(--text-secondary);
    font-size: 13px;
    text-align: center;
}
```

## Стрелки между элементами

Самый простой подход — **не рисовать стрелки**, а полагаться на левостороннее расположение колонок и взаимное расположение карточек. В стандарте Карты гипотез связи итак ясны через структуру колонок.

Если стрелки нужны (для ясности или для презентации), используй SVG overlay с координатами, рассчитанными после рендеринга. Базовый JS-скрипт:

```javascript
// Запускается после загрузки DOM
document.addEventListener('DOMContentLoaded', () => {
    const svg = document.querySelector('.connections-layer');
    const map = document.querySelector('.map');
    const mapRect = map.getBoundingClientRect();
    
    svg.setAttribute('viewBox', `0 0 ${mapRect.width} ${mapRect.height}`);
    svg.setAttribute('preserveAspectRatio', 'none');
    
    // Связи задаются как массив { from: id, to: id, priority: 'high' }
    const connections = [
        { from: 't1_1', to: 'h1', priority: 'high' },
        { from: 'h1', to: 's1', priority: 'high' },
        { from: 's1', to: 'goal', priority: 'high' },
        // ...
    ];
    
    connections.forEach(conn => {
        const from = document.getElementById(conn.from);
        const to = document.getElementById(conn.to);
        if (!from || !to) return;
        
        const fromRect = from.getBoundingClientRect();
        const toRect = to.getBoundingClientRect();
        
        // Координаты относительно SVG
        const x1 = fromRect.right - mapRect.left;
        const y1 = fromRect.top + fromRect.height / 2 - mapRect.top;
        const x2 = toRect.left - mapRect.left;
        const y2 = toRect.top + toRect.height / 2 - mapRect.top;
        
        // Кривая Безье для плавной стрелки
        const path = document.createElementNS('http://www.w3.org/2000/svg', 'path');
        const cx = (x1 + x2) / 2;
        path.setAttribute('d', `M ${x1} ${y1} C ${cx} ${y1}, ${cx} ${y2}, ${x2} ${y2}`);
        path.setAttribute('class', 'connection');
        path.setAttribute('data-priority', conn.priority);
        path.setAttribute('marker-end', 'url(#arrowhead)');
        svg.appendChild(path);
    });
});
```

С маркером стрелки в `<svg>`:

```html
<svg class="connections-layer">
    <defs>
        <marker id="arrowhead" markerWidth="10" markerHeight="10" 
                refX="8" refY="3" orient="auto">
            <polygon points="0 0, 10 3, 0 6" fill="#333"/>
        </marker>
    </defs>
</svg>
```

## Многоуровневые карты

Для двухуровневой карты — два `<main class="map">` с заголовком уровня:

```html
<section class="level upper-level">
    <h2 class="level-title">🔝 Верхняя карта (смыслы)</h2>
    <main class="map">
        <!-- 4 колонки -->
    </main>
</section>

<div class="level-connector">
    <p>↓ Задача верхней карты становится целью нижней ↓</p>
</div>

<section class="level lower-level">
    <h2 class="level-title">🔻 Нижняя карта (инструменты)</h2>
    <main class="map">
        <!-- 4 колонки -->
    </main>
</section>
```

```css
.level {
    margin-bottom: 32px;
    padding: 16px;
    border-radius: var(--border-radius);
}
.upper-level { background: rgba(202, 223, 88, 0.08); }
.lower-level { background: rgba(166, 205, 255, 0.08); }
.level-connector {
    text-align: center;
    padding: 16px;
    color: var(--text-secondary);
    font-size: 14px;
}
```

## Контрстратегия

Две карты бок о бок — наша и конкурента. Используй сетку:

```html
<div class="counter-strategy">
    <section class="our-map">
        <h2>🛡️ Наша карта</h2>
        <main class="map"><!-- 4 колонки --></main>
    </section>
    <section class="competitor-map">
        <h2>⚔️ Карта конкурента (наше предположение)</h2>
        <div class="warning">⚠️ Реконструкция, основана на наблюдениях</div>
        <main class="map"><!-- 4 колонки --></main>
    </section>
</div>
```

```css
.counter-strategy {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 24px;
}
.competitor-map { background: rgba(255, 179, 115, 0.08); }
@media (max-width: 1400px) {
    .counter-strategy { grid-template-columns: 1fr; }
}
```

## Использование скилла frontend-design

Для качественного визуального исполнения **обязательно прочитай** `/mnt/skills/public/frontend-design/SKILL.md` перед генерацией HTML — там содержатся актуальные требования к типографике, отступам, и общей эстетике, специфичные для среды.

## Простая альтернатива: одностраничник через React в артефакте

Если работаешь в чате с Artifacts, можно сделать одностраничный React-компонент с inline-стилями вместо отдельного HTML-файла. Используй создание React-артефакта согласно правилам из `<artifact_usage_criteria>` в системном контексте.

## Как сохранять файл

Имя файла: `hypothesis-map_<краткое-название>_<YYYY-MM-DD>.html`

При работе через Computer Use:
1. Сохрани файл в `/home/claude/`
2. Скопируй в `/mnt/user-data/outputs/`
3. Используй `present_files` для передачи пользователю

Пользователь сможет:
- Открыть HTML в любом браузере
- Распечатать или сохранить как PDF (Ctrl+P → Save as PDF)
- Встроить в почту, Notion (через imported file), презентацию

## Ограничения формата

- HTML-карта — **визуализация для людей**, не код для дальнейшей обработки
- Для версионирования и интеграции с инструментами лучше использовать Markdown или Mermaid
- Для очень больших карт (10+ субъектов, 30+ гипотез) HTML становится трудночитаемым — рассмотри Многоуровневую карту с разделением

## Источник цветовой кодировки

Цветовая палитра приведена по стандарту 1.2 от 17.11.2025:
<https://github.com/Byndyusoft/hypothesismapping/blob/main/standard.md>
