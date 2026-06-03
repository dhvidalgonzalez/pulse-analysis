# Marcador híbrido de pulsos

Programa en Python para revisar audios segmentados, detectar pulsos, ajustarlos manualmente sobre la forma de onda y exportar los resultados para análisis musical.

El proyecto está pensado para apoyar análisis comparativos de interpretación musical, por ejemplo entre distintas grabaciones de una misma obra. Permite marcar pulsos de forma visual y auditiva, guardar sesiones de trabajo y exportar datos para análisis posterior.

## ¿Qué hace el programa?

El programa permite:

- cargar audios desde una carpeta local;
- detectar y distribuir pulsos automáticamente usando `librosa`;
- ajustar manualmente cada pulso sobre la forma de onda;
- mover pulsos con el mouse o con el teclado;
- reproducir el audio con clicks/beeps sobre cada pulso;
- revisar el audio a velocidad normal o reducida;
- guardar y recuperar sesiones de trabajo en JSON;
- exportar los pulsos a CSV y Excel;
- exportar un audio WAV/MP3 con los clicks de pulso incrustados.

## Estructura de carpetas

El programa espera esta estructura básica:

```text
proyecto/
│
├─ marcador_hibrido_pulsos_actualizado.py
│
├─ audio_segmentado/
│  ├─ ejemplo_1.mp3
│  ├─ ejemplo_2.wav
│  └─ ...
│
└─ entradas_pulsos/
```

La carpeta `audio_segmentado/` es la carpeta de entrada. Ahí se deben colocar los audios que se quieren analizar.

La carpeta `entradas_pulsos/` se crea automáticamente y contiene las salidas del programa.

Dentro de `entradas_pulsos/` se generan subcarpetas como:

```text
entradas_pulsos/
├─ _preview_cache/
├─ _sesiones_trabajo/
└─ audio_con_clicks/
```

## Instalación del ambiente

Se recomienda usar Conda.

Crear el entorno:

```bash
conda create -n pulsos_audio python=3.11 -y
```

Activar el entorno:

```bash
conda activate pulsos_audio
```

Instalar dependencias:

```bash
conda install -c conda-forge numpy scipy librosa pygame matplotlib openpyxl pandas ffmpeg -y
```

Verificar instalación:

```bash
python -c "import librosa, numpy, pygame, scipy, matplotlib, openpyxl, pandas; print('Todo OK')"
```

## Ejecución

Desde la carpeta del proyecto:

```bash
python marcador_hibrido_pulsos_actualizado.py
```

También puedes ejecutar una versión específica, por ejemplo:

```bash
python marcador_hibrido_pulsos_actualizado_v14.py
```

## Flujo de trabajo recomendado

1. Colocar los audios recortados en `audio_segmentado/`.
2. Abrir el programa.
3. Seleccionar el audio desde el panel izquierdo.
4. Indicar el número de pulsos esperado.
5. Presionar `D` o el botón `Detectar/distribuir`.
6. Ajustar manualmente las barras de pulso.
7. Guardar la sesión de trabajo.
8. Exportar CSV, Excel o audio con clicks.

## Controles principales

| Acción | Control |
|---|---|
| Reproducir / pausar | Espacio |
| Reproducir desde cursor | P |
| Pausar | S |
| Detectar/distribuir pulsos | D |
| Exportar CSV/Excel | E o G |
| Exportar audio con clicks | Ctrl + M |
| Guardar sesión | Ctrl + S |
| Cargar última sesión | Ctrl + O |
| Listar sesiones en consola | Ctrl + L |
| Agregar pulso en cursor | A |
| Borrar pulso seleccionado | Supr / Backspace |
| Seleccionar siguiente pulso | Tab |
| Seleccionar pulso anterior | Shift + Tab |
| Mover pulso fino | 4 / 6 del teclado numérico |
| Ajuste extra fino | Ctrl + 4 / Ctrl + 6 |
| Ajuste más amplio | Shift + 4 / Shift + 6 |
| Activar/desactivar click | M |
| Cambiar velocidad | V |
| Velocidad 100% | F1 |
| Velocidad 75% | F2 |
| Velocidad 50% | F3 |
| Velocidad 25% | F4 |
| Deshacer | Ctrl + Z |
| Rehacer | Ctrl + Y o Ctrl + Shift + Z |
| Centrar pulso seleccionado | C |
| Ver audio completo | 0 |
| Salir | ESC |

## Sesiones de trabajo

Las sesiones se guardan como archivos JSON en:

```text
entradas_pulsos/_sesiones_trabajo/
```

Una sesión guarda información como:

- nombre de la sesión;
- archivo de audio asociado;
- lista de pulsos;
- pulso seleccionado;
- posición del cursor;
- zoom;
- velocidad de reproducción;
- estado del click;
- información de detección.

El programa intenta recuperar sesiones aunque el archivo de audio haya sido renombrado, siempre que la sesión parezca compatible con el audio actual.

## Exportaciones

El programa puede exportar:

### CSV

Archivo con los tiempos de cada pulso:

```text
entradas_pulsos/*.csv
```

### Excel

Archivo `.xlsx` con tabla de pulsos y visualización, si `openpyxl` está instalado:

```text
entradas_pulsos/*.xlsx
```

### Imagen de forma de onda

Imagen con los pulsos superpuestos:

```text
entradas_pulsos/*_waveform.png
```

### Audio con clicks

Audio con los clicks de pulso incrustados:

```text
entradas_pulsos/audio_con_clicks/
```

El programa siempre intenta generar WAV. Si `ffmpeg` está disponible, también intenta generar MP3.

## Notas importantes

- Los tiempos exportados corresponden al tiempo real del audio original.
- Cuando se reproduce al 75%, 50% o 25%, la escucha se ralentiza, pero los pulsos siguen guardándose en la escala temporal original.
- Se recomienda guardar sesiones frecuentemente durante el ajuste manual.
- Si el programa no exporta MP3, revisa que `ffmpeg` esté instalado y disponible en consola con:

```bash
ffmpeg -version
```

## Problemas comunes

### `ModuleNotFoundError`

Instalar el módulo faltante dentro del entorno activo:

```bash
conda activate pulsos_audio
conda install -c conda-forge nombre_del_modulo -y
```

### No se escucha el click

Revisar:

- que existan pulsos cargados;
- que el botón diga `Click ON`;
- que el volumen de Windows no tenga Python/Pygame silenciado;
- que el cursor esté antes de los pulsos al iniciar la reproducción.

### No se genera Excel

Instalar `openpyxl`:

```bash
conda install -c conda-forge openpyxl -y
```

### No se genera MP3

Instalar o revisar `ffmpeg`:

```bash
conda install -c conda-forge ffmpeg -y
ffmpeg -version
```

## Estado del proyecto

Este proyecto es una herramienta experimental de análisis musical asistido por señal de audio. Está pensada para uso local y académico, no como una aplicación comercial terminada.
