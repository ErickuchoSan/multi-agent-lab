Inicializa el proyecto multi-agente desde cero. Ejecuta cada paso en orden y reporta el resultado.

---

## PASO 1 — Verificar estado actual

```bash
echo "=== Verificando estado del proyecto ==="
ls -la
git status 2>/dev/null || echo "No es repositorio git aún"
node --version 2>/dev/null || echo "ADVERTENCIA: Node.js no encontrado"
jq --version 2>/dev/null || echo "ADVERTENCIA: jq no encontrado (necesario para parsear APIs)"
```

---

## PASO 2 — Inicializar repositorio git

```bash
# Solo si no existe ya
if [ ! -d ".git" ]; then
  git init
  echo ".env" > .gitignore
  echo "node_modules/" >> .gitignore
  echo "dist/" >> .gitignore
  echo "worktrees/" >> .gitignore
  git add .gitignore CLAUDE.md memory.md
  git commit -m "init: proyecto multi-agent-lab"
  echo "✅ Repositorio git inicializado"
else
  echo "ℹ️  Repositorio git ya existe"
fi
```

---

## PASO 3 — Crear worktrees aislados por agente

```bash
mkdir -p worktrees

for agente in frontend backend db devops qa; do
  if [ ! -d "worktrees/$agente" ]; then
    git worktree add "worktrees/$agente" -b "agent/$agente"
    echo "✅ Worktree creado: worktrees/$agente (rama: agent/$agente)"
  else
    echo "ℹ️  Worktree ya existe: worktrees/$agente"
  fi
done
```

---

## PASO 4 — Crear estructura de carpetas del proyecto

```bash
# Frontend
mkdir -p frontend/src/{components,pages,hooks,services}
touch frontend/src/components/.gitkeep
touch frontend/src/pages/.gitkeep
touch frontend/src/hooks/.gitkeep
touch frontend/src/services/.gitkeep

# Backend
mkdir -p backend/src/{modules,common/{guards,interceptors,decorators}}
touch backend/src/modules/.gitkeep

# DB
mkdir -p db/{migrations,seeds}
touch db/migrations/.gitkeep
touch db/seeds/.gitkeep

# Docker
mkdir -p docker

echo "✅ Estructura de carpetas creada"
```

---

## PASO 5 — Crear package.json raíz

```bash
cat > package.json << 'EOF'
{
  "name": "multi-agent-lab",
  "version": "1.0.0",
  "description": "Sistema de desarrollo multi-agente",
  "private": true,
  "scripts": {
    "dev": "docker compose -f docker/docker-compose.dev.yml up",
    "up": "docker compose -f docker/docker-compose.yml up -d",
    "down": "docker compose -f docker/docker-compose.yml down"
  },
  "dependencies": {
    "open-multi-agent": "latest"
  }
}
EOF
```

---

## PASO 6 — Instalar dependencias

```bash
echo "=== Instalando open-multi-agent ==="
npm install open-multi-agent
echo "✅ open-multi-agent instalado"

echo "=== Instalando agent-orchestrator (global) ==="
npm install -g @composio/agent-orchestrator 2>/dev/null && \
  echo "✅ agent-orchestrator instalado" || \
  echo "⚠️  agent-orchestrator: instalar manualmente con: npm install -g @composio/agent-orchestrator"

echo "=== Instalando plugin claude-octopus ==="
claude plugin install nyldn/claude-octopus 2>/dev/null && \
  echo "✅ claude-octopus instalado" || \
  echo "⚠️  claude-octopus: instalar manualmente con: claude plugin install nyldn/claude-octopus"
```

---

## PASO 7 — Crear .env.example

```bash
cat > .env.example << 'EOF'
# === API Keys de los agentes ===
ANTHROPIC_API_KEY=sk-ant-api03-...
GOOGLE_API_KEY=AIza...
DEEPSEEK_API_KEY=sk-...
MINIMAX_API_KEY=...

# === Base de datos ===
DB_NAME=appdb
DB_USER=appuser
DB_PASSWORD=change_me_in_production

# === Backend ===
BACKEND_PORT=3000
JWT_SECRET=change_me_in_production
NODE_ENV=development

# === Frontend ===
FRONTEND_PORT=5173
VITE_API_URL=http://localhost:3000

# === Docker ===
COMPOSE_PROJECT_NAME=multiagent
EOF

echo "✅ .env.example creado"
```

---

## PASO 8 — Verificar que .env existe con las API keys

```bash
if [ ! -f ".env" ]; then
  echo ""
  echo "⚠️  IMPORTANTE: Debes crear el archivo .env con tus API keys."
  echo "Usa .env.example como plantilla:"
  echo ""
  echo "  cp .env.example .env"
  echo "  # Luego edita .env con tus keys reales"
  echo ""
  echo "Keys necesarias:"
  echo "  ANTHROPIC_API_KEY  → https://console.anthropic.com"
  echo "  GOOGLE_API_KEY     → https://aistudio.google.com"
  echo "  DEEPSEEK_API_KEY   → https://platform.deepseek.com"
  echo "  MINIMAX_API_KEY    → https://www.minimax.chat"
else
  echo "✅ .env ya existe"
  # Verificar que tiene las keys necesarias
  for key in ANTHROPIC_API_KEY GOOGLE_API_KEY DEEPSEEK_API_KEY MINIMAX_API_KEY; do
    grep -q "^${key}=" .env && echo "  ✅ $key" || echo "  ⚠️  FALTA: $key"
  done
fi
```

---

## PASO 9 — Actualizar memory.md

Actualiza la sección `## Estado global` de `memory.md`:
- Última tarea: Inicialización del proyecto
- Estado: listo para primera tarea
- Repositorio inicializado: Sí
- Worktrees creados: Sí
- Fecha: [hoy]

---

## PASO 10 — Reporte final

```
✅ Proyecto inicializado

Git:
  - Repositorio: ✅
  - Ramas de agentes: agent/frontend, agent/backend, agent/db, agent/devops, agent/qa
  - Worktrees: worktrees/[agente]/

Dependencias:
  - open-multi-agent: ✅
  - @composio/agent-orchestrator: [estado]
  - claude-octopus plugin: [estado]

Estructura creada:
  - frontend/src/ (components, pages, hooks, services)
  - backend/src/ (modules, common)
  - db/ (migrations, seeds)
  - docker/

Próximo paso:
  Crea tu .env con las API keys y luego usa /orchestrate para comenzar.
```
