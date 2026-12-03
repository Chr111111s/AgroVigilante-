# Asignación de proyecto — Christian Jesús Avilés Sotelo (Chris)

## Módulo a cargo
**Interfaz de usuario y flujo de captura de hallazgos.** Este es el módulo más acotado: construyes las pantallas y conectas los controles con las funciones que entreguen tus compañeros. No necesitas implementar GPS, cámara, IndexedDB, sincronización ni cálculos agronómicos.

## Objetivo
Crear una interfaz clara, móvil y usable bajo el sol para consultar parcelas/plagas, iniciar un reporte, guiar al técnico durante la captura y mostrar el resultado y el estado offline/sincronización.

## Archivos sugeridos
- `styles.css`
- `ui.js` o vistas HTML/plantillas que el equipo acuerde
- Ajustes de interfaz en `index.html` coordinados con Isaac

## Indicaciones de implementación
1. Diseña pantallas simples de alto contraste y texto legible en exteriores. Prioriza botones grandes, etiquetas claras y formularios cómodos en teléfono.
2. Implementa las vistas necesarias: inicio/estado de conexión, selección de parcela, consulta de guía de plagas, formulario de hallazgo, resumen del reporte, lista de pendientes/alertas y tablero visible para el usuario.
3. En el formulario muestra campos como parcela, técnico, plaga, porcentaje de afectación y hectáreas a tratar cuando apliquen. No calcules severidad ni dosis en la interfaz: solicita el resultado al módulo de Alexis.
4. Presenta la tarjeta explicativa de pre-permiso antes de pedir ubicación o cámara. El botón explícito de continuar invoca las funciones de José; nunca solicites permisos al cargar la app.
5. Muestra con claridad los mensajes que devuelvan los módulos: GPS preciso o de baja precisión, fuera de predio, solicitud de foto, reporte guardado como pendiente, alerta cuarentenaria y sincronización completada.
6. Permite una o dos fotos como evidencia. La captura, compresión y liberación de cámara las maneja José; la interfaz solo muestra previsualización/estado y llama el contrato acordado.
7. Deshabilita el envío cuando falten datos obligatorios. Los errores deben aparecer junto al campo o como mensaje entendible, sin borrar lo capturado.
8. No edites directamente IndexedDB. Llama las funciones públicas de `db-helper.js`, GPS/cámara y reglas a través de una interfaz acordada. Mantén el JavaScript vanilla y sin `async`/`await`.
9. Asegura uso responsivo en pantalla pequeña y que las instrucciones/estados se entiendan sin depender solo de color (por ejemplo, texto e icono junto a alerta roja).

## Reglas de negocio que debes reflejar en pantalla
La lógica pertenece a Alexis, Oscar o José según el caso; tu tarea es impedir confusión y presentar sus resultados:
- No dejar enviar sin ubicación resuelta según RN-01 y al menos 1 foto en vivo según RN-03.
- Si el GPS tiene precisión mayor a 25 m, mostrar advertencia y pedir confirmación explícita de baja precisión; si falla, mostrar el plan B de surco/cuadrante.
- Si el foco está fuera del predio, presentar la confirmación requerida antes de guardar.
- Mostrar severidad leve/moderada/crítica y cuarentena según el resultado recibido; una plaga cuarentenaria debe destacarse aunque el porcentaje sea bajo.
- Mostrar que datos originales de reportes sincronizados ya no se pueden editar.

## Contrato con el equipo
Solicita temprano a cada integrante la lista/nombre de funciones que expondrá y acuerden los datos de entrada/salida. Entrega a Alexis el flujo/campos del formulario; usa mensajes de José para ubicación/fotos; usa operaciones de Oscar para guardar/listar; recibe del service worker los avisos de conectividad y sincronización.

## Criterio de terminado
El flujo se puede completar desde un teléfono: elegir parcela y plaga, revisar pre-permisos, capturar datos, revisar mensajes, guardar offline y consultar el estado del reporte. La interfaz no duplica reglas ni fórmulas.

## Defensa individual
Explica el recorrido de una captura, cómo muestras errores y estados offline, y cómo la interfaz respeta el consentimiento antes de abrir cámara o ubicación.

## Restricciones comunes del proyecto
JavaScript vanilla; sin React/Angular/Vue ni librerías PWA/DB; asincronía con `new Promise()`, `.then()`, `.catch()` y `Promise.all()` (no `async`/`await`); GitHub Pages con HTTPS y rutas relativas. Coordina interfaces antes de integrar; conserva commits que identifiquen tu aportación.
