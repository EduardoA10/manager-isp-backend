# ISP Manager — Backend API

API REST para la gestión integral de un Proveedor de Servicios de Internet (ISP), desarrollada con **NestJS**, **TypeScript**, **Prisma 7** y **PostgreSQL**. Permite administrar planes de internet, clientes, tickets de soporte técnico y usuarios del sistema con autenticación basada en **JWT** y contraseñas cifradas con **bcrypt**.

---

## Tecnologías principales

- **Framework:** NestJS + TypeScript
- **Base de datos:** PostgreSQL
- **ORM y Migraciones:** Prisma 7 (`@prisma/client`, `@prisma/adapter-pg`, `pg`)
- **Autenticación y Seguridad:** `@nestjs/jwt`, `bcrypt`
- **Validación:** `class-validator`, `class-transformer` (`ValidationPipe` global y `ParseIntPipe`)
- **Configuración:** `@nestjs/config` (variables de entorno en `.env`)

---

## Arquitectura del proyecto

```text
manager-isp-backend/
├── database/
│   ├── 01_init_schema_parte1.sql
│   └── 02_init_schema_parte2.sql
├── prisma/
│   ├── schema.prisma
│   └── migrations/
│       ├── 20261116214340_init/
│       ├── 20261116214430_add_plan_description/
│       └── 20261119012403_add_customer_phone/
├── prisma7.config.ts
└── src/
    ├── main.ts
    └── modules/
        ├── app/          # Módulo raíz y configuración global
        ├── prisma/       # PrismaModule (@Global), PrismaService y prisma-error.util.ts
        ├── auth/         # Registro, login con JWT y password.util.ts (bcrypt)
        ├── users/        # Consulta, actualización y baja de usuarios del sistema
        ├── plans/        # CRUD de planes de internet
        ├── customers/    # CRUD de clientes asociados a un plan
        └── tickets/      # CRUD de tickets de soporte asociados a clientes y técnicos
```

---

## Modelo de datos (PostgreSQL + Prisma)

- **User (`users`):** Usuarios internos del sistema (administradores / técnicos). Email único y contraseña almacenada como hash de `bcrypt`.
- **Plan (`plans`):** Planes de servicio con velocidades de bajada/subida, precio y descripción opcional.
- **Customer (`customers`):** Clientes del ISP con DNI e IP únicos, estado, teléfono opcional y relación obligatoria con `Plan` (`plan_id`).
- **Ticket (`tickets`):** Reclamos o incidencias asociadas a un `Customer` (`customer_id`) y opcionalmente a un técnico (`assigned_user_id`).

---

## Configuración e instalación

### 1. Clonar el repositorio e instalar dependencias

```bash
git clone <url-del-repositorio>
cd manager-isp-backend
npm install
```

### 2. Configurar variables de entorno

Crear un archivo `.env` en la raíz del proyecto con la siguiente estructura:

```env
PORT=3000
DATABASE_URL="postgresql://USUARIO:PASSWORD@localhost:5432/isp_manager_db?schema=public"
JWT_SECRET="clave_secreta_para_firmar_jwt"
```

### 3. Ejecutar migraciones y generar Prisma Client

```bash
npx prisma migrate dev --config prisma7.config.ts
npx prisma generate --config prisma7.config.ts
```

### 4. Levantar el servidor en modo desarrollo

```bash
npm run start:dev
```

*(Opcional)* Para visualizar y editar los registros de PostgreSQL desde el navegador:

```bash
npx prisma studio --config prisma7.config.ts
```

---

## Endpoints de la API

### Auth (`/auth`)
| Método | Ruta | Descripción |
| :--- | :--- | :--- |
| `POST` | `/auth/register` | Registra un nuevo usuario (email normalizado, validación de duplicados `409` y hash con `bcrypt`). |
| `POST` | `/auth/login` | Valida credenciales (`401` si son incorrectas) y devuelve `access_token` (JWT) + datos seguros del usuario (`200 OK`). |

### Users (`/users`)
> El alta de usuarios está centralizada en `POST /auth/register` para garantizar el cifrado de contraseñas y evitar rutas duplicadas. Ningún endpoint expone el campo `password`.

| Método | Ruta | Descripción |
| :--- | :--- | :--- |
| `GET` | `/users` | Lista todos los usuarios sin el campo `password`. |
| `GET` | `/users/:id` | Obtiene un usuario por ID (`400` si el ID no es numérico, `404` si no existe). |
| `PATCH` | `/users/:id` | Actualiza datos del usuario (si se modifica `password`, se vuelve a hashear con `bcrypt`). |
| `DELETE` | `/users/:id` | Elimina un usuario existente. |

### Plans (`/plans`)
| Método | Ruta | Descripción |
| :--- | :--- | :--- |
| `GET` | `/plans` | Lista todos los planes disponibles. |
| `GET` | `/plans/:id` | Obtiene un plan por ID. |
| `POST` | `/plans` | Crea un nuevo plan. |
| `PATCH` | `/plans/:id` | Actualiza parcialmente un plan. |
| `DELETE` | `/plans/:id` | Elimina un plan. |

### Customers (`/customers`)
| Método | Ruta | Descripción |
| :--- | :--- | :--- |
| `GET` | `/customers` | Lista todos los clientes incluyendo su plan asignado. |
| `GET` | `/customers/:id` | Obtiene un cliente por ID incluyendo su plan y tickets. |
| `POST` | `/customers` | Crea un cliente validando la existencia de `plan_id`. |
| `PATCH` | `/customers/:id` | Actualiza los datos de un cliente. |
| `DELETE` | `/customers/:id` | Elimina un cliente. |

### Tickets (`/tickets`)
| Método | Ruta | Descripción |
| :--- | :--- | :--- |
| `GET` | `/tickets` | Lista todos los tickets con su cliente y técnico asignado (sin exponer `password`). |
| `GET` | `/tickets/:id` | Obtiene un ticket por ID con sus relaciones. |
| `POST` | `/tickets` | Crea un ticket validando `customer_id` y, si corresponde, `assigned_user_id`. |
| `PATCH` | `/tickets/:id` | Actualiza un ticket. |
| `DELETE` | `/tickets/:id` | Elimina un ticket. |

---

## Pruebas

Todos los endpoints (casos exitosos y validaciones de error `400`, `401`, `404` y `409`) fueron verificados mediante colección de **Postman** contra PostgreSQL local.