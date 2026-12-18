# Changas - App Móvil y Web (GitHub Pages + APK)

Este repositorio contiene la versión actualizada de **Changas** (anteriormente AlToque) con diseño estilo **iOS Glassmorphism**, lista para publicar en **GitHub Pages** y convertir a **.apk** instalable para Android o instalar como PWA en iOS.

## Novedades incluidas
- **Identidad actualizada:** renombrada a **Changas** con nuevo ícono `icon.svg`.
- **Autenticación completa:** Iniciar sesión y Crear cuenta con Email/Contraseña, **Celular (+54 9) + SMS OTP** (código demo: `1234`), **Google**, **Facebook** o acceso rápido demo.
- **Dos modos estrictamente separados:**
  - **Modo 1 — Contratar:** Mis tareas publicadas, creación de **Nueva tarea manual** (con categorías, fotos y precio sugerido) y directorio de **Servicios ofrecidos (Premium)** ordenado estrictamente: *Diamante → Oro (sin importar valoración) → Plata (por mejor valoración)*.
  - **Modo 2 — Trabajar:** Anuncios de trabajos disponibles (sin poder contratar) y sección **Modo Premium** con cotización directa por WhatsApp al `5493525632128`.
- **Comisión 5% para ambos lados:** desglose en vivo (+5% cliente / -5% trabajador) en el modal de contraoferta y en **Acuerdo blindado**.
- **Flujo completo:** Perfil del trabajador, **Acuerdo blindado** con adicionales acordados, **Changa en curso** con PIN de seguridad (`4829`), **Calificación mutua**, **Reseñas y Mediación** con derecho a réplica y **Editor completo de perfil** guardado en `localStorage`.

## Paso 1: Subir a un nuevo repositorio en GitHub y activar Pages
1. Creá un repositorio nuevo en GitHub (por ejemplo: `changas-app`) en modo **Public**.
2. Subí estos archivos a la raíz del repositorio: `index.html`, `manifest.json`, `sw.js`, `icon.svg` y `README.md`.
3. Andá a **Settings → Pages**.
4. En **Build and deployment → Source**, elegí **Deploy from a branch**.
5. Seleccioná la rama `main` y la carpeta `/ (root)`, y tocá **Save**.
6. En 1–2 minutos tendrás tu enlace público (`https://tu-usuario.github.io/changas-app/`).

## Paso 2: Instalar en celular o generar el `.apk`
- **PWA rápida (Android / iOS):** abrí el enlace de GitHub Pages en Chrome (Android) o Safari (iOS) y elegí **Agregar a la pantalla de inicio / Instalar app**.
- **Archivo `.apk` con PWABuilder:**
  1. Entrá a [PWABuilder.com](https://www.pwabuilder.com/).
  2. Pegá la URL de tu GitHub Pages.
  3. Tocá **Package for stores → Android → Generate Package** y descargá el `.apk` instalable.
