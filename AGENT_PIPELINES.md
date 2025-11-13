# Пайплайны работы AI агентов Claudable

Документация всех схем работы AI агентов в приложении Claudable. Описаны все возможные пайплайны, их последовательность выполнения, используемые промпты и передача данных между этапами.

---

## Оглавление

1. [Пайплайн инициализации проекта](#1-пайплайн-инициализации-проекта)
2. [Пайплайн обработки сообщения пользователя](#2-пайплайн-обработки-сообщения-пользователя)
3. [Пайплайн потоковой передачи ответов](#3-пайплайн-потоковой-передачи-ответов)
4. [Пайплайн выполнения CLI команд](#4-пайплайн-выполнения-cli-команд)
5. [Пайплайн обработки файловых операций](#5-пайплайн-обработки-файловых-операций)
6. [Пайплайн обработки ошибок](#6-пайплайн-обработки-ошибок)

---

## 1. Пайплайн инициализации проекта

### Описание
Этот пайплайн отвечает за создание нового проекта в системе. Инициализируется при первом запросе пользователя или явном создании проекта.

### Точка входа
- **API маршрут:** `POST /api/projects`
- **Файл:** `app/api/projects/route.ts`

### ASCII схема потока данных

```
┌─────────────────┐
│  Client Request │
│  POST /api/     │
│    projects     │
└────────┬────────┘
         │
         │ {project_id, name, description,
         │  initialPrompt, preferredCli, selectedModel}
         ▼
┌─────────────────────────────────────────┐
│  API Handler: POST /api/projects        │
│  ───────────────────────────────────    │
│  1. Validate request body               │
│     - project_id (required)             │
│     - name (required)                   │
│  2. Parse CLI preference                │
│     - default: 'claude'                 │
│  3. Normalize model ID                  │
└────────┬────────────────────────────────┘
         │
         ▼
┌─────────────────────────────────────────┐
│  lib/services/project.ts                │
│  ───────────────────────────────────    │
│  createProject()                        │
│  1. Resolve project path                │
│     PROJECTS_DIR/project_id             │
│  2. Create directory                    │
│     fs.mkdirSync(projectPath)           │
│  3. Insert to database                  │
└────────┬────────────────────────────────┘
         │
         ▼
┌─────────────────────────────────────────┐
│  Database: Prisma                       │
│  ───────────────────────────────────    │
│  prisma.project.create({                │
│    id: project_id,                      │
│    name: name,                          │
│    status: 'idle',                      │
│    repoPath: projectPath,               │
│    preferredCli: cli,                   │
│    selectedModel: model,                │
│    templateType: 'nextjs',              │
│    lastActiveAt: new Date()             │
│  })                                     │
└────────┬────────────────────────────────┘
         │
         │ Project Record
         ▼
┌─────────────────────────────────────────┐
│  Serialize & Return                     │
│  ───────────────────────────────────    │
│  serializeProject(project)              │
│  - Convert dates to ISO8601             │
│  - Parse JSON fields                    │
└────────┬────────────────────────────────┘
         │
         │ Response: 201 Created
         ▼
┌─────────────────────────────────────────┐
│  Client receives:                       │
│  {                                      │
│    success: true,                       │
│    data: {                              │
│      id, name, status,                  │
│      repoPath, preferredCli,            │
│      selectedModel, createdAt,          │
│      updatedAt, lastActiveAt            │
│    }                                    │
│  }                                      │
└─────────────────────────────────────────┘
```

### Используемые промпты
На этом этапе промпты **НЕ используются**. Проект только создается в базе данных и файловой системе.

### Передаваемые данные

**Вход (Request Body):**
```typescript
{
  project_id: string;        // Уникальный ID проекта
  name: string;              // Название проекта
  description?: string;      // Описание (опционально)
  initialPrompt?: string;    // Начальный промпт (для последующего использования)
  preferredCli?: string;     // Предпочитаемый CLI ('claude' | 'codex' | 'cursor' | 'glm' | 'qwen')
  selectedModel?: string;    // Модель AI
}
```

**Выход (Response):**
```typescript
{
  success: true,
  data: {
    id: string;
    name: string;
    status: 'idle';
    repoPath: string;          // Абсолютный путь к директории проекта
    preferredCli: string;       // Нормализованное значение CLI
    selectedModel: string;      // Нормализованный ID модели
    templateType: 'nextjs';
    createdAt: string;         // ISO8601
    updatedAt: string;         // ISO8601
    lastActiveAt: string;      // ISO8601
  }
}
```

### Последовательность вызовов функций

1. `POST /api/projects` handler
2. `normalizeModelId(selectedModel, preferredCli)` → `lib/constants/cliModels.ts`
3. `createProject(data)` → `lib/services/project.ts`
   - `path.resolve(PROJECTS_DIR, project_id)`
   - `fs.mkdirSync(projectPath, { recursive: true })`
   - `prisma.project.create({ data })`
4. `serializeProject(project)` → `lib/serializers/project.ts`
5. `NextResponse.json({ success: true, data }, 201)`

### Обработка ошибок

- **Validation Error (400):** Отсутствуют обязательные поля (project_id, name)
- **Duplicate Error (409):** Проект с таким ID уже существует
- **Filesystem Error (500):** Не удалось создать директорию
- **Database Error (500):** Ошибка записи в базу данных

---

