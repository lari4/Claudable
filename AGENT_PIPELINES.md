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

## 2. Пайплайн обработки сообщения пользователя

### Описание
Самый важный пайплайн приложения. Обрабатывает инструкции пользователя, формирует промпты для AI, вызывает соответствующий CLI сервис и обрабатывает результаты. Здесь происходит вся магия AI-генерации кода.

### Точка входа
- **API маршрут:** `POST /api/chat/[project_id]/act`
- **Файл:** `app/api/chat/[project_id]/act/route.ts`

### ASCII схема потока данных

```
┌──────────────────────────┐
│  Client sends message    │
│  POST /api/chat/         │
│    [project_id]/act      │
└──────────┬───────────────┘
           │
           │ {instruction, images[], cliPreference, modelId}
           ▼
┌─────────────────────────────────────────────────┐
│  API Handler: act/route.ts                      │
│  ───────────────────────────────────────────    │
│  1. Parse & validate request                    │
│  2. Process image attachments                   │
│  3. Determine CLI & model                       │
│  4. Check if initial prompt                     │
└──────────┬──────────────────────────────────────┘
           │
           ▼
┌─────────────────────────────────────────────────┐
│  Materialize Images (if any)                    │
│  ───────────────────────────────────────────    │
│  For each image:                                │
│  1. Decode base64 → Buffer                      │
│  2. Save to assets/[project_id]/[filename]      │
│  3. Mirror to public/uploads/[filename]         │
│  4. Collect paths for prompt                    │
└──────────┬──────────────────────────────────────┘
           │
           │ image_paths[]
           ▼
┌─────────────────────────────────────────────────┐
│  Create User Message                            │
│  ───────────────────────────────────────────    │
│  lib/services/message.ts::createMessage()       │
│  - role: 'user'                                 │
│  - content: instruction + image_paths           │
│  - metadata: attachments[]                      │
│  - INSERT INTO messages                         │
└──────────┬──────────────────────────────────────┘
           │
           │ User Message ID
           ▼
┌─────────────────────────────────────────────────┐
│  Publish User Message via SSE                   │
│  ───────────────────────────────────────────    │
│  streamManager.publish(project_id, {            │
│    type: 'message',                             │
│    data: serializedMessage                      │
│  })                                             │
└──────────┬──────────────────────────────────────┘
           │
           ▼
┌─────────────────────────────────────────────────┐
│  Track User Request                             │
│  ───────────────────────────────────────────    │
│  1. upsertUserRequest() - Create/update record  │
│  2. markUserRequestAsProcessing()               │
│     - status: 'processing'                      │
└──────────┬──────────────────────────────────────┘
           │
           ▼
┌─────────────────────────────────────────────────┐
│  Dispatch to CLI Executor (ASYNC!)              │
│  ───────────────────────────────────────────    │
│  if (isInitialPrompt) {                         │
│    initializeNextJsProject()                    │
│  } else {                                       │
│    applyChanges()                               │
│  }                                              │
│                                                 │
│  Returns 202 Accepted immediately               │
└──────────┬──────────────────────────────────────┘
           │
           │ 202 Response to client
           ▼         (execution continues async)
           │
           ▼
┌─────────────────────────────────────────────────┐
│  ASYNC: CLI Service Execution                   │
│  ───────────────────────────────────────────    │
│  Based on preferredCli:                         │
│  - claude  → lib/services/cli/claude.ts         │
│  - codex   → lib/services/cli/codex.ts          │
│  - cursor  → lib/services/cli/cursor.ts         │
│  - glm     → lib/services/cli/glm.ts            │
│  - qwen    → lib/services/cli/qwen.ts           │
└──────────┬──────────────────────────────────────┘
           │
           ▼
┌─────────────────────────────────────────────────┐
│  BUILD PROMPT (см. детали ниже)                │
│  ───────────────────────────────────────────    │
│  1. AUTO_INSTRUCTIONS / System Prompt           │
│  2. + User Instruction                          │
│  3. + appendProjectContext()                    │
│     - Scan files in project directory           │
│     - Add file list to context                  │
│  → Final Prompt                                 │
└──────────┬──────────────────────────────────────┘
           │
           │ Final Prompt
           ▼
┌─────────────────────────────────────────────────┐
│  Execute CLI Command                            │
│  ───────────────────────────────────────────    │
│  spawn(cliPath, args, {                         │
│    cwd: projectPath,                            │
│    stdio: 'pipe'                                │
│  })                                             │
│                                                 │
│  Stream output → Parse → Publish via SSE        │
└──────────┬──────────────────────────────────────┘
           │
           ▼
┌─────────────────────────────────────────────────┐
│  Process CLI Output Streaming                   │
│  ───────────────────────────────────────────    │
│  1. Parse chunks (text, status, tool calls)     │
│  2. Publish to SSE stream                       │
│  3. Accumulate assistant response               │
│  4. Detect file changes                         │
└──────────┬──────────────────────────────────────┘
           │
           ▼
┌─────────────────────────────────────────────────┐
│  Save Assistant Message                         │
│  ───────────────────────────────────────────    │
│  createMessage({                                │
│    role: 'assistant',                           │
│    content: accumulatedResponse,                │
│    metadata: toolCalls[]                        │
│  })                                             │
│  → INSERT INTO messages                         │
└──────────┬──────────────────────────────────────┘
           │
           ▼
┌─────────────────────────────────────────────────┐
│  Mark Request as Completed                      │
│  ───────────────────────────────────────────    │
│  markUserRequestAsCompleted(requestId)          │
│  - status: 'completed'                          │
│  - completedAt: now                             │
└─────────────────────────────────────────────────┘
```

### Детальная схема построения промпта

```
User Instruction: "Create a login page"
         │
         ▼
┌─────────────────────────────────────────────────┐
│  Step 1: Базовые инструкции                    │
│  ───────────────────────────────────────────    │
│  Codex/Cursor/GLM/Qwen:                         │
│    prompt = AUTO_INSTRUCTIONS                   │
│                                                 │
│  Claude:                                        │
│    systemPrompt = "You are expert web dev..."   │
│    (передается отдельно в API)                  │
└──────────┬──────────────────────────────────────┘
           │
           ▼
┌─────────────────────────────────────────────────┐
│  Step 2: Добавить инструкцию пользователя      │
│  ───────────────────────────────────────────    │
│  prompt += "\n\n" + userInstruction             │
│                                                 │
│  Если есть изображения:                         │
│  prompt += "\n\nAttached images:"               │
│  prompt += "\n- /assets/[id]/image1.png"        │
└──────────┬──────────────────────────────────────┘
           │
           ▼
┌─────────────────────────────────────────────────┐
│  Step 3: appendProjectContext()                 │
│  ───────────────────────────────────────────    │
│  Scan project directory:                        │
│  - Recursive scan (depth=2)                     │
│  - Skip: node_modules, .next, .git, etc.        │
│  - Collect visible files                        │
│                                                 │
│  prompt += "\n\n<current_project_context>"      │
│  prompt += "\nCurrent files: file1.ts, ..."     │
│  prompt += "\n</current_project_context>"       │
└──────────┬──────────────────────────────────────┘
           │
           ▼
┌─────────────────────────────────────────────────┐
│  FINAL PROMPT                                   │
│  ───────────────────────────────────────────    │
│  Пример для Codex:                              │
│                                                 │
│  "Act autonomously without confirmations.       │
│   Use apply_patch to create and modify files... │
│   [AUTO_INSTRUCTIONS]                           │
│                                                 │
│   Create a login page                           │
│                                                 │
│   <current_project_context>                     │
│   Current files: app/layout.tsx, app/page.tsx,  │
│   package.json, tailwind.config.ts              │
│   </current_project_context>"                   │
│                                                 │
│  → Отправляется в CLI                           │
└─────────────────────────────────────────────────┘
```

### Используемые промпты (по сервисам)

**Claude Service:**
- **System Prompt** (см. PROMPTS_DOCUMENTATION.md §1.1)
- **Template Prompt** (если initial) (см. §3.1)
- **Dynamic Context** через `appendProjectContext()`

**Codex Service:**
- **AUTO_INSTRUCTIONS** (см. §2.1)
- **Template Prompt** (если initial) (см. §3.2)
- **Dynamic Context** через `appendProjectContext()`

**Cursor Service:**
- **AUTO_INSTRUCTIONS** (см. §2.2)
- **Template Prompt** (если initial) (см. §3.3)
- **Dynamic Context** через `appendProjectContext()`

**GLM Service:**
- **AUTO_INSTRUCTIONS** (см. §2.3)
- **Template Prompt** (если initial) (см. §3.4)
- **Dynamic Context** через `appendProjectContext()`

**Qwen Service:**
- **AUTO_INSTRUCTIONS** (см. §2.4)
- **Template Prompt** (если initial) (см. §3.5)
- **Dynamic Context** через `appendProjectContext()`

### Передаваемые данные между этапами

**1. API Request → Message Creation:**
```typescript
{
  instruction: string;
  images?: Array<{data: string, name: string}>;
  cliPreference?: string;
  modelId?: string;
  requestId?: string;
}
```

**2. Message Creation → CLI Service:**
```typescript
{
  projectId: string;
  projectPath: string;
  instruction: string;  // Обогащенный путями к изображениям
  cli: 'claude' | 'codex' | 'cursor' | 'glm' | 'qwen';
  model: string;
  isInitial: boolean;
}
```

**3. CLI Service → AI Model:**
```typescript
// Для Claude (через Anthropic API)
{
  model: string;
  system: systemPrompt,  // System Prompt
  messages: [{
    role: 'user',
    content: finalPrompt  // User instruction + context
  }],
  max_tokens: 4096,
  stream: true
}

// Для Codex/Cursor/GLM/Qwen (через CLI)
{
  instruction: finalPrompt,  // AUTO_INSTRUCTIONS + user + context
  model: string,
  cwd: projectPath
}
```

**4. AI Model → Response Streaming:**
```typescript
// Chunks from CLI/API
{
  type: 'text' | 'tool_use' | 'status' | 'error';
  content: string;
  metadata?: any;
}
```

**5. Response → Database (Assistant Message):**
```typescript
{
  projectId: string;
  role: 'assistant';
  messageType: 'chat';
  content: string;  // Accumulated response
  metadata: {
    toolCalls?: Array<{
      name: string;
      input: any;
    }>;
    files?: string[];  // Modified files
  };
  cliSource: string;
  requestId: string;
}
```

### Последовательность вызовов функций

1. **API Layer** (`app/api/chat/[project_id]/act/route.ts`):
   - `POST()` handler
   - Parse request body
   - Validate project exists

2. **Image Processing** (если есть изображения):
   - `materializeImages(images, projectId)`
   - `fs.writeFileSync()` для каждого изображения
   - Создание публичных URL

3. **Message Management** (`lib/services/message.ts`):
   - `createMessage()` - создание user message
   - `serializeMessage()` - сериализация для SSE

4. **SSE Publishing** (`lib/services/stream.ts`):
   - `streamManager.publish(projectId, event)`

5. **Request Tracking** (`lib/services/userRequest.ts`):
   - `upsertUserRequest()`
   - `markUserRequestAsProcessing()`

6. **Async CLI Dispatch**:
   - `initializeNextJsProject()` ИЛИ `applyChanges()`

7. **CLI Service** (например, `lib/services/cli/codex.ts`):
   - `appendProjectContext(instruction, projectPath)`
   - `spawn(cliPath, [...args])`
   - Parse output stream
   - `streamManager.publish()` для каждого chunk

8. **Message Finalization**:
   - `createMessage()` - создание assistant message
   - `markUserRequestAsCompleted()`

### Обработка ошибок

- **Validation Error (400):** Отсутствует instruction
- **Not Found (404):** Проект не существует
- **Image Processing Error (500):** Ошибка декодирования/сохранения изображения
- **CLI Spawn Error (500):** Не удалось запустить CLI процесс
- **Stream Parse Error (500):** Ошибка парсинга вывода CLI
- **Database Error (500):** Ошибка сохранения сообщения

Все ошибки публикуются через SSE с типом `error` для отображения пользователю в реальном времени.

---

