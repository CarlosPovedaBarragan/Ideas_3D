# Ideas3D – separadores Megacracks 2026/27 (V2)

Objetivo: separadores delgados con pestaña superior, uno por equipo, siguiendo el dibujo del usuario, para colocar en la Box Premium Panini Megacracks 2026/27 ref. 28438. Dentro de cada equipo, cartas ordenadas por número.

## Geometría inicial (NO validada físicamente)
- Cuerpo: 92 × 60 mm
- Pestaña superior: 50 × 8 mm; desplazada a la derecha
- Altura total: 68 mm
- Grosor: 1,2 mm
- Formato: una pieza plana (sin doblez), con relieve de pestaña en el contorno.

Las medidas comerciales externas conocidas de la lata son aproximadamente 170 × 110 × 74 mm, pero **NO se dispone de una medición del volumen interior** ni de la posición final de las cartas. No es correcto garantizar que el modelo de 68 mm permita cerrar la lata. Antes de imprimir un juego completo, imprimir una muestra y probar cierre sin forzar. Dejar al menos 3–4 mm de holgura bajo la tapa tras comprobar la profundidad interior.

## Uso
1. Abre FreeCAD en Windows.
2. Macro → Macros… → elige `separadores_megacracks.FCMacro` y ejecútala.
3. Por defecto se generan tres muestras del primer equipo (REAL MADRID), con la pestaña a la izquierda, en el centro y a la derecha. El nombre va grabado a 0,4 mm de profundidad.
4. Abre `Ideas3D_Exportaciones/Megacracks_2026_27` en tu carpeta de usuario. Cada ejecución crea una subcarpeta con fecha y hora que contiene los STL, los STEP si `EXPORTAR_STEP = True`, el documento de FreeCAD y `manifest.json`.
5. Importa una muestra en Bambu Studio e imprímela plana en PLA+ para comprobar el cierre antes de preparar el lote.

Para cambiar el acabado, ajusta `MODO_TEXTO` a `GRABADO`, `RELIEVE` o `ETIQUETA`. Esta última opción deja la pestaña lisa. Si falta la fuente, indica la ruta de un archivo TTF en `FUENTE_PERSONALIZADA`.

La lista `EQUIPOS` es provisional. Revísala antes de activar `GENERAR_TODOS = True`, que genera una pieza por entrada con la posición indicada.
