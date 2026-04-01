Lee `memory.md` completo. Luego ejecuta la tarea indicada en el argumento (o pregúntala si no se pasó).

---

## PASO 1 — Leer estado

```bash
cat memory.md
```

Identifica: qué se hizo antes, mensajes pendientes entre agentes, dependencias sin resolver.

---

## PASO 2 — Descomponer y anunciar

Di: _"Descomponiendo en subtareas paralelas..."_

Determina qué agentes necesita la tarea usando esta tabla:

| Trabajo | Agente | Modelo |
|---------|--------|--------|
| React, TypeScript, Tailwind, UI, páginas | FRONTEND | gemini-2.5-pro |
| NestJS, Express, APIs, lógica, Guards | BACKEND | claude-sonnet-4-6 |
| PostgreSQL, SQL, migraciones, índices | DB | deepseek-chat |
| Docker, docker-compose, CI/CD, env vars | DEVOPS | deepseek-chat |
| Code review, bugs, tests | QA | MiniMax-M2.5 |

**Orden obligatorio:** DB → Backend → Frontend + DevOps (paralelo) → QA

Lista cada subtarea con su agente antes de ejecutar.

---

## PASO 3 — Ejecutar agentes con sus APIs

Para cada subtarea, construye el prompt especializado del agente e invoca la API correcta.

El prompt de cada agente debe incluir:
- Su rol exacto y tecnologías
- El contexto del proyecto (stack, convenciones)
- Los archivos existentes relevantes (léelos antes con Read)
- La subtarea específica a ejecutar
- Instrucción de que el output sea solo el código, sin explicaciones innecesarias

### Llamar a Gemini (Frontend)
```bash
PROMPT="[prompt del agente frontend]"
curl -s "https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-pro:generateContent" \
  -H "Content-Type: application/json" \
  -H "x-goog-api-key: $GOOGLE_API_KEY" \
  -d "{\"contents\": [{\"parts\": [{\"text\": \"$PROMPT\"}]}]}" \
  | jq -r '.candidates[0].content.parts[0].text'
```

### Llamar a DeepSeek (DB / DevOps)
```bash
PROMPT="[prompt del agente db o devops]"
curl -s "https://api.deepseek.com/chat/completions" \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $DEEPSEEK_API_KEY" \
  -d "{\"model\": \"deepseek-chat\", \"messages\": [{\"role\": \"user\", \"content\": \"$PROMPT\"}]}" \
  | jq -r '.choices[0].message.content'
```

### Llamar a MiniMax (QA)
```bash
PROMPT="[prompt del agente QA]"
curl -s "https://api.minimax.chat/v1/text/chatcompletion_v2" \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $MINIMAX_API_KEY" \
  -d "{\"model\": \"MiniMax-M2.5\", \"messages\": [{\"role\": \"user\", \"content\": \"$PROMPT\"}]}" \
  | jq -r '.choices[0].message.content'
```

---

## PASO 4 — Escribir resultados en worktrees

El output de cada agente se escribe en su worktree aislado:

```bash
# Ejemplo: guardar archivo generado por el agente frontend
cat > worktrees/frontend/src/pages/Login.tsx << 'EOF'
[código generado por gemini]
EOF

# Ejemplo: guardar migración generada por el agente DB
cat > worktrees/db/db/migrations/20260331_create_users.sql << 'EOF'
[SQL generado por deepseek]
EOF
```

---

## PASO 5 — Actualizar memory.md

Actualiza solo la sección global y la sección del agente que trabajó. Nunca toques secciones de otros agentes.

```bash
# Verificar que los worktrees tienen los cambios
ls -la worktrees/frontend/src/
ls -la worktrees/backend/src/
```

---

## PASO 6 — Reporte final

```
✅ Tarea completada

Agentes ejecutados:
- DB (deepseek-chat): [qué hizo]
- Backend (claude-sonnet-4-6): [qué hizo]
- Frontend (gemini-2.5-pro): [qué hizo]
- DevOps (deepseek-chat): [qué hizo]
- QA (MiniMax-M2.5): [qué hizo]

Ramas listas para review:
- agent/frontend → worktrees/frontend/
- agent/backend  → worktrees/backend/
- agent/db       → worktrees/db/

Pendiente de merge a main: aprobación del usuario
```
