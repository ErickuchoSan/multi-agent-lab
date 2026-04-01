Actualiza la sección de un agente específico en `memory.md`.

El argumento debe ser: `[agente] [campo] [valor]`
- agente: frontend | backend | db | devops | qa | global
- campo: contexto | ultima-tarea | mensajes
- valor: el texto a agregar/actualizar

Si no se pasan argumentos, muestra el contenido actual de memory.md y pregunta qué actualizar.

---

## Procedimiento

### 1. Leer memory.md actual

```bash
cat memory.md
```

### 2. Identificar la sección a modificar

Según el agente indicado:
- `frontend` → sección `## [FRONTEND] gemini-2.5-pro`
- `backend` → sección `## [BACKEND] claude-sonnet-4-6`
- `db` → sección `## [DB] deepseek-chat`
- `devops` → sección `## [DEVOPS] deepseek-chat`
- `qa` → sección `## [QA] MiniMax-M2.5`
- `global` → sección `## Estado global`

### 3. Aplicar la actualización

Usa el Edit tool para modificar **únicamente** la sección indicada.

**Reglas críticas:**
- Solo modifica la sección del agente especificado
- Nunca borres información anterior — agrega a las listas existentes
- Actualiza "Última tarea" con la descripción de lo que se hizo
- Si agregas a una lista, usa el formato: `- [nuevo item]`
- Actualiza la fecha en "Estado global" cuando modifiques esa sección

### 4. Confirmar el cambio

```bash
# Mostrar la sección actualizada
grep -A20 "\[$AGENTE\]" memory.md
```

Confirma al usuario que memory.md fue actualizado correctamente.
