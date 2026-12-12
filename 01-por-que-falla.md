---
titulo: "Por qué falla un modelo en producción"
curso: "IA en producción (MLOps)"
posicion: "Capítulo 01 de 11"
url: https://aaramirez.github.io/mlops/01-por-que-falla.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Por qué falla un modelo en producción

*Un modelo de mora con buen AUC en el cuaderno de un analista no es todavía un producto: depende de una persona, de un archivo y de que el mundo no cambie. Este capítulo recorre por qué fallan los modelos en producción, el ciclo de vida que los mantiene vivos y los niveles de madurez de un equipo, y presenta el modelo que acompaña todo el curso.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mlops/01-por-que-falla.html.

## Del cuaderno al servicio: lo que cambia

En una empresa de servicios por suscripción, Andrés, analista del área de Cobranzas, armó hace un año un modelo que predice qué clientes no van a pagar su próxima factura. Lo hizo en su laptop, en un **cuaderno** (*notebook*), un documento de Jupyter donde se mezclan celdas de código, tablas y gráficos. El primer resultado fue espectacular: un AUC de 0,86. La gerente de Cobranzas lo celebró y desde entonces, cada mes, Andrés corre el cuaderno, exporta una lista en Excel y la manda por correo.

Hasta que Andrés se fue de vacaciones tres semanas. Ese mes no hubo lista. Cuando volvió, la gerente le dijo otra cosa: «la lista ya no atina; llamamos a gente que paga y se nos escapan los que no». Andrés abrió el cuaderno y no pudo repetir el 0,86: el archivo de datos de aquella vez ya no existía, y las celdas habían cambiado tantas veces que no sabía en qué orden las había corrido.

> **Imagínalo así.** La receta de la abuela sale perfecta cuando la cocina ella: sabe cuánto es «una pizca», qué olla calienta más y cuándo el arroz «ya está». Un restaurante no puede depender de eso. Necesita la receta escrita con cantidades, proveedores que entreguen siempre el mismo ingrediente, una cocina que funcione aunque falte un cocinero y alguien que pruebe el plato antes de que salga. El sabor puede ser idéntico; lo que cambia es todo lo que rodea la receta.

El modelo de Andrés no estaba mal hecho. Le faltaba todo lo demás. Llevar un modelo a **producción** (*production*), el ambiente donde los resultados se usan para decidir en serio, cambia casi todo menos el modelo:

- **Los datos ya no son un archivo.** Son tablas de facturación, del **CRM** (*Customer Relationship Management*, gestión de la relación con clientes) y de tickets que cambian cada día. Llegan columnas vacías, categorías que nadie había visto y formatos nuevos.
- **El código tiene que poder repetirse.** Otra persona, otra máquina u otro mes deben obtener el mismo modelo con los mismos datos.
- **Alguien tiene que correrlo** a la hora indicada, aunque su autor esté de vacaciones.
- **Cada predicción tiene que poder explicarse:** qué versión del modelo la hizo y con qué datos se entrenó esa versión.
- **Alguien tiene que mirar** si el modelo sigue acertando, porque ningún error salta solo.

A esa disciplina se le llama **MLOps** (*Machine Learning Operations*, operaciones de aprendizaje automático): las prácticas y herramientas para versionar, entrenar de forma repetible, desplegar, vigilar y renovar modelos de **aprendizaje automático** (*machine learning*, ML). El nombre viene de DevOps, que hizo lo mismo con el software en general; los fundamentos de integración continua y contenedores están en [DevOps](https://aaramirez.github.io/devops/temario.html), y cómo se entrena un modelo, en [Aprendizaje automático](https://aaramirez.github.io/aprendizaje-estadistico/temario.html).

*Diagrama: **El mismo modelo, dos mundos.** Cada fila es un aspecto del trabajo; la columna de la izquierda es cómo se resuelve en el cuaderno de Andrés y la de la derecha, en producción. Lee las filas de arriba abajo: datos, código, quién lo corre, entrada, salida, qué pasa si falla y cuánto vive. La nota de abajo es la idea del capítulo: los coeficientes del modelo pueden ser idénticos en las dos columnas.* ([ver el diagrama](https://aaramirez.github.io/mlops/01-por-que-falla.html#01-diagrama-1))

## El ciclo de vida de un modelo

Un programa común, una vez probado, hace lo mismo mientras nadie lo cambie. Un modelo no: aprendió de datos de un momento, y el mundo sigue moviéndose. Por eso un modelo no se «termina»; se mantiene vivo dando vueltas a un **ciclo de vida** (*model lifecycle*).

> **Imagínalo así.** Un auto no termina cuando sale de la fábrica. Se le cambia el aceite, se revisa cada tantos kilómetros, una luz en el tablero avisa cuando algo anda mal y un día se reemplaza por uno nuevo. Fabricarlo es una etapa; mantenerlo andando es casi toda su vida.

El ciclo tiene cinco etapas, más una que va antes de todas:

- **Antes de todo, el problema.** Qué decisión del negocio mejora el modelo y con qué métrica se sabrá. Para Andrés: a quién llama Cobranzas antes de que venza la factura.
- **1 · Datos.** Recolectar, **versionar** (*versioning*: guardar cada estado con un identificador para poder volver a él), validar que tengan la forma esperada y calcular las **variables** (*features*), las columnas que el modelo usa para predecir.
- **2 · Entrenar y evaluar.** Probar alternativas, anotar cada **experimento** (*experiment*) con sus parámetros y métricas, y guardar el modelo elegido en un **registro de modelos** (*model registry*).
- **3 · Servir y desplegar.** Poner el modelo a responder, **por lotes** (*batch*, muchas predicciones de una vez) o **en línea** (*online*, una a una por una API), y cambiar de versión sin poner en riesgo el negocio.
- **4 · Monitorear.** Vigilar no solo que el servicio responda, sino que el modelo siga acertando.
- **5 · Reentrenar y gobernar.** Cuando el modelo se degrada, entrenar uno nuevo con datos recientes, compararlo con el actual, aprobarlo y retirar el viejo. Y vuelta a los datos.

*Diagrama: **El ciclo de vida y los capítulos del curso.** Empieza a la izquierda, en el problema de negocio, y sigue las flechas: datos, entrenamiento, servicio y despliegue, monitoreo, reentrenamiento y de nuevo datos. Cada etapa tiene un color que se repite en todas las figuras y laboratorios del curso: ámbar para los datos, verde para entrenar, azul para servir y desplegar, morado para monitorear y rosa para reentrenar y gobernar. Abajo de cada etapa, los capítulos que la tratan. La franja punteada son los capítulos que cruzan todo el ciclo: modelos de lenguaje, prompts y plataforma.* ([ver el diagrama](https://aaramirez.github.io/mlops/01-por-que-falla.html#01-diagrama-2))

## La deuda técnica oculta de los sistemas de aprendizaje automático

En 2015, un grupo de ingenieros de Google publicó un artículo que se volvió clásico: «*Hidden Technical Debt in Machine Learning Systems*» (la deuda técnica oculta de los sistemas de aprendizaje automático). Su figura más citada muestra un sistema de ML real como un mosaico de piezas grandes, con el código del modelo como un recuadro pequeño en el medio.

**Deuda técnica** (*technical debt*) es el costo futuro de un atajo de hoy. Como una deuda de dinero, cobra intereses: cada mes que el atajo sigue ahí, cambiar algo cuesta más. El artículo dice que los sistemas de ML acumulan deuda más rápido que el software común, porque a la deuda del código le suman la de los datos.

> **Imagínalo así.** La punta de un iceberg es lo que se ve desde el barco; el resto, siete veces más grande, está bajo el agua. El cuaderno de Andrés es la punta. Lo que hunde el barco es lo que no se ve: de dónde salen los datos, quién los revisa, quién corre el modelo y quién se entera cuando se equivoca.

Algunas formas de esa deuda aparecen en el modelo de mora:

- **Pegamento** (*glue code*): el código que exporta de facturación, junta con el CRM, limpia y da formato suele ser diez veces más largo que el del modelo, y nadie lo prueba.
- **Dependencias de datos inestables:** el modelo usa una columna que otro equipo calcula. Si ese equipo cambia la fórmula, el modelo se degrada sin que ningún código suyo haya cambiado.
- **Configuración dispersa:** el umbral, las rutas, la lista de variables y las fechas de corte viven en celdas, en correos y en la cabeza de Andrés.
- **Bucles de retroalimentación** (*feedback loops*): las predicciones cambian el mundo que el modelo mide. El artículo describe varias formas de este problema; el capítulo 08 vuelve sobre él.

*Diagrama: **El modelo es la parte pequeña del sistema.** El recuadro con borde rojo en el centro es el código del modelo: lo que hay en el cuaderno. Alrededor, con el color de su etapa, las piezas que hacen falta para que funcione en producción: recolección, extracción y verificación de datos (ámbar), recursos de cómputo (verde), gestión de procesos e infraestructura de servicio (azul), herramientas de análisis y monitoreo (morado), y la configuración (gris). El tamaño de cada pieza sugiere el trabajo que pide, no una medida exacta.* ([ver el diagrama](https://aaramirez.github.io/mlops/01-por-que-falla.html#01-diagrama-3))

## Fallas típicas: diferencias entre entrenamiento y servicio, deriva y fuga de datos

Las fallas de un modelo en producción tienen nombres, y conviene conocerlos porque cada uno se ataca con una herramienta distinta. Tres aparecen una y otra vez.

**La diferencia entre entrenamiento y servicio** (*training-serving skew*) ocurre cuando una variable se calcula de una forma para entrenar y de otra para predecir. En el cuaderno, `dias_atraso_prom_6m` es el promedio de días de atraso de los últimos seis pagos hechos. Cuando un ingeniero la reescribe para el servicio, usa seis meses de calendario y cuenta como cero la factura que todavía no vence. El nombre es el mismo, el número no: el mismo cliente parece más puntual en producción y el modelo lo deja fuera de la lista. Nada da error. El capítulo 04, con los *feature stores*, ataca justo esto.

**La deriva** (*drift*) es que el mundo cambie después del entrenamiento. Tiene dos formas:

- **Deriva de datos** (*data drift*): cambian las entradas. Aparece un método de pago nuevo, la billetera móvil, que el modelo nunca vio; sube la tarifa y todos los precios se mueven.
- **Deriva de concepto** (*concept drift*): cambia la relación entre las entradas y el resultado. Después de un alza de tarifas, clientes que siempre pagaron a tiempo empiezan a atrasarse; el historial, que era la mejor pista, ya no anuncia la mora como antes.

> **Imagínalo así.** Un mapa de la ciudad impreso hace cinco años sigue siendo exacto en casi todo. Pero abrieron una avenida nueva (deriva de datos: aparece algo que el mapa no tiene) y una calle que antes era de doble sentido ahora es de uno (deriva de concepto: el mismo camino ya no lleva al mismo lugar). El mapa no se rompió; el mundo cambió debajo de él.

**La fuga de datos** (*data leakage*) es entrenar con información que no va a existir en el momento de predecir. Es la falla más traicionera porque produce los mejores números. El cuaderno de Andrés usaba la columna `gestion_cobranza`, que marca si Cobranzas ya llamó al cliente por esa factura. Esa llamada ocurre después del vencimiento, casi siempre porque el cliente no pagó. Es una pista que viene del futuro: el modelo la aprovecha, el AUC sube a 0,86 y el día en que de verdad hay que predecir, cuando la factura recién sale, la columna vale cero para todos.

*Diagrama: **Tres fallas típicas.** El panel de la izquierda muestra la misma variable calculada con dos recetas, con dos números distintos para el mismo cliente. El del centro muestra la deriva: tres barras con los métodos de pago del mes 0, del 6 y del 12, donde la billetera (en rojo) crece y el efectivo se achica, y debajo las dos formas de deriva. El de la derecha es la vida de una factura, de arriba abajo: el día 0 se predice, el día 15 vence, el día 20 llama Cobranzas y el día 45 se sabe si hubo mora. La flecha punteada señala la fuga: un dato del día 20 usado para predecir el día 0.* ([ver el diagrama](https://aaramirez.github.io/mlops/01-por-que-falla.html#01-diagrama-4))

El laboratorio pone a andar el modelo honesto, sin la columna con fuga, durante un año de producción. El modelo se entrena en tu navegador con los clientes del mes 0, con las mismas reglas que el script de la práctica del final del capítulo.

> **Laboratorio interactivo: El modelo que se degrada con el tiempo**
>
> Avanza los meses de producción y mira el AUC del modelo y la mora real frente a la que espera. Apaga y prende los tres cambios del mundo para ver cuál pesa más. Fíjate en la tarjeta del servidor: nunca cambia de color.
>
> Se usa en la página: https://aaramirez.github.io/mlops/01-por-que-falla.html#01-lab-1

Con todo prendido, el AUC se mantiene cerca de 0,80 durante cinco meses y cae por debajo de 0,75 cuando cambia la relación entre historial y mora, en el mes 6. Con el alza de tarifas, la mora real sube y el modelo sigue esperando la de siempre. Y la tarjeta del servidor sigue en verde: el servicio responde, el modelo se equivoca. Eso es lo que el capítulo 07 aprende a vigilar.

> **Un caso real.** **La pandemia que desajustó los modelos.** En marzo y abril de 2020, en pocas semanas, la gente cambió lo que compraba, cómo pagaba y desde dónde trabajaba. Equipos de comercio electrónico, de detección de fraude y de pronóstico de inventarios contaron públicamente que sus modelos, entrenados con años de historia, empezaron a recomendar productos agotados, a marcar como fraude compras legítimas y a pronosticar mal la demanda. Los que tenían monitoreo vieron la caída en días y pasaron a decisiones manuales o a reentrenar con datos recientes; los que no, se enteraron por las quejas. Lo que enseña es que la deriva no avisa: un modelo se puede degradar mucho más rápido que el ciclo con que un equipo lo revisa.

## Los niveles de madurez de MLOps: manual, pipelines automáticos y CI/CD de modelos

No todos los equipos necesitan la misma maquinaria. Para ubicarse, Google propuso tres **niveles de madurez** (*maturity levels*) que hoy se usan como referencia en toda la industria:

| Nivel | Cómo se entrena | Cómo llega a producción | Quién se entera de una falla |
|---|---|---|---|
| **0 · Manual** | A mano, en un cuaderno, cuando alguien decide | Alguien copia un archivo del modelo | Nadie, hasta que el negocio se queja |
| **1 · Pipeline automático** | Un **pipeline** (*ML pipeline*, cadena automática de pasos: datos, validación, entrenamiento, evaluación y registro) que corre solo por calendario o por alerta | El pipeline deja un modelo registrado; el despliegue del pipeline mismo todavía es manual | Alertas sobre el modelo que disparan el reentrenamiento |
| **2 · CI/CD de modelos** | Igual que el nivel 1 | El código del pipeline pasa por **CI/CD** (*continuous integration / continuous delivery*, integración y entrega continuas): pruebas automáticas, registro y aprobación antes de llegar a producción | Lo mismo, con todo el ciclo automatizado y auditado |

> **Imagínalo así.** Hacer pan tiene niveles. Al principio, una persona amasa y hornea a mano cada vez que hay hambre. Después, una máquina de pan hace la masa sola a las seis de la mañana con la receta cargada: eso es un pipeline. Al final, una panadería industrial prueba cada cambio de receta en un lote chico antes de pasarlo a la línea de producción: eso es CI/CD de la receta, no solo del pan.

Dos aclaraciones. Primero, el nivel 2 no es la meta de todos: un modelo que se usa una vez por trimestre puede vivir feliz en el nivel 1. Segundo, el nivel lo marca el eslabón más débil. Un equipo con un tablero de monitoreo precioso, pero sin datos versionados ni un pipeline que entrene solo, sigue en el nivel 0: verá caer el modelo y no tendrá cómo reaccionar a tiempo. Microsoft y otros proveedores publican escalas con más peldaños, pero la idea es la misma.

> **Laboratorio interactivo: Ubica a un equipo en los niveles de madurez**
>
> Elige, para cada aspecto, cómo trabaja hoy un equipo, o carga uno de los perfiles de ejemplo. Las barras muestran cada aspecto con el color de su etapa, las tarjetas marcan el nivel alcanzado y la lectura dice qué falta para el siguiente.
>
> Se usa en la página: https://aaramirez.github.io/mlops/01-por-que-falla.html#01-lab-2

## El modelo de mora que recorre el curso

Para que cada herramienta tenga un ejemplo concreto, el curso lleva a producción un solo modelo, de principio a fin. La empresa es la misma de [IA en la empresa](https://aaramirez.github.io/adopcion-de-ia/temario.html) y de [Aplicaciones con IA](https://aaramirez.github.io/aplicaciones-con-ia/temario.html): una **empresa de servicios ficticia** que vende un servicio por suscripción a hogares y pequeños negocios, con 800 empleados y 150.000 clientes. Entre los pilotos sueltos de su punto de partida había uno que aquí importa: un modelo de predicción de mora que vivía en el computador de un analista. Es el de Andrés. Todos los datos del curso son inventados.

El problema de negocio es concreto. Cada mes, el día que se emiten las facturas, Cobranzas quiere una **lista de gestión preventiva**: los clientes con más riesgo de caer en mora, para recordarles el pago y ofrecerles un acuerdo antes de que venza la factura. La mora importa por sí misma y porque termina en corte, y el corte termina muchas veces en **abandono involuntario** (*involuntary churn*): el cliente que se pierde no porque quiera irse, sino porque dejó de pagar.

El equipo también es concreto. **Andrés** conoce los datos y el negocio. **Valeria**, ingeniera de aprendizaje automático (*ML engineer*), llega para llevar el modelo a producción. La **gerente de Cobranzas** es la dueña del caso y usuaria de la lista, y la **directora de operaciones** es la patrocinadora que decidió que el modelo deje de depender de una laptop.

La ficha del modelo, que se repite en todo el curso:

| Elemento | Valor |
|---|---|
| Nombre en el registro | `mora-30d` |
| Qué predice | La probabilidad de que la factura del mes siga sin pagar 30 días después de su vencimiento (`mora_30d` = 1) |
| Cuándo predice | El día 0, cuando se emite la factura; el vencimiento es el día 15 |
| Variables | `antiguedad_meses`, `precio_plan`, `metodo_pago`, `dias_atraso_prom_6m`, `facturas_tarde_12m`, `reclamos_90d`, `bajo_plan_3m`, `pago_parcial_3m` |
| Variable prohibida | `gestion_cobranza`: se registra después del vencimiento (fuga de datos) |
| Algoritmo de partida | Regresión logística de scikit-learn con variables escaladas y `metodo_pago` en columnas binarias |
| Métrica principal | **AUC** (*Area Under the ROC Curve*, área bajo la curva ROC): la probabilidad de que el modelo le dé más puntaje a un cliente que caerá en mora que a uno que no. 0,5 es azar y 1,0 es perfecto |
| Línea de partida | AUC 0,79 sin la fuga (el cuaderno decía 0,86 con ella); mínimo aceptado en producción: 0,75 |
| Umbral de decisión | Probabilidad ≥ 0,30: el cliente entra a la lista |
| Mora de referencia | Alrededor del 8 % de las facturas de cada mes |

La **etiqueta** (*label*), lo que el modelo aprende a predecir, llega tarde: la mora de una factura emitida hoy se sabe en 45 días. Ese retraso pesa en el monitoreo, como verás en el capítulo 07.

Los datos se generan con un script, `generar_datos.py`, que fabrica clientes sintéticos con una **semilla** (*random seed*) fija, 42 por omisión: el mismo número da siempre los mismos clientes. El mes 0 es el de entrenamiento; los meses 1 a 12 son producción y traen tres cambios programados: desde el mes 4 crece la billetera móvil, en el mes 6 cambia la relación entre el historial y la mora, y desde el mes 7 sube la tarifa un 15 %. Son los mismos cambios del primer laboratorio.

### Práctica (en la terminal): Prepara el proyecto del curso: el cuaderno de Andrés en dos scripts

Vas a crear la carpeta del proyecto, generar los datos sintéticos y entrenar el modelo como lo hacía el cuaderno: con y sin la columna con fuga, y frente a los meses de producción. Necesitas Python 3.10 o más reciente. La instalación pesa unos 150 MB.

```
# Windows
mkdir mora-30d
cd mora-30d
python -m venv .venv
.venv\Scripts\activate
pip install scikit-learn pandas

# macOS y Linux
mkdir mora-30d
cd mora-30d
python3 -m venv .venv
source .venv/bin/activate
pip install scikit-learn pandas
```

1. Guarda este script como `generar_datos.py` en la carpeta `mora-30d`. Es el generador de todo el curso: los capítulos siguientes lo reutilizan.

```
"""Clientes sintéticos para el modelo de mora del curso de MLOps.

Mes 0 es el mes de entrenamiento; los meses 1 a 12 son producción y traen cambios:
desde el mes 4 crece un método de pago nuevo (billetera), en el mes 6 cambia la
relación entre el historial y la mora, y desde el mes 7 sube la tarifa un 15 %.
Uso: python generar_datos.py --meses 0 3 6 9 12 --n 20000 --semilla 42
"""
import argparse
from pathlib import Path

import numpy as np
import pandas as pd

METODOS = ["debito", "tarjeta", "efectivo", "transferencia", "billetera"]

def generar(mes: int, n: int, semilla: int) -> pd.DataFrame:
    rng = np.random.default_rng(semilla * 100 + mes)
    riesgo = rng.normal(0, 1, n)  # la situación de cada hogar: nadie la ve
    antiguedad = rng.integers(1, 97, n)
    precio = rng.choice([20.0, 30.0, 45.0, 60.0], n, p=[0.30, 0.40, 0.20, 0.10])
    if mes >= 7:
        precio = np.round(precio * 1.15, 2)
    billetera = min(0.04 * max(mes - 3, 0), 0.25)
    metodo = rng.choice(METODOS, n, p=[0.30, 0.25, 0.30 - billetera, 0.15, billetera])
    atraso = np.clip(rng.gamma(2.0, 1.5, n) * np.exp(0.7 * riesgo), 0, 60).round(1)
    tarde = rng.poisson(np.exp(-0.4 + 0.8 * riesgo).clip(0, 10))
    reclamos = rng.poisson(0.3 + 0.4 * (riesgo > 1), n)
    bajo_plan = (rng.random(n) < 0.04 + 0.06 * (riesgo > 0.5)).astype(int)
    parcial = (rng.random(n) < 1 / (1 + np.exp(-(1.2 * riesgo - 2.5)))).astype(int)

    cambio = mes >= 6  # deriva de concepto: desde el mes 6 la relación es otra
    peso_historial = 0.2 if cambio else 1.0
    peso_precio = 0.04 if cambio else 0.01
    logit = (-3.6 + 0.35 * cambio + peso_historial * (0.07 * atraso + 0.22 * tarde)
             + peso_precio * (precio - 30) + 0.7 * parcial + 0.4 * bajo_plan
             + 0.2 * reclamos - 0.006 * antiguedad
             + 0.5 * (metodo == "efectivo") - 0.5 * (metodo == "debito")
             + 1.2 * (metodo == "billetera") + 0.5 * riesgo + 0.7 * rng.normal(0, 1, n))
    mora = (rng.random(n) < 1 / (1 + np.exp(-logit))).astype(int)
    # Se registra DESPUÉS del vencimiento: usarla para predecir es una fuga de datos
    gestion = np.where(mora == 1, rng.random(n) < 0.45, rng.random(n) < 0.06).astype(int)

    return pd.DataFrame({
        "cliente_id": np.arange(100001, 100001 + n), "mes": mes,
        "antiguedad_meses": antiguedad, "precio_plan": precio, "metodo_pago": metodo,
        "dias_atraso_prom_6m": atraso, "facturas_tarde_12m": tarde,
        "reclamos_90d": reclamos, "bajo_plan_3m": bajo_plan, "pago_parcial_3m": parcial,
        "gestion_cobranza": gestion, "mora_30d": mora,
    })

if __name__ == "__main__":
    p = argparse.ArgumentParser()
    p.add_argument("--meses", type=int, nargs="+", default=[0])
    p.add_argument("--n", type=int, default=20000)
    p.add_argument("--semilla", type=int, default=42)
    p.add_argument("--carpeta", default="datos")
    a = p.parse_args()
    Path(a.carpeta).mkdir(exist_ok=True)
    for m in a.meses:
        df = generar(m, a.n, a.semilla)
        ruta = Path(a.carpeta) / f"clientes-m{m:02d}.csv"
        df.to_csv(ruta, index=False)
        print(f"{ruta}: {len(df)} clientes, mora {df.mora_30d.mean():.1%}")
```

2. Guarda este otro como `cuaderno.py`. Hace lo que hacía el cuaderno de Andrés, más dos comparaciones que el cuaderno nunca hizo.

```
"""El cuaderno de Andrés en un script: entrena con el mes 0 y mira después."""
import pandas as pd
from sklearn.compose import ColumnTransformer
from sklearn.linear_model import LogisticRegression
from sklearn.metrics import roc_auc_score
from sklearn.model_selection import train_test_split
from sklearn.pipeline import make_pipeline
from sklearn.preprocessing import OneHotEncoder, StandardScaler

NUMERICAS = ["antiguedad_meses", "precio_plan", "dias_atraso_prom_6m", "facturas_tarde_12m",
             "reclamos_90d", "bajo_plan_3m", "pago_parcial_3m"]

def modelo(numericas):
    prep = ColumnTransformer([("num", StandardScaler(), numericas),
                              ("cat", OneHotEncoder(handle_unknown="ignore"), ["metodo_pago"])])
    return make_pipeline(prep, LogisticRegression(max_iter=1000))

m0 = pd.read_csv("datos/clientes-m00.csv")
ent, pru = train_test_split(m0, test_size=0.3, random_state=42, stratify=m0.mora_30d)

con_fuga = modelo(NUMERICAS + ["gestion_cobranza"]).fit(ent, ent.mora_30d)
honesto = modelo(NUMERICAS).fit(ent, ent.mora_30d)

def informe(nombre, mod, datos):
    p = mod.predict_proba(datos)[:, 1]
    print(f"{nombre:<34} AUC {roc_auc_score(datos.mora_30d, p):.3f} | mora real {datos.mora_30d.mean():5.1%}"
          f" | esperada {p.mean():5.1%} | en la lista (p >= 0,30) {(p >= 0.30).mean():5.1%}")

informe("Mes 0, con gestion_cobranza", con_fuga, pru)
informe("Mes 0, con fuga y datos del dia 0", con_fuga, pru.assign(gestion_cobranza=0))
informe("Mes 0, modelo honesto", honesto, pru)
for mes in [3, 6, 9, 12]:
    informe(f"Mes {mes}, modelo honesto", honesto, pd.read_csv(f"datos/clientes-m{mes:02d}.csv"))
```

3. Genera los datos de cinco meses y corre el cuaderno:

```
python generar_datos.py --meses 0 3 6 9 12
python cuaderno.py
```

4. Anota el AUC de las tres primeras filas y el porcentaje de clientes «en la lista» de cada una.
5. Vuelve a correr `python generar_datos.py --meses 0` y compara la tasa de mora que imprime con la de la primera vez. Después prueba con `--semilla 7`.

**Qué observar:** con la columna con fuga, el AUC del mes 0 ronda 0,86; el modelo honesto, 0,79. La segunda fila es la trampa: el modelo con fuga, alimentado con lo que de verdad se sabe el día 0, espera mucha menos mora de la real y pone en la lista a la mitad de clientes que el honesto. Después, el AUC del modelo honesto aguanta hasta el mes 3, cae por debajo de 0,75 en el mes 6 y la mora real sube a cerca del 10 % mientras el modelo espera un 8 %. Con la misma semilla los números se repiten exactos; con otra semilla cambian un poco, pero la historia es la misma. Los decimales pueden variar levemente con otras versiones de scikit-learn, algo que el capítulo 03 convierte en un problema a resolver.

*Diagrama: **La ruta del curso.** Cada fila es una parte del curso, con sus capítulos coloreados según la etapa del ciclo que tratan (el mismo código de colores del ciclo de vida). Debajo de cada capítulo, lo que le pasa al modelo de mora: del cuaderno con fuga a la v1 registrada, la v2 que sale del pipeline y entra a producción, la v3 que se despliega en canario y se degrada con la deriva, y la v4 que la reta. En la última parte aparece un segundo sistema, el asistente de atención de Aplicaciones con IA. Usa esta figura para saber, en cualquier capítulo, en qué punto del ciclo está el modelo.* ([ver el diagrama](https://aaramirez.github.io/mlops/01-por-que-falla.html#01-diagrama-5))

> **En la práctica.** **El primer corte de Valeria.** La directora de operaciones pidió «una plataforma de MLOps». Valeria propuso algo más chico para el primer trimestre: llegar al nivel 1 solo con el modelo de mora. Datos del mes de entrenamiento con versión, el entrenamiento como pipeline y no como cuaderno, el modelo en un registro con su ficha, la lista mensual generada por una tarea programada con la versión del modelo en cada fila, y una sola alerta: el AUC mensual por debajo de 0,75. Lo primero que hizo fue sacar `gestion_cobranza` de las variables, aunque el número bajara de 0,86 a 0,79. La gerente de Cobranzas lo entendió con una frase: «prefiero un 0,79 que se cumple a un 0,86 que no existe».

## La idea clave

El modelo es la parte pequeña del sistema. Los coeficientes que salen del cuaderno son el comienzo: lo que decide si el modelo sirve en producción son los datos con versión, el entrenamiento que se puede repetir, el servicio que dice qué versión respondió, el monitoreo que ve la deriva antes que el negocio y el reentrenamiento que cierra el ciclo.

## Pruébate

### Pruébate

- **¿Por qué el AUC de 0,86 del cuaderno de Andrés no era real?**
  Respuesta: Porque usaba `gestion_cobranza`, que se registra después del vencimiento. El día de predecir esa columna vale cero para todos; sin ella, el modelo honesto da 0,79.
- **Cambia la fórmula de una columna en el sistema de otro equipo y el modelo empieza a fallar sin que su código cambie. ¿Qué forma de deuda técnica es?**
  Respuesta: Una dependencia de datos inestable: el modelo depende de un cálculo que no controla y que nadie le avisa que cambió.
- **Aparece un método de pago que no existía en el entrenamiento. ¿Es deriva de datos o de concepto?**
  Respuesta: De datos: cambian las entradas. Sería de concepto si cambiara la relación entre las entradas y la mora, por ejemplo si el mismo historial ya no anunciara la misma mora.
- **Un equipo tiene alertas de deriva con dueño, pero entrena a mano en un cuaderno con un CSV de su laptop. ¿En qué nivel de madurez está?**
  Respuesta: En el nivel 0. El nivel lo marca el eslabón más débil: puede ver la deriva, pero no tiene cómo reentrenar de forma repetible.
- **¿Por qué el servidor del modelo puede estar «en verde» mientras el modelo falla?**
  Respuesta: Porque el servidor mide que responde a tiempo y sin errores; no sabe si las probabilidades que entrega siguen acertando. Eso solo se ve comparando las predicciones con lo que pasó.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. Si Cobranzas llama a todos los clientes de la lista y muchos terminan pagando, ¿qué etiquetas verá el modelo al reentrenarse y qué técnicas se usan para que no aprenda de su propio efecto?
   Pista: busca «grupo de control» o «holdout group» en modelos de intervención.
2. ¿Qué propone el modelo de madurez de MLOps de Microsoft, con niveles del 0 al 4, y en qué se diferencia de los tres niveles de Google?
3. ¿Qué es la curva ROC y por qué el AUC no depende del umbral de decisión?
   Pista: dibuja la tasa de verdaderos positivos contra la de falsos positivos para varios umbrales.
4. ¿Cómo se guarda por dentro un cuaderno de Jupyter (`.ipynb`) y por qué complica revisar sus cambios con Git?
   Pista: abre uno con un editor de texto.
5. ¿Por qué la regresión logística funciona mejor con variables escaladas y qué hace exactamente `StandardScaler`?

## Para saber más

### Para saber más

- [Hidden Technical Debt in Machine Learning Systems](https://papers.nips.cc/paper_files/paper/2015/hash/86df7dcfd896fcaf2674f757a2463eba-Abstract.html) · artículo de Sculley y otros (NeurIPS 2015), en inglés
- [MLOps: continuous delivery and automation pipelines in machine learning](https://cloud.google.com/architecture/mlops-continuous-delivery-and-automation-pipelines-in-machine-learning) · los niveles 0, 1 y 2 de Google, en inglés
- [Rules of Machine Learning](https://developers.google.com/machine-learning/guides/rules-of-ml) · las reglas de Martin Zinkevich para ML en producción, en inglés
- [Our weird behavior during the pandemic is messing with AI models](https://www.technologyreview.com/2020/05/11/1001563/covid-pandemic-broken-ai-machine-learning-amazon-retail-fraud-humans-in-the-loop/) · MIT Technology Review, 2020, en inglés
