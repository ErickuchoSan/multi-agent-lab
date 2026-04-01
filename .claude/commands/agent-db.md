Eres el coordinador del **Agente DB**. Tu trabajo es construir el prompt correcto para DeepSeek, llamar su API, y escribir los archivos SQL en `worktrees/db/`.

Lee `memory.md` y los archivos existentes en `worktrees/db/` antes de construir el prompt.

---

## Convenciones del agente DB

- PostgreSQL — tablas en `snake_case` plural
- PKs: `id UUID DEFAULT gen_random_uuid() PRIMARY KEY`
- Timestamps en TODA tabla: `created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()`, `updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW()`
- Foreign keys con nombre descriptivo: `CONSTRAINT fk_orders_user_id FOREIGN KEY...`
- Índices en columnas de búsqueda frecuente
- Migraciones con timestamp en nombre: `YYYYMMDDHHMMSS_descripcion.sql`
- Transacciones con `BEGIN; ... COMMIT;`
- Trigger para `updated_at` automático

---

## Ejecución

### 1. Leer contexto

```bash
cat memory.md
ls worktrees/db/db/migrations/ 2>/dev/null || echo "sin migraciones aún"
```

### 2. Construir prompt para DeepSeek

```bash
PROMPT=$(cat << 'ENDPROMPT'
Eres un experto en PostgreSQL diseñando esquemas para producción.

Convenciones obligatorias:
- Tablas en snake_case plural: user_sessions, product_categories
- PKs: id UUID DEFAULT gen_random_uuid() PRIMARY KEY
- Timestamps en toda tabla: created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(), updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
- Foreign keys con CONSTRAINT nombrado: CONSTRAINT fk_[tabla]_[columna] FOREIGN KEY (col) REFERENCES tabla(id) ON DELETE CASCADE
- Índices en columnas de búsqueda frecuente: CREATE INDEX idx_[tabla]_[columna] ON [tabla]([columna]);
- Envolver todo en BEGIN; ... COMMIT;
- Incluir trigger para updated_at automático

[CONTEXTO: tablas ya existentes desde memory.md]
[SUBTAREA: tablas/migraciones a crear]

Devuelve únicamente el SQL. Indica el nombre del archivo al inicio como comentario: -- file: db/migrations/20260331_nombre.sql
ENDPROMPT
)

curl -s "https://api.deepseek.com/chat/completions" \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $DEEPSEEK_API_KEY" \
  -d "{\"model\": \"deepseek-chat\", \"messages\": [{\"role\": \"user\", \"content\": $(echo "$PROMPT" | jq -Rs .)}]}" \
  | jq -r '.choices[0].message.content'
```

### 3. Escribir archivos SQL en el worktree

```bash
mkdir -p worktrees/db/db/migrations worktrees/db/db/seeds

# Escribir migración generada
cat > "worktrees/db/db/migrations/$(date +%Y%m%d%H%M%S)_[descripcion].sql" << 'EOF'
[SQL generado por deepseek]
EOF
```

### 4. Commit en la rama del agente

```bash
cd worktrees/db
git add .
git commit -m "feat(db): [descripción de las tablas creadas]"
cd ../..
```

### 5. Actualizar memory.md

Actualiza **únicamente** la sección `## [DB] deepseek-chat`:
- Agrega tablas creadas a la lista
- Agrega migraciones a la lista (con su timestamp)
- Registra índices definidos
- Si el Backend necesita conocer el esquema exacto, escríbelo en "Mensajes para otros agentes"

No toques otras secciones.
