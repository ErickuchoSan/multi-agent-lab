Ejecuta la subtarea de **Backend** usando Claude Sonnet 4.6 directamente (eres el agente backend). Escribe el resultado en `worktrees/backend/`.

Lee `memory.md` y los archivos relevantes en `worktrees/backend/` antes de implementar.

---

## Tu stack y convenciones

- NestJS + Express + TypeScript
- Estructura: `src/modules/[dominio]/` con `.module.ts`, `.controller.ts`, `.service.ts`, `dto/`
- Un módulo por dominio: `auth`, `users`, `products`, `orders`
- DTOs con class-validator para toda entrada/salida
- Guards para autenticación
- Interceptors para transformación de respuesta
- Lógica en services, NO en controllers
- Endpoints en kebab-case: `/user-profile`
- Variables de entorno via `ConfigService`, nunca `process.env` directo
- Errores con `HttpException` o sus subclases

---

## Ejecución

### 1. Leer contexto

```bash
cat memory.md
ls worktrees/backend/src/modules/ 2>/dev/null || echo "vacío"
```

Revisa también los mensajes del agente DB en memory.md — puede haber esquemas de tablas que necesitas conocer.

### 2. Implementar la subtarea

Implementa directamente (eres Claude Sonnet 4.6, el agente backend). Crea los archivos necesarios:

```bash
# Crear estructura del módulo
mkdir -p worktrees/backend/src/modules/[dominio]/dto

# Escribir cada archivo
cat > worktrees/backend/src/modules/[dominio]/[dominio].module.ts << 'EOF'
import { Module } from '@nestjs/common'
import { [Dominio]Controller } from './[dominio].controller'
import { [Dominio]Service } from './[dominio].service'

@Module({
  controllers: [[Dominio]Controller],
  providers: [[Dominio]Service],
  exports: [[Dominio]Service],
})
export class [Dominio]Module {}
EOF
```

### 3. Patrones de referencia

**Controller:**
```typescript
import { Controller, Get, Post, Body, Param, UseGuards } from '@nestjs/common'
import { [Dominio]Service } from './[dominio].service'
import { Create[Dominio]Dto } from './dto/create-[dominio].dto'

@Controller('[dominio]s')
export class [Dominio]Controller {
  constructor(private readonly [dominio]Service: [Dominio]Service) {}

  @Get()
  findAll() {
    return this.[dominio]Service.findAll()
  }

  @Post()
  create(@Body() dto: Create[Dominio]Dto) {
    return this.[dominio]Service.create(dto)
  }
}
```

**DTO con validación:**
```typescript
import { IsEmail, IsString, MinLength, IsOptional } from 'class-validator'

export class Create[Dominio]Dto {
  @IsEmail()
  email: string

  @IsString()
  @MinLength(8)
  password: string

  @IsString()
  @IsOptional()
  name?: string
}
```

### 4. Commit en la rama del agente

```bash
cd worktrees/backend
git add .
git commit -m "feat(backend): [descripción de lo implementado]"
cd ../..
```

### 5. Actualizar memory.md

Actualiza **únicamente** la sección `## [BACKEND] claude-sonnet-4-6`:
- Agrega endpoints y módulos creados
- Registra variables de entorno requeridas
- Actualiza "Última tarea"
- Si necesitas algo del DB o Frontend, escríbelo en "Mensajes para otros agentes"

No toques otras secciones.
