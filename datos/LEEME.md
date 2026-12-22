# Datos y código del material complementario

Este archivo acompaña al material complementario del artículo «¿Juzgar mejor o publicar menos? Lo que aprendimos al poner a una IA a revisar un diccionario». Describe los datos de evaluación anonimizados (carpeta `article-juez/submission/datos/`) y el paquete `codigo-y-datos.zip`, que contiene los programas de análisis con los archivos de entrada que leen y las tres figuras del artículo en PNG y EPS (carpeta `figuras/`). Los datos no contienen nombres, correos ni rutas de ninguna máquina; las etiquetas se identifican solo como etiquetas del primer autor. Los nombres propios que aparecen en algunos ejemplos los escribió el modelo generador.

En las columnas y en los programas, el *juez generativo* del artículo es `rubric` (juez de rúbrica) y el *juez de decisión* es `nimble` (Nimble).

Todos los CSV están en UTF-8, separados por comas, con fila de encabezados. Los valores de las columnas que vienen de las hojas de etiquetado (por ejemplo `verdict` y `reason`) conservan los códigos en inglés de esas hojas. Los escribe `article-juez/make_material.py`, que se detiene si los datos exportados no reproducen las cifras del artículo (recuentos y tasas ponderadas de cada regla, tasa ponderada de cada muestra de sentidos publicados y acuerdo bruto del reetiquetado).

## Columnas comunes

- `id`: entrada, como `idioma:lema` (por ejemplo `es:puerto`).
- `lemma`, `language` (`en`, `fr` o `es`), `sense` (número del sentido dentro de la entrada).
- `pos`: categoría gramatical (etiquetas Universal Dependencies).
- `definition_en`, `definition_fr`, `definition_es`, `translation_en`, `translation_fr`, `translation_es`, `example_en`, `example_fr`, `example_es`: el sentido tal como lo vio el etiquetador. La traducción al propio idioma de la entrada está vacía.
- `verdict`: `correct` o `incorrect`, etiqueta a ciegas del primer autor.
- `reason`: vacío si `correct`; si `incorrect`, uno de `example-misses-sense`, `forced-word`, `mistranslated-definition`, `near-duplicate`, `wrong-topic` u `other` (definiciones en la guía de etiquetado del material complementario).
- `note`: nota libre del etiquetador, en inglés o en español.

## `etiquetas_examen.csv` (300 filas, 42 columnas)

Los 300 sentidos del examen, nuevos y distintos de los de la calibración, de la segunda versión del diccionario en su primer intento, con la etiqueta a ciegas del primer autor y lo que decidió cada juez. Las reglas y la prueba principal quedaron escritas antes de etiquetarlos (`pipeline/experiments/judge-exam-300/PLAN.md`).

- Columnas comunes (de `id` a `note`).
- `seen_before`: `1` si el primer autor ya había etiquetado el mismo texto en una muestra de sentidos publicados (16 filas).
- `weight`: peso de diseño, el inverso de la probabilidad de que el sentido entrara en el examen.
- `rubric_*`, `nimble_q8_*`, `rubric_published`, `nimble_published_t0015` y `nimble_published_t001`: como en `etiquetas_tandas.csv`.

El error de lo publicado se calcula como en el archivo siguiente (99 de 256 y 37.6 % para el juez generativo; 42 de 159 y 26.7 % para el de decisión con 0.015; 17 de 74 y 23.7 % con 0.01). La AUC de la prueba principal usa, para el juez de decisión, la mayor de `nimble_q8_E14` y `nimble_q8_E14_fit` y, para el juez generativo, la suma de sus notas sin `rubric_E28`.

## `etiquetas_comparacion.csv` (300 filas, 42 columnas)

Los 300 sentidos de la calibración, de la segunda versión del diccionario en su primer intento, con la etiqueta a ciegas del primer autor y lo que decidió cada juez.

- Columnas comunes (de `id` a `note`).
- `inclusion_probability`: probabilidad exacta de que el sentido entrara en la muestra, en sus dos fases.
- `weight`: su inverso, el peso de diseño que usan todas las cifras de la calibración.
- `rubric_*`, `nimble_q8_*`, `rubric_published`, `nimble_published_t0015` y `nimble_published_t001`: como en `etiquetas_tandas.csv`.

El error de lo publicado de una regla es la suma de `weight` de sus filas publicadas con `verdict = incorrect` entre la suma de `weight` de sus filas publicadas (61 de 244 y 27.3 % para el juez generativo; 23 de 158 y 15.6 % para el de decisión con 0.015; 11 de 96 y 11.4 % con 0.01).

## `etiquetas_tandas.csv` (120 filas, 47 columnas)

Los 120 sentidos de las dos tandas de la prueba piloto, con la etiqueta del primer autor y lo que decidió cada juez. Fuentes: las hojas etiquetadas de la ejecución de origen y de la segunda tanda, las notas y señales de la ejecución de origen y las respuestas guardadas de Nimble; ningún modelo se volvió a llamar.

- `sample`: tanda, `1` o `2`.
- Columnas comunes (de `id` a `note`).
- `weight`: peso de la cadena (posestratificación por idioma y decisión del juez de rúbrica), el que usan todas las cifras de la prueba piloto.
- `reached_judge`: `1` si el sentido llegó al juez (98 filas); `0` si lo retuvieron los filtros automáticos previos (22 filas), en cuyo caso cuenta como retenido para todos los jueces.
- `generated_definition`: `1` si la definición en el idioma de la entrada la escribió el modelo (entonces la nota E13 también decide); `0` si viene del diccionario. Es `0` en las 120 filas.
- `rubric_E13`, `rubric_E14`, `rubric_E15`, `rubric_E16`, `rubric_E17`, `rubric_E26`, `rubric_E28`: notas de 1 a 5 del juez de rúbrica (Qwen3.5 9B, Q4_K_M); vacías si el sentido no llegó al juez.
- `nimble_q8_E13`, `nimble_q8_E14`, `nimble_q8_E14_fit`, `nimble_q8_E15_meaning`, `nimble_q8_E15_word`, `nimble_q8_E16`, `nimble_q8_E17`, `nimble_q8_E26_pos`, `nimble_q8_E26_gender`, `nimble_q8_E26_ipa`, `nimble_q8_E26_translation`, `nimble_q8_E28`, `nimble_q8_E18`: probabilidad de «sí» (de problema) que dio Nimble (Q8_0) a cada pregunta; vacía si la pregunta no se hizo (por ejemplo, el género en una palabra sin género) o si el sentido no llegó al juez.
- `rubric_published`: `1` si el juez de rúbrica lo publicó con su regla.
- `nimble_published_t0015`, `nimble_published_t001`: `1` si Nimble (Q8_0) lo publica con el umbral del ejemplo 0.015 o 0.01 (umbral de los demás criterios: 0.90).
- `nimble_rubric_q4_published`, `nimble_rubric_q8_published`: `1` si lo publicó Nimble calificando con la rúbrica, a 4 u 8 bits.
- `nimble_yesno_q4_published_t0015`: `1` si lo publicó Nimble con sus preguntas de sí o no a 4 bits (umbral 0.015).

Con estas columnas se recalculan las tasas de la prueba piloto: por ejemplo, el error de lo publicado de una regla es la suma de `weight` de las filas publicadas con `verdict = incorrect` dividida entre la suma de `weight` de las filas publicadas (21 de 75 y 28.0 % para el juez generativo; 10 de 57 y 17.3 % para el de decisión con 0.015; 3 de 27 y 10.9 % con 0.01).

## `versiones_posteriores.csv` (330 filas, 20 columnas)

Las tres muestras de sentidos publicados del diccionario, etiquetadas a ciegas por el primer autor con la misma guía (Apéndice B.3 del material), después de fijar el umbral 0.01.

- `version`: `v1` (primera versión, 100 filas), `v2-100` (segunda versión, palabras 1 a 100, 130 filas) o `v2-400` (segunda versión, palabras 101 a 400, 100 filas).
- `stratum`: `round-0` (contenido del primer intento), `round-1` (contenido del reintento) o `closed-class` (30 palabras gramaticales de `v2-100`, que se reportan aparte y no entran en la tasa).
- Columnas comunes.
- `weight`: peso del estrato (idioma y ronda) en la versión; vacío en `closed-class`. Con él, la tasa ponderada de los 100 sentidos por ronda es 30.0 % en `v1`, 21.6 % en `v2-100` y 28.0 % en `v2-400`.

## `reetiquetado_frances.csv` (40 filas, 11 columnas)

Los 40 sentidos en francés de las dos tandas, etiquetados dos veces por el primer autor (fiabilidad intra-evaluador).

- `id`, `lemma`, `language`, `sense`, `sample` (tanda).
- `verdict_round1`, `reason_round1`, `note_round1`: etiqueta original, la que usan todas las cifras.
- `verdict_round2`, `reason_round2`, `note_round2`: segunda ronda, en una hoja ciega con otro orden.

Las dos rondas coinciden en 35 de los 40 sentidos (kappa de Cohen 0.72).

## `reetiquetado_espanol.csv` (200 filas, 11 columnas)

Los 100 sentidos en español de la calibración y los 100 del examen, etiquetados otra vez por el primer autor en dos hojas ciegas y mezcladas (las primeras 60 filas, sorteadas al azar, y las otras 140). Los resultados usan la primera ronda; con la segunda solo se comprueba si se mantienen.

- `id`, `lemma`, `language`, `sense`; `sample`: `calibration` o `exam`.
- `verdict_round1`, `reason_round1`, `note_round1` y `verdict_round2`, `reason_round2`, `note_round2`: como en el archivo anterior.

Las dos rondas coinciden en 182 de los 200 sentidos (kappa de Cohen 0.81). Los incorrectos pasan de 25 a 36 en la calibración y de 51 a 50 en el examen.

## Paquete `codigo-y-datos.zip`

Conserva la estructura de carpetas del repositorio del proyecto, de modo que cada programa encuentra sus entradas sin cambios. Contiene:

- Los programas de análisis (carpeta `article-juez/`); el del examen (`pipeline/experiments/judge-exam-300/exam.py`) y el de la comparación por cuantización (`pipeline/experiments/run-976-nimble-yesno-q4/quantization.py`).
- Los archivos que leen: el análisis, la muestra y las respuestas de los dos jueces de la calibración (`pipeline/experiments/judge-comparison-1103/`), que incluyen las de los sentidos del examen; el plan, las reglas, las hojas y el resultado del examen (`pipeline/experiments/judge-exam-300/`), con la segunda revisión en español (`spanish-recheck/` y `spanish-recheck-rest/`), las hojas etiquetadas, las notas del juez de rúbrica, las respuestas de Nimble, las señales de cada ejecución, el barrido de umbrales, las configuraciones y metadatos con los identificadores de los modelos, y, de las dos versiones del diccionario, las muestras etiquetadas y los archivos de la ejecución que se usan para explicar su error.
- Las hojas ciegas en blanco y la guía de etiquetado (`pipeline/experiments/labelling-965/`, y las de las muestras de sentidos publicados).
- Los archivos de la cadena que definen las instrucciones de los dos jueces y la regla de decisión (`pipeline/src/components/` y `pipeline/src/decision-model-client.ts`), como referencia; no hace falta ejecutarlos.
- Estos CSV y este archivo.

Para volver a calcular las cifras basta Python 3.12 sin paquetes externos. Desde la carpeta donde se descomprimió el zip:

```sh
python3 article-juez/recalcular_comparacion.py
python3 article-juez/cifras_diccionario.py
python3 article-juez/cifras_comparacion.py
python3 pipeline/experiments/judge-exam-300/exam.py analyse
python3 pipeline/experiments/judge-exam-300/spanish-recheck/recheck.py analyse
python3 pipeline/experiments/judge-exam-300/spanish-recheck-rest/recheck_rest.py analyse
python3 article-juez/cifras_examen.py
python3 article-juez/cifras_jueces.py
python3 article-juez/validacion.py
python3 article-juez/reetiquetado/kappa.py
(cd pipeline && python3 experiments/run-976-nimble-yesno-q4/quantization.py)
python3 article-juez/cifras_cuantizacion.py
python3 article-juez/figuras/datos_umbral.py
(cd article-juez && python3 make_material.py --solo-datos)
```

`recalcular_comparacion.py` repite desde los datos el análisis de la calibración y termina con error si alguna cifra no es la de `judge-comparison-1103/metrics.json`. `cifras_diccionario.py` calcula de dónde sale el error del diccionario publicado. `exam.py analyse` repite el análisis del examen, y `cifras_examen.py` comprueba sus coberturas, errores y AUC desde las etiquetas. Los programas `cifras_diccionario.py`, `cifras_examen.py` y `recalcular_comparacion.py` imprimen además las tablas del material complementario.

Los demás programas escriben sus resultados junto a sí mismos (archivos `cifras_*.tex` con las cifras del artículo como macros de LaTeX, y CSV y JSON con las tablas) y se detienen con un mensaje si alguna comprobación interna falla. Los resultados son deterministas: los remuestreos usan semillas fijas. `figuras/figura_igual_cobertura.py` dibuja la Figura 2 a partir de `judge-exam-300/metrics.json` y `figuras/figura_versiones.py`, la Figura 3; los dos necesitan además `matplotlib`.
