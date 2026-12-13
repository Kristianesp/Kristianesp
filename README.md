<div align="center">

# Hola, soy Kristian 👋

**Hago juegos, apps y cacharreo con hardware.**

Juegos para navegador · apps de escritorio en Rust · Android y Android TV · paneles domésticos · dispositivos viejos con segunda vida

[![Web](https://img.shields.io/badge/kristianesp.com-0b1020?style=for-the-badge)](https://www.kristianesp.com)
[![Juega a VBALL](https://img.shields.io/badge/Juega-VBALL-ff7a3d?style=for-the-badge&logo=godotengine&logoColor=white)](https://www.kristianesp.com/vball/)
[![Snake.Bite](https://img.shields.io/badge/Juega-SNAKE.BITE-7bd66a?style=for-the-badge)](https://serpientes.kristianesp.com)
[![Ports](https://img.shields.io/badge/Catálogo-Ports_PC-6c8cff?style=for-the-badge)](https://ports.kristianesp.com)

</div>

---

## 🎮 Juegos

| Proyecto | Qué es | Tecnología | |
|---|---|---|---|
| **VBALL** | Vóley playa arcade 2 contra 2 en 3D low-poly con estética de 32 bits: supertiros con cámara cinematográfica, modo Historia, logros, pase y tienda de aspectos. Teclado, mando y táctil. | Godot 4 · GDScript · Blender | [▶ Jugar](https://www.kristianesp.com/vball/) |
| **SNAKE.BITE** | Serpientes multijugador en HTML5 con salas privadas en tiempo real, perfiles y power-ups. También en APK para Android. | JavaScript · PixiJS · WebSocket · Docker | [▶ Jugar](https://serpientes.kristianesp.com) |
| **K'world Soccer 2026** | Fútbol arcade 5 contra 5 frente a la IA: césped, fútbol sala con vallas y entrenamiento libre. Teclado + ratón o mando. | JavaScript · Phaser 3 | [▶ Jugar](https://www.kristianesp.com/juego/) |
| **V-Ball: Beach Volley Heroes · port nativo** | Port experimental a Windows del clásico de PSX mediante recompilación estática: 1080p interno, geometría de precisión, vista panorámica y filtros CRT. Necesita el disco original. | C · PSXRecomp | privado |

## 🕹️ Retro y ports

- **[Kristian Ports](https://ports.kristianesp.com)** — Catálogo de ports, descompilaciones y recompilaciones de juegos para PC, más una sección de juegos jugables en el navegador. Se actualiza solo a partir de varias fuentes públicas y tiene panel de administración propio. *Python · HTML estático · Docker.*
- **[K'Os Game Launcher](https://github.com/Kristianesp/kos-game-launcher)** — Frontend de juegos para consolas Android portátiles, pensado para mando: biblioteca automática por sistemas, carátulas en 2D o en carrusel 3D, descarga de las que faltan, filtros CRT/LCD y reproductor de música. A 60 fps. *Kotlin · Jetpack Compose.*
- **[Xperiesp](https://github.com/Kristianesp/Xperiesp)** — App de Windows para preparar tus propios juegos para la Xperia Play, con perfiles de compatibilidad por disco. *C# · .NET 10.*
- **Xperia Play en «modo consola»** — Una Xperia Play de 2011 convertida en consola dedicada: sistema aligerado, ajustes de rendimiento al arranque y un launcher propio hecho a medida para Android 2.3.

## 📺 Tele y pantallas de casa

- **Kristianesp TV** — Reproductor de listas IPTV para Android TV / Google TV y Windows con la misma base: inicio tipo streaming, directo con guía, películas y series con fichas, «seguir viendo», favoritos y grupos propios, varios estilos visuales, auto frame rate y actualizaciones desde la propia app. Se vincula con un código, como las plataformas grandes. *Kotlin · Compose for TV · Compose Desktop.*
- **Launcher para la TCL** — Pantalla de inicio alternativa y ligera para Google TV, integrada en la app: hora, entradas HDMI, apps en filas y carpetas, sin recomendaciones ni publicidad. Acompañado de una limpieza reversible de las apps de fábrica.
- **Smart Klock V2** — Un reloj inteligente **Xiaomi X04G** rooteado y reconvertido en panel doméstico, junto a una tablet de pared. Cada pantalla con su perfil: reloj de paletas, fútbol en directo con celebración de gol, consumo de IA, el tiempo, domótica táctil, vídeos enviados desde el PC y un contador de tiempo de juego para peques. Todo configurable desde una web con vista previa en vivo. *FastAPI · Docker · HTML sin framework (WebView 74) · APK mínimas compiladas sin Gradle · extensión de navegador.*

## 🗓️ Productividad

- **[Kalendiario](https://kalendiario.kristianesp.com)** — Mi agenda y centro de productividad: tareas, calendario, notas, proyectos, hábitos, objetivos, radio, Spotify y un inicio de 19 bloques a medida. Web, PWA y app de Windows; con servidor MCP para manejarla desde asistentes de IA. Usa como base [Dayly](https://github.com/PoxiiTV/Dayly) de PoxiiTV. *TypeScript · React · MariaDB · Tauri.*
- **[Kchat](https://chat.kristianesp.com)** — Chat propio nacido de Kalendiario: servidor en Rust, cliente de escritorio y versión web compartiendo el mismo núcleo compilado a WebAssembly. *Rust · axum · SQLite · Tauri 2 · Leptos.*
- **MenusesFIT** *(próximamente)* — Planificador de menús del hogar y seguimiento de alimentación: recetas, menú de 7/14/28 días, diario, compra, despensa y cocina por lotes, con acceso por passkeys. *TypeScript · PostgreSQL · PWA.*
- **[ControlaTusGastos](https://www.controlatusgastos.es/)** — Finanzas personales: cuentas, movimientos importados, suscripciones y simulador de deudas (avalancha / bola de nieve). *React 19 · FastAPI · PostgreSQL.*

## 🖥️ Escritorio

- **BrowKser** — Navegador propio para Windows 11 con una obsesión: **poca RAM y carga ultrarrápida**. Bloqueo de anuncios en dos capas, contraseñas cifradas, grupos de pestañas, PiP, descargas y actualizaciones OTA. *Rust · wry / WebView2 · SQLite.*
- **[Ordenasion](https://github.com/Kristianesp/Ordenasion)** — Organizador de archivos para Windows: qué ocupa espacio, duplicados y biblioteca musical, con interfaz Fluent y vista previa antes de mover nada. *Python · PyQt6.*

## 🤖 IA y agentes

- **Office of Stars** — Gestor de agentes de programación con forma de oficina en pixel-art: cada personaje es un agente (motor, modelo, carpeta y permisos) y sus subagentes orbitan a su alrededor. Arte original generado por código e iluminado en WebGL 2 a 60 fps.
- **IDOL 3D Local** — Estudio local de generación de imagen, vídeo y música sobre ComfyUI en la GPU de casa, con servidor MCP para usarlo desde asistentes.
- **Radar de mercados en modo simulado** — Canal de exploración → filtros → riesgo → ejecutor en papel; sin operaciones reales. *Python.*

## 🔐 Infraestructura y seguridad

- **Docker y Docker Compose** — Empaquetado y despliegue de aplicaciones multicontenedor (web, API, base de datos), redes internas, volúmenes, versiones con vuelta atrás y gestión con Portainer.
- **Cloudflare** — DNS, Tunnels y Zero Trust / Access para publicar servicios sin exponer puertos, con control de acceso por delante de la aplicación.
- **Proxy inverso con nginx** — Enrutado por rutas y subdominios, cabeceras de seguridad, CSP y caché.
- **Autenticación y datos** — Passkeys (WebAuthn), contraseñas con hash scrypt, cifrado AES-GCM de credenciales, tokens por dispositivo y permisos de mínimo privilegio.
- **Linux y automatización** — Administración por SSH, scripts de despliegue y copias de seguridad.

## 🧰 Con qué trabajo

![Rust](https://img.shields.io/badge/Rust-000?style=flat-square&logo=rust)
![TypeScript](https://img.shields.io/badge/TypeScript-3178c6?style=flat-square&logo=typescript&logoColor=white)
![Kotlin](https://img.shields.io/badge/Kotlin-7f52ff?style=flat-square&logo=kotlin&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776ab?style=flat-square&logo=python&logoColor=white)
![Godot](https://img.shields.io/badge/Godot_4-478cbf?style=flat-square&logo=godotengine&logoColor=white)
![React](https://img.shields.io/badge/React-20232a?style=flat-square&logo=react)
![Tauri](https://img.shields.io/badge/Tauri-24c8db?style=flat-square&logo=tauri&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ed?style=flat-square&logo=docker&logoColor=white)
![Cloudflare](https://img.shields.io/badge/Cloudflare-f38020?style=flat-square&logo=cloudflare&logoColor=white)
![nginx](https://img.shields.io/badge/nginx-009639?style=flat-square&logo=nginx&logoColor=white)
![Blender](https://img.shields.io/badge/Blender-e87d0d?style=flat-square&logo=blender&logoColor=white)

<div align="center">
<sub>Varios repositorios son privados: lo que se puede probar está enlazado arriba.</sub>
</div>
