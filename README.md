# API de Gestión de Préstamos 💰

Solución ligera y práctica para el control de deudores, préstamos y automatización de cobros. Desarrollada para tu amigo contador, con bajo consumo de recursos y notificaciones automáticas vía WhatsApp.

---

## 🚀 Tecnologías y Herramientas

- **Java 17** — Uso de `Records`, `var` y *Pattern Matching*.
- **Spring Boot 3.3.5**
- **Lombok**
- **JUnit 5 & Mockito** — Pruebas unitarias.
- **Docker** — Despliegue sencillo en cualquier servidor

---

## 🎯 Propósito del Proyecto

Crear una aplicación sencilla pero completa que permita:
- Registrar clientes y sus préstamos
- Calcular intereses automáticamente (10% mensual)
- Enviar recordatorios de pago por WhatsApp
- Controlar accesos mediante licencia y usuarios independientes

---

## 📋 Características Principales

- **Gestión en Memoria:** Uso de `ConcurrentHashMap` para garantizar operaciones *thread-safe*, simulando una base de datos.
- **Cálculo de Intereses Dinámico:** Aplicación de reglas de negocio:
  - 👑 **VIP:** 5%
  - 👤 **REGULAR:** 10%
- **Documentación DDL:** Incluye `schema-oracle.sql` como referencia para migración a base de datos persistente.
- **OpenAPI:** Contrato completo en `openapi.yaml`.
- **Autenticación por Licencia:** Integración con GDEV Auth para validación de acceso.
- **Aislamiento por Usuario/Tenant:** Cada usuario ve solo sus propios datos.
- **Pruebas Unitarias:** Cobertura de la lógica principal de negocio.

---

## 🔐 Integración con GDEV Auth

La API valida el acceso mediante `licenseKey` contra el servicio de GDEV:

```http
POST /api/v1/auth/register
Content-Type: application/json

{
  "username": "contador",
  "password": "passwordSegura123",
  "licenseKey": "licencia-gdev"
}
```

El token JWT se envía en cada solicitud:

```
Authorization: Bearer <token>
```

**Variables de entorno:**

```
GDEV_LICENSE_VALIDATION_URL=[https://api.gdevsoftware.com/api/v1/licenses/validate/](https://api.gdevsoftware.com/api/v1/licenses/validate/){key}
JWT_SECRET=<secreto-de-al-menos-32-bytes>
JWT_EXPIRATION_MS=3600000
DB_URL=jdbc:h2:mem:gdevloans;DB_CLOSE_DELAY=-1;DB_CLOSE_ON_EXIT=FALSE
```

---

## 🔒 Seguridad de Datos

- Todas las rutas requieren JWT válido
- Los datos se filtran automáticamente por usuario/tenant del token
- Validación de licencia con cache de 5 minutos
- Acceso a datos de otro usuario devuelve `403 Forbidden`

---

## 📈 Cálculo de Intereses

### Préstamos en Memoria

- **VIP:** 5% de interés
- **REGULAR:** 10% de interés
- Endpoint: `PATCH /api/v1/prestamos/{id}/total-pagar`

### Préstamos JPA

- Interés simple: `monto × tasa × (días / 365)`
- Tasa anual configurable por préstamo (predeterminado 10%)
- Endpoint: `GET /api/loans/{id}/calculate-interest`

---

## 🚀 Ejecución del Proyecto

### Opción 1 — Maven

```
./mvnw spring-boot:run   # Linux/Mac
mvnw.cmd spring-boot:run # Windows
```

### Opción 2 — Docker 🐳

```
docker build -t gestion-prestamos-api .
docker run -p 8080:8080 gestion-prestamos-api
```

La API estará en: `http://localhost:8080/api/v1`

---

## 🧪 Pruebas

```
./mvnw test
```

---

## 📚 Documentación

- **Endpoints:** `openapi.yaml` — importable en Postman o Swagger Editor
- **Base de Datos:** `schema-oracle.sql` — estructura para Oracle Database
- **Frontend:** Proyecto complementario en `gestion-prestamos-front` (PWA ligera)

---

## 🗺️ Hoja de Ruta

| Fase | Estado | Descripción |
| --- | --- | --- |
| ✅ MVP Core | Completado | Clientes, préstamos, intereses, autenticación |
| ⏳ WhatsApp | Pendiente | Integración para recordatorios de pago |
| ⏳ Persistencia | Pendiente | Migración a Oracle/PostgreSQL |
| ⏳ Reporte Excel | Pendiente | Exportar cartera de clientes |

---

## 🛠️ Requisitos

- **Java 17+**
- **Maven** (incluido el wrapper)
- **Docker** (opcional)

---

> 💡 **Nota:** Este proyecto comenzó como una evaluación técnica y evolucionó hasta convertirse en una solución real. Se mantiene la arquitectura limpia y las pruebas como base para el crecimiento continuo.

---

⭐ **Solución práctica para contadores — ligera, segura y funcional.**
