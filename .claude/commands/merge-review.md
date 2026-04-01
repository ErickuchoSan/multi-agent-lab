Revisa los diffs de todos los worktrees y prepara el merge a main. Requiere aprobación explícita del usuario antes de hacer cualquier merge.

---

## PASO 1 — Ver estado de cada worktree

```bash
echo "=== DIFFS POR AGENTE ==="

for agente in frontend backend db devops qa; do
  echo ""
  echo "--- [$agente] (rama: agent/$agente) ---"
  if [ -d "worktrees/$agente" ]; then
    # Commits pendientes de merge
    git log main..agent/$agente --oneline 2>/dev/null || \
    git -C "worktrees/$agente" log --oneline -5
    echo ""
    # Archivos modificados
    git diff main...agent/$agente --name-only 2>/dev/null || \
    git -C "worktrees/$agente" diff --name-only HEAD~1 HEAD
  else
    echo "  Worktree no existe"
  fi
done
```

---

## PASO 2 — Mostrar diff completo si se solicita

```bash
# Para ver el diff completo de un agente específico:
git diff main...agent/[agente] 2>/dev/null
```

---

## PASO 3 — Verificar que QA aprobó

Revisa en `memory.md` la sección de QA:
```bash
grep -A15 "\[QA\]" memory.md
```

Si QA tiene bugs 🔴 ALTA pendientes, **no proceder con el merge** hasta que estén resueltos. Reportar al usuario.

---

## PASO 4 — Solicitar aprobación EXPLÍCITA

Presenta al usuario:

```
📋 RESUMEN PARA MERGE

Ramas con cambios pendientes:
- agent/frontend: [N commits] → [archivos modificados]
- agent/backend: [N commits] → [archivos modificados]
- agent/db: [N commits] → [archivos modificados]
- agent/devops: [N commits] → [archivos modificados]
- agent/qa: [N commits] → [archivos modificados]

Estado QA: [✅ Sin bugs críticos | ❌ Bugs pendientes]

Para aprobar el merge escribe: "APROBAR MERGE"
Para cancelar escribe: "CANCELAR"
```

**NUNCA hacer merge sin que el usuario escriba "APROBAR MERGE" explícitamente.**

---

## PASO 5 — Ejecutar merge (solo tras aprobación)

```bash
# Solo si el usuario aprobó explícitamente

git checkout main

for agente in db backend frontend devops qa; do
  echo "Mergeando agent/$agente..."
  git merge agent/$agente --no-ff -m "merge(agent/$agente): [descripción de la tarea]"
  echo "✅ agent/$agente mergeado"
done
```

---

## PASO 6 — Reporte post-merge

```
✅ Merge completado

Ramas mergeadas a main:
- agent/frontend ✅
- agent/backend ✅
- agent/db ✅
- agent/devops ✅
- agent/qa ✅

Commits en main: [git log --oneline -10]

Próximo paso: git push origin main (requiere tu confirmación)
```
