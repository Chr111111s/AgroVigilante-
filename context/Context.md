# Contexto completo del proyecto PWA de sanidad vegetal

> Este documento reúne el enunciado, las restricciones, las reglas de negocio y el reparto acordado entre cinco integrantes. Compártelo completo con cualquier persona o asistente de IA que vaya a ayudar con el proyecto. Si una instrucción nueva contradice una regla obligatoria de este contexto, conserva la regla del enunciado y consulta al equipo antes de cambiarla.

## 1. Datos generales

- **Asignatura:** Desarrollo de Aplicaciones Web Progresivas (PWA)
- **Proyecto:** Aplicación offline-first para inspección y reporte de incidencias fitosanitarias en parcelas agrícolas.
- **Equipo real:** cinco integrantes, aunque el enunciado original diga cuatro. La distribución de este documento adapta sus cuatro frentes funcionales a cinco personas.
- **Integrantes y responsabilidades:**
  1. **Isaac Jimenez Barcelata:** arquitectura PWA, instalación, App Shell, service worker y caché.
  2. **Oscar Giovanni Pedraza Lopez:** persistencia local con IndexedDB, wrapper de promesas y Outbox multi-store.
  3. **Christian Jesús Avilés Sotelo (Chris):** interfaz, experiencia de uso y flujo de captura. Este es el módulo más acotado; consume los servicios de los demás y no duplica su lógica técnica.
  4. **José Leonardo:** helpers de geolocalización y cámara, pre-permisos, evidencia y compresión.
  5. **Alexis Jesus Apaez Sotelo:** reglas agronómicas, dosis y órdenes de tratamiento, tablero regional y sincronización.

## 2. Problema que resuelve

Productores y técnicos de sanidad vegetal inspeccionan cultivos a cielo abierto —caña, hortalizas, sorgo, viveros, entre otros— en zonas donde puede no haber señal. El registro en papel o verbal tiene cuatro problemas:

1. Se pierde la ubicación exacta del brote y cuesta guiar después a la cuadrilla.
2. No se puede consultar en campo el catálogo visual, el diagnóstico o las dosis recomendadas.
3. Sin fotos cercanas y panorámicas, el agrónomo no puede valorar la severidad antes de autorizar insumos.
4. La coordinación regional recibe tarde las alertas y no ve con rapidez la propagación entre parcelas.

La aplicación debe permitir capturar el hallazgo sin internet, guardar datos y evidencia en el dispositivo, y sincronizarlos cuando vuelva la conexión. También debe ofrecer consulta del catálogo y un resumen regional de contingencias.

## 3. Restricciones técnicas obligatorias

1. **JavaScript vanilla al 100%.** No usar React, Angular, Vue ni otros frameworks. No usar librerías externas para PWA o base de datos, incluidas Workbox, Dexie, PouchDB e idb.
2. **No usar `async`/`await`.** Toda asincronía se construye y consume con `new Promise()`, `.then()`, `.catch()` y `Promise.all()`.
3. **Despliegue:** el producto final debe funcionar en GitHub Pages mediante HTTPS, tanto en computadora como en teléfonos Android y iOS.
4. **Rutas relativas:** usar `./` para recursos y navegación. GitHub Pages puede alojar el sitio bajo la ruta del repositorio; no depender de rutas absolutas desde `/`.
5. **Privacidad y permisos:** no pedir ubicación ni cámara al iniciar. Explicar el propósito en una tarjeta de pre-permiso y solicitar el acceso solo tras una acción explícita del técnico.
6. **Trabajo colaborativo:** acordar contratos entre módulos, trabajar en archivos separados cuando sea posible y conservar commits identificables que reflejen la participación de las cinco personas.

## 4. Alcance y recorrido del usuario

El flujo de trabajo esperado es:

1. El técnico abre la PWA instalada o el sitio y consulta parcelas, cultivos y catálogo de plagas que se hayan almacenado para uso offline.
2. Selecciona parcela, técnico y tipo de plaga, y captura el porcentaje de afectación y los datos necesarios del recorrido.
3. Lee la explicación de privacidad y acepta iniciar la captura de ubicación y cámara.
4. La app valida precisión GPS y pertenencia al predio, o solicita el plan B manual si el GPS falla.
5. El técnico captura de una a dos fotografías en vivo. La app las comprime antes de guardarlas.
6. El motor aplica severidad y reglas de cuarentena. Para casos moderados o críticos crea la orden de tratamiento y calcula la cantidad de insumo.
7. El reporte y la orden se guardan localmente en estado pendiente cuando no hay conexión.
8. Al volver la conexión, el sistema intenta sincronizar la cola, actualiza los estados y avisa a las pestañas activas.
9. El tablero resume contingencias activas por cultivo y muestra el estado disponible de los reportes.

## 5. Entidades y datos

El sistema debe modelar cinco entidades principales. El equipo acordará el esquema final de campos, claves e índices antes de integrarlas. Los siguientes nombres y atributos vienen del enunciado; cualquier campo adicional debe documentarse.

| Entidad | Almacenamiento | Datos mencionados en el enunciado |
|---|---|---|
| `Parcelas` | Cache API con TTL 24 h e IndexedDB | `idParcela`, `nombrePredio`, `productorTitular`, `tipoCultivo` (por ejemplo `cana`), `superficieHectareas`, `latitudCentro`, `longitudCentro`, `radioMaxMetros` |
| `TecnicosAgronomos` | Cache API con TTL 24 h | `idTecnico`, `nombreCompleto`, `cedulaProfesional`, `zonaAsignada` |
| `TiposPlaga` | Cache API con TTL 24 h e IndexedDB | `codigoPlaga`, `nombreComun`, `nombreCientifico`, `cultivoAfectado`, `esCuarentenaria`, `imagenReferenciaUrl`, `insumoRecomendado`, `dosisPorHectarea` |
| `ReporteCampo` | IndexedDB, store `outbox_hallazgos` | `folioHallazgo`, `idParcela`, `idTecnico`, `codigoPlaga`, `timestampCaptura`, `coordenadasFoco` (`lat`, `lng`, `precisionMetros`), validación de parcela (`dentro_predio`/`fuera_predio`), `porcentajeAfectacion`, severidad, evidencia fotográfica, estado de sincronización y banderas de confirmación requeridas |
| `OrdenTratamiento` | IndexedDB, store `bitacora_tratamientos` | `folioOrden`, `folioHallazgoOrigen`, `hectareasATratar`, `insumoSugerido`, `cantidadTotalInsumo`, `requiereCuarentena`, `estatusAplicacion` (inicia como `pendiente_aplicar`) |

La captura de GPS fallida puede requerir el número manual de surco/cuadrante según RN-01. La evidencia almacenada debe ser la versión comprimida, no una imagen original pesada.

## 6. Reglas de negocio obligatorias

Estas reglas se identifican como RN-01 a RN-07 para que el equipo y las IAs usen los mismos nombres. Deben validarse antes de guardar un hallazgo cuando corresponda.

### RN-01 — Georreferenciación obligatoria

- Invocar `geo-helper.js` con alta precisión: `enableHighAccuracy: true`.
- Si `accuracy > 25` metros, advertir al técnico para esperar estabilización o confirmar explícitamente la lectura. Si confirma, guardar la bandera `baja_precision_gps`.
- Si el GPS falla por completo, activar el plan B y pedir el número de surco/cuadrante de la parcela.

### RN-02 — Pertenencia al predio

- Cuando las coordenadas sean válidas (`accuracy <= 25 m`), calcular la distancia entre el punto del hallazgo y el centroide de la parcela (`latitudCentro`, `longitudCentro`).
- Si la distancia excede `radioMaxMetros`, marcar el reporte `fuera_predio` y pedir confirmación explícita de que puede tratarse de un foco colindante antes de guardar.

### RN-03 — Evidencia fotográfica obligatoria

- No guardar un reporte sin al menos una fotografía capturada en vivo mediante `camera-helper.js`.
- Máximo dos fotografías: una de detalle de hoja/tallo y otra panorámica del surco.
- Mostrar primero la tarjeta de pre-permiso ético. No sustituir la evidencia en vivo por una selección del carrete.

### RN-04 — Compresión de fotografías

- Antes de guardar en IndexedDB, redimensionar cada foto en un `<canvas>` oculto a un máximo de 800 px de ancho.
- Convertir a JPEG con calidad `0.7`.

### RN-05 — Severidad y alerta cuarentenaria

Clasificar automáticamente con `porcentajeAfectacion`:

- Del 1% al 15%: `leve`.
- Del 16% al 40%: `moderado`.
- Mayor al 40%: `critico`.
- Si `plaga.esCuarentenaria === true`, la severidad es `critico` sin importar que el porcentaje sea bajo; activar alerta visual roja y `requiereCuarentena: true`.

### RN-06 — Dosis y orden de tratamiento

- Al guardar un reporte con severidad `moderado` o `critico`, generar automáticamente una `OrdenTratamiento`.
- Calcular la cantidad con `parcela.superficieHectareas * plaga.dosisPorHectarea`, o aplicar la dosis proporcional sobre el área afectada seleccionada.
- No permitir alterar manualmente la fórmula agronómica ni el resultado calculado.

### RN-07 — Inmutabilidad posterior a la sincronización

- Cuando el reporte pase de `pendiente` a `sincronizado` en IndexedDB, bloquear la edición de sus coordenadas, fotografías y porcentajes originales.
- Después de sincronizar, solo se puede actualizar `estatusAplicacion` de la orden de tratamiento.

## 7. Requisitos de la PWA

### Instalación y compatibilidad

- Crear `manifest.json` con `display: "standalone"`, `start_url: "./index.html"`, `scope: "./"` e iconos PNG exactos de 192×192 y 512×512.
- Capturar `beforeinstallprompt` para ofrecer instalación directa en Android/Chrome.
- Detectar iOS/Safari y mostrar instrucciones para instalación manual: **Compartir → Agregar a inicio**.
- Incluir `<link rel="apple-touch-icon">`.
- El elemento `<video>` de cámara debe llevar `autoplay`, `playsinline` y `muted` para compatibilidad iOS.

### Service worker y caché

- **App Shell — Cache First:** precargar vistas, estilos, iconos y módulos JS necesarios. Incluir, como mínimo según la arquitectura final, `db-helper.js`, `geo-helper.js`, `camera-helper.js` y `app.js`.
- **Parcelas, guía de plagas e imágenes de referencia — Cache First con TTL:** TTL de 24 horas, registro de tiempo mediante `x-sw-timestamp` y límite máximo de 30 imágenes de referencia.
- **FIFO:** al superar el límite de imágenes, eliminar primero las entradas más antiguas.
- **Boletines regionales y reportes consolidados — Network First:** intentar obtener la versión más actual y usar la última copia cacheada si falla la red.

### IndexedDB y sincronización

- Crear stores `parcelas_productores`, `catalogo_plagas`, `outbox_hallazgos` y `bitacora_tratamientos`.
- Usar promesas explícitas y manejar `onupgradeneeded`, `tx.oncomplete` y errores de transacción.
- En modo offline, poner reportes y órdenes correspondientes en cola con estado `pendiente`.
- Procesar la sincronización con `self.addEventListener('sync')` en `sw.js`, incluso cuando la app esté cerrada si el navegador soporta Background Sync.
- Notificar pestañas abiertas mediante `postMessage`.
- Para navegadores sin `SyncManager`, como respaldo en Safari/iOS, usar `window.addEventListener('online')`.
- Prevenir envíos duplicados si coinciden el evento `sync` y `online`; conservar pendientes si la operación falla.

### Hardware y consentimiento

- Implementar helpers reutilizables `geo-helper.js` y `camera-helper.js`.
- Explicar el propósito antes de llamar `getCurrentPosition()` o `getUserMedia()`.
- Detener todos los `MediaStreamTrack` con `track.stop()` al terminar la captura o cancelar.

## 8. Reparto de trabajo y límites entre módulos

### Isaac — PWA, instalación y caché

Dueño de manifest, metadatos de instalación, App Shell, registro/ciclo de vida del service worker, estrategias de caché, TTL y FIFO. Coordina con Alexis la integración de Background Sync en `sw.js` para evitar conflictos en el mismo archivo.

### Oscar — IndexedDB y persistencia

Dueño de `db-helper.js`, stores, índices, transacciones, Outbox, bitácora y funciones de lectura/guardado/actualización. Expone una API clara para que Alexis sincronice sin editar datos por fuera de sus operaciones.

### Chris — interfaz y flujo de captura

Dueño de pantallas, estilos y estados visibles. Construye la experiencia para seleccionar parcela/plaga, iniciar permisos después de mostrar el pre-permiso, capturar un reporte, mostrar errores, severidad, alertas y estados offline/sincronización. No implementa la validación agronómica, el acceso directo a IndexedDB, GPS, cámara ni compresión; llama las funciones públicas de sus compañeros.

### José Leonardo — geolocalización y cámara

Dueño de `geo-helper.js` y `camera-helper.js`, precisión, plan B, pre-permisos, flujo de cámara, compresión y liberación de recursos. Devuelve datos estructurados para la persistencia y el motor de reglas.

### Alexis — reglas, tratamiento, tablero y sincronización

Dueño del motor RN-02 y RN-05 a RN-06, cálculo de dosis, órdenes, resumen regional y lógica de sincronización; integra RN-02 con las coordenadas de José. Coordina cambios del service worker con Isaac y operaciones de la Outbox con Oscar. Oscar hace cumplir técnicamente la inmutabilidad RN-07 en la capa de persistencia.

## 9. Contratos de integración que el equipo debe acordar

Antes de conectar módulos, dejar por escrito:

- Formato y nombres de funciones públicas para GPS, cámara, IndexedDB, reglas, sincronización y vistas.
- Esquema final de las cinco entidades, claves/folios únicos y estados permitidos.
- Cómo se representan fotos comprimidas en memoria y en IndexedDB.
- Qué valores devuelve la validación GPS/parcela, y qué confirmaciones debe hacer la interfaz.
- Cómo se calculan hectáreas a tratar cuando se elige área afectada proporcional.
- Cómo responde el backend o API simulada y qué se considera una sincronización confirmada.
- Qué mensajes envía `postMessage` a la interfaz.
- Qué archivos modifica cada integrante, especialmente `sw.js`, `index.html` y `app.js`.

Mantener la lógica de negocio en funciones de negocio y la presentación en la interfaz. Evitar que dos módulos implementen la misma regla con resultados distintos.

## 10. Entregables y evaluación

### Entregables

1. Repositorio público en GitHub con código modular en JavaScript vanilla.
2. Historial de commits que muestre la participación de los **cinco** integrantes. El texto original menciona cuatro; para este equipo debe documentarse la realidad de cinco.
3. `README.md` que explique stores de IndexedDB, reglas fitosanitarias, estrategias de caché, ejecución, despliegue y decisiones relevantes.
4. Sitio funcional en GitHub Pages mediante HTTPS, auditable en Chrome DevTools y sin errores por rutas relativas.

### Demostración grupal

El enunciado asigna cinco minutos a la demostración del equipo completo:

1. Instalar la PWA en Android o iPhone.
2. Activar modo avión físico.
3. Consultar la guía visual cacheada y registrar un hallazgo offline.
4. Mostrar precisión GPS y su validación, pre-permiso, foto comprimida, severidad/cuarentena y escritura en IndexedDB.
5. Cerrar la PWA, desactivar modo avión y demostrar sincronización automática al volver la conexión.

### Defensa individual

El enunciado asigna 90 segundos por integrante. Para cinco integrantes, planeen 7 minutos y 30 segundos en total para esta parte, además de los cinco minutos de demostración grupal, salvo que el docente indique otro formato. Cada persona debe defender su módulo y poder explicar o modificar un caso en vivo.

## 11. Instrucciones para asistentes de IA

Al ayudar con este proyecto:

- Respeta todas las restricciones técnicas y las RN-01 a RN-07.
- Identifica qué integrante/módulo solicita el trabajo y modifica solo su responsabilidad salvo que el equipo pida una integración compartida.
- Antes de inventar contratos, revisa los contratos ya acordados por el equipo; si no existen, propone uno simple y explícito.
- No agregues frameworks, librerías prohibidas, `async`/`await`, rutas absolutas ni permisos automáticos.
- No cambies silenciosamente requisitos ni fórmulas agronómicas. Señala contradicciones y pide una decisión cuando afecten el comportamiento.
- Evita duplicar reglas entre interfaz, persistencia y motor de negocio.
- Mantén compatibilidad con GitHub Pages y con pantallas móviles.
- Explica qué archivos cambiaste y cómo se integra el resultado con los otros módulos.

## 12. Criterio global de éxito

El equipo puede instalar y abrir la aplicación en un teléfono, trabajar sin señal consultando el catálogo cacheado, registrar una incidencia con datos y evidencia válidos, aplicar las reglas de severidad y tratamiento, guardar el trabajo en IndexedDB, cerrar la app y sincronizar al recuperar la conexión. Cada integrante puede explicar con claridad su parte y las interfaces entre módulos funcionan sin duplicar ni contradecir las reglas.
