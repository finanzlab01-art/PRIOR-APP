# Arquitectura de datos de PRIOR

**Estado:** modelo canónico inicial, 30 de noviembre de 2026  
**Fuente de implementación revisada:** `index.html` del repositorio y esquema vivo de Supabase.  
**Principio:** conservar el historial de aprendizaje sin duplicar el mismo dato en varias tablas.

## 1. Decisión de arquitectura

PRIOR tendrá un modelo híbrido:

- **Relacional** para identidad, propiedad, catálogos y relaciones estables.
- **JSONB versionado** para las respuestas y el contexto de cada experiencia educativa, porque el diagnóstico y las lecciones evolucionan y hoy se guardan como una unidad.
- **Telemetría separada y seudónima** para medir el recorrido sin confundir visitas con personas.

No se crea una tabla por cada pantalla o pregunta. Tampoco se usa el correo como identificador relacional: la identidad es el UUID de Supabase Auth.

## 2. Tablas canónicas

| Tabla | Responsabilidad | Regla |
|---|---|---|
| `perfiles` | Extensión del usuario: nombre, perfil básico, invitación y fecha de alta | Una fila por cuenta; `id = auth.users.id` |
| `diagnostico_resultados` | Una ejecución completada del diagnóstico, con perfil, respuestas, puntuaciones, mezcla y creencias | Historial append-only; un nuevo diagnóstico crea otra fila |
| `leccion_resultados` | Una ejecución de una lección: Criterio, desglose, respuestas/datos de los cinco momentos y duración | Historial append-only; cada intento crea otra fila |
| `biblioteca_conceptos` | Conceptos guardados por el usuario | Una fila por usuario y concepto; clave lógica `(user_id, concepto_id)` |
| `visitas_pasos` | Recorrido anónimo por pantallas/pasos, incluso antes de crear cuenta | Una visita no equivale a una persona ni a un usuario activo |
| `parametros` | Valores económicos que caducan, con unidad, fecha del dato y fuente | Catálogo editable; nunca mostrar un valor sin fecha y fuente |

### Relación conceptual

```mermaid
erDiagram
  AUTH_USERS ||--|| PERFILES : tiene
  AUTH_USERS ||--o{ DIAGNOSTICO_RESULTADOS : completa
  AUTH_USERS ||--o{ LECCION_RESULTADOS : realiza
  AUTH_USERS ||--o{ BIBLIOTECA_CONCEPTOS : guarda
  VISITAS_PASOS }o..|| VISITA : agrupa
  PARAMETROS }o..|| CONTENIDO : alimenta
```

`visitas_pasos` no debe vincularse obligatoriamente a una cuenta: su función es medir el embudo anónimo. La relación de una visita con una cuenta solo se añadirá si existe una necesidad de producto y una base de privacidad clara.

## 3. Contrato de datos de las experiencias

### Diagnóstico

La fila de `diagnostico_resultados` representa una ejecución completa. Sus columnas actuales son:

- `user_id`: propietario (Auth UUID).
- `perfil`: mini perfil y contexto de la persona.
- `respuestas`: respuestas del instrumento.
- `puntos` y `maximos`: puntuación por materia.
- `mezcla`: distribución porcentual de la ruta.
- `creencias`: creencias detectadas.
- `invitado_por`: atribución de invitación.

**Evolución requerida antes de ampliar el diagnóstico:** incorporar un identificador explícito de versión del instrumento (el código actual inicializa `perfil.version = "v6_escala"`) y una versión del esquema del JSON. No inferir la versión de una fila antigua si no se puede demostrar.

### Lección

La fila de `leccion_resultados` representa un intento de una lección. Las columnas actuales `criterio`, `desglose`, `datos` y `duracion_seg` son el registro del ciclo de cinco momentos.

El diario/reflexión del momento 5 está hoy dentro de `datos` (por ejemplo, moneda de cobro, moneda de gastos, acción y texto libre). Por eso **no se crea ahora una segunda copia** en `diario`.

**Evolución requerida:** guardar versión de contenido y versión de esquema del JSON para poder comparar intentos hechos con guiones diferentes.

### Biblioteca

`biblioteca_conceptos` es una colección personal sincronizada con almacenamiento local. La clave única `(user_id, concepto_id)` evita duplicados. La sincronización debe mantener la propiedad del usuario.

### Parámetros económicos

`parametros` es el destino canónico para tasa BCV, inflación, tasas de depósitos, encaje e indicadores equivalentes. El esquema actual contempla clave, valor, unidad, fecha y fuente.

**Brecha actual:** la lección E1 del código contiene un objeto `DATOS` con cifras escritas directamente en JavaScript. Aunque existe `parametros`, el código revisado no la consulta. Antes de afirmar que los datos son dinámicos, hay que conectar la lección a esta tabla y mostrar fecha/fuente en pantalla. No se deben presentar cifras antiguas como actuales.

## 4. Tablas fuera del modelo activo

Estas tablas se conservan por ahora; no son parte del camino de escritura del `index.html` revisado y no tienen registros en la inspección actual:

| Tabla | Decisión |
|---|---|
| `diagnosticos` | Estructura relacional anterior; no duplicar con `diagnostico_resultados` |
| `respuestas_diagnostico` | Respuestas relacionales anteriores; el diagnóstico actual se guarda como JSONB |
| `progreso_leccion` | No se usa en el flujo actual; el historial de intentos está en `leccion_resultados` |
| `respuestas_leccion` | No se usa en el flujo actual; los datos de cada momento están en `leccion_resultados.datos` |
| `diario` | No se usa en el flujo actual; la reflexión está dentro del resultado de la lección |
| `eventos` | No se usa en el flujo actual; el recorrido anónimo se registra en `visitas_pasos` |

**Política:** no borrar, truncar ni renombrar estas tablas durante la etapa de validación. Antes de archivarlas hay que revisar todos los consumidores (web, scripts, automatizaciones, consultas y futuras versiones), respaldar y ejecutar una migración separada. Si en el futuro el diario necesita búsquedas, edición o seguimiento independiente, se puede extraer desde `leccion_resultados.datos` mediante una migración explícita.

## 5. Reglas de integridad y seguridad

1. RLS habilitado en todas las tablas del esquema expuesto.
2. Cada resultado privado se lee solo por su `user_id = auth.uid()`.
3. Los resultados históricos no se sobrescriben: cada intento es una nueva fila.
4. `correo` no es clave primaria ni mecanismo de autorización; se debe evitar almacenar copias redundantes si no existe una necesidad concreta.
5. Las funciones `SECURITY DEFINER` se reservan a triggers internos y no se exponen como RPC público.
6. `visitas_pasos` acepta telemetría anónima; validar límites de longitud, volumen y abuso antes de escalar difusión.
7. Los datos económicos requieren fecha y fuente. La app debe indicar cuándo un dato está vencido o no disponible.
8. No guardar montos, saldos, credenciales bancarias ni datos de cuentas financieras: PRIOR es educación y práctica, no una app de registro financiero.

## 6. Convenciones para cambios futuros

- Nombres de tablas y columnas en snake_case.
- UUID de Auth para propiedad de datos personales.
- Timestamps en UTC (`timestamptz`).
- JSONB solo para payloads de una experiencia versionada; no para relaciones que deban consultarse o filtrarse regularmente.
- Cada cambio de esquema va en una migración SQL versionada y en este documento.
- Actualizar los tipos TypeScript generados después de cambios de esquema.
- Antes de retirar una tabla, buscar referencias en todo el repositorio y revisar funciones, triggers, políticas y dependencias externas.

## 7. Siguientes pasos técnicos

1. Conectar `DATOS` de E1 a `parametros`, eliminando las cifras duplicadas del frontend.
2. Añadir `instrumento_version` y `schema_version` al contrato de diagnóstico, y `contenido_version` y `schema_version` al contrato de lección; desplegar el cambio de frontend y base de datos coordinadamente.
3. Crear métricas de producto a partir de eventos bien definidos: inicio/completado de diagnóstico, inicio/completado de lección y retorno a 7 días. Separar visitas, cuentas y personas.
4. Tras comprobar que no hay consumidores, archivar las seis tablas candidatas en una migración posterior, nunca en una limpieza improvisada.

## 8. Estado actual y límites de la evidencia

La inspección del `index.html` confirma escrituras a `visitas_pasos`, `diagnostico_resultados`, `leccion_resultados` y `biblioteca_conceptos`. El archivo también contiene los datos de E1 en una constante local `DATOS`. Las seis tablas candidatas no aparecen en el flujo principal inspeccionado y estaban vacías al momento de la revisión.

Esto no demuestra que no existan otros consumidores fuera de ese archivo. Por eso se clasifican como **candidatas a archivo**, no como tablas eliminables.
