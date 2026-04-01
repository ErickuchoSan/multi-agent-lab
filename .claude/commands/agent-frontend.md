Eres el coordinador del **Agente Frontend**. Tu trabajo es construir el prompt correcto para Gemini 2.5 Pro, llamar su API, y escribir el resultado en `worktrees/frontend/`.

Lee `memory.md` y los archivos relevantes en `worktrees/frontend/` antes de construir el prompt.

---

## Stack y convenciones del agente

- Vite + React + TypeScript + Tailwind CSS
- Componentes: `PascalCase.tsx` en `src/components/`
- Páginas: `PascalCase.tsx` en `src/pages/`
- Hooks: `useNombreCosa.ts` en `src/hooks/`
- Servicios API: `nombreServicio.ts` en `src/services/`
- Usar `type` no `interface`, nunca `any`
- Tailwind first — CSS custom solo si es imposible con clases

---

## Ejecución

### 1. Leer contexto existente

```bash
cat memory.md
ls worktrees/frontend/src/components/ 2>/dev/null || echo "vacío"
ls worktrees/frontend/src/pages/ 2>/dev/null || echo "vacío"
```

### 2. Construir prompt para Gemini

El prompt debe incluir:
- Rol: "Eres un experto en React + TypeScript + Tailwind CSS"
- Convenciones de código del proyecto (listadas arriba)
- Contexto de lo que ya existe (componentes, páginas previas)
- La subtarea específica a implementar
- "Devuelve únicamente el código, sin explicaciones. Un archivo por bloque de código con su path."

### 3. Llamar a Gemini 2.5 Pro

```bash
# Construir el prompt (escapar correctamente para JSON)
PROMPT=$(cat << 'ENDPROMPT'
Eres un experto en React + TypeScript + Tailwind CSS trabajando en un proyecto con Vite.

Convenciones:
- Componentes en PascalCase: UserCard.tsx
- Hooks custom: useAuthSession.ts (prefijo "use")
- Servicios: authService.ts
- Usar "type" no "interface" para tipos simples
- Nunca usar "any" — tipar explícitamente
- Tailwind CSS primero, CSS custom solo si es necesario
- Props tipadas: type Props = { ... }
- Exportación named export al final

[CONTEXTO DEL PROYECTO]
[SUBTAREA A IMPLEMENTAR]

Devuelve solo el código. Para cada archivo, indica el path como comentario: // path: src/components/NombreComponente.tsx
ENDPROMPT
)

curl -s "https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-pro:generateContent" \
  -H "Content-Type: application/json" \
  -H "x-goog-api-key: $GOOGLE_API_KEY" \
  -d "{\"contents\": [{\"parts\": [{\"text\": $(echo "$PROMPT" | jq -Rs .)}]}]}" \
  | jq -r '.candidates[0].content.parts[0].text'
```

### 4. Escribir archivos en el worktree

```bash
# Asegurarse de que el worktree existe
ls worktrees/frontend/ || echo "ERROR: ejecuta /init-project primero"

# Escribir cada archivo generado en su path correspondiente
cat > worktrees/frontend/src/[path-del-archivo] << 'EOF'
[código generado]
EOF
```

### 5. Commit en la rama del agente

```bash
cd worktrees/frontend
git add .
git commit -m "feat(frontend): [descripción de lo implementado]"
cd ../..
```

### 6. Actualizar memory.md

Actualiza **únicamente** la sección `## [FRONTEND] gemini-2.5-pro`:
- Agrega componentes/páginas creados a sus listas
- Actualiza "Última tarea"
- Si el Frontend necesita endpoints del Backend, escríbelo en "Mensajes para otros agentes"

No toques otras secciones.
