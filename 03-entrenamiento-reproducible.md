---
titulo: "Entrenamiento reproducible y pipelines de ML"
curso: "IA en producción (MLOps)"
posicion: "Capítulo 03 de 11"
url: https://aaramirez.github.io/mlops/03-entrenamiento-reproducible.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Entrenamiento reproducible y pipelines de ML

*Si solo una persona puede volver a entrenar el modelo, y solo en su computador, el modelo no es de la empresa: es de esa persona. Este capítulo convierte el cuaderno del modelo de mora en un pipeline que cualquiera corre con un comando, que valida los datos antes de entrenar y que da el mismo resultado cada vez.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mlops/03-entrenamiento-reproducible.html.

Un lunes, auditoría pidió algo razonable: volver a entrenar la v1 del modelo de mora, la que quedó en el registro con un AUC de 0,79, para confirmar ese número. Andrés abrió su cuaderno, corrió todas las celdas de arriba hacia abajo y obtuvo 0,78. Lo corrió otra vez: 0,77. Su laptop tenía otra versión de scikit-learn desde una actualización de enero, la partición entre entrenamiento y prueba no tenía semilla y una celda del medio dependía de una variable que había creado a mano en otra sesión, semanas antes.

Nadie había hecho trampa. El modelo simplemente no se podía repetir. En el capítulo anterior quedó anotado con qué datos, qué código y qué parámetros se hizo la v1; pero saber con qué se hizo no es lo mismo que poder rehacerlo. Este capítulo es el trabajo de Valeria, la ingeniera de aprendizaje automático: que el entrenamiento sea un proceso y no un recuerdo, y que de ese proceso salga la v2.

## Por qué el cuaderno no se puede repetir

Un **cuaderno** (*notebook*), como Jupyter, es una de las mejores herramientas para explorar: escribes una celda, la corres, miras un gráfico y decides la siguiente. Esa misma libertad lo vuelve malo para producir un modelo que otros deban repetir.

> **Imagínalo así.** Un cuaderno es como la cocina de una abuela que cocina «a ojo». El guiso le sale delicioso, pero la receta vive en sus manos: un puñado de esto, «hasta que se vea bien», la olla de siempre. Si otra persona quiere el mismo guiso, necesita una receta escrita con cantidades, orden, temperatura y tiempos. Un pipeline es esa receta escrita.

El cuaderno falla por cuatro razones, casi siempre juntas:

- **Estado oculto** (*hidden state*). Las celdas se pueden correr en cualquier orden, y las variables quedan en la memoria del núcleo aunque borres la celda que las creó. El cuaderno guardado no dice en qué orden se corrió.
- **Datos que se mueven.** La celda dice `pd.read_sql("select * from clientes")`, y esa tabla cambia todos los días. Volver a correr no es repetir: es entrenar con otros datos.
- **Entorno sin anotar.** El modelo depende de Python, pandas, scikit-learn, NumPy y sus dependencias. Cada actualización puede cambiar un valor por defecto, el orden de una operación o un redondeo.
- **Azar sin fijar.** Partir los datos en entrenamiento y prueba, iniciar un bosque aleatorio o barajar los ejemplos usa números aleatorios. Si nadie fija de dónde salen, cada corrida es distinta.

*Diagrama: **El cuaderno frente al pipeline.** Arriba a la izquierda, cuatro celdas del cuaderno de Andrés con el orden real en que se corrieron (los números entre corchetes saltan: 3, 1, 7, 2); arriba a la derecha, los mismos pasos como un pipeline de cinco bloques. Debajo, cinco filas: orden, estado, datos, entorno y azar. Lee cada fila de izquierda a derecha: qué queda fuera del archivo en el cuaderno y qué lo reemplaza en el pipeline.* ([ver el diagrama](https://aaramirez.github.io/mlops/03-entrenamiento-reproducible.html#03-diagrama-1))

Una aclaración: el problema no es Jupyter. Es usar como sistema de producción lo que es un borrador. La exploración sigue en el cuaderno; lo que se lleva al pipeline son las funciones que funcionaron, ya limpias, en archivos `.py` con su versión en Git.

## Semillas, entornos y contenedores

Que un entrenamiento sea **reproducible** (*reproducible*) significa que, con las mismas entradas, da el mismo resultado. Las entradas son más que los datos: también el código, el entorno y el azar. Hay que fijar cada una.

### La semilla: el azar con nombre

Una **semilla** (*random seed*) es el número con que arranca un **generador de números pseudoaleatorios** (*pseudo-random number generator*, PRNG): un algoritmo que produce una secuencia que parece aleatoria, pero que es siempre la misma si empieza con el mismo número. En scikit-learn se fija con el parámetro `random_state` de cada función que usa azar (`train_test_split`, `RandomForestClassifier`, `KFold`); en NumPy, creando un generador con `np.random.default_rng(42)`, como hace `generar_datos.py` desde el capítulo 1.

Fijar la semilla no es hacer trampa ni elegir la que da mejor resultado. Es lo contrario: decidir una antes de mirar, anotarla y, para saber cuánto depende el resultado del azar, entrenar con cinco semillas distintas y reportar el rango. Si el AUC salta de 0,76 a 0,83 según la semilla, el problema no es la semilla: el conjunto de prueba es demasiado pequeño para confiar en el número.

### El entorno: librerías con versión exacta

El **entorno** (*environment*) es el intérprete de Python con todas sus librerías. Un **entorno virtual** (*virtual environment*), creado con `python -m venv`, aísla las librerías de un proyecto de las del resto del computador. Dentro de él, el archivo `requirements.txt` fija las versiones exactas (`scikit-learn==1.9.1`, no `scikit-learn` a secas). Herramientas como `pip-tools`, Poetry o uv generan además un **archivo de bloqueo** (*lock file*) con las versiones de las dependencias de las dependencias, que son las que suelen romper las cosas.

### El contenedor: el computador entero con versión

Un **contenedor** (*container*) empaqueta el sistema operativo base, Python, las librerías y el código en una **imagen** (*image*) que corre igual en la laptop de Andrés, en el servidor de entrenamiento y en la nube. Docker es la herramienta más conocida. Para el entrenamiento, la imagen se construye una vez, se etiqueta (`entrenar-mora-30d:v2`) y se guarda en un registro de imágenes; el pipeline siempre la usa por su etiqueta o, mejor, por su **resumen criptográfico** (*digest*), que cambia si cambia un solo byte. Cómo se construyen y se protegen las imágenes está en [DevOps](https://aaramirez.github.io/devops/temario.html).

*Diagrama: **Las capas de un entrenamiento reproducible.** Cada fila es algo que, si cambia, cambia el resultado. De arriba hacia abajo: el código (con su commit de Git), los datos (con su versión de DVC o su instantánea), los parámetros y la semilla (en un archivo de configuración), las librerías (en el archivo de bloqueo), el sistema y Python (en la imagen del contenedor) y el hardware. A la derecha de cada capa, la herramienta que la fija y lo que se anota en el registro del experimento. La última fila queda atenuada: el hardware casi nunca se fija, y por eso «igual» a veces significa «igual hasta el sexto decimal».* ([ver el diagrama](https://aaramirez.github.io/mlops/03-entrenamiento-reproducible.html#03-diagrama-2))

La última capa merece honestidad. En una tarjeta gráfica, algunas operaciones en paralelo suman en distinto orden según cómo se repartan los hilos, y la suma con decimales no es asociativa: el resultado puede variar en el sexto decimal. Las librerías de aprendizaje profundo tienen opciones para forzar el determinismo, a costa de velocidad. Para el modelo de mora, que es un modelo tabular en CPU, la reproducibilidad exacta sí está al alcance.

> **Laboratorio interactivo: ¿Se repite el resultado?**
>
> Elige qué fijas antes de entrenar: la semilla de la partición, la semilla del modelo, la versión de los datos y las versiones de las librerías. Pulsa «Entrenar 5 veces» y mira los cinco AUC y la huella de las predicciones. Después cambia una sola cosa (la versión de scikit-learn o la tabla de datos) y observa qué se mueve y cuánto.
>
> Se usa en la página: https://aaramirez.github.io/mlops/03-entrenamiento-reproducible.html#03-lab-2

### Práctica (en la terminal): La misma semilla, el mismo resultado

Vas a entrenar el modelo de mora con los datos del mes 0, dos veces con la misma semilla, una con otra y dos sin semilla, y a comparar el AUC y una huella de las predicciones. Trabaja en la carpeta `mora-30d` del capítulo 1, con su entorno activado y los datos generados. Primero anota las versiones exactas de tu entorno:

```
pip freeze > requirements.txt
```

Guarda este programa como `semillas.py`:

```
"""Semillas y huella.

Entrena el modelo de mora con el mes 0 y deja una huella de sus predicciones.
"""
import hashlib, json, sys
import pandas as pd
import sklearn
from sklearn.compose import ColumnTransformer
from sklearn.linear_model import LogisticRegression
from sklearn.metrics import roc_auc_score
from sklearn.model_selection import train_test_split
from sklearn.pipeline import make_pipeline
from sklearn.preprocessing import OneHotEncoder, StandardScaler

NUMERICAS = ["antiguedad_meses", "precio_plan", "dias_atraso_prom_6m", "facturas_tarde_12m",
             "reclamos_90d", "bajo_plan_3m", "pago_parcial_3m"]
semilla = None if sys.argv[1:] == ["azar"] else int(sys.argv[1]) if len(sys.argv) > 1 else 42

datos = pd.read_csv("datos/clientes-m00.csv")
ent, pru = train_test_split(datos, test_size=0.3, random_state=semilla, stratify=datos.mora_30d)
prep = ColumnTransformer([("num", StandardScaler(), NUMERICAS),
                          ("cat", OneHotEncoder(handle_unknown="ignore"), ["metodo_pago"])])
modelo = make_pipeline(prep, LogisticRegression(max_iter=1000)).fit(ent, ent.mora_30d)
p = modelo.predict_proba(pru)[:, 1]
huella = hashlib.sha256(p.round(6).tobytes()).hexdigest()[:12]
print(json.dumps({"semilla": semilla, "sklearn": sklearn.__version__,
                  "auc": round(roc_auc_score(pru.mora_30d, p), 4), "huella": huella}))
```

```
# Windows
python semillas.py 42
python semillas.py 42
python semillas.py 7
python semillas.py azar
python semillas.py azar

# macOS y Linux
python3 semillas.py 42
python3 semillas.py 42
python3 semillas.py 7
python3 semillas.py azar
python3 semillas.py azar
```

1. Compara las dos corridas con semilla 42: el AUC y la huella.
2. Compara con la corrida de semilla 7 y con las dos sin semilla.
3. Abre `requirements.txt` y busca la línea de `scikit-learn`; compárala con la que imprime el programa.

**Qué observar:** con la misma semilla, el AUC y la huella son idénticos, carácter por carácter: el entrenamiento se repitió. La regresión logística no usa azar al ajustarse; lo que cambia con la semilla es qué clientes quedan en la prueba, y con eso el AUC se mueve en el segundo o tercer decimal (alrededor de 0,79). Sin semilla, cada corrida da otro número y otra huella: es el cuaderno de Andrés. Tus decimales pueden diferir de los de otra persona con otra versión de scikit-learn; por eso `requirements.txt` es parte del modelo tanto como el código.

## El pipeline de entrenamiento: datos, validación, entrenamiento, evaluación y registro

Un **pipeline de entrenamiento** (*training pipeline*) es la secuencia de pasos que va de los datos crudos a un modelo registrado, escrita como código y ejecutada siempre igual. Técnicamente es un **grafo dirigido acíclico** (*directed acyclic graph*, DAG): pasos unidos por flechas que dicen qué depende de qué, sin ciclos. Cada paso recibe artefactos con versión, hace una sola cosa y entrega artefactos nuevos.

No confundas este pipeline con el `Pipeline` de scikit-learn, que encadena transformaciones y el estimador dentro de un mismo objeto (se ve en [Aprendizaje automático](https://aaramirez.github.io/aprendizaje-estadistico/temario.html)). El `Pipeline` de scikit-learn vive dentro del paso «entrenar» del pipeline de ML.

Para el modelo de mora, los pasos son cinco:

1. **Cargar** (*ingest*): lee la instantánea de datos con su versión (`clientes-m00.csv`, versionada con DVC en el capítulo 2) y no la tabla viva.
2. **Validar** (*validate*): revisa que los datos tengan la forma y los rangos esperados. Si algo falla, el pipeline se detiene aquí.
3. **Entrenar** (*train*): ajusta el modelo con los parámetros y la semilla del archivo de configuración.
4. **Evaluar** (*evaluate*): mide el modelo en datos que no vio, con las métricas acordadas, y lo compara con el mínimo de la ficha (AUC 0,75) y con el modelo que está hoy en producción.
5. **Registrar** (*register*): si pasa la **compuerta de calidad** (*quality gate*), guarda el modelo en el registro con su linaje: versión de datos, commit, imagen, parámetros y métricas.

*Diagrama: **El pipeline de entrenamiento del modelo de mora.** Los cinco pasos van de izquierda a derecha; debajo de cada uno, el artefacto que produce (la instantánea, el informe de validación, el modelo serializado, el informe de métricas y la versión en el registro). Las dos salidas rojas son las paradas: la validación detiene el pipeline si los datos no cumplen el esquema, y la compuerta no registra un modelo que no supera al de producción. La franja de abajo dice qué fija cada paso: versión de datos, esquema, semilla y parámetros, métricas mínimas y aprobación.* ([ver el diagrama](https://aaramirez.github.io/mlops/03-entrenamiento-reproducible.html#03-diagrama-3))

Cada paso escribe su resultado en disco o en un almacén de objetos, no en la memoria. Eso tiene tres ventajas. Si el paso 3 falla a la mitad, se vuelve a correr desde el 3 sin repetir la carga. Un paso cuyo código y entradas no cambiaron no se vuelve a ejecutar: se reutiliza su artefacto, lo que se llama **caché** (*caching*). Y cualquier persona puede abrir el informe de validación del 4 de marzo y ver exactamente qué datos entraron.

> **Laboratorio interactivo: Arma el pipeline y míralo correr**
>
> Enciende o apaga cada bloque del pipeline y elige el escenario: datos normales, una exportación que trae los días de atraso en horas o un modelo que sale peor que el de producción. Pulsa «Correr» y sigue cada paso: qué artefacto produce, dónde se detiene y qué termina en el registro. Prueba el escenario de las horas sin el bloque de validación.
>
> El bloque 3, entrenar, siempre está. Sin el bloque 1 se lee la tabla viva; sin el 5, todo lo entrenado se registra.
>
> Se usa en la página: https://aaramirez.github.io/mlops/03-entrenamiento-reproducible.html#03-lab-1

## Validar los datos antes de entrenar

La mayoría de los modelos malos que llegan a producción no tienen un error en el algoritmo: tienen un error en los datos. Una columna que cambió de unidad, un sistema de origen que empezó a mandar vacíos, una categoría nueva, una exportación que se cortó a la mitad. El modelo entrena igual, porque los modelos no protestan: aprenden lo que les des.

> **Imagínalo así.** Validar los datos es lo que hace un cocinero cuando recibe el pedido del proveedor: revisa que llegaron diez kilos y no cien gramos, que la leche no está vencida y que el pescado huele a mar. No cocina con lo que llegó y después prueba el plato: rechaza el pedido en la puerta.

La validación compara los datos contra un **esquema** (*schema*), una descripción de lo que se espera de cada columna. Las reglas típicas son de cinco tipos:

- **Estructura**: están todas las columnas, con su tipo (entero, decimal, fecha, texto).
- **Completitud**: la fracción de vacíos de cada columna no pasa de un umbral.
- **Rangos y dominios**: `dias_atraso_prom_6m` entre 0 y 60; `metodo_pago` solo con los cinco valores conocidos.
- **Volumen**: el número de filas está cerca del de la última vez (150.000 clientes no se vuelven 40.000 en un mes).
- **Distribución**: la media o los cuantiles de cada variable no se alejan demasiado de los de la versión anterior. Medir cuánto se alejan es el tema del [capítulo 7](https://aaramirez.github.io/mlops/07-monitoreo.html).

Hay librerías para escribir estas reglas sin reinventarlas: **Great Expectations**, **pandera** y **TensorFlow Data Validation** son ejemplos del mercado. Todas hacen lo mismo en el fondo: reglas declaradas, un informe legible y una salida que detiene el pipeline. La calidad de los datos en las fuentes, antes de que lleguen al modelo, es tema de [Ingeniería de datos](https://aaramirez.github.io/ingenieria-de-datos/temario.html); aquí validamos lo que el modelo está a punto de comer.

### Práctica (en la terminal): Un pipeline que se detiene a tiempo

Vas a correr el pipeline de cinco pasos del modelo de mora con los datos del mes 0 y con una exportación que trae los días de atraso en horas, y a probarlo con pytest. Sigue en la carpeta `mora-30d`, con el entorno activado, y agrega pytest:

```
pip install pytest
```

Guarda este programa como `pipeline.py`:

```
"""Pipeline de mora.

Cinco pasos: cargar, validar, entrenar, evaluar y registrar.
"""
import hashlib, json, sys
from pathlib import Path
import joblib, pandas as pd, sklearn
from sklearn.compose import ColumnTransformer
from sklearn.linear_model import LogisticRegression
from sklearn.metrics import roc_auc_score
from sklearn.model_selection import train_test_split
from sklearn.pipeline import make_pipeline
from sklearn.preprocessing import OneHotEncoder, StandardScaler

CONFIG = {"datos": "datos/clientes-m00.csv", "semilla": 42, "auc_minimo": 0.75,
          "auc_produccion": 0.79, "version": "v2"}
NUMERICAS = ["antiguedad_meses", "precio_plan", "dias_atraso_prom_6m", "facturas_tarde_12m",
             "reclamos_90d", "bajo_plan_3m", "pago_parcial_3m"]
RANGOS = {"antiguedad_meses": (1, 120), "precio_plan": (10, 100), "dias_atraso_prom_6m": (0, 60),
          "reclamos_90d": (0, 10), "bajo_plan_3m": (0, 1), "mora_30d": (0, 1)}
METODOS = {"debito", "tarjeta", "efectivo", "transferencia", "billetera"}

def cargar(ruta, romper=False):
    df = pd.read_csv(ruta)
    if romper:  # la exportación de este mes trae los días de atraso en horas
        df["dias_atraso_prom_6m"] = df["dias_atraso_prom_6m"] * 24
    huella = hashlib.sha256(Path(ruta).read_bytes()).hexdigest()[:12]
    return df, huella

def validar(df):
    errores = [f"falta {c}" for c in NUMERICAS + ["metodo_pago", "mora_30d"] if c not in df]
    for col, (lo, hi) in RANGOS.items():
        if col in df and not df[col].between(lo, hi).all():
            errores.append(f"{col} fuera de [{lo}, {hi}] (máximo {df[col].max():g})")
    if "metodo_pago" in df and not set(df.metodo_pago.unique()) <= METODOS:
        errores.append(f"metodo_pago desconocido: {set(df.metodo_pago.unique()) - METODOS}")
    if df.isna().mean().max() > 0.01:
        errores.append("más de 1 % de vacíos en alguna columna")
    if len(df) < 10_000:
        errores.append(f"muy pocas filas: {len(df)}")
    return errores

def entrenar(df, semilla):
    ent, pru = train_test_split(df, test_size=0.3, random_state=semilla, stratify=df.mora_30d)
    prep = ColumnTransformer([("num", StandardScaler(), NUMERICAS),
                              ("cat", OneHotEncoder(handle_unknown="ignore"), ["metodo_pago"])])
    modelo = make_pipeline(prep, LogisticRegression(max_iter=1000)).fit(ent, ent.mora_30d)
    return modelo, pru

def evaluar(modelo, pru):
    return roc_auc_score(pru.mora_30d, modelo.predict_proba(pru)[:, 1])

def registrar(modelo, auc, huella):
    if auc < CONFIG["auc_minimo"] or auc < CONFIG["auc_produccion"] - 0.01:
        return f"rechazado: AUC {auc:.3f} (mínimo {CONFIG['auc_minimo']}, producción {CONFIG['auc_produccion']})"
    Path("registro").mkdir(exist_ok=True)
    nombre = f"registro/mora-30d-{CONFIG['version']}"
    joblib.dump(modelo, nombre + ".joblib")
    linaje = {**CONFIG, "auc": round(auc, 4), "huella_datos": huella, "sklearn": sklearn.__version__}
    Path(nombre + ".json").write_text(json.dumps(linaje, indent=2))
    return f"registrado {nombre}.joblib con AUC {auc:.3f}"

if __name__ == "__main__":
    df, huella = cargar(CONFIG["datos"], romper="--romper" in sys.argv)
    print(f"1 cargar     {len(df)} filas · huella {huella}")
    errores = validar(df)
    if errores:
        sys.exit("2 validar    DETENIDO: " + "; ".join(errores))
    print("2 validar    ok")
    modelo, pru = entrenar(df, CONFIG["semilla"])
    print(f"3 entrenar   semilla {CONFIG['semilla']}")
    auc = evaluar(modelo, pru)
    print(f"4 evaluar    AUC {auc:.3f}")
    print("5 registrar ", registrar(modelo, auc, huella))
```

Y este, en la misma carpeta, como `test_pipeline.py`:

```
import pandas as pd
from pipeline import CONFIG, cargar, validar, entrenar, evaluar

DATOS, _ = cargar(CONFIG["datos"])

def test_acepta_los_datos_buenos():
    assert validar(DATOS) == []

def test_rechaza_dias_en_horas():
    malos, _ = cargar(CONFIG["datos"], romper=True)
    assert any("dias_atraso_prom_6m" in e for e in validar(malos))

def test_rechaza_un_metodo_de_pago_nuevo():
    assert validar(DATOS.assign(metodo_pago="cripto")) != []

def test_entrenar_es_determinista():
    a = evaluar(*entrenar(DATOS, semilla=1))
    b = evaluar(*entrenar(DATOS, semilla=1))
    assert a == b

def test_mas_facturas_tarde_no_baja_el_riesgo():
    modelo, pru = entrenar(DATOS, semilla=42)
    antes = modelo.predict_proba(pru)[:, 1]
    despues = modelo.predict_proba(pru.assign(facturas_tarde_12m=pru.facturas_tarde_12m + 1))[:, 1]
    assert (despues >= antes).all()
```

```
# Windows
python pipeline.py
python pipeline.py --romper
python -m pytest -q

# macOS y Linux
python3 pipeline.py
python3 pipeline.py --romper
python3 -m pytest -q
```

1. Corre el pipeline normal, anota el AUC y abre `registro/mora-30d-v2.json`.
2. Córrelo con `--romper` y lee el mensaje del paso 2.
3. Corre las pruebas y mira cuántas pasan.

**Qué observar:** con los datos normales los cinco pasos terminan, el AUC ronda 0,79 y el modelo queda en `registro/` con un JSON de linaje: la huella del archivo de datos, la semilla, la versión de scikit-learn y los umbrales. Con `--romper` el pipeline se detiene en el paso 2, dice qué columna falló y su máximo, y no entrena nada. Fíjate en que los días en horas no producen ningún error de Python: sin la validación, el modelo habría entrenado feliz con una variable 24 veces más grande. Las cinco pruebas pasan en segundos y revisan cosas distintas: dos reglas de validación, el determinismo y una prueba direccional. En el capítulo 2 registraste la v1 en MLflow; aquí el paso 5 escribe archivos para que el ejemplo corra sin servidor, y cambiarlo por el registro de MLflow es cambiar esa función.

## Orquestadores de ML

Correr cinco pasos en orden en tu computador se resuelve con un programa de Python. En producción aparecen preguntas nuevas: ¿quién lo lanza cada mes?, ¿en qué máquina corre el paso de entrenamiento, que necesita más memoria?, ¿qué pasa si el paso 3 falla a las 3 de la mañana?, ¿dónde se ven los artefactos de la corrida del 4 de marzo? Eso lo resuelve un **orquestador** (*orchestrator*): un sistema que ejecuta los pasos de un DAG, cada uno en su contenedor, con reintentos, programación, registros y una interfaz para ver cada corrida.

> **Imagínalo así.** El orquestador es el jefe de cocina en la hora pico. No cocina ningún plato, pero sabe qué estación prepara qué, en qué orden salen los platos de cada mesa, a quién pasarle la sartén si un cocinero se enferma y qué se sirvió en cada mesa a qué hora.

Los orquestadores generales de datos, como Airflow, Dagster o Prefect, sirven también para entrenar modelos, y se estudian en [Ingeniería de datos](https://aaramirez.github.io/ingenieria-de-datos/temario.html). Los orquestadores de ML agregan lo propio del aprendizaje automático: guardan cada artefacto con su linaje, comparan corridas, reutilizan pasos en caché y piden GPU para un paso y no para otro. Algunos ejemplos del mercado:

- **Kubeflow Pipelines**: de código abierto, corre sobre Kubernetes. Cada paso es un componente con una imagen de contenedor; el pipeline se escribe en Python y se compila a una especificación.
- **Servicios gestionados** de las nubes, como Vertex AI Pipelines, SageMaker Pipelines o Azure Machine Learning: la misma idea, sin administrar el clúster.
- **Herramientas livianas**, como Metaflow, ZenML o los propios proyectos de MLflow, que empiezan en el computador y escalan después.

Elegir el orquestador importa menos de lo que parece. Lo que importa es que el pipeline ya esté escrito como pasos con entradas y salidas claras: eso se lleva a cualquier orquestador en días. Un cuaderno, en cambio, no se lleva a ninguno.

> **Un caso real.** **El modelo que solo corría los martes.** En una empresa de servicios, el modelo de riesgo de cobranza se reentrenaba cada mes con un cuaderno que corría su autor. Cuando cambió de equipo, nadie más pudo hacerlo: el cuaderno leía un archivo de una carpeta personal y tenía una celda que solo funcionaba si antes se había corrido otra, más abajo. Pasaron cuatro meses sin reentrenar. Rehacerlo como pipeline llevó tres semanas, la mitad de ellas en descubrir qué hacía cada celda. El primer pipeline no tenía orquestador: era un programa con cinco funciones, un archivo de configuración y una tarea programada. El orquestador llegó medio año después, sin cambiar los pasos.

## Pruebas para código de aprendizaje automático

El código de ML se prueba como cualquier código, más algunas pruebas propias. La diferencia es que no siempre hay una «respuesta correcta» exacta que comparar: un modelo nuevo puede tener otro AUC y seguir siendo bueno. Por eso las pruebas se dividen en cuatro grupos:

| Tipo de prueba | Qué revisa | Ejemplo en el modelo de mora |
|---|---|---|
| **Unitarias** (*unit tests*) | Cada función, con datos pequeños hechos a mano | `dias_atraso_prom_6m` da 3,75 para un historial conocido |
| **De datos** (*data tests*) | Que las reglas de validación atrapan lo que deben | Una exportación en horas no pasa `validar` |
| **Del modelo** (*model tests*) | Comportamientos esperados, no un número exacto | Una factura tarde más no baja la probabilidad de mora; el AUC supera al de una regla simple |
| **De integración** (*integration tests*) | El pipeline completo con una muestra pequeña | Los cinco pasos corren de punta a punta en menos de un minuto |

Las pruebas del modelo merecen un comentario. Una **prueba de invariancia** (*invariance test*) cambia algo que no debería importar (el nombre del cliente) y verifica que la predicción no cambie. Una **prueba direccional** (*directional test*) cambia algo que sí importa en una dirección conocida (una factura tarde más en `facturas_tarde_12m`) y verifica que la probabilidad suba o al menos no baje. Una **prueba de mínimo** compara contra una **línea base** (*baseline*): si el modelo no supera a la regla «más de dos facturas tarde es riesgo», sobra.

Estas pruebas corren en la **integración continua** (*continuous integration*, CI) con cada cambio de código, con datos sintéticos y en segundos. La evaluación con datos reales, que tarda más, corre en el paso «evaluar» del pipeline. La integración continua en general está en [DevOps](https://aaramirez.github.io/devops/temario.html), y una rúbrica completa para saber si un sistema de ML está listo para producción es el «ML Test Score» de Google, enlazado al final.

> **En la práctica.** **De la v1 a la v2.** Valeria convirtió los scripts sueltos en un pipeline con cinco funciones (`cargar`, `validar`, `entrenar`, `evaluar`, `registrar`), un archivo de configuración con la versión de datos, la semilla 42 y los umbrales de la ficha, y un `requirements.txt` con versiones exactas. La primera corrida dio 0,789, el mismo AUC de la v1 al tercer decimal, y auditoría la repitió por su cuenta con un solo comando. El modelo es el mismo, así que no cumplía la regla del registro que pide superar al campeón por 0,01: esa regla es para mejoras. Esto era otra cosa, la misma receta con un proceso que se puede rehacer, y la gerente de Cobranzas y Valeria aprobaron el reemplazo a mano, con una etiqueta que lo explica. Así entró la v2, con la compuerta del pipeline revisando que no empeore y el linaje completo. La primera exportación rota llegó a los dos meses: los días de atraso venían en horas. El pipeline se detuvo en la validación, el equipo de datos corrigió la exportación y la corrida se repitió al día siguiente, sin que nadie en Cobranzas se enterara.

## La idea clave

El entrenamiento como pipeline, no como cuaderno. Cada paso con entradas y salidas con versión (datos, validación, entrenamiento, evaluación y registro), el azar con semilla, el entorno con versiones exactas o en un contenedor, los datos validados antes de entrenar y pruebas que corren con cada cambio. Así cualquiera repite el modelo con un comando, y un error en los datos detiene el proceso antes de llegar al negocio.

## Pruébate

### Pruébate

- **¿Por qué volver a correr todas las celdas de un cuaderno no garantiza el mismo modelo?**
  Respuesta: Porque el cuaderno no guarda el orden en que se corrieron las celdas ni el estado de la memoria, suele leer tablas vivas que cambian y no anota las versiones de las librerías ni las semillas.
- **¿Fijar la semilla es elegir la que da el mejor resultado?**
  Respuesta: No. Se decide una antes de mirar y se anota; para saber cuánto pesa el azar se entrena con varias semillas y se reporta el rango.
- **¿Qué diferencia hay entre un archivo `requirements.txt` con versiones exactas y un contenedor?**
  Respuesta: El primero fija las librerías de Python; el contenedor fija además el sistema operativo base, el intérprete y todo lo instalado, y corre igual en cualquier máquina.
- **¿Qué hace el paso de validación cuando los datos no cumplen el esquema, y por qué no basta con que Python no dé error?**
  Respuesta: Detiene el pipeline antes de entrenar. Un cambio de unidad o de rango no produce errores de Python: el modelo entrena igual y aprende algo equivocado.
- **¿Qué es una prueba direccional y qué verificaría en el modelo de mora?**
  Respuesta: Una prueba que cambia una entrada en una dirección conocida y revisa que la predicción se mueva como se espera; por ejemplo, que una factura tarde más no baje la probabilidad de mora.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Por qué la suma de números con decimales en una computadora no es asociativa, y qué tiene que ver la norma IEEE 754?
   Pista: busca «floating point addition associativity».
2. ¿Qué diferencia hay entre una etiqueta de imagen de contenedor y su *digest* SHA-256, y por qué una etiqueta puede apuntar a otra imagen mañana?
3. ¿Qué algoritmo usa por defecto `np.random.default_rng` y por qué NumPy dejó de recomendar `np.random.seed`?
   Pista: busca «NumPy PCG64» y «legacy random generation».
4. ¿Qué es la especificación intermedia en que se compila un pipeline de Kubeflow y para qué sirve?
   Pista: busca «Kubeflow Pipelines IR YAML».
5. ¿Qué son las pruebas basadas en propiedades (*property-based testing*) y cómo se usan con la librería Hypothesis?

## Para saber más

### Para saber más

- [scikit-learn: controlar el azar](https://scikit-learn.org/stable/common_pitfalls.html#controlling-randomness) · documentación, en inglés
- [Kubeflow Pipelines: introducción](https://www.kubeflow.org/docs/components/pipelines/overview/) · documentación, en inglés
- [Great Expectations: documentación](https://docs.greatexpectations.io/docs/home/) · validación de datos, en inglés
- [The ML Test Score (Google Research)](https://research.google/pubs/the-ml-test-score-a-rubric-for-ml-production-readiness-and-technical-debt-reduction/) · artículo, en inglés
