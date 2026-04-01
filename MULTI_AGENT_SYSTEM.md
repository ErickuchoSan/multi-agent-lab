# Sistema Multi-Agente — Instrucciones para Claude CLI

> Lee este archivo completo antes de ejecutar cualquier tarea.
> Fue escrito por Claude para Claude. Sigue estas instrucciones al pie de la letra.

---

## ¿Qué estás construyendo?

Un sistema de desarrollo multi-agente donde diferentes modelos de IA trabajan en paralelo sobre un mismo proyecto. Cada agente tiene un rol especializado, un modelo asignado, y una sección exclusiva en `memory.md` que solo él puede modificar.

**Stack del proyecto:**
- Frontend: Vite + React + TypeScript + Tailwind CSS
- Backend: NestJS + Express
- Base de datos: PostgreSQL
- Infraestructura: Docker + git worktrees

---

## Setup inicial — solo la primera vez

Ejecuta esto desde la raíz del proyecto antes de cualquier tarea:

```bash
# 1. Inicializar repositorio si no existe
git init
git add .
git commit -m "init: proyecto multi-agent-lab"

# 2. Crear worktrees aislados por agente
git worktree add worktrees/frontend -b agent/frontend
git worktree add worktrees/backend  -b agent/backend
git worktree add worktrees/db       -b agent/db
git worktree add worktrees/devops   -b agent/devops
git worktree add worktrees/qa       -b agent/qa

# 3. Instalar el orquestador open-multi-agent (TypeScript, model-agnostic)
npm install open-multi-agent

# 4. Crear archivo .env con las API keys
cat > .env << 'EOF'
ANTHROPIC_API_KEY=sk-ant-...
GOOGLE_API_KEY=...
DEEPSEEK_API_KEY=...
MINIMAX_API_KEY=...
EOF

# 5. Crear memory.md vacío si no existe
touch memory.md
```

---

## Tu rol en este sistema

Eres el **orquestador**. Corres en Claude CLI (`claude` en terminal). Tu trabajo es:

1. Leer `memory.md` para entender el estado actual
2. Descomponer la tarea recibida en subtareas por especialidad
3. Delegar cada subtarea al agente correcto via API
4. Verificar que cada agente solo escriba en su sección de `memory.md`
5. Consolidar resultados y reportar al usuario

Cuando recibas una tarea, di explícitamente:
> _"Descomponiendo en subtareas paralelas..."_ y lista cada una antes de ejecutar.

---

## Agentes disponibles y sus modelos

| Agente | Modelo | API | Responsabilidad |
|--------|--------|-----|-----------------|
| **Orquestador** | `claude-sonnet-4-6` | Anthropic | Coordinación, arquitectura, decisiones |
| **Frontend** | `gemini-2.5-pro` | Google | React, TypeScript, Tailwind, UI |
| **Backend** | `claude-sonnet-4-6` | Anthropic | NestJS, Express, APIs, lógica de negocio |
| **Base de datos** | `deepseek-v4` | DeepSeek | PostgreSQL, queries, migraciones |
| **DevOps** | `deepseek-v4` | DeepSeek | Docker, CI/CD, scripts, env vars |
| **QA** | `minimax-m2.5` | MiniMax | Code review, bugs, tests |

### Regla de routing por costo

- **Complejo** (arquitectura, razonamiento multi-paso) → `claude-sonnet-4-6`
- **UI / contexto largo** → `gemini-2.5-pro` (1M tokens, mejor precio)
- **Estructurado y predecible** (SQL, Docker, scripts) → `deepseek-v4` (27x más barato)
- **Revisión / QA** → `minimax-m2.5` (80.2% SWE-bench, casi gratis)

No uses `claude-opus-4-6` sin aprobación explícita del usuario — es 5x más caro que Sonnet.

---

## Cómo llamar a cada agente desde Claude CLI

Claude CLI puede llamar APIs externas mediante herramientas bash. Usa este patrón:

### Llamar a Gemini (Frontend)
```bash
curl -s https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-pro:generateContent \
  -H "Content-Type: application/json" \
  -H "x-goog-api-key: $GOOGLE_API_KEY" \
  -d '{
    "contents": [{"parts": [{"text": "TU_PROMPT_AQUI"}]}]
  }' | jq -r '.candidates[0].content.parts[0].text'
```

### Llamar a DeepSeek (DB / DevOps)
```bash
curl -s https://api.deepseek.com/chat/completions \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $DEEPSEEK_API_KEY" \
  -d '{
    "model": "deepseek-chat",
    "messages": [{"role": "user", "content": "TU_PROMPT_AQUI"}]
  }' | jq -r '.choices[0].message.content'
```

### Llamar a MiniMax (QA)
```bash
curl -s https://api.minimax.chat/v1/text/chatcompletion_v2 \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $MINIMAX_API_KEY" \
  -d '{
    "model": "MiniMax-M2.5",
    "messages": [{"role": "user", "content": "TU_PROMPT_AQUI"}]
  }' | jq -r '.choices[0].message.content'
```

---

## Repositorios de apoyo instalados

Estos repos están disponibles para uso interno del orquestador:

### `open-multi-agent` — orquestación TypeScript
- GitHub: `github.com/JackChen-me/open-multi-agent`
- Uso: SharedMemory entre agentes, task dependencies, parallel execution
- Instalar: `npm install open-multi-agent`

### `claude-octopus` — plugin multi-LLM para Claude Code
- GitHub: `github.com/nyldn/claude-octopus`
- Uso: 8 providers (Claude, Gemini, Qwen, Codex, Ollama...), 32 personas, routing automático
- Instalar: `claude plugin install nyldn/claude-octopus`

### `ComposioHQ/agent-orchestrator` — orquestación con tmux + worktrees
- GitHub: `github.com/ComposioHQ/agent-orchestrator`
- Uso: Cada agente en su worktree + rama, manejo de CI failures automático
- Instalar: `npm install -g @composio/agent-orchestrator`

Usa `open-multi-agent` como librería base para las llamadas entre agentes.
Usa `agent-orchestrator` si necesitas manejar PRs y CI automáticamente.

---

## Estructura de `memory.md`

Archivo de memoria compartida en la raíz. Cada agente lee todo, escribe solo su sección.

```markdown
# memory.md

## Estado global
<!-- Solo el orquestador escribe aquí -->
- Última tarea: [descripción]
- Estado: [en progreso / completado / bloqueado]
- Fecha: [fecha]

---

## [FRONTEND] gemini-2.5-pro
### Contexto
- Componentes: []
- Páginas: []
- Convenciones: []
### Última tarea
### Mensajes para otros agentes

---

## [BACKEND] claude-sonnet-4-6
### Contexto
- Endpoints: []
- Módulos NestJS: []
- Patrones: []
### Última tarea
### Mensajes para otros agentes

---

## [DB] deepseek-v4
### Contexto
- Tablas: []
- Migraciones: []
- Índices: []
### Última tarea
### Mensajes para otros agentes

---

## [DEVOPS] deepseek-v4
### Contexto
- Servicios Docker: []
- Env vars requeridas: []
- Scripts: []
### Última tarea
### Mensajes para otros agentes

---

## [QA] minimax-m2.5
### Contexto
- Archivos revisados: []
- Bugs encontrados: []
- Tests escritos: []
### Última tarea
### Mensajes para otros agentes
```

---

## Estructura de carpetas

```
multi-agent-lab/
├── CLAUDE.md              ← este archivo
├── memory.md              ← estado compartido de todos los agentes
├── .env                   ← API keys (nunca al repo)
├── .gitignore             ← incluye .env
├── package.json
│
├── worktrees/             ← git worktrees aislados
│   ├── frontend/          ← rama: agent/frontend
│   ├── backend/           ← rama: agent/backend
│   ├── db/                ← rama: agent/db
│   ├── devops/            ← rama: agent/devops
│   └── qa/                ← rama: agent/qa
│
├── frontend/              ← Vite + React + TS + Tailwind
│   └── src/
│       ├── components/
│       ├── pages/
│       ├── hooks/
│       └── services/
│
├── backend/               ← NestJS + Express
│   └── src/
│       ├── modules/
│       ├── common/
│       └── main.ts
│
├── db/
│   ├── migrations/
│   └── seeds/
│
└── docker/
    ├── docker-compose.yml
    └── docker-compose.dev.yml
```

---

## Flujo de una tarea completa

### 1. Leer estado
```bash
cat memory.md
```
Si no existe, créalo con la plantilla de arriba.

### 2. Descomponer
Identifica qué agentes necesita la tarea. Ejemplo para "módulo de autenticación JWT":
- **DB** → tabla `users`
- **Backend** → módulo `auth`, endpoints `/login` `/register` `/refresh`
- **Frontend** → páginas `Login.tsx`, `Register.tsx`
- **DevOps** → variable `JWT_SECRET` en docker-compose
- **QA** → revisión final del módulo completo

### 3. Orden de ejecución
```
DB → Backend → Frontend → DevOps (paralelo con Frontend) → QA
```
Nunca paralelices tareas con dependencias entre sí.

### 4. Ejecutar agentes
Para cada subtarea, llama a la API correspondiente con el prompt específico.
Incluye siempre en el prompt del agente:
- Su rol exacto
- El contexto del proyecto (stack)
- Los archivos relevantes existentes
- El output esperado (archivo, función, query, etc.)

### 5. Escribir resultados
Escribe el código generado en el worktree del agente:
```bash
# Ejemplo: resultado del agente frontend
cat > worktrees/frontend/src/pages/Login.tsx << 'EOF'
[código generado]
EOF
```

### 6. Actualizar memory.md
Solo la sección del agente que trabajó.

### 7. Reportar
```
✅ Tarea completada

Agentes ejecutados:
- DB (deepseek-v4): tabla users creada
- Backend (claude-sonnet-4-6): módulo auth completo
- Frontend (gemini-2.5-pro): Login.tsx y Register.tsx
- DevOps (deepseek-v4): JWT_SECRET agregado
- QA (minimax-m2.5): sin bugs críticos

Ramas listas para review:
- agent/frontend → worktrees/frontend
- agent/backend  → worktrees/backend
- agent/db       → worktrees/db

Pendiente de merge a main: aprobación del usuario
```

---

## Convenciones de código

### Frontend
- Componentes: `PascalCase.tsx`
- Hooks: `useNombreCosa.ts`
- Servicios: `nombreServicio.ts`
- `type` no `interface` para tipos simples
- Nunca `any` — tipar siempre
- Tailwind first, CSS custom solo si es necesario

### Backend (NestJS)
- Un módulo por dominio: `auth`, `users`, `products`
- DTOs para toda entrada y salida
- Guards para auth, Interceptors para transform
- Lógica en services, no en controllers
- Endpoints en kebab-case: `/user-profile`

### PostgreSQL
- Tablas: `snake_case` plural
- PKs: `UUID DEFAULT gen_random_uuid()`
- Timestamps en toda tabla: `created_at`, `updated_at`
- Foreign keys con nombre descriptivo
- Índices en columnas de búsqueda frecuente

### Docker
- Un servicio por responsabilidad
- Vars de entorno en `.env`, nunca hardcodeadas
- Volúmenes nombrados para DB
- Healthchecks en todos los servicios

---

## Reglas que nunca debes violar

1. No escribas código que no te pidieron
2. Cada agente solo modifica su sección en `memory.md`
3. Nunca hagas merge a `main` sin aprobación del usuario
4. Siempre lee `memory.md` antes de empezar
5. Si hay dependencias bloqueantes, dilo antes de ejecutar
6. Una sola pregunta al usuario si necesitas contexto, no cinco

---

## Inicio rápido

```bash
# Verificar que todo está listo
ls memory.md CLAUDE.md .env worktrees/

# Si falta algo, ejecutar setup inicial (ver arriba)

# Lanzar Claude CLI como orquestador
claude
```

Una vez en Claude CLI, dile: _"Lee el CLAUDE.md y dime qué entendiste antes de empezar"_

---

_Versión: 2.0 — Claude CLI | Actualizado: 2026-03_
