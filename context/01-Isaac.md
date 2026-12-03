# Asignación de proyecto — Isaac Jimenez Barcelata

## Módulo a cargo
**Arquitectura PWA, instalación, App Shell y estrategias de caché.** Eres responsable de que la aplicación pueda abrirse e instalarse y de que sus recursos y catálogos estén disponibles sin conexión.

## Objetivo
Entregar una PWA publicada en GitHub Pages bajo HTTPS, con rutas relativas, App Shell precargado y políticas de caché adecuadas para uso en parcelas sin internet.

## Archivos sugeridos
- `manifest.json`
- `sw.js` (caché y ciclo de vida; coordina la parte de sincronización con Alexis)
- `index.html` (metadatos de instalación y estructura inicial; coordina la vista con Christian)
- Iconos PNG de 192×192 y 512×512
- Una nota de configuración para GitHub Pages

## Indicaciones de implementación
1. Usa JavaScript vanilla y rutas relativas (`./`) en enlaces, recursos y navegación para que funcione en el subdirectorio de GitHub Pages.
2. Configura `manifest.json` con `display: "standalone"`, `start_url: "./index.html"`, `scope: "./"` e iconos de los tamaños requeridos.
3. Captura `beforeinstallprompt` para Android/Chrome. Para iOS/Safari muestra instrucciones visuales: Compartir → Agregar a inicio, y agrega `apple-touch-icon`.
4. En `sw.js`, implementa Cache First para App Shell y recursos estáticos. Precarga todas las vistas, CSS e imports JS acordados con el equipo.
5. Cachea parcelas y catálogo/guía de plagas con TTL de 24 horas. Conserva como máximo 30 imágenes de referencia y elimina primero las más antiguas (FIFO).
6. Usa Network First con fallback de caché para boletines regionales y reportes consolidados.
7. Almacena el estampado de tiempo de entradas dinámicas (`x-sw-timestamp`) y define cómo se actualiza/verifica su TTL.
8. Gestiona cuota y errores de caché sin dejar la aplicación en una pantalla vacía. No solicites permisos de cámara o ubicación al arrancar.
9. Coordina con Oscar los nombres/rutas de recursos y con Alexis los eventos de sincronización del service worker; no dupliques su implementación.

## Reglas y requisitos relacionados
- No usar Workbox ni librerías externas de PWA/base de datos.
- GitHub Pages funciona bajo HTTPS y puede estar publicado bajo una ruta de repositorio: evita rutas absolutas desde `/`.
- App Shell disponible offline; catálogo con TTL/FIFO; boletines priorizan red y caen a caché.
- iOS requiere instrucciones de instalación manual; Android puede ofrecer instalación directa.

## Contrato con el equipo
Entrega a Christian el mecanismo/estado que indica si hay red y si la app está instalada; informa a Oscar qué catálogos se almacenan en Cache API; acuerda con Alexis los mensajes `postMessage` y el evento `sync`.

## Criterio de terminado
Una persona puede abrir la URL de GitHub Pages, instalar la app (o seguir la guía de iOS), recargarla en modo avión y navegar el App Shell y el catálogo previamente cargado. Las rutas funcionan desde un subdirectorio.

## Defensa individual
Explica las estrategias Cache First y Network First, TTL de 24 h, expulsión FIFO de 30 imágenes y cómo verificaste las rutas de GitHub Pages.

## Restricciones comunes del proyecto
JavaScript vanilla; sin frameworks ni librerías PWA/DB; asincronía con `new Promise()`, `.then()`, `.catch()` y `Promise.all()` (no `async`/`await`); despliegue en GitHub Pages con HTTPS y rutas relativas. Coordina interfaces antes de integrar; conserva commits que identifiquen tu aportación.
