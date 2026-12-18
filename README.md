# Stream Radio

**Stream Radio** es una aplicación de escritorio para Windows, construida con Electron, que permite transmitir radio en vivo desde un micrófono o consola hacia Zeno.fm y servidores Centova Cast. La aplicación combina captura de audio nativa, FFmpeg, biblioteca de pistas, transiciones, grabación local opcional, monitorización profesional y actualización automática desde GitHub.

> **Versión actual: v1.4.0**

[Repositorio principal](https://github.com/jhersara/Stream-Unirradio) · [Releases](https://github.com/jhersara/Stream-Unirradio/releases)

## Capturas de la aplicación

La interfaz utiliza una identidad editorial oscura con acentos azules, controles de emisión visibles y navegación adaptable a ventanas pequeñas.

### Centro de emisión

![Centro de emisión de Stream Radio](docs/screenshots/estudio.png)

El Centro de emisión muestra el estado de la sesión, el contador, el vúmetro segmentado, el monitor de señal, el ecualizador y los controles principales de Iniciar, Pausar/Reanudar y Detener.

### Biblioteca de pistas

![Biblioteca de pistas de Stream Radio](docs/screenshots/biblioteca.png)

La Biblioteca conserva las pistas importadas dentro del almacenamiento de la aplicación y permite reproducir una preescucha antes de utilizar una pista como intro, outro o clip de Podcast Studio.

### Configuración

![Configuración de Stream Radio](docs/screenshots/configuracion.png)

La configuración utiliza un selector de proveedor y campos dinámicos. Los datos sensibles se pueden mostrar u ocultar, copiar y validar antes de comenzar una transmisión.

### Navegación responsive

![Navegación responsive de Stream Radio](docs/screenshots/navegacion-responsive.png)

En ventanas pequeñas, la navegación lateral se transforma en un menú desplegable sobre el contenido y la barra superior conserva los controles esenciales de emisión.

## Novedades de la v1.4.0

Esta versión reorganiza el proceso principal y reduce el consumo de recursos durante la emisión.

### Rendimiento

- **Vúmetro y espectro en el proceso principal.** Se eliminó el worker thread. El cálculo usa vistas `Int16Array` y tablas precalculadas de FFT, y cuesta unos 130 µs por llamada.
- **Menos copias de audio.** Cada bloque capturado se copia una sola vez y la ganancia se aplica en sitio con saturación.
- **Métricas solo cuando se ven.** Con la ventana minimizada solo se vigila el aire muerto, una vez por segundo. Vúmetro y espectro viajan en un único mensaje IPC.
- **Disco sin bloqueos.** Configuración, historial, programación, biblioteca y episodios se mantienen en memoria y se escriben de forma asíncrona y atómica. El programador ya no lee disco cada 20 segundos.
- **Formas de onda en caché.** Podcast Studio ya no lanza un FFmpeg por clip en cada redibujado del timeline.
- **Menos memoria retenida.** El intro decodificado se libera tras usarse y los outros de más de 120 s no se pre-decodifican durante toda la sesión.
- **Arranque más ligero.** `electron-updater` se carga bajo demanda y los procesos FFmpeg de análisis y exportación corren con prioridad baja.
- **Instalador más pequeño.** Solo se incluye `ffmpeg.exe` (sin `ffplay` ni `ffprobe`) y únicamente los idiomas español e inglés de Electron.

### Estabilidad

- Tras una reconexión, el encoder recibe audio de nuevo; antes podía quedar bloqueado por contrapresión heredada.
- Detener durante la conexión inicial cancela el arranque.
- Una grabación local pendiente de guardar ya no impide iniciar otra transmisión: se guarda en la carpeta predeterminada.
- El diálogo de guardado de la grabación vuelve a mostrarse al detener una transmisión grabada.
- Un error de pipe (`EPIPE`) en el encoder o la grabación ya no puede interrumpir el proceso principal.

### Arquitectura

- `ffmpeg-stream.js` se dividió en módulos dentro de `src/main/services/stream/`.
- El proceso principal se organiza en `app/`, `ipc/`, `services/`, `stores/` y `utils/`.
- La ventana usa `sandbox: true` y se muestra al primer pintado.
- Los manejadores IPC se registran una sola vez.

## Funciones principales

| Área | Funcionalidad |
|---|---|
| Emisión en vivo | Conexión a Zeno.fm y Centova Cast mediante Icecast o SHOUTcast. |
| Motor de audio | Captura nativa con `naudiodon` y procesamiento con FFmpeg. |
| Transiciones | Intro antes de abrir el micrófono y outro diferido al detener la sesión. |
| Pausa | Pausa y reanudación manteniendo la conexión activa y enviando silencio controlado. |
| Grabación local | Confirmación opcional al iniciar; al detener permite definir nombre y carpeta mediante un selector de guardado, con una carpeta local de la aplicación como destino predeterminado. |
| Preescucha | Reproducción local mediante un protocolo de archivo seguro; no convierte pistas completas a base64 ni carga todo el audio en memoria. |
| Biblioteca | Importación múltiple, almacenamiento persistente, eliminación y preescucha. |
| Podcast Studio | Episodios, grabación de voz, clips, línea de tiempo, exportación MP3, ducking y medición opcional. |
| Monitorización | Vúmetro, pico retenido, RMS, estéreo L/R, clip y ecualizador de 24 bandas. |
| Actualizaciones | Detección desde GitHub, progreso 0–100%, estado persistente y reinicio para instalar. |
| Responsive | Barra superior y menú desplegable para distintos tamaños de ventana. |

## Proveedores de streaming

Selecciona el proveedor en **Configuración** según los datos que aparecen en el panel de conexiones de fuente de tu plataforma.

| Proveedor | Protocolo | Campos principales | Transporte interno |
|---|---|---|---|
| Zeno.fm · Icecast | Icecast | Host, puerto, mountpoint, usuario y contraseña | FFmpeg envía directamente al endpoint Icecast. |
| Centova Cast · Icecast | Icecast | Host, puerto, mountpoint, usuario y contraseña | Comparte el perfil Icecast compatible con Zeno. |
| Centova Cast · SHOUTcast | SHOUTcast ICY | Host, puerto, contraseña y Stream ID cuando aplica | FFmpeg codifica a `stdout`; el puente TCP/ICY realiza el handshake y entrega el MP3. |

### Diferencia operativa

Icecast y SHOUTcast cumplen una función semejante, pero no utilizan el mismo protocolo de fuente. En Icecast, FFmpeg puede conectarse directamente usando una URL con mountpoint. En SHOUTcast, la aplicación separa la codificación MP3 del transporte y utiliza `src/main/services/providers/shoutcast-source.js` para autenticar y enviar la fuente mediante el protocolo ICY.

## Flujo de transmisión

El flujo de emisión está diseñado para que la intro ocurra antes de liberar el micrófono al operador.

```text
Validar configuración
        ↓
Conectar al proveedor seleccionado
        ↓
Iniciar encoder FFmpeg
        ↓
Reproducir intro completa
        ↓
Abrir captura de micrófono · EN VIVO
        ↓
Pausar/Reanudar sin cerrar conexión, si es necesario
        ↓
Detener captura de micrófono
        ↓
Reproducir outro
        ↓
Cerrar la conexión cuando faltan 2 segundos
        ↓
Guardar historial y finalizar la grabación local opcional
```

Zeno.fm y algunos servicios de AutoDJ pueden introducir una latencia de varios segundos al detectar el cambio entre programación automática y fuente en vivo. Esa latencia pertenece al servicio receptor y no significa que el encoder local haya comenzado tarde.

## Grabación local durante una transmisión

Al pulsar **Iniciar**, Stream Radio pregunta si también se desea guardar una copia local. Si se responde afirmativamente, la aplicación crea un segundo proceso FFmpeg que recibe una copia del audio de intro, voz y outro.

La grabación local se inicia después de confirmar que el encoder principal está preparado. Su presión de escritura se controla de forma independiente para que una grabación lenta no detenga la emisión en vivo. Si el grabador local falla, la transmisión continúa y el incidente queda registrado en la actividad.

Los archivos se guardan por defecto en una carpeta local de datos de la aplicación, evitando rutas redirigidas a OneDrive que pueden tardar demasiado durante una operación de archivo:

```text
%APPDATA%/Stream Radio/Stream Radio - Grabaciones/
```

El usuario puede seleccionar otra carpeta desde el formulario integrado de guardado. Las operaciones de acceso, creación, movimiento y copia tienen límites de tiempo para que una unidad lenta o una carpeta de red no congele la interfaz ni la transmisión.

## Podcast Studio

Podcast Studio está organizado como un flujo guiado:

1. **Graba o añade clips.** Usa la captura directa de voz o selecciona recursos de la Biblioteca.
2. **Ordena la historia.** Arrastra los clips y utiliza la preescucha de cada segmento.
3. **Guarda y exporta.** Conserva el borrador y genera un MP3 cuando el episodio esté listo.

Las funciones profesionales, como ducking automático, RMS, LUFS, fades, recorte IN/OUT, volumen por segmento y automatización por envolvente, permanecen disponibles dentro de paneles avanzados plegables para no sobrecargar la primera vista.

## Auto-updater en producción

La aplicación utiliza `electron-updater` y los Releases del repositorio de GitHub. Cuando detecta una versión nueva, la vista **Información** muestra el ciclo completo:

| Estado | Visualización |
|---|---|
| Comprobando | Estado de consulta al repositorio. |
| Disponible | Nueva versión encontrada y descarga preparada. |
| Descargando | Porcentaje, barra, MB transferidos y velocidad. |
| Descargada | Barra conservada al 100%, estado “Lista para instalar” y botón de reinicio. |
| Error | Mensaje de diagnóstico y posibilidad de volver a comprobar. |

El último estado se conserva en el proceso principal para que no se pierda si la descarga termina antes de que la interfaz termine de cargar.

## Arquitectura

```text
Renderer (HTML/CSS/JS)
        │
        ▼
Preload · contextBridge seguro
        │
        ▼
IPC · ipc/register.js y handlers por área
        │
        ├── services/stream/      transmisión, pausa, intro, outro, reconexión y grabación
        ├── services/audio/       captura nativa, DSP (vúmetro, espectro) y utilidades PCM
        ├── services/providers/   perfiles Zeno/Icecast/Centova y puente SHOUTcast
        ├── services/podcast/     grabación de voz, exportación y medición
        ├── services/media/       biblioteca, análisis con FFmpeg y preescucha
        ├── services/scheduler/   programación automática
        ├── services/updater/     actualizaciones desde GitHub
        └── stores/               configuración (contraseña cifrada), historial, programación y podcast
```

La interfaz utiliza `contextIsolation` y expone únicamente APIs controladas a través de `src/preload/preload.js`. La contraseña de transmisión se cifra con `safeStorage` en Windows antes de guardarse en la configuración local.

## Estructura del proyecto

```text
Stream-Unirradio/
├── package.json
├── README.md
├── CHANGELOG.md
├── resources/
│   ├── icon.ico
│   └── ffmpeg/              # Recursos locales para construir el instalador
├── docs/
│   └── screenshots/         # Capturas públicas de documentación
└── src/
    ├── main/
    │   ├── main.js
    │   ├── app/             # ventana, protocolo streamradio://, diagnóstico
    │   ├── ipc/             # canales IPC: register.js, events.js y handlers/
    │   ├── services/
    │   │   ├── audio/       # capture, dsp, pcm
    │   │   ├── stream/      # lifecycle, connection, output, live-metrics...
    │   │   ├── providers/   # radio-providers, shoutcast-source
    │   │   ├── podcast/     # recorder, exporter, metrics
    │   │   ├── media/       # library, probe, preview-store
    │   │   ├── scheduler/
    │   │   └── updater/
    │   ├── stores/          # json-store, settings, history, schedule, podcast
    │   └── utils/           # paths, process, limiter, fs
    ├── preload/
    │   └── preload.js
    └── renderer/
        ├── index.html
        ├── renderer.js
        ├── styles.css
        ├── icons.js
        └── sound-fx.js
```

## Instalación para desarrollo

El proyecto requiere Windows, Node.js, herramientas de compilación compatibles con módulos nativos y los recursos locales de FFmpeg en `resources/ffmpeg/`. `naudiodon` necesita recompilarse para el ABI de Electron.

```bash
git clone https://github.com/jhersara/Stream-Unirradio.git
cd Stream-Unirradio
npm install
npm start
```

Para ejecutar el modo de prueba con GPU desactivada:

```bash
npm start -- --disable-gpu
```

## Construcción del instalador

El instalador NSIS se genera dentro de `dist/`. El binario de FFmpeg se incluye como recurso del instalador, pero se mantiene fuera del repositorio mediante `.gitignore` por su tamaño.

```bash
npm run dist
```

Para construir y publicar mediante la configuración de GitHub de `electron-builder`:

```bash
npm run dist:publish
```

El release de Windows contiene normalmente el instalador `.exe`, `latest.yml` y el archivo `.blockmap` utilizado por las actualizaciones diferenciales.

## Pruebas y validación

Los módulos JavaScript se validan con `node --check`. El proyecto también incluye pruebas para los perfiles de proveedores, el puente SHOUTcast y la salida MP3 de FFmpeg.

```bash
node --check src/main/main.js
node --check src/main/services/stream/lifecycle.js
node test-radio-providers.js
node test-shoutcast-source.js
node test-ffmpeg-shoutcast-profile.js
```

Las pruebas de conexión real dependen de las credenciales del servidor de radio. No se deben escribir contraseñas reales en el repositorio, en capturas ni en archivos de configuración compartidos.

## Solución de problemas frecuentes

| Síntoma | Revisión recomendada |
|---|---|
| No conecta con Icecast | Verifica host, puerto, usuario, contraseña y mountpoint copiados desde el panel del proveedor. |
| SHOUTcast rechaza la fuente | Selecciona el proveedor SHOUTcast y revisa el Stream ID cuando el panel lo requiera. |
| La barra de actualización no aparece | Abre Información; el estado descargando debe mostrar porcentaje y la actualización terminada debe conservar la barra al 100%. |
| La grabación local falla | Revisa `%APPDATA%/Stream Radio/Stream Radio - Grabaciones/` o la carpeta elegida en el selector de guardado y el log; un fallo local no debería detener la transmisión. |
| La app se cierra al reproducir una pista | Actualiza a la versión que usa la preescucha por protocolo local; evita cargar copias antiguas de la app mientras instalas la actualización y revisa el log si el archivo fue eliminado. |
| La app parece congelarse al terminar | La emisión debe finalizar sin esperar la copia local. Si una carpeta elegida tarda demasiado, el guardado muestra un error acotado y la ventana permanece disponible para reintentar. |
| Aviso de GPU de Chromium | Es un aviso gráfico de Electron; no implica por sí mismo un fallo de audio. |
| Aviso final de libmp3lame | El mensaje sobre la cola de muestras puede aparecer durante el cierre del encoder y no necesariamente indica una transmisión fallida. |

## Licencia y publicación

El proyecto es privado para uso de UNIR Radio y se distribuye mediante los Releases configurados en GitHub. Consulta las notas completas de la versión en [CHANGELOG.md](CHANGELOG.md) y descarga el instalador desde [Stream Radio v1.4.0](https://github.com/jhersara/Stream-Unirradio/releases/tag/v1.4.0).
