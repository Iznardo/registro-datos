# Registro de datasets de CervantesLabs

Lista única de todos los datasets que el proyecto propone, usa o descarta. Vive en `registro-datasets.csv` y se abre con Excel, Google Sheets o cualquier editor.

## Para qué sirve

- Saber en todo momento qué datos hay, de dónde salen y si se pueden usar.
- Poder reproducir cualquier entrenamiento: versión exacta y filtros aplicados.
- Cumplir el AI Act. Al publicar el modelo hay que acompañarlo de un resumen público de los datos de entrenamiento, con la plantilla de la Comisión Europea (C(2025) 8311). Esta obligación también aplica a modelos abiertos. Las columnas del registro siguen esa plantilla, así que el resumen se rellena copiando columnas, sin reconstruir nada a posteriori.

## Cómo funciona

Cada fila es un dataset, con un id fijo (DS-001, DS-002...) que no se reutiliza nunca.

Las columnas responden a tres preguntas:

- **Qué es:** nombre, enlace, idiomas, tipo de contenido, tamaño.
- **Si se puede usar:** licencia, si permite entrenar, si respeta exclusiones de derechos, si lleva datos personales.
- **Qué hemos hecho con él:** fecha de descarga, versión exacta, filtros aplicados, en qué fase se usa.

Cada fila pasa por estos estados: **por verificar** → **en revisión** → **verificado** o **descartado**. Nada se usa para entrenar si no está verificado. Un descarte lleva el motivo en notas.

Los huecos sin confirmar se marcan `[por verificar]`.

Los cambios entran por PR. Quien mantiene la tabla fusiona; el paso a verificado lo aprueba el lead de Data & Evals.

## Columnas

| Columna | Qué poner |
|---|---|
| id | DS-001, DS-002... |
| nombre | Nombre oficial del dataset |
| enlace | URL de descarga (Hugging Face, web...) |
| categoria_ai_act | 2.1 público · 2.2 privado de terceros · 2.3 rastreado por nosotros · 2.5 sintético generado por nosotros · 2.6 otros. Un dataset sintético de terceros descargado (Hugging Face...) va en 2.1 |
| modalidad | texto (en v1, siempre) |
| idiomas | es, ca/va, gl, eu, en, separados por comas. Sin valores genéricos como mix |
| tipo_contenido | web, libros, jurídico, código, matemáticas, conversación... |
| licencia | Tal como la declara el dataset (CC BY 4.0, ODC-By, Apache 2.0...) |
| permite_entrenar | sí · no · dudoso. Gratis no significa libre de derechos |
| reserva_derechos_tdm | Si la fuente respeta las exclusiones de minería de textos (robots.txt y similares) |
| datos_personales | sí · no · posible |
| tamano_tras_filtrado_tokens | Tamaño después de nuestro filtrado, contado con el tokenizador de referencia spanislm-16k-baseline (el del baseline del minigolfo). Si supera el 3% del total de datos públicos usados, el AI Act lo considera "grande" y hay que nombrarlo en el resumen |
| fecha_descarga | DD.MM.AAAA |
| periodo_recogida | MM.AAAA a MM.AAAA, si se conoce |
| tratamiento_aplicado | Filtros, deduplicación, descontaminación de benchmarks |
| fase_uso | pre-training · mid-training · post-training · evaluación |
| generado_por_ia_modelo | Si es sintético, qué modelo lo generó. Revisar sus términos de uso |
| version_commit | Versión o commit exacto descargado |
| propuesto_por | Usuario de Discord que lo propone |
| responsable | Usuario de Discord que lo verifica |
| estado | por verificar · en revisión · verificado · descartado |
| notas | Lo que no quepa en otra columna |

## Reglas

1. Ningún dataset entra en un entrenamiento sin fila aprobada.
2. Los datasets de evaluación también se registran, con fase_uso = evaluación, para poder quitar del entrenamiento lo que se solape con ellos.
3. Un dataset filtrado no es uno nuevo: misma fila, y el filtro se apunta en tratamiento_aplicado.

## Cómo añadir un dataset

1. Abre su ficha (Hugging Face o la web de origen).
2. Añade una fila con estado **por verificar** y rellena lo que puedas: licencia, tamaño, idioma, enlace.
3. Marca **dudoso** en permite_entrenar si la licencia no está clara o si el contenido lo ha generado un modelo comercial (ChatGPT, Claude...).
4. Coméntalo en el canal de Data & Evals para pasarlo a en revisión y, después, a verificado o descartado.
