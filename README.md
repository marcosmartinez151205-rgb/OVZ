# OVZ.pro

Grabadora de pantalla sencilla hecha con Electron, HTML, CSS y JavaScript.

## Funciones

- Calidad de 480p, 720p o 1080p
- 15, 24, 30 o 60 FPS
- Formatos WebM, MP4 y MKV (se desactivan los que tu equipo no soporte)
- Audio del sistema o del micrófono
- Pausar y reanudar la grabación
- Vista previa antes de descargar el video

## Requisitos

- [Node.js](https://nodejs.org) 22.12 o superior
- En Windows también se puede usar sin Node.js, con Edge, Chrome o Brave

## Instalación

```bash
git clone https://github.com/marcosmartinez151205-rgb/OVZ.git
cd OVZ
npm install
```

## Uso

| Sistema | Cómo abrirla |
| --- | --- |
| Cualquiera | `npm start` |
| Linux | `./OVZ.pro.sh` (instala las dependencias si faltan) |
| Windows | Doble clic en `OVZ.pro.bat` (se abre en el navegador, sin Electron) |

1. Elige calidad, FPS, formato y audio.
2. Pulsa **Iniciar Grabación** y acepta el permiso para compartir pantalla si aparece.
3. Pulsa **Detener** al terminar y revisa la vista previa.
4. Pulsa **Descargar Video** antes de cerrar la app o empezar otra grabación; si no, se pierde.

## Limitaciones

- Con Electron, el audio del sistema solo está habilitado en Windows.
- El micrófono y el audio del sistema no se mezclan. Si activas ambos, es posible que solo se grabe uno.

## Estructura

```
OVZ/
├── assets/
│   └── icono.ico
├── src/
│   ├── css/styles.css
│   ├── js/script.js      Lógica de grabación
│   └── index.html        Interfaz
├── main.js               Proceso principal de Electron
├── OVZ.pro.bat           Lanzador para Windows
├── OVZ.pro.sh            Lanzador para Linux
├── package.json
└── package-lock.json
```
