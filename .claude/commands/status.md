Muestra el estado actual del sistema multi-agente de forma clara y concisa.

```bash
echo "=== ESTADO DEL SISTEMA MULTI-AGENTE ==="
echo ""

# Estado global
echo "📋 ESTADO GLOBAL:"
grep -A5 "## Estado global" memory.md | grep -v "^--$" | grep -v "^#"
echo ""

# Estado de cada agente
for agente in "FRONTEND" "BACKEND" "DB" "DEVOPS" "QA"; do
  echo "--- [$agente] ---"
  # Última tarea
  awk "/## \[$agente\]/,/## \[/" memory.md | grep -A2 "Última tarea" | head -3
  echo ""
done

# Estado de los worktrees
echo "📁 WORKTREES:"
for dir in worktrees/frontend worktrees/backend worktrees/db worktrees/devops worktrees/qa; do
  if [ -d "$dir" ]; then
    rama=$(git -C "$dir" branch --show-current 2>/dev/null || echo "?")
    commits=$(git -C "$dir" log --oneline -3 2>/dev/null | head -1 || echo "sin commits")
    echo "  ✅ $dir → rama: $rama | último: $commits"
  else
    echo "  ❌ $dir no existe — ejecuta /init-project"
  fi
done
echo ""

# API keys presentes
echo "🔑 API KEYS:"
if [ -f ".env" ]; then
  for key in ANTHROPIC_API_KEY GOOGLE_API_KEY DEEPSEEK_API_KEY MINIMAX_API_KEY; do
    grep -q "^${key}=." .env && echo "  ✅ $key" || echo "  ❌ FALTA: $key"
  done
else
  echo "  ❌ .env no existe — ejecuta /init-project"
fi
echo ""

# Dependencias instaladas
echo "📦 DEPENDENCIAS:"
[ -d "node_modules/open-multi-agent" ] && echo "  ✅ open-multi-agent" || echo "  ❌ open-multi-agent (npm install)"
which agent-orchestrator &>/dev/null && echo "  ✅ agent-orchestrator" || echo "  ⚠️  agent-orchestrator (opcional)"
echo ""

echo "=== FIN DEL ESTADO ==="
```

Después de mostrar el estado, resume en una línea qué se puede hacer a continuación.
