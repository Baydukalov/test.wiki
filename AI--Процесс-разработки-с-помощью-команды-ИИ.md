AI  Процесс разработки с помощью команды ИИ

```mermaid
flowchart TD
    %% ============ СТИЛИ И ЛЕГЕНДА ============
    classDef input fill:#e3f2fd,stroke:#1976d2,stroke-width:2px
    classDef human fill:#f3e5f5,stroke:#7b1fa2,stroke-width:2px
    classDef agent fill:#e8f5e9,stroke:#388e3c,stroke-width:2px,stroke-dasharray:5
    classDef gate fill:#ffccbc,stroke:#d84315,stroke-width:3px
    classDef artifact fill:#fff9c4,stroke:#fbc02d,stroke-width:2px
    classDef phaseSpec fill:#fff3e0,stroke:#f57c00,stroke-width:2px
    classDef phaseCode fill:#e8f5e9,stroke:#388e3c,stroke-width:2px
    classDef phaseTest fill:#f3e5f5,stroke:#7b1fa2,stroke-width:2px
    classDef phaseRelease fill:#fce4ec,stroke:#c2185b,stroke-width:2px
    classDef metrics fill:#e0f7fa,stroke:#00838f,stroke-width:2px
    classDef diag1link fill:#e1f5fe,stroke:#01579b,stroke-width:3px,stroke-dasharray: 6 4

    %% ============ 🔗 СВЯЗЬ С ДИАГРАММОЙ 1 (НОВОЕ МЕСТО ДЛЯ СВЯЗКИ) ============
    subgraph DIAG1_REFERENCE ["🔗 СВЯЗЬ С ДИАГРАММОЙ 1: Работа владельца продукта (Фазы 0-4)"]
        D1_Output["✅ ВЫХОД ДИАГРАММЫ 1:<br/>📄 phase4-architecture.md + ADR<br/>👤 Виза Архитектора и PO получена<br/>🚀 Задача официально готова к спринту разработки"]
    end
    class D1_Output diag1link

    %% ============ 📥 ВХОД: Product vs Sprint Backlog ============
    subgraph INPUTS ["📥 ВХОД: два бэклога"]
        PB["📦 Product Backlog<br/>• Stories с ценностью 1-10<br/>• Приоритизация Impact/Effort<br/>• Горизонт 3-6 месяцев"]
        Grooming["🧠 Груминг<br/>• 1-2 раза в спринт владельцу продукта<br/>• DoR-чеклист<br/>• Выход: задачи Ready"]
        SB["📋 Sprint Backlog<br/>• Задачи на 2-4 недели<br/>• Story Points<br/>• Sprint Goal"]
    end

    %% ============ 📋 КОНТЕКСТ-БРИФ ============
    subgraph CONTEXT_BRIEF ["📋 КОНТЕКСТ-БРИФ (обязателен при передаче Люди → Агенты)"]
        CB_Template["📄 Шаблон Контекст-брифа:<br/>1. Проблема (Problem Statement)<br/>2. AS-IS (как сейчас)<br/>3. TO-BE (как будет)<br/>4. Вопросы к экспертам/агентам<br/>5. Ограничения (Constraints)<br/>6. Критерии успеха (Success Criteria)<br/>💡 Правило: Нет брифа = нет делегирования"]
        CB_Examples["📌 Примеры использования:<br/>• Аналитик → Constitution Agent: рамки проекта<br/>• Разработчик → Code Explorer: область анализа кода<br/>• Тимлид, Техлид, Руководитель → Architect Agent: ограничения архитектуры<br/>• PO → Summary Agent: что показать бизнесу"]
    end

    %% ============ 👥 КОМАНДА ЛЮДЕЙ ============
    subgraph HUMAN_TEAM ["👥 КОМАНДА ЛЮДЕЙ"]
        PO["📊 PO<br/>• Приоритизация<br/>• Приёмка Stories<br/>• Фазы 0, 8 ✅"]
        Analyst["📝 Аналитик (Скрам мастер)<br/>• Требования<br/>• Груминг<br/>• Фазы 0-3 ✅"]
        Dev["👨‍💻 Разработчик<br/>• Оценка<br/>• Дизайн-ревью<br/>• Фазы 2, 6, 7 ✅"]
        Tester["🧪 Тестировщик<br/>• Проверка AC<br/>• E2E-тесты<br/>• Фаза 7 ✅"]
        TechLead["🛡️ Тимлид, Техлид, Руководитель<br/>• Архитектура<br/>• Critical Path<br/>• Фазы 4, 5 ✅"]
        DevOps["⚙️ DevOps<br/>• CI/CD<br/>• Деплой<br/>• Пре-релиз ✅"]
    end

    %% ============ 🤖 КОМАНДА АГЕНТОВ ============
    subgraph AGENT_TEAM ["🤖 КОМАНДА АГЕНТОВ (автономный поток)"]
        ConstitutionAgent["🤖 Constitution Agent<br/>(Агент формирования основ)<br/>📤 Вход: Контекст-бриф<br/>⚙️ Генерирует: mission, stack<br/>📥 Выход: phase0-constitution.md<br/>➡️ Передаёт: Discovery Agent"]
        DiscoveryAgent["🤖 Discovery Agent<br/>(Агент первичного сбора требований)<br/>📤 Вход: phase0 + бриф<br/>⚙️ Ищет: стейкхолдеры, зависимости<br/>📥 Выход: phase1-requirements.md<br/>➡️ Передаёт: Code Explorer"]
        CodeExplorer["🤖 Code Explorer (1-4x)<br/>(Агенты для анализа кода)<br/>📤 Вход: phase1 + бриф<br/>⚙️ Анализирует: код 1С<br/>📥 Выход: phase2-exploration.md<br/>➡️ Передаёт: Clarification Agent"]
        ClarificationAgent["🤖 Clarification Agent<br/>(Агент уточнения требований)<br/>📤 Вход: phase2 + бриф<br/>⚙️ Уточняет: edge cases<br/>📥 Выход: phase3-clarifications.md<br/>➡️ Передаёт: Architect Agent"]
        ArchitectAgent["🤖 Architect Agent (1-3x)<br/>(Агенты проектирования решения)<br/>📤 Вход: phase3 + бриф<br/>⚙️ Проектирует: решение<br/>📥 Выход: phase4-architecture.md + ADR<br/>➡️ Передаёт: Plan Reviewer"]
        PlanReviewer["🤖 Plan Reviewer<br/>(Агент-критик, ищущий уязвимости и риски)<br/>📤 Вход: phase4<br/>⚙️ Проверяет: план, риски<br/>📥 Выход: phase5-plan-review.md<br/>➡️ Ожидает: утверждения людьми"]
        CodeWriter["🤖 Code Writer<br/>(Агент написания кода и тестов)<br/>📤 Вход: approved plan + бриф<br/>⚙️ Пишет: код, тесты<br/>📥 Выход: .bsl + тесты<br/>➡️ Ожидает: ревью людьми"]
        TestGapAnalyzer["🤖 Test Gap Analyzer<br/>(Агент анализа пробелов в тестировании)<br/>📤 Вход: код + тесты<br/>⚙️ Считает: coverage<br/>📥 Выход: coverage report<br/>➡️ Ожидает: подтверждения людьми"]
        RiskAssessor["🤖 Risk Assessor<br/>(Агент оценки рисков)<br/>📤 Вход: артефакты<br/>⚙️ Оценивает: риск 0-100%<br/>📥 Выход: risk-assessment.md<br/>➡️ Ожидает: решения людьми"]
        SummaryAgent["🤖 Summary Agent<br/>(Агент подведения итогов)<br/>📤 Вход: итоги<br/>⚙️ Фиксирует: ценность<br/>📥 Выход: phase8-summary.md<br/>🔄 Цикл завершён"]
    end

    %% ============ 🔐 УТВЕРЖДЕНИЕ АРХИТЕКТУРЫ ============
    ArchGate{"🔐 УТВЕРЖДЕНИЕ АРХИТЕКТУРЫ<br/>(Архитектурный комитет)<br/>✅ Стандарты 1С<br/>✅ Риски ≤ порога<br/>✅ Тимлид, Техлид, Руководитель утвердили<br/>⚠️ Только люди!"}
    class ArchGate gate

    %% ============ 🎨 ДИЗАЙН-РЕВЬЮ (Проверка реализации) ============
    DesignReview["🎨 ДИЗАЙН-РЕВЬЮ<br/>(Проверка реализации)<br/>👥 Только люди<br/>✅ Peer review<br/>✅ Минимум 1 разработчик"]

    %% ============ 🚀 ПРЕ-РЕЛИЗ (Подготовка к выпуску) ============
    PreRelease["📦 ПРЕ-РЕЛИЗ<br/>(Подготовка к выпуску)<br/>👥 DevOps + Тимлид, Техлид, Руководитель<br/>🤖 Risk Assessor<br/>✅ Риск ≤ порога"]

    %% ============ 📊 МЕТРИКИ ============
    subgraph METRICS ["📊 МЕТРИКИ"]
        Dash["🖥️ Дашборд:<br/>• Velocity<br/>• Cycle Time<br/>• CFD"]
        ValueStream["💎 Лента ценности:<br/>• Спринт | Доставка | Эффект<br/>• Теги: 💰⚡🔒😊"]
    end

    %% ============ СВЯЗИ: ДИАГРАММА 1 → ВХОД → ГРУМИНГ → SPRINT ============
    PB ==>|Приоритизация, Ценность | PO
    PO ==> D1_Output
    D1_Output ==>|DoR выполнен | SB
    SB ==>|Задачи Ready | Analyst

    %% ============ ЛЮДИ → АГЕНТЫ (с Контекст-брифом) ============
    PO -.->|📤 Контекст-бриф | ConstitutionAgent
    ConstitutionAgent -->|📥 phase0-constitution.md | D1_Output
    PO -.->|📤 Контекст-бриф | DiscoveryAgent
    DiscoveryAgent -->|📥 phase1-requirements.md | D1_Output
    Dev -.->|📤 Контекст-бриф | CodeExplorer
    CodeExplorer -->|📥 phase2-exploration.md | P2
    CodeExplorer -->|📥 phase2-exploration.md | D1_Output


    Analyst -.->|📤 Контекст-бриф | ClarificationAgent
    ClarificationAgent -->|📥 phase3-clarifications.md | P3
    ClarificationAgent -->|📥 phase3-clarifications.md | D1_Output

    TechLead -.->|📤 Контекст-бриф | ArchitectAgent
    ArchitectAgent -->|📥 phase4-architecture.md | P4
    ArchitectAgent -->|📥 phase4-architecture.md | D1_Output

    
    %% ============ ФАЗА 2: ПОГРУЖЕНИЕ И АНАЛИЗ КОДА ============
    subgraph Phase2 ["🔬 ФАЗА 2: ПОГРУЖЕНИЕ И АНАЛИЗ КОДА (Exploration)"]
        P2["🔬 Фаза 2: Погружение и анализ<br/>👤 Разработчик → Code Explorer<br/>✅ Карта зависимостей полная<br/>✅ Техдолг зафиксирован<br/>✅ Сложность оценена<br/>✅ Разработчик подтвердил"]
    end
    class Phase2 phaseSpec

    %% ============ ФАЗА 3: СИНХРОНИЗАЦИЯ БИЗНЕСА И РАЗРАБОТКИ ============
    subgraph Phase3 ["💬 ФАЗА 3: СИНХРОНИЗАЦИЯ БИЗНЕСА И РАЗРАБОТКИ (Clarifications)"]
        P3["💬 Фаза 3: Синхронизация<br/>👤 Аналитик → Clarification Agent<br/>✅ Все 'что если' закрыты<br/>✅ Вопросы и Граничные случаи учтены и обговорены разработчиком с аналитиком<br/>✅ Аналитик подтвердил"]
    end
    class Phase3 phaseSpec

    %% ============ ФАЗА 4: ПРОЕКТИРОВАНИЕ РЕШЕНИЯ ============
    subgraph Phase4 ["🏗️ ФАЗА 4: ПРОЕКТИРОВАНИЕ РЕШЕНИЯ (Architecture)"]
        P4["🏗️ Фаза 4: Проектирование<br/>👤 Тимлид, Техлид, Руководитель → Architect Agent<br/>✅ Детальная техническая реализация и спецификация написана. Техническая реализация готова к утверждению"]
    end
    class Phase4 phaseSpec

    %% ============ ФАЗА 5: ФИНАЛЬНАЯ ВАЛИДАЦИЯ ПЛАНА ============
    subgraph Phase5 ["👀 ФАЗА 5: ФИНАЛЬНАЯ ВАЛИДАЦИЯ ПЛАНА (Plan Review)"]
        P5["👀 Фаза 5: Финальная валидация<br/>👤 Тимлид, Техлид, Руководитель → Plan Reviewer<br/>✅ Риски оценены <br/>✅ Слабые места найдены <br/>✅ План безопасен <br/>✅ Тимлид, Техлид, Руководитель утвердил"]
    end
    class Phase5 phaseCode

    %% ============ ФАЗА 6: РЕАЛИЗАЦИЯ (НАПИСАНИЕ КОДА) ============
    subgraph Phase6 ["⚙️ ФАЗА 6: РЕАЛИЗАЦИЯ (Написание кода)"]
        P6["⚙️ Фаза 6: Реализация<br/>👤 Разработчик → Code Writer<br/>✅ Код по стандартам 1С<br/>✅ Unit-тесты написаны"]
    end
    class Phase6 phaseCode

    %% ============ ФАЗА 7: ПРОВЕРКА КОДА И ТЕСТОВ ============
    subgraph Phase7 ["🔍 ФАЗА 7: ПРОВЕРКА КОДА И ТЕСТОВ (Code Review)"]
        P7["🔍 Фаза 7: Проверка кода<br/>👤 Тестировщик → Test Gap Analyzer<br/>✅ Coverage ≥80%<br/>✅ Пробелы в тестах найдены<br/>✅ Критические баги исправлены<br/>✅ Ревьюер подтвердил"]
    end
    class Phase7 phaseTest

    %% ============ ФАЗА 8: ПОДВЕДЕНИЕ ИТОГОВ ============
    subgraph Phase8 ["📊 ФАЗА 8: ПОДВЕДЕНИЕ ИТОГОВ (Summary)"]
        P8["📊 Фаза 8: Подведение итогов<br/>👤 PO → Summary Agent<br/>✅ Ценность зафиксирована<br/>✅ Метрики обновлены<br/>✅ Value Stream обновлён<br/>✅ PO принял результат"]
    end
    class Phase8 phaseRelease

    %% ============ ПОТОК ФАЗ ============
    P2 -->|✅ Чек-лист пройден | P3
    P3 -->|✅ Чек-лист пройден | P4
    P4 -->|✅ Чек-лист пройден | P5
    P5 -->|✅ Чек-лист пройден | ArchGate
    ArchGate -->|✅ Одобрено | P6
    ArchGate -->|❌ Отклонено | P4
    P6 -->|✅ Чек-лист пройден | DesignReview
    DesignReview -->|✅ Одобрено | P7
    P7 -->|✅ Чек-лист пройден | PreRelease
    PreRelease -->|✅ Одобрено | P8
    P8 -->|✅ Чек-лист пройден | Dash & ValueStream

    %% ============ АГЕНТЫ ↔ АГЕНТЫ ============
    ConstitutionAgent -.->|🤖→🤖 | DiscoveryAgent
    DiscoveryAgent -.->|🤖→🤖 | CodeExplorer
    CodeExplorer -.->|🤖→🤖 | ClarificationAgent
    ClarificationAgent -.->|🤖→🤖 | ArchitectAgent
    ArchitectAgent -.->|🤖→🤖 | PlanReviewer

    %% ============ ОБРАТНАЯ СВЯЗЬ ============
    ValueStream -->|Ценность | PB
    Dash -->|Метрики | PB

    %% ============ СТИЛИ ============
    class PB,SB,Grooming input
    class PO,Analyst,Dev,Tester,TechLead,DevOps human
    class ConstitutionAgent,DiscoveryAgent,CodeExplorer,ClarificationAgent,ArchitectAgent,PlanReviewer,CodeWriter,TestGapAnalyzer,RiskAssessor,SummaryAgent agent
    class CB_Template,CB_Examples artifact
    class Dash,ValueStream metrics
```