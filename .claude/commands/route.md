Analiza la tarea indicada en el argumento y determina qué agentes necesita, en qué orden, y si pueden ejecutarse en paralelo. NO ejecutes nada — solo planifica.

---

## Análisis de routing

Lee `memory.md` para entender el contexto actual. Luego analiza la tarea:

### Tabla de routing

| Si la tarea involucra... | Agente | Modelo | Costo relativo |
|--------------------------|--------|--------|----------------|
| React, TypeScript, Tailwind, componentes UI, páginas, rutas, formularios | FRONTEND | gemini-2.5-pro | ~$0.07/M tokens |
| NestJS, Express, endpoints REST, lógica de negocio, Guards, DTOs | BACKEND | claude-sonnet-4-6 | ~$3/M tokens |
| PostgreSQL, tablas, SQL, migraciones, seeds, índices | DB | deepseek-chat | ~$0.27/M tokens |
| Docker, docker-compose, CI/CD, variables de entorno, scripts, Dockerfile | DEVOPS | deepseek-chat | ~$0.27/M tokens |
| Code review, detección de bugs, tests, revisión de código | QA | MiniMax-M2.5 | ~$0/M tokens |

### Reglas de dependencia (orden secuencial obligatorio)

```
DB → BACKEND → FRONTEND
                └── DEVOPS (puede ir en paralelo con FRONTEND)
                               └── QA (siempre al final)
```

**Nunca paralelices** si una tarea depende del output de otra.

---

## Output esperado

Presenta el plan en este formato:

```
📋 PLAN DE EJECUCIÓN

Tarea: [tarea recibida]

Agentes necesarios:
✅ DB (deepseek-chat) — [qué hará exactamente]
✅ BACKEND (claude-sonnet-4-6) — [qué hará exactamente]
✅ FRONTEND (gemini-2.5-pro) — [qué hará exactamente]
✅ DEVOPS (deepseek-chat) — [qué hará exactamente]
✅ QA (MiniMax-M2.5) — [qué revisará]

Orden de ejecución:
1. DB [bloqueante para Backend]
2. BACKEND [bloqueante para Frontend]
3. FRONTEND + DEVOPS [en paralelo]
4. QA [al final]

Dependencias identificadas:
- Backend necesita el esquema de DB para las entidades TypeORM
- Frontend necesita los endpoints del Backend
- DevOps necesita las env vars que Backend definió

Estimación de costo: ~[estimado según modelos usados]

¿Procedo con /orchestrate? [sí/no]
```

Si hay dependencias circulares o bloqueantes, adviértelas explícitamente.
