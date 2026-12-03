# Asignación de proyecto — José Leonardo

## Módulo a cargo
**Servicios de hardware y evidencia de campo: geolocalización y cámara.** Eres responsable de capturar el foco del hallazgo con sus límites de precisión, obtener evidencia fotográfica con consentimiento y optimizarla para uso offline.

## Objetivo
Entregar helpers independientes que solicite la interfaz únicamente después de explicar al técnico por qué necesita cada permiso.

## Archivos sugeridos
- `geo-helper.js`
- `camera-helper.js`

## Indicaciones de implementación
### Geolocalización (`geo-helper.js`)
1. No pidas permisos al cargar la app. La vista de Christian debe mostrar primero la tarjeta de pre-permiso y llamar el helper tras la acción explícita del técnico.
2. Usa `navigator.geolocation.getCurrentPosition` con `enableHighAccuracy: true` y promesas explícitas (`new Promise`, `.then`, `.catch`; no `async`/`await`).
3. Devuelve latitud, longitud, `accuracy`/`precisionMetros` y timestamp con un formato acordado.
4. Si `accuracy > 25` m, informa que se requiere esperar estabilización o confirmación explícita y conserva la bandera `baja_precision_gps` cuando se confirme.
5. Si el GPS falla, devuelve un estado que active el plan B manual: número de surco/cuadrante. No inventes coordenadas.
6. Para GPS válido, entrega punto y precisión al módulo que valida pertenencia (Alexis) con centroide/radio de la parcela. El resultado puede ser `dentro_predio` o `fuera_predio`; no guardes sin la confirmación indicada.

### Cámara (`camera-helper.js`)
1. Presenta/respeta la tarjeta de pre-permiso antes de `getUserMedia`; Christian controla el momento de invocación.
2. Usa `video` compatible con iOS (`autoplay`, `playsinline`, `muted`) y ofrece captura en vivo de detalle y/o panorámica.
3. Requiere mínimo 1 y máximo 2 fotografías en vivo por reporte. No aceptes que el selector de archivos sustituya esta evidencia obligatoria.
4. Antes de guardar, dibuja cada imagen en un `<canvas>` oculto, redimensiona a un máximo de 800 px de ancho y produce JPEG con calidad 0.7.
5. Devuelve el resultado optimizado en un formato que Oscar pueda persistir en IndexedDB y una vista previa para Christian.
6. Detén todos los `MediaStreamTrack` (`track.stop()`) inmediatamente después de capturar o cancelar, y maneja rechazo de permiso/cámara no disponible con mensajes útiles.

## Reglas de negocio relacionadas
- **RN-01:** alta precisión; umbral de advertencia de 25 m; confirmación explícita de baja precisión o plan B manual si falla GPS.
- **RN-02:** entrega las coordenadas para calcular pertenencia contra el centroide y `radioMaxMetros`; confirmar foco colindante si excede el radio.
- **RN-03:** 1–2 fotografías capturadas en vivo; mostrar pre-permiso ético primero.
- **RN-04:** máximo 800 px de ancho, JPEG calidad 0.7, antes de persistir.
- Liberación explícita de cámara tras captura/cancelación.

## Contrato con el equipo
Acuerda con Christian la forma de invocación y estados/mensajes de cada helper. Acuerda con Oscar cómo representar fotos comprimidas. Devuelve geolocalización al validador de parcela acordado con Alexis.

## Criterio de terminado
En teléfono compatible, el técnico puede aceptar el pre-permiso, obtener ubicación o seguir el plan B, tomar 1–2 fotos, verlas optimizadas y volver a la app sin dejar la cámara encendida. Los fallos de permiso se muestran con claridad.

## Defensa individual
Explica el umbral de 25 m, la confirmación de baja precisión, el plan B, cómo reduces imágenes y cómo liberas el flujo de cámara.

## Restricciones comunes del proyecto
JavaScript vanilla; sin librerías PWA/DB; asincronía con `new Promise()`, `.then()`, `.catch()` y `Promise.all()` (no `async`/`await`); GitHub Pages con HTTPS y rutas relativas. Coordina interfaces antes de integrar; conserva commits que identifiquen tu aportación.
