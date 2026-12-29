<p align="center">
  <img src="https://raw.githubusercontent.com/AndyCG03/andy_clemente_portfolio/main/public/projects/card-vidcrush.webp" alt="VidCrush Pro" width="100%">
</p>

<h1 align="center">VidCrush Pro</h1>

<p align="center">Compresor de video y creador de GIF para la terminal</p>

VidCrush Pro es un script de Bash que usa FFmpeg para comprimir videos y crear GIF optimizados. Procesa un archivo o una carpeta completa, y los videos no salen de tu equipo.

## Requisitos

- **Bash.** En Windows usa [Git Bash](https://git-scm.com/downloads); el script no funciona en CMD ni en PowerShell.
- **FFmpeg.**
  - Windows: descárgalo de [gyan.dev](https://www.gyan.dev/ffmpeg/builds/) y agrega la carpeta `bin` al PATH.
  - Linux: `sudo apt install ffmpeg`
  - macOS: `brew install ffmpeg`

Si no quieres instalar FFmpeg en Windows, pon la carpeta `ffmpeg` junto al script:

```
tu-carpeta/
├── vidcrush_pro.sh
└── ffmpeg/
    └── bin/
        ├── ffmpeg.exe
        └── ffprobe.exe
```

## Uso

| Modo | Comando | Resultado |
|---|---|---|
| Interactivo | `bash vidcrush_pro.sh` | Abre el menú |
| Un video | `bash vidcrush_pro.sh video.mp4` | `video_comprimido.mp4` |
| Solo GIF | `bash vidcrush_pro.sh video.mp4 gif` | `video.gif` |
| Ambos | `bash vidcrush_pro.sh video.mp4 ambos` | Video comprimido y GIF |

### Carpeta completa

1. Ejecuta `bash vidcrush_pro.sh` y elige la opción 1.
2. Arrastra la carpeta a la terminal.
3. Elige comprimir, crear GIF o ambos.

El script crea dos carpetas dentro de la tuya:

```
tu-carpeta/
├── VIDEOS_COMPRIMIDOS/   # Videos y GIF generados
└── LOGS_VIDCRUSH/        # Historial de cada sesión
```

## Configuración por defecto

Todo se puede cambiar desde la opción 5 del menú.

| Parámetro | Valor | Función |
|---|---|---|
| CRF | 35 | Calidad, de 18 a 51 (menor es mejor) |
| Ancho máximo | 720p | Escala automática |
| FPS | 24 | Fotogramas por segundo |
| Audio | 64k | Bitrate de audio |
| Ancho del GIF | 480 px | Resolución del GIF |
| FPS del GIF | 10 | Fluidez del GIF |
| Duración del GIF | 30 s | Máximo por video |

### Ajustes recomendados

| Objetivo | Configuración |
|---|---|
| Máxima compresión | CRF 45, 15 FPS, audio 32k |
| Mejor calidad | CRF 18, preset `slow` |
| WhatsApp y redes | CRF 32, 720p |
| GIF pequeño | 320 px de ancho, 6 FPS |
| Más velocidad | Preset `ultrafast` |

## Solución de problemas

| Problema | Solución |
|---|---|
| No se reconoce el comando | Abre Git Bash en lugar de CMD o PowerShell |
| `ffmpeg` no encontrado | Instálalo o usa la versión portátil junto al script |
| Permiso denegado | Ejecuta `bash vidcrush_pro.sh` |
| No encuentra videos | Comprueba que estén en la carpeta que arrastraste |
| El GIF pesa mucho | Baja a 320 px de ancho y 6 FPS |

---

<p align="center">
  <sub>Desarrollado por <a href="https://andyclemente.com"><b>Andy Clemente Gago</b></a><br>
  <a href="https://andyclemente.com">andyclemente.com</a> · <a href="https://github.com/AndyCG03">GitHub</a> · <a href="https://www.linkedin.com/in/andy-clemente-gago/">LinkedIn</a></sub>
</p>
