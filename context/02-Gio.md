# Asignación de proyecto — Oscar Giovanni Pedraza Lopez

## Módulo a cargo
**Persistencia local: IndexedDB, wrapper promisificado y Outbox multi-store.** Eres responsable de conservar catálogos, hallazgos y tratamientos en el dispositivo para que el trabajo de campo no dependa de internet.

## Objetivo
Diseñar una capa pequeña y reutilizable para abrir IndexedDB y realizar operaciones de lectura/escritura de forma segura, transaccional y compatible con el patrón de promesas requerido.

## Archivos sugeridos
- `db-helper.js`
- `data-seed.js` o datos locales de demostración (si el equipo acuerda usarlos)
- Documentación del esquema de stores y estados para el `README.md`

## Indicaciones de implementación
1. Crea una base de datos versionada y maneja `onupgradeneeded`, errores de apertura, `tx.oncomplete`, `tx.onerror` y `tx.onabort`.
2. Usa exclusivamente `new Promise((resolve, reject) => ...)`, `.then()`, `.catch()` y `Promise.all()`. No uses `async`/`await`.
3. Crea los stores requeridos: `parcelas_productores`, `catalogo_plagas`, `outbox_hallazgos` y `bitacora_tratamientos`. Define claves e índices que permitan buscar por folio, parcela, estado y fecha según haga falta.
4. Proporciona funciones pequeñas con nombres acordados, por ejemplo `guardarHallazgo`, `obtenerHallazgosPendientes`, `actualizarEstadoHallazgo`, `guardarOrden` y `actualizarEstatusAplicacion`.
5. Al trabajar offline, permite encolar reporte y orden con estado `pendiente`. Las escrituras relacionadas deben agruparse en una transacción cuando corresponda, para evitar que quede el reporte sin su orden (o viceversa).
6. Persiste campos de trazabilidad, coordenadas, precisión/flags, fotografías comprimidas, porcentaje, severidad, datos de la plaga y timestamps según el contrato acordado.
7. Define un contrato sencillo para que Alexis lea y marque elementos sincronizados. Controla duplicados usando folios/IDs estables e idempotentes.
8. Haz que las funciones rechacen con errores útiles; no ocultes fallos de cuota o transacción.
9. Respeta RN-07: una vez sincronizado un reporte, las funciones normales no deben cambiar sus datos originales. Expón una operación específica solo para el `estatusAplicacion` del tratamiento.

## Reglas de negocio relacionadas
- Los stores y estados deben soportar la cola pendiente y la bitácora de tratamientos.
- **RN-07:** al pasar un hallazgo de `pendiente` a `sincronizado`, coordenadas, fotos y porcentaje quedan inmutables. Solo se puede cambiar `estatusAplicacion` de la orden.
- Los datos de parcelas y plagas también viven en Cache API según estrategia de Isaac, y pueden persistirse aquí para consulta local.

## Contrato con el equipo
Acuerda con Alexis nombres y forma de los métodos de lectura/actualización de la Outbox. Acuerda con Christian qué campos se necesitan para renderizar formularios/listas. Acuerda con José el formato de coordenadas y fotografías. Documenta el esquema final en el README.

## Criterio de terminado
La capa abre/actualiza la base, escribe y consulta cada store, conserva pendientes tras cerrar y reabrir la app, maneja fallos transaccionales y bloquea la modificación accidental de reportes sincronizados.

## Defensa individual
Explica el esquema de object stores, el uso de transacciones, cómo se marca un hallazgo sincronizado y cómo evitas editar sus datos originales.

## Restricciones comunes del proyecto
JavaScript vanilla; sin frameworks ni librerías PWA/DB (incluyendo Dexie, PouchDB e idb); asincronía con `new Promise()`, `.then()`, `.catch()` y `Promise.all()` (no `async`/`await`); GitHub Pages con HTTPS y rutas relativas. Coordina interfaces antes de integrar; conserva commits que identifiquen tu aportación.
