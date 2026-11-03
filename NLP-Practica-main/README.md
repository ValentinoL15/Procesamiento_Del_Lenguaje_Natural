# TP de NLP — Extracción, embeddings y búsqueda semántica

Repositorio de los trabajos prácticos de NLP. Incluye la extracción de metadatos y
sinopsis de libros (TP1), su análisis con embeddings y búsqueda semántica (TP2), y
la resolución del TP3: auditoría de un catálogo y un recomendador personalizado de
libros.

---

## Integrantes del grupo

| Integrante |
|---|
| Gimbatti Tomas| 
| Longo Valentino|
| Nasini Rodrigo| 
| Paredes Julian| 

---

## Categoría seleccionada

| | |
|---|---|
| **Categoría** | Thriller / Intriga |
| **URL** | https://ww3.lectulandia.co/genero/intriga/ |
| **Cantidad de libros extraídos** | 150 |
| **Criterio de selección** | Los primeros 150 libros del listado de la categoría, recorriendo la paginación en el orden que presenta el sitio |
| **Fecha de extracción** | Se registra en `data/libros.csv` y `data/libros.json` |

---

## Estructura del repositorio

```
README.md
requirements.txt
TP2_Gimbatti_Longo_Nasini_Paredes.ipynb # Parte 2: embeddings y búsqueda semántica
src/
  scraper.py                           # Parte 1: línea de comandos
data/
  libros.csv                           # corpus tabular
  libros.json                          # mismo corpus, con arrays nativos
  libros_parcial.csv                   # guardado incremental del scraper
  queries.json                         # consultas y juicios de relevancia
  hoja_queries.csv                     # hoja de apoyo para evaluar consultas
  corpus_preparado.csv                 # corpus preparado para el TP2
embeddings/                            # matrices calculadas; caché local, no versionada
docs/
  diseno_extraccion.md                 # Parte 1: análisis previo
TP3/
  TP3_grupo.ipynb                      # Auditoría y recomendador personalizado
  TP3_Recomendador_personalizado_de_libros.docx # Consigna
  catalogo_tp3.jsonl                   # Catálogo ampliado de entrada
  muestra_etiquetada.csv               # Muestra etiquetada para la auditoría
  catalogo_limpio.csv                  # Catálogo después de la auditoría
  sospechosos.csv                      # Libros detectados como sospechosos
  preferencias.csv                     # Valoraciones y división entrenamiento/prueba
  informe.pdf                          # Informe del TP3
  ejemplo_preferencias.csv             # Archivo de ejemplo
  ejemplo_preferencias.xlsx            # Archivo de ejemplo
  ejemplo_sospechosos.csv              # Archivo de ejemplo
  muestra_etiquetada.xlsx              # Versión Excel de la muestra etiquetada
```

---

## Campos del dataset

| Campo | Tipo | Descripción |
|---|---|---|
| `titulo` | texto | Título del libro |
| `autores` | **lista** | Autor o autores |
| `generos` | **lista** | Género o géneros |
| `serie` | texto | Serie a la que pertenece, si corresponde |
| `sinopsis` | texto | Texto completo de la sinopsis |
| `url_libro` | texto | Dirección de la ficha (clave del dataset) |
| `categoria_origen` | texto | Categoría seleccionada por el grupo |
| `fecha_extraccion` | texto | Fecha en que se obtuvo el registro (`AAAA-MM-DD`) |
| `url_portada` | texto | Dirección de la imagen de portada (campo opcional) |

`autores` y `generos` son listas porque un libro puede tener varios. En `libros.csv`
cada celda guarda un array JSON, por ejemplo `["Javier Cosnava", "Teresa Ortiz-Tagle"]`;
en `libros.json` son arrays nativos.

Los campos ausentes se representan siempre igual: `""` en los de texto y `[]` en los
de lista.

### Cómo leer el dataset

Desde el CSV, recuperando las listas:

```python
import json
import pandas as pd

df = pd.read_csv("data/libros.csv", keep_default_na=False,
                 converters={"autores": json.loads, "generos": json.loads})
```

Desde el JSON, donde las listas ya vienen como listas:

```python
df = pd.read_json("data/libros.json")
```

---

## Instrucciones de instalación

### Opción A — Google Colab (recomendada)

No requiere instalar nada en la computadora.

1. Abrir [Google Colab](https://colab.research.google.com/).
2. `Archivo → Subir cuaderno` y elegir `src/scraper_lectulandia_colab.ipynb`.
3. La primera celda instala todas las dependencias dentro de la sesión.

### Opción B — Instalación local

Requiere **Python 3.9 o superior**.

```bash
python -m venv .venv
```

Activar el entorno virtual — en Windows:

```bash
.venv\Scripts\activate
```

En Linux o macOS:

```bash
source .venv/bin/activate
```

Instalar las dependencias de Python:

```bash
pip install -r requirements.txt
```

Descargar el navegador que usa Playwright (paso aparte, obligatorio):

```bash
playwright install chromium
```

---

## Instrucciones para ejecutar el programa

### En Colab

`Entorno de ejecución → Ejecutar todo`. El notebook instala las dependencias,
recorre la categoría, arma el dataset, verifica los controles mínimos y descarga
`libros.csv` y `libros.json`.

La corrida completa tarda varios minutos para 150 libros, por las pausas entre
visitas. Si la sesión se interrumpe, basta con volver a ejecutar la celda de
scraping: el proceso retoma desde lo ya guardado en `data/libros_parcial.csv`.

En la celda de configuración:

* `N_LIBROS_OBJETIVO = 10` hace una **corrida de prueba** (el control de cantidad se
  omite en lugar de fallar).
* `REINICIAR = True` borra el CSV parcial y extrae todo de nuevo.

### Desde la línea de comandos

Extraer 150 libros (valor por defecto):

```bash
python src/scraper.py
```

Corrida de prueba con 10 libros (el control de cantidad se omite en lugar de fallar):

```bash
python src/scraper.py --n 10
```

Borrar el CSV parcial y extraer todo de nuevo (necesario después de cambiar el código
de extracción, porque si no el programa retoma y no vuelve a visitar lo ya guardado):

```bash
python src/scraper.py --reiniciar
```

Ver el navegador mientras trabaja (útil para depurar los selectores):

```bash
python src/scraper.py --no-headless
```

Rearmar `libros.csv` desde el CSV parcial, sin volver a navegar:

```bash
python src/scraper.py --solo-dataset
```

---

## Controles mínimos

El programa verifica automáticamente, antes de exportar:

- [x] No existen registros duplicados por `url_libro`
- [x] Todos los registros tienen título
- [x] Todos los registros tienen una URL válida
- [x] Más del 80 % de los registros tiene sinopsis
- [x] No quedan espacios ni saltos de línea innecesarios
- [x] Los campos ausentes se representan de manera consistente (`""` o `[]`)
- [x] La cantidad obtenida está entre 100 y 150 libros (se omite en corridas de prueba)

Si alguno falla, el programa indica **cuál** no se cumple.

Además informa dos **advertencias de calidad**, que no bloquean la entrega: sinopsis
con oraciones pegadas (`"hacerlo.Respeto"`) y portadas repetidas entre libros
distintos.

---

## Principales dificultades encontradas

1. **Playwright y asyncio dentro de Colab.** Colab ya tiene un *event loop* de
   asyncio en marcha, así que la API sincrónica de Playwright falla con
   `It looks like you are using Playwright Sync API inside the asyncio loop`. Se
   resolvió usando la API asincrónica más `nest_asyncio.apply()` en el notebook, y
   dejando la versión sincrónica para el script de línea de comandos.

2. **El navegador se instala aparte de la librería.** `pip install playwright` sólo
   instala el paquete de Python; sin `playwright install chromium` el programa falla
   con `Executable doesn't exist`. En Colab hace falta además `playwright
   install-deps` para las bibliotecas del sistema.

3. **Los rótulos venían pegados a los datos.** El sitio guarda el rótulo
   (`"Autor: "`, `"Generos: "`) dentro del mismo `<div>` que el dato, de modo que un
   `.get_text()` directo devolvía `"Autor: David McCloskey"`. Se resolvió eliminando
   el `<span class="tagTitle">` con `decompose()` antes de leer el texto.

4. **Selectores frágiles en el listado.** Buscar los enlaces a las fichas por su
   clase CSS ataba el scraper al maquetado del momento. Se pasó a filtrarlos por la
   forma de la ruta (`/book/<slug>/`), que es mucho más estable.

5. **URL que parecían distintas y eran el mismo libro.** Las variantes con
   *query string* (`?utm=…`) y con fragmento (`#comentarios`) generaban duplicados.
   Se normaliza cada enlace antes de compararlo.

6. **Párrafos de la sinopsis pegados entre sí.** Un `get_text()` sobre el bloque
   completo unía los párrafos sin separación (`"...del primero.Empieza el
   segundo..."`). Se recorren los `<p>` uno por uno y se unen con un espacio.

7. **Espacios duros y saltos de línea del maquetado.** Las sinopsis llegaban con
   `&nbsp;` (`\xa0`) y saltos de línea que rompían el CSV. Se normaliza todo el texto
   antes de escribirlo.

8. **Riesgo de perder una corrida larga.** Extraer 150 libros lleva varios minutos y
   Colab puede desconectarse. Se implementó el guardado incremental más la
   reanudación automática a partir del CSV parcial.

9. **Aviso de controles en la corrida de prueba.** Una prueba con 10 libros terminó
   con *"hay controles mínimos que no se cumplen"*, sin decir cuál. El único que
   fallaba era el de cantidad (rango 100–150), esperable en una prueba. Se agregó un
   modo prueba que omite ese control, y el mensaje final ahora nombra los controles
   que fallan.

10. **Portadas de otro libro.** En esa misma prueba, 9 de 10 libros tenían la portada
    de *Misteriosa noche de paz*: el selector de respaldo `article img` tomaba la
    imagen de otro bloque de la página. Ningún control lo detectaba. Ahora la portada
    sólo se acepta si su dirección contiene el título del libro; si no, queda vacía.

11. **Oraciones pegadas en las sinopsis.** El sitio separa los renglones con `<br>`, y
    `get_text()` los pegaba: `"hacerlo.Respeto"`, `"navidad?19 de diciembre"` (28
    casos en 8 de 10 libros). Para el procesamiento de texto es grave, porque el
    tokenizador ve una sola palabra. Se convierten los `<br>` en espacios antes de
    extraer el texto, y se agregó una advertencia que detecta el patrón.

12. **Listas en un CSV.** Al pasar `autores` y `generos` a listas, hubo que
    serializarlas como JSON (un CSV sólo guarda texto) y adaptar la deduplicación:
    pandas no puede comparar listas con `drop_duplicates` porque no son "hasheables".

---

## Alcance y consideraciones

Este trabajo se limita a **metadatos y sinopsis públicas**. **No se descargan libros,
ni archivos EPUB, PDF u otros contenidos**, ni se registran enlaces de descarga, tal
como indica la consigna. Se incorpora una pausa aleatoria entre visitas para no
sobrecargar el servidor del sitio.

---

## Unidad 2 — Embeddings y búsqueda semántica (TP2)

El notebook [TP2_Gimbatti_Longo_Nasini_Paredes.ipynb](./TP2_Gimbatti_Longo_Nasini_Paredes.ipynb)
analiza el corpus extraído en la Parte 1. No vuelve a hacer scraping: carga
`data/libros.csv`, construye representaciones vectoriales de los textos y las usa
para evaluar y consultar libros.

### Qué contiene el notebook

El cuaderno está organizado en estos bloques:

1. Carga y análisis exploratorio del corpus.
2. Preparación del texto: una versión cruda para SBERT y una tokenizada/limpia para
   TF-IDF y Word2Vec.
3. Línea de base léxica con TF-IDF.
4. Word2Vec entrenado con el corpus del proyecto, comparación con el modelo SBW
   preentrenado y creación de vectores de documento mediante promedio ponderado
   por IDF.
5. Embeddings de oración con SBERT.
6. Comparación de modelos, cobertura del vocabulario y visualizaciones/proyecciones.
7. Persistencia de metadatos y vectores en PostgreSQL/Supabase con pgvector; creación
   y verificación de índices HNSW.
8. Búsqueda semántica en SQL con filtro opcional por género, y medición del efecto
   del recall del índice aproximado.
9. Evaluación de consultas etiquetadas en `data/queries.json`, con precision@k y
   una línea de base aleatoria.
10. Parte avanzada de *chunking* para representar sinopsis largas.

El notebook conserva las salidas de las ejecuciones. Esas salidas ayudan a revisar
los resultados, pero no sustituyen la base activa de Supabase ni dan acceso a ella.

### Instalación y ejecución local

La instalación de dependencias desde la raíz del repositorio cubre ambos trabajos:

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
```

En VS Code, abrir el notebook, seleccionar como kernel el Python de `.venv` y
ejecutar las celdas en orden. En Python 3.13 se requiere `gensim` 4.4.0 o superior;
esa restricción ya está reflejada en `requirements.txt`.

El notebook usa también el modelo preentrenado
`SBW-vectors-300-min5` (Spanish Billion Word). Es un archivo grande, de más de 1 GB,
que no se incluye en el repositorio. Descárgalo desde la fuente indicada en el
notebook y deja el archivo descomprimido `sbw_vectors.bin` en la raíz del repositorio,
o usa la ruta `modelos/SBW-vectors-300-min5.bin.gz`. El cuaderno comprueba que el
archivo esté presente y que la descarga binaria no esté incompleta.

SBERT se carga desde `sentence-transformers` y puede descargar el modelo
`distiluse-base-multilingual-cased-v1` la primera vez que se ejecuta; hace falta
conexión a Internet para esa descarga inicial.

### Configuración de Supabase/PostgreSQL

Para ejecutar las celdas de persistencia y búsqueda se necesita una base PostgreSQL
accesible con la extensión **pgvector** habilitada. Crea un archivo local `.env` en
la raíz del repositorio con la URL de conexión proporcionada por Supabase:

```dotenv
DATABASE_URL=postgresql://USUARIO:CONTRASEÑA@HOST:PUERTO/BASE
```

Reemplaza los valores de ejemplo por los datos reales del proyecto. Si la contraseña
incluye caracteres especiales, usa la URL de conexión codificada que proporciona
Supabase. El archivo `.env` está excluido por `.gitignore`: **no lo subas al
repositorio, no lo incluyas en el notebook ni compartas su contenido**. Actualmente
no hay un archivo `.env.ejemplo` en el repositorio; el fragmento anterior muestra
la única variable que necesita este notebook.

La base debe tener pgvector y las tablas requeridas creadas de antemano: `books`
(metadatos y textos), `books_sbert` (columna `embedding vector(512)`) y
`books_word2vec` (columna `embedding vector(300)`, enlazadas ambas a `books.id`).
El notebook **verifica** el esquema, las dimensiones y los índices; crea los índices
HNSW si no existen, pero no crea las tablas principales.

> **Cuidado al ejecutar la carga:** la celda de persistencia usa `TRUNCATE books
> CASCADE` y vuelve a cargar los registros y embeddings. Esto vacía también las dos
> tablas de vectores enlazadas. Ejecuta esa celda únicamente contra la base del TP y
> con permisos adecuados.

Para búsquedas, la consulta puede codificarse con SBERT o con el promedio de vectores
de palabras de SBW. El resultado se ordena por similitud coseno y puede filtrarse por
género. HNSW es aproximado: con filtros selectivos puede omitir resultados; el
notebook lo compara contra una búsqueda exacta y analiza `ef_search`.

### Archivos generados por el notebook

La carpeta local `embeddings/` contiene:

- `w2v_propio.npy`: matriz de vectores de documento del Word2Vec propio.
- `sbw.npy`: matriz de vectores de documento calculados con SBW.
- `sbert.npy`: matriz de embeddings de SBERT.
- `orden_documentos.csv`: correspondencia entre filas de las matrices y libros.

Son salidas/cache locales: el notebook las calcula y las guarda, pero no las carga
para ejecutar el flujo. Si se eliminan, se pueden volver a generar ejecutando las
celdas; no se borra lo que ya está persistido en Supabase. Tanto esos vectores como
el modelo SBW están excluidos del control de versiones por su tamaño.

### Entregables de la Parte 2

Según el enunciado, la entrega incluye:

1. El notebook ejecutado, con salidas visibles.
2. `data/queries.json`, con al menos diez consultas y sus juicios de relevancia.
3. El informe en PDF (máximo tres páginas, según el enunciado).
4. La base poblada y accesible en Supabase.

La URL, contraseña y demás credenciales de Supabase no son entregables para poner
en el repositorio: acuerda con la cátedra el mecanismo seguro para dar acceso a la
base. El README y las salidas del notebook documentan el trabajo, pero no reemplazan
esos cuatro elementos.

---

## TP3 — Recomendador personalizado de libros

El notebook [TP3/TP3_grupo.ipynb](./TP3/TP3_grupo.ipynb) resuelve el Trabajo
Práctico 3 de la Unidad 3. A partir del catálogo ampliado, primero identifica
registros contaminados con enlaces, mensajes promocionales o sinopsis copiadas;
después usa las preferencias de un lector para entrenar y comparar recomendadores.
El trabajo combina limpieza y semejanza de cadenas, expresiones regulares,
normalización Unicode, detección de idioma, reconocimiento de entidades (NER),
clasificación de texto con TF-IDF y embeddings, regresión logística, métricas de
clasificación, similitud coseno y resumen extractivo.

### Pasos del cuaderno

La consigna define ocho pasos. El registro de preferencias del paso 3 se conserva
en `preferencias.csv`; el cuaderno continúa con la separación de esos datos en el
paso 4.

1. **Cargar y revisar los libros:** eliminar registros sin sinopsis y duplicados,
   normalizar espacios e identificar versiones casi iguales de una obra.
2. **Auditar el catálogo:** medir detectores basados en expresiones regulares,
   normalización, idioma, NER, clasificación de oraciones y búsqueda de copias;
   combinar sus resultados y producir el catálogo limpio y la lista de sospechosos.
3. **Registrar las preferencias:** una persona del grupo valora los libros. La
   consigna pide al menos 100 respuestas válidas y 20 de cada clase; las abstenciones
   se conservan como preferencias desconocidas, no como respuestas negativas.
4. **Separar los libros:** dividir las valoraciones válidas en entrenamiento y prueba
   de forma estratificada y reproducible.
5. **Entrenar dos clasificadores:** comparar TF-IDF y embeddings multilingües con
   regresión logística, usando la misma división.
6. **Comprobar las predicciones:** informar precision, recall y F1, matrices de
   confusión y validación cruzada; revisar ejemplos y errores.
7. **Convertir las predicciones en recomendaciones:** ordenar los libros de prueba
   con ambos clasificadores y con un perfil del lector basado en similitud coseno;
   comparar las listas mediante precision@5.
8. **Recomendar desde el catálogo completo:** puntuar libros aún no valorados,
   revisar las recomendaciones principales, generar resúmenes extractivos y describir
   el perfil del lector con frases sustantivas y entidades. El cuaderno define
   `recomendar(n=5)` para devolver identificador, título, puntuación y resumen.

### Archivos y ejecución

Los archivos de entrada y resultados están en [TP3/](./TP3/). El notebook necesita
`catalogo_tp3.jsonl` y `muestra_etiquetada.csv` en su directorio de trabajo. Guarda
los resultados de la auditoría en `sospechosos.csv` y `catalogo_limpio.csv`, y las
valoraciones en `preferencias.csv`.

Para ejecutarlo localmente, se puede reutilizar el entorno virtual y las
dependencias instaladas desde la raíz con `pip install -r requirements.txt`. Luego,
abrir el notebook en VS Code, seleccionar ese entorno como kernel y ejecutar las
celdas en orden. La primera celda instala las dependencias adicionales del TP3
(`rapidfuzz`, `langdetect` y spaCy) y descarga el modelo `es_core_news_lg` si no está
instalado. El notebook también usa `sentence-transformers`, incluido en
`requirements.txt`. Se necesita conexión a Internet para instalar paquetes,
descargar el modelo de spaCy y cargar el modelo de embeddings la primera vez.

Los pasos de Playwright de la instalación general corresponden al scraper del TP1;
no son necesarios para ejecutar este notebook. Para Google Colab, hay que subir el
notebook junto con los dos archivos de entrada, instalar `sentence-transformers`
si el entorno no lo tiene y ejecutar las celdas en orden. La primera celda instala
las otras dependencias adicionales del TP3 y el modelo de spaCy.

### Entrega solicitada por la consigna

La entrega incluye:

1. `TP3_grupo.ipynb` ejecutado, organizado en los ocho pasos y con tablas, resultados
   y recomendaciones.
2. `grupoNN_sospechosos.csv`, con las columnas `slug` y `motivo`.
3. `grupoNN_preferencias.csv`, con los libros valorados, sus etiquetas, la columna
   `conjunto` y las abstenciones identificadas.
4. `informe.pdf`.
