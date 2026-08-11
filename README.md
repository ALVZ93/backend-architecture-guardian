# Backend Architecture Guardian

Skill para agentes de IA que diseñan, implementan, revisan, depuran o escalan backends y productos digitales.

Su objetivo es ayudar a producir sistemas sencillos pero resistentes: correctos bajo concurrencia, seguros frente a clientes no confiables, recuperables ante fallos y preparados para crecer sin añadir infraestructura innecesaria.

## Qué hace

La skill guía al agente para:

- preguntar y documentar requisitos no funcionales antes de recomendar una arquitectura;
- convertir reglas de negocio en invariantes verificables;
- separar autenticación de autorización y revisar el aislamiento multi-tenant;
- detectar condiciones de carrera, duplicados e idempotencia insuficiente;
- definir límites transaccionales y separar efectos externos mediante colas u outbox cuando corresponde;
- revisar reintentos, backpressure, rate limiting, DLQ y protección de dependencias;
- evaluar caché, consultas, índices, migraciones y rendimiento con evidencia;
- endurecer pagos, webhooks, integraciones, subidas de archivos y secretos;
- considerar zonas horarias, observabilidad, backups, recuperación, privacidad y coste;
- explicar las decisiones técnicas con un breve `Technical Deep Dive` cuando la decisión no sea obvia.

No impone una arquitectura concreta ni añade Redis, Kafka, Kubernetes u otros componentes sin una necesidad demostrable.

## Requisitos antes de recomendar arquitectura

Antes de proponer una solución, el agente debe aclarar los atributos de calidad que realmente importan para el caso:

- latencia objetivo y qué trabajo puede ser asíncrono;
- disponibilidad, SLO, degradación aceptable y fallos regionales;
- volumen actual, picos, concurrencia, ráfagas, crecimiento y retención;
- RPO, RTO, backups, restauración y failover;
- consistencia, frescura, orden y resolución de conflictos;
- presupuesto, coste por unidad y carga operativa;
- ritmo de cambio, ownership y compatibilidad durante migraciones;
- requisitos legales, privacidad, residencia, retención, auditoría y seguridad;
- restricciones de producto, plataforma, equipo, proveedores y soporte.

Cada requisito se clasifica como restricción dura, objetivo/preferencia o supuesto pendiente. No existe un ranking universal de calidad: las decisiones deben justificar sus trade-offs contra los objetivos acordados.

## Requisitos

- No requiere dependencias de runtime.
- Solo necesita que el agente soporte instrucciones de skills o pueda cargar un archivo Markdown como instrucciones del sistema/proyecto.
- La referencia adicional está en `references/architecture-review-scenarios.md`.

## Instalación

No existe un instalador universal para todos los agentes: cada herramienta tiene su propio directorio de skills. El formato de este repositorio es portable porque la entrada es un `SKILL.md` estándar y las referencias permanecen junto a él.

### Codex

Instala la skill en el directorio de usuario:

```bash
git clone https://github.com/ALVZ93/backend-architecture-guardian.git ~/.codex/skills/backend-architecture-guardian
```

En Windows PowerShell:

```powershell
git clone https://github.com/ALVZ93/backend-architecture-guardian.git "$env:USERPROFILE\.codex\skills\backend-architecture-guardian"
```

Si utilizas `CODEX_HOME`, coloca el repositorio en:

```text
$CODEX_HOME/skills/backend-architecture-guardian
```

Reinicia o inicia una nueva conversación para que el agente detecte la skill.

### Claude Code y agentes compatibles con skills

Para una instalación a nivel de usuario, clona el repositorio en el directorio de skills de tu agente. Por ejemplo, en agentes que usan la convención de Claude Code:

```bash
git clone https://github.com/ALVZ93/backend-architecture-guardian.git ~/.claude/skills/backend-architecture-guardian
```

Para una instalación por proyecto, usa una carpeta `skills/` o la ubicación que indique tu herramienta:

```bash
git clone https://github.com/ALVZ93/backend-architecture-guardian.git ./skills/backend-architecture-guardian
```

Después, configura el agente para cargar:

```text
skills/backend-architecture-guardian/SKILL.md
```

Si tu agente no tiene soporte nativo para skills, incluye el contenido de `SKILL.md` como instrucciones de sistema o de proyecto y conserva la carpeta `references/` en la misma ubicación.

## Uso

La skill se activa automáticamente cuando el agente trabaja en tareas como APIs, bases de datos, autenticación, pagos, webhooks, colas, caché, jobs, integraciones, multi-tenancy o infraestructura de producción.

También puedes invocarla explícitamente:

```text
Usa $backend-architecture-guardian para revisar este cambio de backend.
Identifica invariantes, carreras, duplicados, fallos de dependencias,
riesgos de seguridad y pruebas que faltan.
```

En agentes que no reconocen la sintaxis `$skill`, usa el mismo texto sin `$backend-architecture-guardian` y adjunta o referencia `SKILL.md`.

### Modos de mentoría

Puedes pedir cualquiera de estos modos en lenguaje natural:

- `/mentor quick`: explicación breve de una decisión reciente;
- `/mentor deep`: alternativas, trade-offs y modos de fallo;
- `/mentor quiz`: preguntas primero, solución después;
- `/mentor incident`: incidente de producción guiado;
- `/mentor review`: revisión senior de una feature o pull request.

## Flujo recomendado

1. Define el cambio, sus reglas de negocio y sus restricciones.
2. Pide al agente que aclare latencia, disponibilidad, volumen, RPO/RTO, consistencia, coste, ritmo de cambio y requisitos legales o de seguridad aplicables.
3. Pide que identifique fuente de verdad, invariantes y trade-offs entre atributos de calidad.
4. Implementa el camino crítico con límites transaccionales claros.
5. Revisa concurrencia, repetición, fallos a mitad de proceso y clientes hostiles.
6. Añade pruebas de invariantes, autorización, idempotencia y recuperación.
7. Pide un `Technical Deep Dive` para documentar las decisiones no obvias.

## Estructura

```text
backend-architecture-guardian/
├── SKILL.md
├── README.md
└── references/
    └── architecture-review-scenarios.md
```

`SKILL.md` contiene las instrucciones que carga el agente. La referencia contiene escenarios reutilizables para revisiones, quizzes e incidentes. Este README está dirigido a las personas que instalan y mantienen la skill.

## Actualizar o eliminar

Para actualizar una instalación clonada:

```bash
git -C ~/.codex/skills/backend-architecture-guardian pull --ff-only
```

Para eliminarla, borra la carpeta instalada en el directorio de skills de tu agente. La eliminación no afecta al repositorio público.

## Contribuciones

Las mejoras deben mantener el foco en integridad de datos, seguridad, recuperabilidad, claridad y complejidad proporcional al problema. Incluye escenarios de fallo y pruebas recomendadas cuando añadas una nueva guía.
