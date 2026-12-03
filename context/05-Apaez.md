# Asignación de proyecto — Alexis Jesus Apaez Sotelo

## Módulo a cargo
**Motor de reglas agronómicas, órdenes de tratamiento, tablero regional y sincronización.** Este módulo integra decisiones del negocio con la cola offline y los reportes consolidados.

## Objetivo
Validar el hallazgo antes de guardarlo, clasificar severidad, calcular tratamientos, mostrar alertas regionales y sincronizar pendientes cuando vuelva la conectividad.

## Archivos sugeridos
- `business-rules.js` (clasificación, validación de parcela y cálculo de orden)
- `sync-helper.js` o funciones de sincronización para `sw.js` (coordinar edición con Isaac)
- `dashboard.js` o lógica del tablero

## Indicaciones de implementación
1. Implementa las reglas en funciones independientes de la interfaz. Recibe datos ya capturados y devuelve resultados explícitos; no hagas que Christian u Oscar repliquen las fórmulas.
2. Valida pertenencia: con coordenadas válidas, calcula distancia entre el foco y el centroide (`latitudCentro`, `longitudCentro`). Si excede `radioMaxMetros`, marca `fuera_predio` y requiere confirmación de foco colindante.
3. Calcula severidad desde `porcentajeAfectacion`: 1–15% = `leve`; 16–40% = `moderado`; más de 40% = `critico`. Si `plaga.esCuarentenaria === true`, fuerza `critico`, alerta visual roja y `requiereCuarentena: true`, incluso con porcentaje bajo.
4. Si la severidad es `moderado` o `critico`, genera una `OrdenTratamiento`. Calcula automáticamente `superficieHectareas * dosisPorHectarea` o la dosis proporcional sobre el área afectada seleccionada. No permitas editar manualmente la fórmula/cantidad calculada.
5. Resume contingencias activas por cultivo/zona en el tablero regional; distingue reportes pendientes de sincronización de los consolidados recibidos. Si el backend es simulado, deja clara la fuente/limitación en la interfaz y README.
6. Implementa sincronización para Background Sync: registra/procesa `sync` en `sw.js`, envía pendientes de la Outbox al backend/API simulada, actualiza estado a `sincronizado` solo ante respuesta válida y notifica pestañas abiertas con `postMessage`.
7. Evita envíos duplicados cuando coinciden `sync` y el evento `online`; usa un guard/lock y folios idempotentes. En navegadores sin `SyncManager` (Safari/iOS), intenta el respaldo con `window.addEventListener('online')`.
8. Mantén tratamiento y reporte consistentes en IndexedDB mediante las funciones transaccionales que entregue Oscar. Maneja fallos y conserva el estado `pendiente` para reintento.
9. Implementa con promesas explícitas (`new Promise`, `.then`, `.catch`, `Promise.all`), sin `async`/`await`.
10. Coordina con Isaac antes de modificar `sw.js`, porque también es responsable de caché y ciclo de vida.

## Reglas de negocio relacionadas
- **RN-02:** calcular dentro/fuera de predio con centroide y radio; confirmar foco colindante fuera del radio.
- **RN-05:** severidad por porcentaje y excepción cuarentenaria crítica.
- **RN-06:** orden automática para `moderado` o `critico`; cantidad derivada de superficie/dosis, sin alteración manual de fórmula.
- **RN-07:** después de sincronizar, bloquear coordenadas, fotografías y porcentaje originales; solo permitir actualizar `estatusAplicacion` del tratamiento (Oscar implementa el límite de persistencia).
- Sincronización debe conservar pendientes ante error y evitar duplicados.

## Contrato con el equipo
Solicita a Oscar la API de Outbox/transacciones y a Isaac el registro del evento `sync`/canal `postMessage`. Expón a Christian funciones para validar, calcular y cargar el tablero con respuestas que pueda renderizar. Consume los datos de geolocalización/fotos que entregue José.

## Criterio de terminado
Un hallazgo válido produce severidad correcta; un caso moderado/crítico genera una orden automática; las alertas cuarentenarias siempre son críticas; la cola reintenta sin duplicar reportes al volver la conexión; el tablero refleja los datos disponibles.

## Defensa individual
Explica el cálculo de severidad, la excepción cuarentenaria, la fórmula de dosis, la prevención de duplicados entre `sync` y `online` y el cambio de estado tras confirmación del servidor.

## Restricciones comunes del proyecto
JavaScript vanilla; sin frameworks ni librerías PWA/DB; asincronía con `new Promise()`, `.then()`, `.catch()` y `Promise.all()` (no `async`/`await`); GitHub Pages con HTTPS y rutas relativas. Coordina interfaces antes de integrar; conserva commits que identifiquen tu aportación.
