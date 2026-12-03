# Coffee Store API

API REST para una tienda de café (grano y molido) con autenticación JWT, roles, catálogo de productos, descuentos y facturación.

## Tecnologías

- Java 17
- Spring Boot 4.1.1 (Web, Security, Validation, Data MongoDB)
- MongoDB
- JWT (jjwt 0.12.6)
- Gradle
- JUnit 5 + Mockito

## Requisitos

- JDK 17
- Una base de datos MongoDB (por ejemplo, un cluster en Atlas)

## Configuración

La app lee dos variables de entorno. No las escribas en el código ni las subas al repositorio.

| Variable | Descripción |
|---|---|
| `MONGODB_URI` | URI de conexión a MongoDB |
| `JWT_SECRET` | Clave para firmar los tokens (mínimo 32 caracteres) |

La base de datos usada es `db_coffee_store` y los tokens expiran a las 24 horas (`src/main/resources/application.properties`).

## Ejecutar

```bash
./gradlew bootRun
```

La API queda en `http://localhost:8080`.

## Tests

```bash
./gradlew test
```

Son tests unitarios con Mockito (sin conexión a base de datos) sobre `ProductService`, `DiscountService` e `InvoiceService`.

## Datos iniciales

Al arrancar, `DataSeederConfig` crea (si no existen):

- **Estados:** `active`, `inactive`, `blocked`, `cancelled`, `expired`
- **Roles:** `admin`, `collab`, `customer`
- **Categorías:** `Café en grano`, `Café molido`

`/auth/signup` crea siempre usuarios con rol `customer`. Para tener un `admin` o `collab`, cambia el `roleId` del usuario directamente en MongoDB.

## Autenticación

1. `POST /auth/signup` para registrarse.
2. `POST /auth/signin` devuelve un token.
3. Envía el token en cada petición: `Authorization: Bearer <token>`.

## Endpoints

| Método | Ruta | Acceso |
|---|---|---|
| POST | `/auth/signup` | Público |
| POST | `/auth/signin` | Público |
| POST | `/products` | admin |
| PUT | `/products/{id}` | admin |
| DELETE | `/products/{id}` | admin (borrado lógico) |
| GET | `/products` | admin |
| GET | `/products/dashboard?search=&page=&size=` | Autenticado |
| GET | `/products/{id}` | Autenticado |
| POST | `/discounts` | admin |
| PUT | `/discounts/{id}` | admin |
| DELETE | `/discounts/{id}` | admin (borrado lógico) |
| GET | `/discounts/dashboard?search=&page=&size=` | Autenticado |
| GET | `/discounts/{id}` | Autenticado |
| POST | `/invoices` | admin, collab |
| PUT | `/invoices/{id}` | admin (cancela la factura) |
| GET | `/invoices/dashboard?page=&size=` | Autenticado |
| GET | `/invoices/{id}` | Autenticado |

## Reglas de negocio

- **Descuentos:** tipo `FIXED` (monto fijo por unidad) o `PERCENTAGE` (porcentaje, por ejemplo `20` para 20%). Un producto puede tener varios descuentos activos y se acumulan.
- **Facturas:**
  - Se crea con `userId` (cliente registrado) o `customerInfo` (cliente sin cuenta), nunca ambos.
  - El precio y los descuentos se calculan en el servidor. El `total` que envía el cliente solo se usa para comparar: si no coincide, se rechaza con `409`.
  - Valida el stock y lo descuenta, todo dentro de una transacción.
  - Cada línea guarda una copia de los datos del producto al momento de la venta.
- **Cancelar factura:** cambia el estado a `cancelled` y guarda quién la canceló, cuándo y por qué (`{"cancelReason": "..."}`). No se borra.
- **Borrado:** productos y descuentos usan borrado lógico (`deletedAt`).

### Ejemplo: crear una factura

```json
{
  "customerInfo": "Juan Pérez - 3001234567",
  "details": [
    { "productId": "<id del producto>", "quantity": 2 }
  ],
  "total": 50000
}
```

## Estructura

```
src/main/java/com/example/coffee_store_api/
├── config/        Seguridad, Mongo, datos iniciales, tareas programadas
├── controllers/   Endpoints REST
├── dto/           Objetos de entrada y salida
├── exceptions/    Excepciones propias y manejador global
├── models/        Documentos de MongoDB
├── repositories/  Acceso a datos
├── scheduled/     Tareas programadas (cron)
├── security/      Filtro JWT
└── services/      Lógica de negocio
```
