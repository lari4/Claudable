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

## 3. Пайплайн потоковой передачи ответов (SSE Streaming)

### Описание
Обеспечивает двунаправленную связь между сервером и клиентом в реальном времени используя Server-Sent Events (SSE). Клиенты подписываются на поток и получают обновления по мере выполнения AI операций.

### Точка входа
- **API маршрут:** `GET /api/chat/[project_id]/stream`
- **Файл:** `app/api/chat/[project_id]/stream/route.ts`

### ASCII схема

```
┌──────────────────────┐
│  Client establishes  │
│  SSE connection      │
│  GET /stream         │
└──────────┬───────────┘
           │
           ▼
┌─────────────────────────────────────┐
│  Create ReadableStream              │
│  ─────────────────────────          │
│  Headers:                           │
│  - Content-Type: text/event-stream  │
│  - Cache-Control: no-cache          │
│  - Connection: keep-alive           │
└──────────┬──────────────────────────┘
           │
           ▼
┌─────────────────────────────────────┐
│  Register with StreamManager        │
│  ─────────────────────────          │
│  streamManager.addStream(           │
│    projectId,                       │
│    controller                       │
│  )                                  │
└──────────┬──────────────────────────┘
           │
           ▼
┌─────────────────────────────────────┐
│  Send welcome event                 │
│  ─────────────────────────          │
│  data: {                            │
│    type: "connected",               │
│    data: {                          │
│      projectId: "...",              │
│      timestamp: "..."               │
│    }                                │
│  }                                  │
└──────────┬──────────────────────────┘
           │
           ▼
┌─────────────────────────────────────┐
│  Start heartbeat (every 30s)        │
│  ─────────────────────────          │
│  Prevent connection timeout         │
└──────────┬──────────────────────────┘
           │
           ├─────────────────────────────────┐
           │                                 │
           ▼                                 ▼
  ┌──────────────────┐          ┌──────────────────────┐
  │  Receive events  │          │  On disconnect       │
  │  from services   │          │  ─────────────────   │
  │  ──────────────  │          │  1. Clear heartbeat  │
  │  For each event: │          │  2. removeStream()   │
  │  1. Format SSE   │          └──────────────────────┘
  │  2. Enqueue      │
  │  3. Client recv  │
  └──────────────────┘
```

### Типы событий SSE

```typescript
// 1. Connected - подтверждение подключения
{type: 'connected', data: {projectId, timestamp}}

// 2. Message - сообщения от AI (streaming или complete)
{type: 'message', data: {
  id, role, content,
  isStreaming?: boolean,
  metadata?: any
}}

// 3. Tool Use - уведомления о выполнении инструментов
{type: 'tool', data: {
  toolName, filePath,
  action, summary
}}

// 4. Status - изменения статуса выполнения
{type: 'status', data: {status: 'processing' | 'completed' | 'error'}}

// 5. Heartbeat - keep-alive пинг
{type: 'heartbeat', data: {timestamp}}

// 6. Error - сообщения об ошибках
{type: 'error', data: {message, code?, stack?}}
```

### StreamManager - центральный координатор

**Файл:** `lib/services/stream.ts`

```typescript
class StreamManager {
  private streams = new Map<projectId, Set<Controller>>();

  // Регистрация подключения
  addStream(projectId, controller) {
    if (!this.streams.has(projectId)) {
      this.streams.set(projectId, new Set());
    }
    this.streams.get(projectId).add(controller);
  }

  // Удаление подключения
  removeStream(projectId, controller) {
    this.streams.get(projectId)?.delete(controller);
  }

  // Broadcast события всем подписчикам проекта
  publish(projectId, event: RealtimeEvent) {
    const controllers = this.streams.get(projectId);
    if (!controllers) return;

    const encoded = new TextEncoder().encode(
      `data: ${JSON.stringify(event)}\n\n`
    );

    for (const controller of controllers) {
      try {
        controller.enqueue(encoded);
      } catch (err) {
        // Connection closed, remove it
        this.removeStream(projectId, controller);
      }
    }
  }
}

export const streamManager = new StreamManager();
```

### Используемые промпты
Промпты **НЕ используются** напрямую. Этот пайплайн только транспортирует события.

---

## 4. Пайплайн выполнения CLI команд

### Описание
Управляет выполнением AI команд через различные CLI сервисы. Каждый сервис (Claude, Codex, Cursor, GLM, Qwen) имеет свою реализацию, но следует общему паттерну.

### ASCII схема (общий паттерн)

```
AI Instruction готов к выполнению
         │
         ▼
┌─────────────────────────────────────────┐
│  Select CLI Service                     │
│  ─────────────────────────────          │
│  Based on preferredCli:                 │
│  - claude → Claude Agent SDK            │
│  - codex  → Codex CLI spawn             │
│  - cursor → Cursor Agent spawn          │
│  - glm    → GLM API (Anthropic compat)  │
│  - qwen   → Qwen CLI spawn              │
└──────────┬──────────────────────────────┘
           │
           ▼
┌─────────────────────────────────────────┐
│  Prepare Environment                    │
│  ─────────────────────────────          │
│  1. Resolve project path                │
│  2. Append project context              │
│  3. Build final prompt                  │
│     (AUTO_INSTRUCTIONS + user + context)│
└──────────┬──────────────────────────────┘
           │
           ▼
┌─────────────────────────────────────────┐
│  Execute CLI / SDK                      │
│  ─────────────────────────────          │
│  spawn() или SDK.query()                │
│  с финальным промптом                   │
└──────────┬──────────────────────────────┘
           │
           ▼
┌─────────────────────────────────────────┐
│  Process Output Stream                  │
│  ─────────────────────────────          │
│  Parse events:                          │
│  - Text chunks                          │
│  - Tool use events                      │
│  - Status updates                       │
│  - Error messages                       │
└──────────┬──────────────────────────────┘
           │
           ├─────────┬──────────┬──────────┐
           │         │          │          │
           ▼         ▼          ▼          ▼
      ┌────────┐ ┌──────┐ ┌────────┐ ┌────────┐
      │ Publish│ │ Save │ │ Track  │ │ Update │
      │ to SSE │ │ to DB│ │ Tools  │ │ Status │
      └────────┘ └──────┘ └────────┘ └────────┘
```

### Сервис-специфичные детали

#### Claude Service (SDK-based)

**Файл:** `lib/services/cli/claude.ts`

**Метод:** `executeClaude()`

**Ключевые особенности:**
- Использует `@anthropic-ai/sdk` напрямую (не CLI процесс)
- Async generator для streaming
- Поддержка tool placeholders `[Tool: ...]`

**Промпты:**
- System Prompt (см. PROMPTS_DOCUMENTATION.md §1.1)
- Dynamic Context через `appendProjectContext()`

**Обработка инструментов:**
```typescript
// Из streaming events
content_block_delta → {
  type: 'text_delta',
  text: "Some text or [Tool: edit-file app/page.tsx]"
}

// Проверка на placeholder
if (text.includes('[Tool:')) {
  handleToolPlaceholderMessage() // Extract и create tool message
}

// Из полных сообщений
assistant message → {
  content: [
    {type: 'text', text: '...'},
    {type: 'tool_use', name: 'edit_file', input: {...}}
  ]
}

// Для каждого tool_use:
dispatchToolMessage() → createMessage(messageType: 'tool_use')
```

#### Codex/Cursor/Qwen Services (spawn-based)

**Общий паттерн:**

1. **Spawn subprocess:**
```typescript
const proc = spawn(cliPath, args, {
  cwd: projectPath,
  stdio: ['pipe', 'pipe', 'pipe'],
  env: {...process.env}
});
```

2. **Parse stdout:** JSON events или text streams

3. **Handle events:**
```typescript
proc.stdout.on('data', (chunk) => {
  const lines = chunk.toString().split('\n');
  for (const line of lines) {
    if (!line.trim()) continue;

    try {
      const event = JSON.parse(line);
      handleEvent(event); // Process based on event.type
    } catch {
      // Plain text output
      streamManager.publish({
        type: 'message',
        data: {content: line}
      });
    }
  }
});
```

4. **Tool tracking:**
```typescript
// Codex example
if (event.type === 'apply_patch') {
  createMessage({
    messageType: 'tool_use',
    metadata: {
      toolName: 'apply_patch',
      filePath: event.file,
      action: 'Edited'
    }
  });
}
```

#### GLM Service (API-based)

**Файл:** `lib/services/cli/glm.ts`

**Особенность:** Использует Claude Agent SDK с кастомным API endpoint

```typescript
const sdk = new Anthropic({
  apiKey: process.env.GLM_API_KEY,
  baseURL: 'https://api.z.ai/api/anthropic'
});

// Дальше идентично Claude Service
```

### Mapping инструментов к действиям

```typescript
Tool Name          → Action (в UI)
────────────────────────────────────
read_file          → 'Read'
write_file         → 'Created'
create_file        → 'Created'
edit_file          → 'Edited'
apply_patch        → 'Edited'
update_file        → 'Edited'
delete_file        → 'Deleted'
list_files         → 'Searched'
glob               → 'Searched'
grep               → 'Searched'
bash               → 'Executed'
run_command        → 'Executed'
exec_command       → 'Executed'
todo_write         → 'Generated'
plan_write         → 'Generated'
web_search         → 'Searched'
```

### Используемые промпты
- **AUTO_INSTRUCTIONS** для Codex, Cursor, GLM, Qwen
- **System Prompt** для Claude
- **Template Prompts** при initial проекте
- **Dynamic Context** для всех сервисов

---

## 5. Пайплайн обработки файловых операций

### Описание
Обрабатывает загрузку, сохранение и управление файлами (в основном изображениями) в рамках проектов.

### ASCII схема

```
User attaches image to message
         │
         ▼
┌────────────────────────────────────────┐
│  normalizeImageAttachment()            │
│  ────────────────────────────           │
│  Check if:                             │
│  - file path provided                  │
│  - OR base64 data                      │
└──────────┬─────────────────────────────┘
           │
           ├─── Path provided ─────┐
           │                       │
           ▼                       ▼
┌──────────────────────┐  ┌──────────────────────┐
│  Access file         │  │  Decode base64       │
│  ──────────────      │  │  ──────────────      │
│  1. Read from disk   │  │  1. Buffer.from()    │
│  2. Get stats        │  │  2. Infer extension  │
│  3. Return abs path  │  │  3. Generate name    │
└──────────┬───────────┘  └──────────┬───────────┘
           │                         │
           └──────────┬──────────────┘
                      │
                      ▼
           ┌───────────────────────────┐
           │  materializeBase64Image() │
           │  ─────────────────────    │
           │  1. Create unique ID      │
           │  2. Save to assets/       │
           │     [project_id]/[file]   │
           │  3. Copy to public/       │
           │     uploads/[file]        │
           └──────────┬────────────────┘
                      │
                      ▼
           ┌───────────────────────────┐
           │  Return attachment object │
           │  ─────────────────────    │
           │  {                        │
           │    name: string,          │
           │    path: string,          │
           │    url: string,           │
           │    publicUrl?: string     │
           │  }                        │
           └──────────┬────────────────┘
                      │
                      ▼
           ┌───────────────────────────┐
           │  Add to message metadata  │
           │  ─────────────────────    │
           │  metadata: {              │
           │    attachments: [...]     │
           │  }                        │
           └───────────────────────────┘
```

### Структура хранения файлов

```
data/
└── projects/
    └── [project_id]/
        ├── assets/              # Оригиналы файлов
        │   ├── image1.png
        │   ├── image2.jpg
        │   └── ...
        └── ...                  # Другие файлы проекта

public/
└── uploads/                     # Публично доступные копии
    ├── [uuid]-image1.png
    ├── [uuid]-image2.jpg
    └── ...
```

### Используемые промпты
Промпты **НЕ используются**. Это чисто файловые операции.

---

## 6. Пайплайн обработки ошибок

### Описание
Централизованная обработка ошибок на всех уровнях приложения с передачей в реальном времени клиентам через SSE.

### ASCII схема

```
Error occurs anywhere in system
         │
         ▼
┌────────────────────────────────────────┐
│  Catch & Classify Error                │
│  ────────────────────────               │
│  Types:                                │
│  - ValidationError (400)               │
│  - NotFoundError (404)                 │
│  - UnauthorizedError (401)             │
│  - DatabaseError (500)                 │
│  - CLIError (500)                      │
│  - NetworkError (502/503)              │
└──────────┬─────────────────────────────┘
           │
           ▼
┌────────────────────────────────────────┐
│  Log Error                             │
│  ────────────────────────               │
│  console.error() with:                 │
│  - Error message                       │
│  - Stack trace                         │
│  - Context (projectId, requestId)      │
└──────────┬─────────────────────────────┘
           │
           ▼
┌────────────────────────────────────────┐
│  Publish to SSE (if applicable)        │
│  ────────────────────────               │
│  streamManager.publish({               │
│    type: 'error',                      │
│    data: {                             │
│      message: sanitized,               │
│      code: errorCode,                  │
│      timestamp: now                    │
│    }                                   │
│  })                                    │
└──────────┬─────────────────────────────┘
           │
           ▼
┌────────────────────────────────────────┐
│  Update Request Status (if applicable) │
│  ────────────────────────               │
│  markUserRequestAsFailed(requestId, {  │
│    error: errorMessage,                │
│    failedAt: now                       │
│  })                                    │
└──────────┬─────────────────────────────┘
           │
           ▼
┌────────────────────────────────────────┐
│  Return HTTP Response                  │
│  ────────────────────────               │
│  NextResponse.json({                   │
│    success: false,                     │
│    error: message,                     │
│    code: errorCode                     │
│  }, statusCode)                        │
└────────────────────────────────────────┘
```

### Категории ошибок

**1. Client Errors (4xx):**
- 400 Bad Request - невалидные данные
- 401 Unauthorized - отсутствует авторизация
- 404 Not Found - ресурс не найден
- 409 Conflict - конфликт (напр. дубликат)

**2. Server Errors (5xx):**
- 500 Internal Server Error - общая серверная ошибка
- 502 Bad Gateway - ошибка внешнего сервиса
- 503 Service Unavailable - сервис недоступен

**3. Application-Specific:**
- CLI Execution Error - ошибка выполнения CLI
- Stream Parse Error - ошибка парсинга потока
- Database Error - ошибка БД
- Filesystem Error - ошибка ФС

### Обработка по уровням

**API Layer:**
```typescript
try {
  // API operation
} catch (error) {
  console.error('[API Error]', error);

  if (error instanceof ValidationError) {
    return NextResponse.json({
      success: false,
      error: error.message
    }, {status: 400});
  }

  // Default 500
  return NextResponse.json({
    success: false,
    error: 'Internal server error'
  }, {status: 500});
}
```

**Service Layer:**
```typescript
try {
  // Service operation
} catch (error) {
  console.error('[Service Error]', error);

  // Publish to SSE if streaming context
  if (projectId) {
    streamManager.publish(projectId, {
      type: 'error',
      data: {
        message: error.message,
        code: error.code
      }
    });
  }

  throw error; // Re-throw для API layer
}
```

**CLI Execution:**
```typescript
proc.on('error', (error) => {
  console.error('[CLI Spawn Error]', error);

  streamManager.publish(projectId, {
    type: 'error',
    data: {message: `Failed to start CLI: ${error.message}`}
  });

  markUserRequestAsFailed(requestId, {
    error: error.message
  });
});

proc.stderr.on('data', (chunk) => {
  const stderr = chunk.toString();
  console.error('[CLI stderr]', stderr);

  // Некоторые CLI пишут прогресс в stderr,
  // не все stderr = ошибки
  // Фильтруем по ключевым словам
  if (stderr.includes('ERROR') || stderr.includes('FATAL')) {
    streamManager.publish(projectId, {
      type: 'error',
      data: {message: stderr}
    });
  }
});
```

### Используемые промпты
Промпты **НЕ используются**. Это инфраструктурная логика.

---

## Итоговая диаграмма взаимодействия всех пайплайнов

```
┌──────────────────────────────────────────────────────────────────┐
│                         CLIENT (Browser)                         │
└──────────┬───────────────────────────────────────────────┬───────┘
           │                                               │
           │ POST /api/projects                            │ GET /stream (SSE)
           │                                               │
           ▼                                               ▼
    ┌──────────────┐                              ┌──────────────────┐
    │ Pipeline #1  │                              │   Pipeline #3    │
    │ Init Project │                              │  SSE Streaming   │
    └──────┬───────┘                              └────────┬─────────┘
           │                                               │
           │ POST /act {instruction}                       │
           ▼                                               │
    ┌──────────────┐                                       │
    │ Pipeline #2  │ ──── Publish events ─────────────────►│
    │ Process Msg  │                                       │
    └──────┬───────┘                                       │
           │                                               │
           ├──► Pipeline #4 (CLI Execution)                │
           │    ├─► Tools: read/write/bash                 │
           │    └─► Publish updates ──────────────────────►│
           │                                               │
           ├──► Pipeline #5 (File Ops)                     │
           │    └─► Images/Assets handling                 │
           │                                               │
           └──► Pipeline #6 (Error Handling) ──────────────►│
                └─► All errors routed to SSE

                     ▼ (Client receives all events)
              ┌─────────────────────┐
              │  UI Updates         │
              │  - Messages         │
              │  - File changes     │
              │  - Status           │
              │  - Errors           │
              └─────────────────────┘
```

---

## Заключение

Все 6 пайплайнов работают совместно для обеспечения полного цикла AI-ассистированной разработки:

1. **Инициализация** - создание проекта
2. **Обработка** - формирование промптов и выполнение AI
3. **Streaming** - real-time обновления для клиента
4. **CLI Execution** - выполнение инструментов и команд
5. **File Operations** - управление ресурсами
6. **Error Handling** - надежная обработка ошибок

Для детальной информации о промптах см. `PROMPTS_DOCUMENTATION.md`.

