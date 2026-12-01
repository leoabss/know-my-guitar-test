# Know My Guitar

Juego web para aprender el diapasón de la guitarra tocando una guitarra real.
El juego escucha lo que tocas (micrófono o interfaz de audio USB), detecta la nota
y su octava, y comprueba si es correcta.

Todo está en un solo archivo: `index.html` (sin dependencias externas).

## Cómo abrirlo

El navegador solo permite usar el micrófono en **HTTPS** o en **localhost**:

```bash
python3 -m http.server 8000
```

Luego abre <http://localhost:8000>. Abriendo el archivo directamente (`file://`)
también puedes jugar en **modo sin audio** (clic en el diapasón).

## Modos

- **Encuentra la tónica**: toca la nota pedida en todas sus posiciones, cuerda por cuerda.
- **⚡ Desafío — Encuentra la tónica**: lo mismo, con metrónomo (una posición por pulso).
- **🧪 Prueba (beta) — Laboratorio de acordes**: compón progresiones con acordes de la escala,
  la relativa, la paralela, los modos y recursos armónicos (dominantes secundarias, ii–V,
  sustitutos tritonales, disminuidos de paso, napolitano, mediantes…), escúchalas, mira su
  pentagrama y entiende de dónde sale cada acorde. Incluye guía de teoría y consejero.
- Próximamente: una nota en todas las cuerdas, intervalos, escalas, arpegios.

## Estructura del código (dentro de `index.html`)

| Módulo | Función |
| --- | --- |
| `Music` | Nombres de notas, afinaciones (`TUNINGS`), cálculo de posiciones |
| `Settings` | Ajustes persistentes en `localStorage` |
| `PitchDetect` | Algoritmo YIN (70–1400 Hz) y `NoteTracker` (estabilidad, ataque, armónicos) |
| `AudioEngine` | Dispositivos, `getUserMedia` sin procesamiento de voz, canal, nivel |
| `NoteBus` | Eventos de notas aceptadas (audio real o clic simulado) |
| `Fretboard` | Diapasón SVG compartido (19–24 trastes, zurdos, marcas) |
| `MODES` | Registro de modos. Cada modo implementa `renderSetup()` y `start()` |
| `Metronome` | Metrónomo compartido (desafíos y laboratorio) |
| `Harmony`, `Staff`, `LabSynth`, `LAB_GUIDE`, `ChordLab` | Laboratorio de acordes: teoría con ortografía correcta, pentagrama SVG, sonido, contenido de la guía y pantalla |

Para agregar un modo nuevo: crea un objeto como `TonicMode` y añádelo a `MODES`.
Para agregar una afinación: añade una entrada a `Music.TUNINGS`.
