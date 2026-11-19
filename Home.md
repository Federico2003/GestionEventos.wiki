# PLANORA: Plataforma Integral de Gestión Operativa, Gastronómica y Financiera para Organizadores de Eventos

**Asignatura:** Infraestructura para el Desarrollo Continuo (9º Semestre)  
**Tipo de Documento:** Propuesta y Especificación Técnica de Proyecto Final  
**Nombre del Sistema:** **PLANORA**  
**Repositorio:** [Federico2003/GestionEventos](https://github.com/Federico2003/GestionEventos)  
**Project Board:** [PLANORA - Project Board](https://github.com/users/Federico2003/projects/3/views/1)

---

# 1. Título del Proyecto

### **PLANORA: Plataforma Integral de Gestión Operativa, Gastronómica y Financiera para Organizadores Profesionales de Eventos**

#### Justificación del Nombre:
El nombre **PLANORA** nace de la convergencia conceptual entre *Planning* (planificación metódica, orden y logística rigurosa) y *Aura* (la atmósfera, esencia y distinción única que caracteriza a cada celebración). 

Es una marca corta (3 sílabas), fonéticamente armónica, memorable y de alcance internacional. A diferencia de nombres excesivamente nupciales o informales, PLANORA proyecta una identidad neutra y profesional aplicable con la misma solidez a bodas, fiestas de XV años, galas de graduación, aniversarios y congresos corporativos.

> **Lema Oficial:** *"PLANORA: Tu centro de control operativo para eventos extraordinarios."*

---

# 2. Descripción del Proyecto

**PLANORA** es una solución de software web desarrollada bajo el modelo *Software as a Service* (SaaS) orientada al segmento B2B, diseñada para convertirse en el **centro de control operativo, logístico y financiero** de personas y agencias dedicadas profesionalmente a la organización de eventos (tales como *wedding planners*, coordinadores sociales y organizadores de eventos corporativos).

El sistema responde a una necesidad crítica de la industria: los coordinadores de eventos administran celebraciones de alto impacto emocional y económico donde un solo error en el conteo de comensales, una mesa sobrepasada en su capacidad física, una alergia alimentaria no notificada a la cocina o una desviación en los pagos de proveedores puede arruinar el evento o generar severas pérdidas financieras.

**PLANORA** no es una plataforma pública para descubrir fiestas ni una boletera de venta masiva de entradas al estilo de Eventbrite o Ticketmaster. Su propósito es actuar como la **herramienta de gestión interna del organizador**, permitiéndole:
1. Administrar el ciclo de vida completo de múltiples eventos de forma simultánea.
2. Mantener un control exacto de la lista de invitados, confirmaciones de asistencia (RSVP) y distribución de mesas.
3. Centralizar las preferencias gastronómicas de los comensales y emitir alertas preventivas sobre alergias alimentarias críticas para el equipo de catering.
4. Monitorear el presupuesto acordado frente a los gastos reales mediante alertas de semáforo preventivas.
5. Gestionar la contratación de proveedores y la custodia de contratos y comprobantes en formato digital.
6. Coordinar el cronograma del "minuto a minuto" del día del evento garantizando que no existan colisiones de horarios entre proveedores.

---

# 3. Problemática y Justificación

### 3.1 Problemática Identificada
Como parte de una exploración inicial con una persona con experiencia práctica en la coordinación y producción de eventos, se identificaron los siguientes puntos de dolor operativos:

1. **Gestión de Invitados y Conteo de Asistentes:**  
   En eventos sociales como bodas y graduaciones resulta muy complejo llevar el conteo exacto de personas confirmadas, declinadas y acompañantes (+1s). Cualquier error en esta cifra deriva en cobros excesivos por cubiertos no utilizados o, en el peor de los casos, falta de asientos el día del evento.
2. **Distribución y Aforo de Mesas:**  
   Asignar manualmente a decenas o cientos de invitados en mesas respetando su capacidad física máxima y afinidades familiares/sociales es una tarea laboriosa propensa a sobrecupos de último minuto.
3. **Alimentación y Asignación de Menús:**  
   Es complicado determinar con exactitud qué platillo corresponde a cada persona una vez sentada en su mesa (menú regular, menú infantil, vegetariano, vegano, kosher), provocando confusiones y demoras en el servicio de los meseros.
4. **Alergias y Restricciones Médicas Críticas:**  
   Representa un punto de alto riesgo para la seguridad física de los invitados. No contar con un registro riguroso de alergias severas (mariscos, frutos secos, celiaquía/gluten, lactosa) puede desencadenar emergencias médicas y demandas legales si la cocina no recibe indicaciones precisas por mesa.
5. **Gestión de Bebidas:**  
   Coordinar insumos y cantidades de bebidas (barra libre, destilados por mesa, descorche, bebidas sin alcohol) suele generar dudas en las compras o desabasto durante las horas pico de la fiesta.
6. **Coordinación de Transporte:**  
   Cuando el organizador asume la logística de traslados (autobuses, camionetas para comitivas, traslados entre templo y salón), coordinar horarios, capacidades de vehículos y puntos de reunión incrementa considerablemente la carga de trabajo.
7. **Dispersión de la Información (Hipótesis Inicial de Trabajo):**  
   Se plantea como hipótesis que los organizadores gestionan actualmente estos procesos recurriendo a múltiples herramientas separadas (hojas de cálculo en Excel, conversaciones y confirmaciones informales por WhatsApp, y minutas o contratos en Google Drive), lo que provoca información desactualizada y falta de trazabilidad.

### 3.2 Justificación Técnica y de Negocio
La concurrencia de estas problemáticas demuestra que los aspectos logísticos más críticos comparten un sujeto común: **el asistente al evento**. Centralizar en una plataforma web la relación entre invitados, mesas, menús, alergias, cronogramas y presupuesto permite al organizador mitigar riesgos humanos, eliminar la duplicación de datos y brindar reportes consolidados inmediatos tanto al cliente como al proveedor del banquete.

Desplegar esta solución sobre la infraestructura Serverless de **Cloudflare** (Pages, Workers, D1, R2 y KV) proporciona ventajas estratégicas:
- **Baja latencia:** El cómputo se ejecuta en el centro de datos más cercano al usuario, por lo que el organizador y sus coordinadores en campo consultan datos desde sus teléfonos móviles sin demoras perceptibles.
- **Cero mantenimiento de servidores:** Se elimina la carga de aprovisionar y parchar máquinas virtuales o contenedores permanentes en la nube.
- **Costos operativos prácticamente nulos:** El plan gratuito de Cloudflare cubre el volumen esperado del MVP, lo que lo hace sustentable como proyecto universitario individual.

### 3.3 Delimitación de Alcance: MVP vs. Funcionalidades Futuras
Para garantizar la viabilidad y excelencia técnica de un desarrollo individual de 9º semestre, se define una frontera estricta entre el MVP y versiones posteriores:

- **En el Alcance del MVP:**
  - Núcleo de invitados (RSVP, acompañantes, aforo y asignación de mesas).
  - Asignación de menús por comensal y registro de alergias con emisión del **Reporte Oficial para Catering**.
  - Ciclo de vida del evento y gestión de clientes.
  - Conciliación de presupuestos, registro de gastos y semáforo financiero (Verde, Amarillo, Rojo).
  - Directorio de proveedores, contratación de servicios y archivo digital de contratos/comprobantes en Cloudflare R2.
  - Tablero de tareas operativas y cronograma minuto a minuto con validación de choques horarios.
  - Bebidas y transporte cubiertos de forma pragmática como servicios contratados (categoría `transport` / `catering`), tareas y partidas presupuestarias.
- **Diferido a Funcionalidades Futuras (Post-MVP):**
  - Módulo de logística de flotas en tiempo real (asignación de asientos en buses, tracking GPS y pases de abordar QR).
  - Calculadora predictiva de botellas de licor y control de mermas/descorche en almacén.
  - Pasarelas bancarias de cobro en vivo (Stripe) para venta masiva de boletos.
  - Aplicación móvil nativa compilada para tiendas de apps (el MVP es una web SPA 100% responsiva).

---

# 4. Componentes y Funcionalidades

El sistema está compuesto por 10 módulos altamente cohesivos y desacoplados:

### 1. Componente de Usuarios (`UserComponent`)
- **Propósito:** Autenticación de identidad, seguridad y autorización basada en roles (RBAC).
- **Datos Principales:** `id`, `name`, `email`, `password_hash`, `role` (`admin`, `organizer`, `client`), `phone`, `is_active`, `timestamps`.
- **Operaciones CRUD:** `createUser()`, `getUserById()`, `updateUser()`, `deleteUser()`.
- **Métodos de Negocio:**
  - `authenticate(email, password)`: Valida credenciales, comprueba estado activo y genera token JWT firmado mediante Web Crypto API.
  - `changePassword(userId, oldPass, newPass)`: Valida la robustez y actualiza el hash seguro.
  - `deactivateUser(userId)`: Suspende accesos de forma lógica preservando el historial.

### 2. Componente de Clientes (`ClientComponent`)
- **Propósito:** Administración de anfitriones y empresas contratantes.
- **Datos Principales:** `id`, `organizer_id`, `user_id` (opcional), `first_name`, `last_name`, `email`, `phone`, `notes`.
- **Operaciones CRUD:** `createClient()`, `getClientById()`, `getClientsByOrganizer()`, `updateClient()`, `deleteClient()`.
- **Métodos de Negocio:**
  - `linkUserAccount(clientId, userId)`: Habilita el acceso del cliente al portal de consulta.
  - `getClientHistorySummary(clientId)`: Genera el consolidado histórico de eventos y volumen económico contratado.

### 3. Componente de Eventos (`EventComponent`)
- **Propósito:** Agregado raíz del sistema. Coordina el ciclo de vida y la logística central.
- **Datos Principales:** `id`, `organizer_id`, `client_id`, `title`, `event_type`, `status` (`draft`, `planning`, `confirmed`, `in_progress`, `completed`, `cancelled`), `event_date`, `venue_name`, `venue_address`, `initial_budget`, `estimated_guests`.
- **Operaciones CRUD:** `createEvent()`, `getEventById()`, `listEvents()`, `updateEvent()`, `deleteEvent()`.
- **Métodos de Negocio:**
  - `confirmEvent(eventId)`: Valida que la fecha sea futura, el presupuesto sea $\ge 0$ y exista un cliente titular antes de transicionar a `confirmed`.
  - `cancelEvent(eventId, reason)`: Pasa a `cancelled` las tareas no completadas y las contrataciones pendientes, y congela la agenda.
  - `calculateEventProgress(eventId)`: Computa el porcentaje ponderado de avance ($0\% - 100\%$) basado en tareas completadas.
  - `cloneEventStructure(sourceEventId, newTitle, newDate)`: Clona tareas base y cronograma para reutilizarlos como plantilla.

### 4. Componente de Invitados y Gastronomía (`GuestComponent`)
- **Propósito:** Control de asistentes, confirmaciones (RSVP), mesas, menús y alergias.
- **Datos Principales:** `id`, `event_id`, `first_name`, `last_name`, `email`, `phone`, `table_number`, `rsvp_status` (`pending`, `confirmed`, `declined`), `plus_ones`, `meal_preference` (`standard`, `vegetarian`, `vegan`, `child`, `kosher`, `other`), `allergies`, `dietary_restrictions`.
- **Operaciones CRUD:** `addGuest()`, `getGuestById()`, `listGuestsByEvent()`, `updateGuest()`, `removeGuest()`.
- **Métodos de Negocio:**
  - `registerRsvp(guestId, status, confirmedPlusOnes)`: Actualiza confirmación y valida límite de acompañantes.
  - `assignTable(guestId, tableNumber, maxCapacity)`: Evalúa algorítmicamente que la suma de personas en la mesa (titulares + acompañantes ya sentados + el nuevo titular y sus acompañantes) no sobrepase su aforo máximo. En el MVP la capacidad de la mesa se recibe como parámetro; un catálogo de mesas por recinto queda como mejora futura.
  - `registerDietaryProfile(guestId, mealPref, allergies, notes)`: Sella las preferencias gastronómicas y advertencias médicas.
  - `generateCateringDietaryReport(eventId)`: Emite un informe estructurado para el chef/banquetero desglosando: (a) total de platillos por tipo de menú, (b) distribución de comensales por mesa, y (c) alertas críticas de alergias severas geolocalizadas por mesa.
  - `calculateRsvpMetrics(eventId)`: Retorna totales de invitados, confirmados, declinados y porcentaje de asistencia.

### 5. Componente de Proveedores (`VendorComponent`)
- **Propósito:** Directorio y evaluación de empresas externas prestadoras de servicios.
- **Datos Principales:** `id`, `organizer_id`, `business_name`, `category` (`catering`, `photography`, `music_dj`, `venue`, `decoration`, `flowers`, `security`, `transport`, `other`), `contact_name`, `email`, `phone`, `rating`.
- **Operaciones CRUD:** `createVendor()`, `getVendorById()`, `listVendors()`, `updateVendor()`, `deleteVendor()`.
- **Métodos de Negocio:**
  - `updateRating(vendorId, newRating)`: Calcula la calificación promedio histórica (escala 1.0 a 5.0).

### 6. Componente de Servicios y Contrataciones (`EventServiceComponent`)
- **Propósito:** Formalización de contrataciones entre eventos y servicios de proveedores.
- **Datos Principales:** `id`, `event_id`, `service_id`, `agreed_price`, `status` (`quoted`, `contracted`, `paid`, `cancelled`), `contract_url`, `notes`.
- **Operaciones CRUD:** `contractService()`, `getContractById()`, `listContractsByEvent()`, `cancelContract()`.
- **Métodos de Negocio:**
  - `attachContractDocument(contractId, r2Key)`: Enlaza el archivo digital del contrato en Cloudflare R2.
  - `generateExpense(contractId)`: Crea automáticamente el registro presupuestario con el monto pactado en estado `pending`.

### 7. Componente de Presupuesto y Gastos (`BudgetComponent` / `ExpenseComponent`)
- **Propósito:** Control financiero exhaustivo, pagos y conciliación presupuestaria.
- **Datos Principales:** `id`, `event_id`, `event_service_id` (opcional), `concept`, `category` (mismas categorías de proveedor más `contingency`), `amount`, `due_date`, `payment_status` (`pending`, `partial`, `paid`), `receipt_url`, `paid_at`.
- **Operaciones CRUD:** `recordExpense()`, `getExpenseById()`, `listExpensesByEvent()`, `updateExpense()`, `deleteExpense()`.
- **Métodos de Negocio:**
  - `calculateBudgetStatus(eventId)`: Computa:
    $$\text{Balance} = \text{Presupuesto Inicial} - \sum \text{Gastos Registrados}$$
  - `checkBudgetOverrunAlert(eventId)`: Determina el semáforo financiero: Verde ($<90\%$), Amarillo ($\ge 90\%$ y $<100\%$) o Rojo ($\ge 100\%$, sobrecosto).
  - `registerPayment(expenseId, receiptR2Key)`: Transiciona el gasto a `paid`, sella la fecha `paid_at` y vincula el comprobante digital en Cloudflare R2.

### 8. Componente de Tareas Operativas (`TaskComponent`)
- **Propósito:** Checklist y seguimiento de actividades logísticas con plazos de vencimiento.
- **Datos Principales:** `id`, `event_id`, `assigned_to`, `title`, `description`, `priority` (`low`, `medium`, `high`, `urgent`), `status` (`todo`, `in_progress`, `completed`, `cancelled`), `due_date`, `completed_at`.
- **Operaciones CRUD:** `createTask()`, `getTaskById()`, `listTasksByEvent()`, `updateTask()`, `deleteTask()`.
- **Métodos de Negocio:**
  - `completeTask(taskId)`: Cambia el estado a `completed`, registra `completed_at` y actualiza el avance general del evento.
  - `getOverdueTasks(eventId)`: Detecta actividades no completadas cuya fecha límite sea anterior a hoy.

### 9. Componente de Agenda y Cronograma (`AgendaComponent`)
- **Propósito:** Coordinación del itinerario del "minuto a minuto" durante el día del evento.
- **Datos Principales:** `id`, `event_id`, `title`, `start_time`, `end_time`, `responsible_person`, `location_detail`, `notes`, `order_index`.
- **Operaciones CRUD:** `addAgendaItem()`, `getAgendaItemById()`, `listAgendaByEvent()`, `updateAgendaItem()`, `deleteAgendaItem()`.
- **Métodos de Negocio:**
  - `reorderTimeline(eventId, orderedItemIds)`: Recalcula y persiste el índice de ordenamiento (`order_index`).
  - `detectTimeConflicts(eventId)`: Algoritmo que compara intervalos $[t_{start}, t_{end}]$ y emite alertas ante solapamientos en la misma locación o con el mismo responsable.

### 10. Componente de Dashboard Ejecutivo (`DashboardComponent`)
- **Propósito:** Consultas agregadas y analítica operativa para el organizador.
- **Métodos de Negocio:**
  - `getOrganizerOverview(organizerId)`: Agrega eventos activos, monto total administrado y tareas críticas por vencer en una sola consulta SQL optimizada en D1.

---

# 5. Diagrama UML de Clases

A continuación se presenta el modelo orientado a objetos del dominio de **PLANORA** generado en Mermaid UML, reflejando entidades, atributos tipados, operaciones CRUD y métodos de lógica de negocio:

```mermaid
%%{init: {
  'theme': 'base',
  'themeVariables': {
    'primaryColor': '#ffffff',
    'primaryBorderColor': '#1e293b',
    'primaryTextColor': '#0f172a',
    'lineColor': '#334155',
    'secondaryColor': '#ffffff',
    'tertiaryColor': '#ffffff',
    'mainBkg': '#ffffff',
    'nodeBorder': '#1e293b',
    'nodeTextColor': '#0f172a',
    'classText': '#0f172a'
  }
}}%%
classDiagram
    direction TB

    class User {
        +string id
        +string name
        +string email
        +string passwordHash
        +UserRole role
        +string phone
        +boolean isActive
        +DateTime createdAt
        +create(data: CreateUserDTO) User
        +getById(userId: string) User
        +update(userId: string, data: UpdateUserDTO) User
        +delete(userId: string) boolean
        +authenticate(password: string) AuthToken
        +changePassword(oldPass: string, newPass: string) boolean
        +deactivate() void
    }

    class Client {
        +string id
        +string organizerId
        +string userId
        +string firstName
        +string lastName
        +string email
        +string phone
        +string notes
        +create(data: CreateClientDTO) Client
        +getById(clientId: string) Client
        +update(clientId: string, data: UpdateClientDTO) Client
        +delete(clientId: string) boolean
        +linkUserAccount(userId: string) void
        +getClientHistorySummary() ClientSummaryVO
    }

    class Event {
        +string id
        +string organizerId
        +string clientId
        +string title
        +EventType eventType
        +EventStatus status
        +Date eventDate
        +string venueName
        +string venueAddress
        +number initialBudget
        +number estimatedGuests
        +create(data: CreateEventDTO) Event
        +getById(eventId: string) Event
        +update(eventId: string, data: UpdateEventDTO) Event
        +delete(eventId: string) boolean
        +confirmEvent() boolean
        +cancelEvent(reason: string) void
        +calculateBudget() BudgetSummaryVO
        +calculateProgress() number
        +cloneStructure(newTitle: string, newDate: Date) Event
        +getEventSummary() EventDashboardVO
        +generateCateringReport() CateringReportVO
    }

    class Guest {
        +string id
        +string eventId
        +string firstName
        +string lastName
        +string email
        +string phone
        +number tableNumber
        +RsvpStatus rsvpStatus
        +number plusOnes
        +MealPreference mealPreference
        +string allergies
        +string dietaryRestrictions
        +create(data: CreateGuestDTO) Guest
        +getById(guestId: string) Guest
        +update(guestId: string, data: UpdateGuestDTO) Guest
        +delete(guestId: string) boolean
        +registerRsvp(status: RsvpStatus, plusOnes: number) boolean
        +assignTable(tableNum: number, maxCapacity: number) boolean
        +registerDietaryProfile(mealPref: MealPreference, allergies: string, notes: string) void
        +hasCriticalAllergies() boolean
    }

    class Vendor {
        +string id
        +string organizerId
        +string businessName
        +VendorCategory category
        +string contactName
        +string email
        +string phone
        +number rating
        +create(data: CreateVendorDTO) Vendor
        +getById(vendorId: string) Vendor
        +update(vendorId: string, data: UpdateVendorDTO) Vendor
        +delete(vendorId: string) boolean
        +updateRating(newRating: number) void
    }

    class Service {
        +string id
        +string vendorId
        +string name
        +string description
        +number basePrice
        +create(data: CreateServiceDTO) Service
        +getById(serviceId: string) Service
        +update(serviceId: string, data: UpdateServiceDTO) Service
        +delete(serviceId: string) boolean
    }

    class EventService {
        +string id
        +string eventId
        +string serviceId
        +number agreedPrice
        +ContractStatus status
        +string contractUrl
        +string notes
        +contract(data: ContractServiceDTO) EventService
        +getById(contractId: string) EventService
        +cancelContract() boolean
        +attachContractDocument(r2Key: string) void
        +generateExpense() Expense
    }

    class Expense {
        +string id
        +string eventId
        +string eventServiceId
        +string concept
        +ExpenseCategory category
        +number amount
        +Date dueDate
        +PaymentStatus paymentStatus
        +string receiptUrl
        +DateTime paidAt
        +create(data: CreateExpenseDTO) Expense
        +getById(expenseId: string) Expense
        +update(expenseId: string, data: UpdateExpenseDTO) Expense
        +delete(expenseId: string) boolean
        +registerPayment(receiptR2Key: string) void
        +isOverdue() boolean
    }

    class Task {
        +string id
        +string eventId
        +string assignedTo
        +string title
        +string description
        +TaskPriority priority
        +TaskStatus status
        +Date dueDate
        +DateTime completedAt
        +create(data: CreateTaskDTO) Task
        +getById(taskId: string) Task
        +update(taskId: string, data: UpdateTaskDTO) Task
        +delete(taskId: string) boolean
        +completeTask() void
        +isOverdue() boolean
    }

    class AgendaItem {
        +string id
        +string eventId
        +string title
        +string startTime
        +string endTime
        +string responsiblePerson
        +string locationDetail
        +number orderIndex
        +create(data: CreateAgendaItemDTO) AgendaItem
        +getById(itemId: string) AgendaItem
        +update(itemId: string, data: UpdateAgendaItemDTO) AgendaItem
        +delete(itemId: string) boolean
        +reposition(newOrderIndex: number) void
        +hasTimeConflict(other: AgendaItem) boolean
    }

    %% Relaciones y Cardinalidades
    User "1" --> "0..*" Client : "administra"
    User "1" --> "0..*" Event : "coordina (organizer)"
    User "1" --> "0..*" Vendor : "registra"
    User "1" <-- "0..*" Task : "asignado a"

    Client "1" --> "0..*" Event : "titular de"
    Client "0..1" --> "0..1" User : "acceso portal"

    Event "1" *-- "0..*" Guest : "compuesto por"
    Event "1" *-- "0..*" Expense : "acumula"
    Event "1" *-- "0..*" Task : "contiene"
    Event "1" *-- "0..*" AgendaItem : "itinerario"
    Event "1" *-- "0..*" EventService : "servicios contratados"

    Vendor "1" *-- "1..*" Service : "ofrece"
    Service "1" <-- "0..*" EventService : "referencia a"
    EventService "0..1" <-- "0..*" Expense : "origina pago"
```

---

# 6. Stack Tecnológico

El stack tecnológico ha sido seleccionado bajo la premisa de **eficiencia en el borde (Edge Computing), tipado estricto de extremo a extremo y cero sobrecarga de servidores**:

| Tecnología | Rol en el Proyecto | ¿Por qué se utiliza? | ¿Qué parte del proyecto resuelve? |
|---|---|---|---|
| **React 18 + TypeScript + Vite** | Frontend SPA | Ecosistema maduro, compilación ultrarrápida con Vite y tipado estricto. | Interfaz de usuario dinámica para gestión de mesas, comensales y cronogramas. |
| **Tailwind CSS** | Framework de Estilos | Estilos utilitarios sin peso muerto en bundle y alta velocidad de desarrollo visual. | Diseño profesional y consistente del dashboard con soporte para dispositivos móviles. |
| **Hono** | Backend API Framework | Microframework ligero, optimizado para V8 Isolates de Cloudflare Workers y portable a Node.js mediante `@hono/node-server`. | Enrutamiento veloz, validación de esquemas Zod y middleware de autenticación JWT. |
| **Cloudflare Workers** | Cómputo Serverless Backend | Arranque prácticamente instantáneo sobre V8 Isolates y ejecución distribuida en la red global de Cloudflare. | Ejecuta la API sin pagar servidores ni lidiar con clústeres permanentes. |
| **Cloudflare D1** | Base de Datos Relacional | Motor SQLite transaccional serverless integrado en la red de Cloudflare. | Almacenamiento ACID de usuarios, eventos, comensales, tareas y finanzas. |
| **Drizzle ORM** | Capa de Mapeo Relacional | ORM tipado con TypeScript con mínima sobrecarga en tiempo de ejecución. | Consultas seguras y generación automática de migraciones SQL para D1. |
| **Cloudflare R2** | Almacenamiento de Objetos | Compatible con la API de Amazon S3 sin costos de transferencia saliente (*zero egress*). | Custodia de contratos de proveedores en PDF y fotografías de comprobantes de pago. |
| **Cloudflare KV** | Almacén Clave-Valor | Lecturas de baja latencia distribuidas globalmente (consistencia eventual). | Lista negra de tokens JWT revocados (*logout*). |
| **Rate Limiting de Workers** | Seguridad Anti-abuso | Binding nativo `ratelimits` de Cloudflare Workers (gratuito); las reglas del WAF solo aplican a zonas con dominio propio, no a `*.workers.dev`, y KV no sirve para contadores por su consistencia eventual. | Bloquea fuerza bruta contra `/api/v1/auth/*`: 10 peticiones / 10 s por IP, responde 429 con `Retry-After: 10`. |
| **Vitest** | Framework de Testing | Compatible de forma nativa con ESM y TypeScript; rápida ejecución paralela. | Pruebas unitarias de la lógica matemática de presupuestos y aforo de mesas. |
| **Git & GitHub** | Control de Versiones | Estándar global de gestión de código fuente colaborativo. | Trazabilidad del desarrollo, revisión de Pull Requests y ramas de trabajo. |
| **GitHub Actions** | Automatización CI/CD | Orquestador de integración continua integrado nativamente en GitHub. | Ejecución automatizada de pruebas, linter, builds y despliegues sin intervención manual. |
| **Docker & Docker Hub** | Contenedores y Registro OCI | Construcción multi-stage de imágenes y registro público de artefactos. | Entorno de desarrollo local y de pruebas 100% reproducible; distribución de imágenes versionadas. |
| **Terraform (HCP Terraform)** | Infraestructura como Código | Declara los recursos de Cloudflare en código versionado, con plan y apply auditables desde HCP (flujo VCS). | Crea las bases D1, los Workers y los proyectos de Pages de los ambientes Dev y Prod. |
| **Sentry** | APM y Monitoreo | SDK oficial para Cloudflare Workers y React con errores, trazas y logs estructurados. | Visibilidad de errores y rendimiento en Dev y Prod; panel de prueba APM en el portal de administrador. |
| **Cloudflare Workers Metrics** | Métricas de Infraestructura | Métricas nativas sin configuración adicional. | Requests, errores, tiempo de CPU y memoria de `planora-api-dev` y `planora-api-prod`. |

---

# 7. Diagrama de Infraestructura

> [!NOTE]
> **Aclaración de Arquitectura:**  
> Cloudflare Workers **NO ejecuta contenedores Docker en tiempo de ejecución**; se ejecuta sobre **V8 Isolates** nativos. Docker se utiliza para tres fines: (1) entorno de desarrollo local hermético con Docker Compose, (2) compilación y pruebas reproducibles en el pipeline de CI, y (3) publicación de imágenes versionadas en Docker Hub como artefacto distribuible (por ejemplo, para ejecutar la aplicación completa en cualquier máquina con un solo `docker compose up`). El despliegue a producción se realiza con Wrangler.

### 7.1 Diagrama de Infraestructura Cloud en Producción (Cloudflare Native)

El siguiente diagrama representa la arquitectura física y de red en el entorno de producción de **Cloudflare**, mostrando el flujo de solicitudes desde el usuario hasta la capa de persistencia en el Edge:

```mermaid
%%{init: {
  'theme': 'base',
  'themeVariables': {
    'primaryColor': '#ffffff',
    'primaryBorderColor': '#1e293b',
    'primaryTextColor': '#0f172a',
    'lineColor': '#334155',
    'secondaryColor': '#ffffff',
    'tertiaryColor': '#ffffff',
    'mainBkg': '#ffffff',
    'nodeBorder': '#1e293b',
    'nodeTextColor': '#0f172a',
    'clusterBkg': '#ffffff',
    'clusterBorder': '#64748b',
    'clusterTextColor': '#0f172a',
    'titleColor': '#0f172a',
    'edgeLabelBackground': '#ffffff'
  }
}}%%
flowchart TD
    subgraph Tier1["1. Capa de Clientes / Usuarios"]
        Users["👤 Usuarios Finales (Wedding Planners / Clientes)\nNavegadores Web & Dispositivos Móviles"]
    end

    subgraph Tier2["2. Perímetro de Red Global Cloudflare (Anycast Edge)"]
        WAF["🛡️ Cloudflare Anycast DNS & WAF\nTLS 1.3 / Mitigación DDoS\nEnrutamiento Global"]
    end

    subgraph Tier3["3. Capa de Cómputo y Aplicación (Serverless Edge)"]
        Pages["💻 Cloudflare Pages\nFrontend SPA (React 18 + Vite)\nDistribución Global de Assets"]
        Workers["⚡ Cloudflare Workers\nBackend REST API (Hono Framework)\nRuntime V8 Isolates"]
    end

    subgraph Tier4["4. Capa de Persistencia y Almacenamiento (Edge Storage)"]
        D1[("🗄️ Cloudflare D1\nBase de Datos SQLite ACID\nTablas: Events, Guests, Expenses")]
        R2[("🪣 Cloudflare R2\nObject Storage (Compatible S3)\nPDFs Contratos y Comprobantes")]
        KV[("⚡ Cloudflare KV\nAlmacén Clave-Valor\nBlacklist de JWT Revocados")]
    end

    Users -->|"1. Petición HTTPS"| WAF
    WAF -->|"2. Servir Assets Web (/)"| Pages
    WAF -->|"3. Consumo REST API (/api/v1/*)"| Workers

    Workers -->|"Binding env.DB (SQL)"| D1
    Workers -->|"Binding env.STORAGE (Put/Get)"| R2
    Workers -->|"Binding env.KV_CACHE"| KV

    classDef whiteNode fill:#ffffff,stroke:#1e293b,stroke-width:1.5px,color:#0f172a;
    class Users,WAF,Pages,Workers,D1,R2,KV whiteNode;

    style Tier1 fill:#ffffff,stroke:#64748b,stroke-width:1.5px,color:#0f172a
    style Tier2 fill:#ffffff,stroke:#64748b,stroke-width:1.5px,color:#0f172a
    style Tier3 fill:#ffffff,stroke:#64748b,stroke-width:1.5px,color:#0f172a
    style Tier4 fill:#ffffff,stroke:#64748b,stroke-width:1.5px,color:#0f172a
```

---

### 7.2 Diagrama de Deployment y Pipeline CI/CD

El CI/CD se divide en cuatro workflows de GitHub Actions, uno por componente y ambiente: `backend-dev.yml`, `backend-prod.yml`, `frontend-dev.yml` y `frontend-prod.yml`. Los workflows Dev corren las pruebas en cada Pull Request y despliegan al **Ambiente Dev** con cada push a `develop`; los workflows Prod corren con cada push a `main` y, tras la aprobación manual del Environment `production` (Required reviewers), despliegan al **Ambiente Prod**:

```mermaid
%%{init: {
  'theme': 'base',
  'themeVariables': {
    'primaryColor': '#ffffff',
    'primaryBorderColor': '#1e293b',
    'primaryTextColor': '#0f172a',
    'lineColor': '#334155',
    'secondaryColor': '#ffffff',
    'tertiaryColor': '#ffffff',
    'mainBkg': '#ffffff',
    'nodeBorder': '#1e293b',
    'nodeTextColor': '#0f172a',
    'clusterBkg': '#ffffff',
    'clusterBorder': '#64748b',
    'clusterTextColor': '#0f172a',
    'titleColor': '#0f172a',
    'edgeLabelBackground': '#ffffff'
  }
}}%%
flowchart LR
    subgraph IAC["0. Infraestructura como Código"]
        TF["🏗️ Terraform (HCP)\nmódulos d1 / worker / pages"]
    end

    subgraph DEV["1. Desarrollo Local"]
        DevStation["💻 Estación de Trabajo\n(TypeScript)"]
        DockerEnv["🐳 Docker Compose\n(API + Frontend)"]
        DevStation --> DockerEnv
    end

    subgraph CICD["2. CI/CD (GitHub Actions: backend.yml / frontend.yml)"]
        GitHub["🐙 GitHub\nPR → develop → main"]
        TestStage["🧪 Build + Lint + Vitest\nUAT Report (JUnit) + Cobertura"]
        DockerStage["🐳 Docker Build & Push\n(multi-stage)"]
        DeployDev["🚀 Ambiente Dev\nMigraciones D1 + Worker + Pages"]
        Approval{"⏸ Aprobación manual\nEnvironment production"}
        DeployProd["🚀 Ambiente Prod\nMigraciones D1 + Worker + Pages"]
        GitHub --> TestStage --> DockerStage
        TestStage --> DeployDev --> Approval --> DeployProd
    end

    subgraph REGISTRY["3. Registro OCI"]
        DockerHub[("📦 Docker Hub\nplanora-api\nplanora-web")]
    end

    subgraph CLOUD["4. Cloudflare + Monitoreo"]
        CloudflareDev["🌐 Dev\nplanora-api-dev · planora-web-dev · planora-d1-dev"]
        CloudflareProd["🌐 Prod\nplanora-api-prod · planora-web · planora-d1-prod"]
        Sentry["📈 Sentry (APM)\n+ Workers Metrics"]
    end

    TF -->|"crea recursos"| CloudflareDev
    TF -->|"crea recursos"| CloudflareProd
    DevStation -->|"git push"| GitHub
    DockerStage -->|"docker push"| DockerHub
    DeployDev --> CloudflareDev
    DeployProd --> CloudflareProd
    CloudflareDev -.-> Sentry
    CloudflareProd -.-> Sentry

    classDef whiteNode fill:#ffffff,stroke:#1e293b,stroke-width:1.5px,color:#0f172a;
    class TF,DevStation,DockerEnv,GitHub,TestStage,DockerStage,DeployDev,Approval,DeployProd,DockerHub,CloudflareDev,CloudflareProd,Sentry whiteNode;

    style IAC fill:#ffffff,stroke:#64748b,stroke-width:1.5px,color:#0f172a
    style DEV fill:#ffffff,stroke:#64748b,stroke-width:1.5px,color:#0f172a
    style CICD fill:#ffffff,stroke:#64748b,stroke-width:1.5px,color:#0f172a
    style REGISTRY fill:#ffffff,stroke:#64748b,stroke-width:1.5px,color:#0f172a
    style CLOUD fill:#ffffff,stroke:#64748b,stroke-width:1.5px,color:#0f172a
```

---

### 7.3 Diagrama de Infraestructura Homologado a Microsoft Azure

Para facilitar la lectura de la arquitectura con servicios de referencia del catálogo de **Microsoft Azure**, se presenta la homologación de **PLANORA** con sus servicios equivalentes:

<!-- Si el profesor exige los íconos oficiales de Azure, sustituir este Mermaid por una imagen hecha en diagrams.net con la librería "Azure" y subirla a la Wiki. -->

```mermaid
%%{init: {
  'theme': 'base',
  'themeVariables': {
    'primaryColor': '#ffffff',
    'primaryBorderColor': '#1e293b',
    'primaryTextColor': '#0f172a',
    'lineColor': '#334155'
  }
}}%%
flowchart TD
    subgraph AzureTier1 ["1. Capa de Acceso y Clientes"]
        AzureUsers["👤 Users\n(Wedding Planners, Clientes y Administradores)\nNavegadores Web & Móviles"]
    end

    subgraph AzureTier2 ["2. Perímetro de Red Global y Seguridad"]
        AzureDNS["🌐 Azure DNS\n(Resolución de Nombres)"]
        AzureWAF["🛡️ Azure Front Door + Azure WAF\n(Terminación TLS / Mitigación DDoS / Rate Limiting / Enrutamiento)"]
        AzureDNS --> AzureWAF
    end

    subgraph AzureTier3 ["3. Capa de Cómputo y Aplicación (Serverless)"]
        AzureStaticWeb["💻 Azure Static Web Apps (≈ Cloudflare Pages)\nFrontend SPA: React 18 + Vite"]
        AzureFunctions["⚡ Azure Functions (≈ Cloudflare Workers)\nBackend REST API: Hono Framework"]
    end

    subgraph AzureTier4 ["4. Capa de Persistencia y Almacenamiento"]
        AzureSQL[("🗄️ Azure SQL Database Serverless (≈ D1)\nBase de Datos Relacional ACID")]
        AzureBlob[("🪣 Azure Blob Storage (≈ R2)\nPDFs Contratos y Comprobantes")]
        AzureRedis[("⚡ Azure Cache for Redis (≈ KV)\nBlacklist de JWT Revocados")]
    end

    AzureUsers -->|"Peticiones HTTPS"| AzureDNS
    AzureWAF -->|"Ruta: / (Assets Web)"| AzureStaticWeb
    AzureWAF -->|"Ruta: /api/v1/*"| AzureFunctions

    AzureFunctions -->|"Transacciones SQL"| AzureSQL
    AzureFunctions -->|"Put / Get Binarios"| AzureBlob
    AzureFunctions -->|"Tokens revocados (TTL)"| AzureRedis

    classDef whiteNode fill:#ffffff,stroke:#1e293b,stroke-width:1.5px,color:#0f172a;
    class AzureUsers,AzureDNS,AzureWAF,AzureStaticWeb,AzureFunctions,AzureSQL,AzureBlob,AzureRedis whiteNode;
    style AzureTier1 fill:#ffffff,stroke:#64748b,stroke-width:1.5px,color:#0f172a
    style AzureTier2 fill:#ffffff,stroke:#64748b,stroke-width:1.5px,color:#0f172a
    style AzureTier3 fill:#ffffff,stroke:#64748b,stroke-width:1.5px,color:#0f172a
    style AzureTier4 fill:#ffffff,stroke:#64748b,stroke-width:1.5px,color:#0f172a
```

#### Tabla de Equivalencias con Azure:

| Componente de PLANORA | Recurso Cloudflare | Servicio Equivalente Azure | Propósito y Rol en el Sistema |
|---|---|---|---|
| **Usuarios / Acceso** | Navegadores Web/Móvil | `General / Users` | Wedding Planners y anfitriones interactuando con la plataforma. |
| **Frontend Web** | Cloudflare Pages | `Azure Static Web Apps` | Hospedaje y distribución global de la SPA React 18 + Vite. |
| **DNS y Enrutamiento** | Cloudflare Anycast DNS | `Azure DNS` | Resolución de nombres con latencia mínima. |
| **Seguridad Perimetral** | Cloudflare DDoS y Rate Limiting de Workers | `Azure Front Door + WAF` | Inspección de tráfico, mitigación de ataques, terminación TLS y límite de peticiones en `/api/v1/auth/*`. |
| **Cómputo Serverless** | Cloudflare Workers | `Azure Functions` | Ejecución de la API REST de Hono. |
| **Base de Datos** | Cloudflare D1 (SQLite) | `Azure SQL Database Serverless` | Persistencia relacional ACID para usuarios, eventos, comensales y gastos. |
| **Almacenamiento Objetos** | Cloudflare R2 | `Azure Blob Storage` | Custodia de contratos PDF de proveedores y comprobantes fotográficos. |
| **Caché y Sesiones** | Cloudflare KV | `Azure Cache for Redis` | Lista negra de JWT revocados. |

---

### 7.4 Estrategia de Registro y Publicación en Docker Hub

El proyecto empaqueta sus componentes como imágenes OCI estandarizadas y las publica de forma automatizada en **Docker Hub**:

- **Organización y Nombres de Repositorio:**
  - `docker.io/frederickz/planora-api` ([`docker/Dockerfile.api`](https://github.com/Federico2003/GestionEventos/blob/main/docker/Dockerfile.api)): Imagen multi-stage basada en `node:20-alpine`, ejecutada con el usuario sin privilegios `planora`. La API de Hono corre con el adaptador `@hono/node-server`, usando la misma lógica de dominio que en Workers con adaptadores en memoria. Incluye `HEALTHCHECK` contra `/api/v1/health`.
  - `docker.io/frederickz/planora-web` ([`docker/Dockerfile.frontend`](https://github.com/Federico2003/GestionEventos/blob/main/docker/Dockerfile.frontend)): Compilación con Vite y servidor `nginx:1.27-alpine` configurado para SPA.
  - [`docker-compose.yml`](https://github.com/Federico2003/GestionEventos/blob/main/docker-compose.yml): levanta API (puerto 8787) y frontend (puerto 3000) en la red bridge `planora-net` con `docker compose up -d --build`.
- **Estrategia de Etiquetado (*Tagging*):**
  - `latest`: Versión estable integrada en la rama `main`.
  - `dev`: Versión de integración de la rama `develop`.
  - `sha-<commit>`: Etiqueta inmutable que permite auditar qué commit originó cada imagen.
  - La versión semántica de la entrega se marca con el tag de Git `v1.0.0`.
- **Automatización CI/CD:**  
  Los jobs `BackEnd - Docker Hub` y `Frontend - Docker Hub` se autentican con los secretos `DOCKER_USERNAME` y `DOCKER_TOKEN` y publican las imágenes en cada push a `develop` o `main`, solo después de que el job de Build y Pruebas termina en verde.

---

### 7.5 Estrategia de Ramas Git y Flujo de Trabajo

Se implementa un modelo de **Git Flow Adaptado**, balanceando el rigor de control de versiones con la agilidad requerida para un desarrollo individual:

- **Ramas Troncales Protegidas:**
  - `main`: Código productivo 100% probado. Protegida contra *direct pushes*; únicamente recibe cambios mediante *Pull Requests* desde `develop` o ramas `hotfix/*`. Cada merge a `main` dispara el despliegue a Cloudflare.
  - `develop`: Rama de integración activa donde convergen las nuevas funcionalidades terminadas.
- **Ramas Efímeras de Trabajo:**
  - `feature/<issue-id>-<slug>` (ej. `feature/02-esquema-d1-drizzle`, `feature/21-deploy-cloudflare`): una rama por Issue, creada desde `develop`.
  - `fix/<issue-id>-<slug>` (ej. `fix/21-node22-wrangler`): Corrección de defectos detectados en CI/CD.
  - `hotfix/<slug>`: Correcciones urgentes de producción originadas desde `main`.
- **Convención de Mensajes (Conventional Commits v1.0.0):**
  - Formato: `<tipo>(<alcance>): <descripción>` (ej. `feat(budget): add overage warning calculation`).
  - Tipos admitidos: `feat`, `fix`, `docs`, `style`, `refactor`, `test`, `chore`.
- **Integración Obligatoria por Pull Request:**
  - Ningún código se fusiona sin pasar los *Status Checks* de GitHub Actions (ESLint, verificación de tipos TypeScript y $\ge 85\%$ de cobertura en pruebas Vitest).
  - Cada PR referencia su Issue (`Closes #NN`) para que el Board avance automáticamente.
- **Estrategia de Merge:** `feature/*` y `fix/*` → `develop` con **Create a merge commit** (cada rama contiene un commit atómico ligado a su issue); `develop` → `main` con **merge commit** y tag de versión `v1.0.0`.

```mermaid
gitGraph
    commit id: "propuesta"
    branch develop
    checkout develop
    branch feature/02-esquema-d1-drizzle
    checkout feature/02-esquema-d1-drizzle
    commit id: "feat(db): esquema D1 #2"
    checkout develop
    merge feature/02-esquema-d1-drizzle
    branch feature/21-deploy-cloudflare
    checkout feature/21-deploy-cloudflare
    commit id: "ci(deploy): Dev y Prod #21"
    checkout develop
    merge feature/21-deploy-cloudflare
    branch fix/21-node22-wrangler
    checkout fix/21-node22-wrangler
    commit id: "fix(ci): Node 22 #21"
    checkout develop
    merge fix/21-node22-wrangler
    checkout main
    merge develop tag: "v1.0.0"
```

---

### 7.6 Infraestructura como Código con Terraform

La infraestructura de Cloudflare se declara en el repositorio [GestionEventos-infra](https://github.com/Federico2003/GestionEventos-infra) y se aplica desde **HCP Terraform** con flujo VCS (cada push genera un plan; el apply se confirma manualmente).

| Módulo | Recurso de Cloudflare | Dev | Prod |
|---|---|---|---|
| `modules/d1` | `cloudflare_d1_database` | `planora-d1-dev` | `planora-d1-prod` |
| `modules/worker` | `cloudflare_workers_script` + subdominio workers.dev | `planora-api-dev` | `planora-api-prod` |
| `modules/pages` | `cloudflare_pages_project` | `planora-web-dev` | `planora-web` |

- Terraform crea los recursos (8 en total) con un Worker provisional; los pipelines despliegan después el código real con Wrangler.
- El output `d1_databases` entrega los IDs que se registran en la variable `D1_DATABASE_ID` de cada Environment de GitHub.
- `terraform.tfvars` y el estado nunca se suben al repositorio; el token y el Account ID viven como variables sensibles en HCP.

### 7.7 Ambientes, Configuración y Monitoreo

| | Dev | Prod |
|---|---|---|
| **API (Worker)** | `planora-api-dev.federico-zaragoza.workers.dev` | `planora-api-prod.federico-zaragoza.workers.dev` |
| **Frontend (Pages)** | `planora-web-dev.pages.dev` | `planora-web-31d.pages.dev` |
| **Base de datos** | `planora-d1-dev` | `planora-d1-prod` |
| **Despliegue** | Automático en cada push a `develop` o `main` | Tras aprobación manual (Environment `production`) |

- **Secretos por Environment:** `CLOUDFLARE_API_TOKEN` (Workers, Pages y D1 con permiso Edit), `CLOUDFLARE_ACCOUNT_ID`, `JWT_SECRET` (distinto por ambiente), `SENTRY_DSN` y `VITE_SENTRY_DSN`. **Variables:** `CF_PAGES_PROJECT`, `FRONTEND_URL`, `VITE_API_URL` y `D1_DATABASE_ID`.
- **Healthcheck:** `GET /api/v1/health` reporta el ambiente, el estado de Sentry y la conexión con D1.
- **APM con Sentry:** errores, trazas y logs estructurados por petición. Verificación con `GET /api/v1/apm/test?mode=error|message|log` o desde el panel de APM del portal de administrador.
- **Métricas:** Cloudflare → Workers & Pages → `planora-api-dev` / `planora-api-prod` → *Metrics* (requests, errores, CPU y memoria).

---

# 8. Plan de Trabajo

El desarrollo del proyecto se organiza en **8 Fases de Ingeniería** que agrupan los **10 Milestones** del Project Board (ver tabla de relación más abajo):

```mermaid
%%{init: {
  'theme': 'base',
  'gantt': {
    'leftPadding': 180,
    'sidePadding': 40
  },
  'themeVariables': {
    'primaryColor': '#ffffff',
    'primaryBorderColor': '#1e293b',
    'primaryTextColor': '#0f172a',
    'lineColor': '#334155',
    'sectionBkgColor': '#ffffff',
    'sectionBkgColor2': '#f8fafc',
    'altSectionBkgColor': '#f8fafc',
    'taskBkgColor': '#ffffff',
    'taskBorderColor': '#1e293b',
    'taskTextColor': '#0f172a',
    'taskTextLightColor': '#0f172a',
    'taskTextOutsideColor': '#0f172a',
    'activeTaskBkgColor': '#f1f5f9',
    'activeTaskBorderColor': '#0f172a',
    'doneTaskBkgColor': '#e2e8f0',
    'doneTaskBorderColor': '#475569',
    'gridColor': '#e2e8f0'
  }
}}%%
gantt
    title Plan de Trabajo (04/10/2026 – 24/11/2026) — PLANORA
    dateFormat  YYYY-MM-DD
    axisFormat  %d/%m
    todayMarker off

    section F1: Análisis
    Casos de Uso, D1 DDL y UML        :done, 2026-10-04, 2026-10-10
    section F2: Base Proyecto
    Monorepo, Drizzle, Wrangler       :active, 2026-10-10, 2026-10-16
    section F3: Backend API
    Hono API, Auth, Dominio           :2026-10-16, 2026-10-26
    section F4: Frontend SPA
    React SPA, Vistas y Mesas         :2026-10-26, 2026-11-05
    section F5: Integración
    Enlace R2, D1 y Manejo Global     :2026-11-05, 2026-11-12
    section F6: Pruebas
    Unit Tests Vitest (>=85%)         :2026-11-12, 2026-11-17
    section F7: CI/CD, Docker y Deploy
    Dockerfiles, Docker Hub, Actions, Wrangler :2026-11-17, 2026-11-21
    section F8: Documentación
    Entrega Final y Presentación      :2026-11-21, 2026-11-24
```

### Relación Fases ↔ Milestones ↔ Issues

| Fase | Periodo | Milestones | Issues |
|---|---|---|---|
| **F1 — Análisis y Diseño** | 04/10 – 10/10 | (Diseño previo al Board) | — |
| **F2 — Base del Proyecto** | 10/10 – 16/10 | M1, M2 | #01, #02 |
| **F3 — Backend API y Dominio** | 16/10 – 26/10 | M3, M4, M5 (backend) | #03 – #13 |
| **F4 — Frontend SPA** | 26/10 – 05/11 | M4, M5 (frontend) | #14, #15 |
| **F5 — Integración** | 05/11 – 12/11 | M5 | #09 (R2), integración de #15 |
| **F6 — Pruebas Unitarias** | 12/11 – 17/11 | M6 | #16 |
| **F7 — CI/CD, Docker y Deploy** | 17/11 – 21/11 | M7, M8, M9 | #17 – #21 |
| **F8 — Documentación y Cierre** | 21/11 – 24/11 | M10 | #22 |

### Detalle de Fases (Calendario Oficial: 04/10/2026 al 24/11/2026):
- **Fase 1 — Análisis y Diseño (04/10/2026 – 10/10/2026):**  
  *Objetivo:* Formalizar requisitos, modelo relacional D1 y diseño de clases UML.  
  *Entregables:* DDL SQL de D1, especificación de casos de uso y diagramas UML.  
  *Dependencias:* Ninguna.
- **Fase 2 — Base del Proyecto (10/10/2026 – 16/10/2026):**  
  *Objetivo:* Configurar monorepo, tooling (TypeScript, ESLint, Wrangler) y esquemas Drizzle.  
  *Entregables:* Repositorio base con build tipado sin errores.  
  *Dependencias:* Fase 1.
- **Fase 3 — Backend API y Dominio (16/10/2026 – 26/10/2026):**  
  *Objetivo:* Desarrollar API REST con Hono y los servicios de dominio de cada componente.  
  *Entregables:* Endpoints REST funcionales en local con `wrangler dev`.  
  *Dependencias:* Fase 2.
- **Fase 4 — Frontend SPA (26/10/2026 – 05/11/2026):**  
  *Objetivo:* Construir la interfaz de usuario en React 18, Vite y Tailwind CSS.  
  *Entregables:* Pantallas de Dashboard, Eventos, Invitados (con asignación de mesas, menús y alergias) y Finanzas.  
  *Dependencias:* Fase 3.
- **Fase 5 — Integración (05/11/2026 – 12/11/2026):**  
  *Objetivo:* Conectar el frontend con el backend y validar subida de contratos y comprobantes a Cloudflare R2.  
  *Entregables:* Flujo end-to-end probado en desarrollo local.  
  *Dependencias:* Fase 4.
- **Fase 6 — Pruebas Unitarias y Calidad (12/11/2026 – 17/11/2026):**  
  *Objetivo:* Completar y consolidar las suites de Vitest para lógica financiera, RSVP, mesas, catering y choques de agenda (las pruebas de cada módulo se escriben junto con su Issue; esta fase cierra la cobertura).  
  *Entregables:* Reporte de cobertura $\ge 85\%$ en servicios de dominio.  
  *Dependencias:* Fase 5.
- **Fase 7 — CI/CD, Docker y Despliegue (17/11/2026 – 21/11/2026):**  
  *Objetivo:* Automatizar construcción multi-stage de imágenes Docker, publicación en Docker Hub y despliegue a Cloudflare con Wrangler.  
  *Entregables:* Imágenes públicas en Docker Hub, pipeline de GitHub Actions en verde y aplicación desplegada.  
  *Dependencias:* Fase 6.
- **Fase 8 — Documentación Final y Cierre (21/11/2026 – 24/11/2026):**  
  *Objetivo:* Consolidar la documentación final, preparar diapositivas ejecutivas y guion de defensa.  
  *Entregables:* Documento final (Wiki + PDF), diapositivas y repositorio listo para entrega.  
  *Dependencias:* Fase 7.

---

# 9. Pruebas del Sistema (Estrategia y Especificación de Casos de Prueba)

### 9.1 Estrategia de Aseguramiento de Calidad
El aseguramiento de calidad de **PLANORA** se fundamenta en pruebas automatizadas ejecutadas con **Vitest** (compatible nativamente con TypeScript y módulos ESM).

La estrategia prioriza la verificación de la **capa de dominio y lógica de negocio pura** bajo el paradigma de *Clean Architecture*. Los algoritmos críticos (cálculos financieros, aforo de mesas, segregación de dietas médicas y detección de conflictos de agenda) se evalúan de forma aislada en memoria, sustituyendo D1, R2 y KV por dobles de prueba (*mocks*) que implementan los mismos puertos. Esto permite una ejecución de segundos tanto en desarrollo local como en el pipeline de CI en GitHub Actions. Las pruebas de middleware (CP-SEC-05) se ejecutan con `@cloudflare/vitest-pool-workers` sobre el runtime de Workers.

- **Meta de Cobertura de Código:** $\ge 85\%$ en servicios de dominio y reglas de negocio; $\ge 75\%$ a nivel global.
- **Criterio de Aceptación:** El 100% de los casos de prueba deben finalizar en estado exitoso (*Passing*) previo a la integración de ramas o despliegues productivos.

---

### 9.2 Descripción Detallada de Casos de Prueba

#### Caso de Prueba 1: Conciliación Financiera y Semáforo de Presupuesto (`CP-FIN-01`)
- **Módulo / Componente:** `BudgetComponent` / `ExpenseComponent` — métodos `calculateBudgetStatus()` y `checkBudgetOverrunAlert()`.
- **Propósito:** Validar que el motor financiero compute con precisión el balance remanente, el porcentaje ejecutado y la activación del semáforo preventivo de sobrecosto conforme a los umbrales de negocio.
- **Precondiciones:** Evento registrado con un presupuesto base pactado con el cliente.
- **Escenarios de Prueba Evaluados:**
  1. **Escenario 1.1 — Margen Seguro (Semáforo Verde):**  
     *Entrada:* Presupuesto inicial de \$100,000 MXN; gastos registrados por \$45,000 MXN.  
     *Ejecución:* El servicio calcula el balance remanente y el porcentaje ejecutado (\$55,000 MXN restantes, 45.0% consumido).  
     *Resultado Esperado:* Semáforo `verde` y `isOverrun = false`.
  2. **Escenario 1.2 — Alerta Preventiva (Semáforo Amarillo):**  
     *Entrada:* Presupuesto inicial de \$100,000 MXN; gastos acumulados por \$92,000 MXN.  
     *Ejecución:* El consumo alcanza el 92.0%, sobrepasando el umbral preventivo del 90%.  
     *Resultado Esperado:* Semáforo `amarillo`, `isOverrun = false` y advertencia visual para restringir nuevas contrataciones no planificadas.
  3. **Escenario 1.3 — Sobrecosto Crítico (Semáforo Rojo):**  
     *Entrada:* Presupuesto inicial de \$50,000 MXN; gastos registrados por \$55,000 MXN.  
     *Ejecución:* El gasto total rebasa el 100% pactado (110.0% consumido, balance de -\$5,000 MXN).  
     *Resultado Esperado:* Semáforo `rojo`, `isOverrun = true` y alerta crítica de déficit presupuestal.
  4. **Escenario 1.4 — Validación Defensiva (Presupuesto en Cero):**  
     *Entrada:* Evento sin presupuesto inicial (\$0 MXN) que registra un gasto imprevisto de \$1,500 MXN.  
     *Ejecución:* Algoritmo defensivo que previene divisiones por cero (`NaN` o `Infinity`).  
     *Resultado Esperado:* Balance de -\$1,500 MXN y semáforo `rojo` sin interrumpir la ejecución del sistema.
  5. **Escenario 1.5 — Valores Límite Exactos:**  
     *Entrada:* Presupuesto de \$100,000 MXN con tres conjuntos de gastos: \$89,999, \$90,000 y \$100,000 MXN.  
     *Ejecución:* Se evalúa el semáforo en cada frontera de umbral.  
     *Resultado Esperado:* `verde` (89.999%), `amarillo` (90.0% exacto) y `rojo` con `isOverrun = true` (100.0% exacto).

---

#### Caso de Prueba 2: Control de Aforo y Asignación de Mesas (`CP-MES-02`)
- **Módulo / Componente:** `GuestComponent` — método `assignTable(guestId, tableNumber, maxCapacity)`.
- **Propósito:** Comprobar que la asignación respete estrictamente la capacidad física máxima de cada mesa, considerando al invitado titular y a sus acompañantes confirmados (+1s).
- **Precondiciones:** Invitados del evento con RSVP registrado; la ocupación actual de la mesa se calcula a partir de los invitados ya asignados a ese `tableNumber`.
- **Escenarios de Prueba Evaluados:**
  1. **Escenario 2.1 — Asignación Válida con Acompañante:**  
     *Entrada:* Mesa #4 con `maxCapacity = 10`; actualmente ocupada por 6 personas. Se asigna a un invitado titular que confirmó 1 acompañante (+1).  
     *Ejecución:* El sistema calcula la ocupación resultante ($6 + 1 + 1 = 8$ personas).  
     *Resultado Esperado:* Asignación autorizada (`true`) y ocupación de la mesa actualizada a 8 comensales.
  2. **Escenario 2.2 — Rechazo por Sobrecupo:**  
     *Entrada:* Mesa #2 con `maxCapacity = 10`; ocupada por 9 personas. Se intenta asignar a un invitado que confirmó 2 acompañantes (+2).  
     *Ejecución:* El sistema detecta que la demanda excede el aforo disponible ($9 + 1 + 2 = 12 > 10$).  
     *Resultado Esperado:* Asignación rechazada (`false`), sin cambios en base de datos y emisión del error `TableCapacityExceededError`.
  3. **Escenario 2.3 — Llenado Exacto (Valor Límite):**  
     *Entrada:* Mesa #7 con `maxCapacity = 10`; ocupada por 8 personas. Se asigna a un invitado con 1 acompañante (+1).  
     *Ejecución:* Ocupación resultante $8 + 1 + 1 = 10$.  
     *Resultado Esperado:* Asignación autorizada (`true`); la mesa queda llena y cualquier asignación posterior se rechaza.

---

#### Caso de Prueba 3: Gestión de Menús, Alergias y Reporte de Catering (`CP-CAT-03`)
- **Módulo / Componente:** `GuestComponent` — métodos `registerDietaryProfile()`, `hasCriticalAllergies()` y `generateCateringDietaryReport()`.
- **Propósito:** Validar la captura fidedigna de preferencias alimentarias y la consolidación de advertencias médicas críticas para prevenir emergencias en el banquete.
- **Precondiciones:** Invitados registrados con RSVP = `confirmed`.
- **Escenarios de Prueba Evaluados:**
  1. **Escenario 3.1 — Registro y Sellado de Alergias Severas:**  
     *Entrada:* Invitado confirma asistencia, selecciona menú "Vegetariano" y documenta alergia severa a "Cacahuates / Frutos Secos (Riesgo de Choque Anafiláctico)".  
     *Ejecución:* La entidad de dominio valida y sella los datos; `hasCriticalAllergies()` retorna `true`.  
     *Resultado Esperado:* Registro exitoso con etiquetado de alta prioridad médica vinculado al número de mesa del comensal.
  2. **Escenario 3.2 — Emisión del Reporte Oficial para Banquetero:**  
     *Entrada:* 150 comensales confirmados con diversas opciones de platillo (regular, vegano, kosher, infantil) y 4 comensales con alergias críticas.  
     *Ejecución:* Se ejecuta `generateCateringDietaryReport(eventId)`.  
     *Resultado Esperado:* Reporte estructurado con: (a) total de platillos por menú (la suma debe ser exactamente 150), (b) conteo de platillos por mesa, y (c) sección de alertas médicas con Comensal, Mesa y Alérgeno (exactamente 4 registros).
  3. **Escenario 3.3 — Exclusión de Invitados No Confirmados:**  
     *Entrada:* Lista con invitados `pending` y `declined` que tienen alergias registradas.  
     *Ejecución:* Se genera el reporte de catering.  
     *Resultado Esperado:* Solo se contabilizan platillos y alertas de invitados `confirmed` y sus acompañantes.

---

#### Caso de Prueba 4: Agenda Minuto a Minuto y Detección de Conflictos Horarios (`CP-AGE-04`)
- **Módulo / Componente:** `AgendaComponent` — métodos `detectTimeConflicts()` y `AgendaItem.hasTimeConflict()`.
- **Propósito:** Verificar que el algoritmo detecte solapamientos de horario entre actividades que compiten por el mismo espacio físico o por el mismo responsable.
- **Precondiciones:** Evento activo con actividades programadas con hora de inicio y fin $[t_{inicio}, t_{fin}]$.
- **Escenarios de Prueba Evaluados:**
  1. **Escenario 4.1 — Itinerario Secuencial Válido:**  
     *Entrada:* Actividad A ("Vals de los Novios", 20:00 a 20:30, Pista Central) y Actividad B ("Apertura de Cena", 20:30 a 22:00, Salón Principal).  
     *Ejecución:* El comparador de intervalos evalúa que los rangos sean disjuntos (un fin igual al inicio de la siguiente no cuenta como choque).  
     *Resultado Esperado:* `conflicts.length = 0`, permitiendo publicar el itinerario.
  2. **Escenario 4.2 — Detección de Choque en la Misma Locación:**  
     *Entrada:* Actividad A ("Show de Mariachi", 21:00 a 22:00, Pista Central) y Actividad B ("Show de Baile Sorpresa", 21:30 a 22:30, Pista Central).  
     *Ejecución:* Se detecta solapamiento ($\max(t_{inicio, A}, t_{inicio, B}) < \min(t_{fin, A}, t_{fin, B})$).  
     *Resultado Esperado:* `conflicts.length = 1`, especificando los IDs de las actividades y la locación en disputa.
  3. **Escenario 4.3 — Choque por Mismo Responsable en Distinta Locación:**  
     *Entrada:* Actividad A (19:00 a 20:00, Jardín) y Actividad B (19:30 a 20:30, Salón), ambas con el mismo `responsiblePerson`.  
     *Ejecución:* Se evalúa el solapamiento por responsable.  
     *Resultado Esperado:* `conflicts.length = 1` con motivo "mismo responsable".

---

#### Caso de Prueba 5: Seguridad, Autenticación y Autorización RBAC (`CP-SEC-05`)
- **Módulo / Componente:** `UserComponent` (`authenticate()`) y middleware RBAC de Hono.
- **Propósito:** Garantizar el aislamiento de información entre organizadores (*Multitenancy*) y el cumplimiento de restricciones según el rol del usuario autenticado.
- **Precondiciones:** Cuentas creadas para los tres roles del sistema (`admin`, `organizer`, `client`).
- **Escenarios de Prueba Evaluados:**
  1. **Escenario 5.1 — Autenticación y Emisión de Token JWT:**  
     *Entrada:* Credenciales legítimas de un organizador.  
     *Ejecución:* Verificación de hash con Web Crypto API y firma HMAC-SHA256 del token con expiración a 8 horas.  
     *Resultado Esperado:* Token JWT válido que contiene el identificador de usuario, el rol `organizer` y un `jti` único.
  2. **Escenario 5.2 — Restricción de Privilegios para Rol Cliente:**  
     *Entrada:* `POST /api/v1/events/{id}/expenses` con el token de un usuario con rol `client`.  
     *Ejecución:* El middleware de autorización valida la matriz de permisos RBAC.  
     *Resultado Esperado:* `403 Forbidden`, impidiendo que el cliente modifique presupuestos o contratos.
  3. **Escenario 5.3 — Aislamiento Multitenant:**  
     *Entrada:* El organizador A solicita `GET /api/v1/events/{id}` de un evento que pertenece al organizador B.  
     *Ejecución:* El servicio filtra por `organizer_id` del token.  
     *Resultado Esperado:* `404 Not Found` (no se revela la existencia del recurso ajeno).
  4. **Escenario 5.4 — Revocación de Sesión (Logout vía Cloudflare KV):**  
     *Entrada:* Usuario cierra sesión y envía su token JWT vigente al endpoint de invalidación.  
     *Ejecución:* El `jti` del token se inserta en KV con clave `blacklist:<jti>` y TTL igual al tiempo de vida restante del token. La prueba usa un KV simulado.  
     *Resultado Esperado:* Peticiones posteriores con ese token son rechazadas con `401 Unauthorized`.  
     *Nota de diseño:* KV es eventualmente consistente, por lo que en producción la revocación puede tardar hasta alrededor de un minuto en propagarse a otras regiones. Para el MVP se acepta este margen por la expiración corta del token. Si se requiriera revocación estrictamente inmediata, la lista negra se migraría a Durable Objects.

---

### 9.3 Matriz de Trazabilidad y Resumen de Pruebas

| Identificador | Componente | Escenarios | Tipo de Prueba | Issue | Criterio de Aceptación |
|:---:|:---|:---|:---:|:---:|:---|
| **CP-FIN-01** | Presupuesto y Gastos | 1.1 – 1.5 | Unitaria / Valores Límite | #10 | Transición exacta del semáforo en cada umbral y balance matemático exacto. |
| **CP-MES-02** | Invitados (Mesas) | 2.1 – 2.3 | Unitaria / Regla de Negocio | #07 | Bloqueo de asignaciones que sobrepasen la capacidad; llenado exacto permitido. |
| **CP-CAT-03** | Invitados (Catering) | 3.1 – 3.3 | Unitaria | #07 | Totales de platillos cuadran con confirmados; alertas médicas por mesa. |
| **CP-AGE-04** | Agenda y Cronograma | 4.1 – 4.3 | Unitaria / Algorítmica | #12 | Detección de choques por locación y por responsable. |
| **CP-SEC-05** | Usuarios y Seguridad | 5.1 – 5.4 | Integración / Seguridad | #03, #04, #05 | 403 a clientes, 404 entre tenants e invalidación de sesiones. |

**Resultado de la entrega v1.0.0:** 69 pruebas en verde y cobertura global de **92.5%** (meta $\ge 85\%$ en dominio). Además de los cinco casos formales, se prueban el esquema D1 (11 tablas, índices, FK compuesta invitado → mesa y seed), el CRUD de clientes y eventos, las tareas vencidas, el dashboard y los logs de Sentry. El pipeline publica el **UAT Report** (JUnit) en cada ejecución.

---

# 10. GitHub Project Board y Plan de Trabajo

**Tablero en vivo:** [PLANORA - Project Board](https://github.com/users/Federico2003/projects/3/views/1) <!-- Agregar captura del tablero -->

### 10.1 Estructura del Tablero Kanban (6 Columnas)

```mermaid
%%{init: {
  'theme': 'base',
  'themeVariables': {
    'primaryColor': '#ffffff',
    'primaryBorderColor': '#1e293b',
    'primaryTextColor': '#0f172a',
    'lineColor': '#334155'
  }
}}%%
flowchart LR
    C1["1. Backlog\n(Requerimientos)"] --> C2["2. To Do\n(Sprint Activo)"]
    C2 --> C3["3. In Progress\n(Desarrollo)"]
    C3 --> C4["4. Review (PR)\n(Revisión de Código)"]
    C4 --> C5["5. Testing (CI)\n(GitHub Actions)"]
    C5 --> C6["6. Done\n(Desplegado)"]

    classDef whiteNode fill:#ffffff,stroke:#1e293b,stroke-width:1.5px,color:#0f172a;
    class C1,C2,C3,C4,C5,C6 whiteNode;
```

**Convenciones del tablero:**
- Cada Issue lleva un **Milestone** (M1–M10), una etiqueta de **prioridad** (`priority: critical/high/medium`) y una etiqueta de **área** (`backend`, `frontend`, `infra`, `testing`, `docs`).
- Un Issue pasa a *In Progress* al crear su rama `feature/<id>-<slug>` y se cierra automáticamente con `Closes #NN` en el PR.

### 10.2 Relación de Milestones (10 Hitos del Proyecto)

| Milestone | Descripción | Fecha objetivo |
|---|---|---|
| **M1** | Setup del Monorepo y Herramientas Base | 13/10/2026 |
| **M2** | Base de Datos D1 y Esquemas Drizzle | 16/10/2026 |
| **M3** | Autenticación JWT y Roles RBAC | 19/10/2026 |
| **M4** | Módulo Core (Eventos, Clientes, Invitados y Mesas) | 30/10/2026 |
| **M5** | Motor Financiero, Gastronómico y Operativo | 12/11/2026 |
| **M6** | Pruebas Unitarias Automatizadas en Vitest | 17/11/2026 |
| **M7** | Containerización con Docker Multi-stage | 19/11/2026 |
| **M8** | Pipeline CI/CD en GitHub Actions y Docker Hub | 20/11/2026 |
| **M9** | Despliegue en Producción a Cloudflare Workers y Pages | 21/11/2026 |
| **M10** | Documentación Final y Preparación de la Defensa | 24/11/2026 |

### 10.3 Backlog de 22 Issues

| # Issue | Título del Issue | Milestone | Prioridad | Dependencias | Criterio de Aceptación |
|:-------:|------------------|:---------:|:---------:|:------------:|------------------------|
| **#01** | Setup del Monorepo, TypeScript, ESLint y Wrangler | M1 | Crítica | Ninguna | `npm run build` y `npm run lint` sin errores. |
| **#02** | Esquema Relacional D1 y Migraciones con Drizzle ORM | M2 | Crítica | #01 | Migraciones aplicadas en D1 local con todas las tablas del modelo. |
| **#03** | Módulo de Autenticación JWT y Roles RBAC (`admin`, `organizer`, `client`) | M3 | Alta | #02 | Login devuelve JWT; CP-SEC-05 (5.1, 5.2) en verde. |
| **#04** | Revocación de Tokens (Logout) con Cloudflare KV y Rate Limiting en WAF | M3 | Media | #03 | CP-SEC-05 (5.4) en verde; exceso de peticiones devuelve 429. |
| **#05** | CRUD de Clientes y Aislamiento Multitenant por Organizador | M4 | Alta | #03 | CP-SEC-05 (5.3) en verde. |
| **#06** | Módulo de Eventos y Máquina de Estados del Ciclo de Vida | M4 | Crítica | #05 | Transiciones inválidas rechazadas; `confirmEvent()` valida fecha, cliente y presupuesto. |
| **#07** | Módulo de Invitados, RSVP, Aforo de Mesas y Reporte de Catering | M4 | Alta | #06 | CP-MES-02 y CP-CAT-03 en verde. |
| **#08** | Directorio de Proveedores y Catálogo de Servicios Base | M5 | Media | #03 | CRUD completo; rating acotado a 1.0–5.0. |
| **#09** | Contratación de Servicios (`event_services`) y Almacenamiento en Cloudflare R2 | M5 | Alta | #06, #08 | Contrato PDF subido y recuperable desde R2; `generateExpense()` crea gasto `pending`. |
| **#10** | Motor de Presupuesto, Gastos y Semáforo de Sobrecosto | M5 | Crítica | #06, #09 | CP-FIN-01 en verde. |
| **#11** | Tablero de Tareas y Cálculo Dinámico de Progreso Porcentual | M5 | Alta | #06 | Progreso del evento se actualiza al completar tareas; vencidas detectadas. |
| **#12** | Cronograma Minuto a Minuto con Detección de Conflictos Horarios | M5 | Alta | #06 | CP-AGE-04 en verde. |
| **#13** | Endpoints del Dashboard Ejecutivo de Métricas y KPIs | M5 | Media | #10, #11, #12 | `GET /dashboard` devuelve eventos activos, monto total y tareas atrasadas. |
| **#14** | Frontend: Setup de React 18, Vite, Tailwind CSS y Enrutamiento Protegido | M4 | Alta | #03 | Rutas privadas redirigen a login sin token válido. |
| **#15** | Frontend: Vistas de Dashboard, Evento, Invitados y Presupuesto | M5 | Alta | #13, #14 | Flujo completo navegable consumiendo la API real. |
| **#16** | Suite Integral de Pruebas Unitarias con Vitest ($\ge 85\%$ Dominio) | M6 | Crítica | #10, #11, #12 | Reporte de cobertura $\ge 85\%$ en dominio. |
| **#17** | Dockerización del Backend con Dockerfile Multi-Stage y Healthcheck | M7 | Alta | #01, #16 | Contenedor responde `200` en `/api/v1/health`. |
| **#18** | Dockerización del Frontend con Nginx Alpine y Docker Compose Local | M7 | Alta | #15, #17 | `docker compose up` levanta frontend y API funcionales. |
| **#19** | Configuración de Pipeline CI en GitHub Actions (Lint, Types, Tests) | M8 | Crítica | #16 | Status checks obligatorios en PRs hacia `develop` y `main`. |
| **#20** | Automatización de Construcción y Push a Docker Hub | M8 | Crítica | #17, #18, #19 | Imágenes con tags `latest` y `sha-<commit>` publicadas en Docker Hub. |
| **#21** | Automatización de Despliegue a Cloudflare Workers y Pages con Wrangler | M9 | Crítica | #20 | Merge a `main` despliega API, frontend y migraciones D1. |
| **#22** | Documentación Técnica de Arquitectura y Especificación en Wiki | M10 | Alta | Todas | Wiki completa y alineada con el código entregado. |

> Estado de la entrega v1.0.0: los 22 issues están cerrados; cada uno se integró con su propia rama `feature/NN-<slug>` y Pull Request hacia `develop`, y la release `develop` → `main` desplegó a producción tras la aprobación manual.

---

# 11. Conclusión

**PLANORA** se sustenta en una problemática identificada mediante una exploración inicial con una persona dedicada a la organización de eventos, y ataca los mayores dolores de cabeza de la profesión: el conteo de invitados, la asignación de mesas, la prevención de riesgos por alergias alimentarias y el control contra sobrecostos financieros.

La adopción de una arquitectura **Serverless Edge en Cloudflare** combinada con **Clean Architecture** permite que el sistema sea rápido, económico de operar y completamente testeable de forma automatizada mediante Vitest, GitHub Actions y Docker Hub.

### Criterios de Éxito del Proyecto:
1. Emisión exitosa del **Reporte Oficial para Catering** con segregación de menús y alertas médicas de alergias por mesa.
2. Conciliación presupuestaria exacta con activación del semáforo financiero en tiempo real.
3. Cobertura de pruebas unitarias superior al 85% en la capa de servicios de dominio.
4. Pipeline de CI/CD automatizado que publica imágenes multi-stage en Docker Hub y despliega continuamente en Cloudflare Pages y Workers.