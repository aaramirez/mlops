---
titulo: "Feature stores"
curso: "IA en producción (MLOps)"
posicion: "Capítulo 04 de 11"
url: https://aaramirez.github.io/mlops/04-feature-stores.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Feature stores

*El modelo de mora aprendió con una receta de «días de atraso» y en producción recibe otra. Este capítulo muestra cómo nace esa diferencia, cómo la evita un feature store con una sola definición de cada variable para el entrenamiento y para el servicio, por qué hay que unir los datos sin mirar el futuro y cuándo basta con algo más simple.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mlops/04-feature-stores.html.

En el capítulo 1 viste un cliente con dos números para la misma variable: 12,4 días de atraso promedio en el cuaderno de Andrés y 7,1 en el servicio. No era un error de tipeo. Eran dos recetas: la del cuaderno promediaba los últimos seis pagos hechos; la del servicio, escrita meses después por otro equipo, tomaba seis meses de calendario y contaba como cero la factura que todavía no vencía. El cliente parecía más puntual en producción, y el modelo lo dejaba fuera de la lista de cobranza preventiva.

El pipeline del capítulo anterior hace que el entrenamiento se repita. Pero un pipeline repetible puede repetir, con toda exactitud, una variable distinta de la que verá el modelo en producción. Este capítulo trata de cerrar esa grieta.

## El sesgo entre entrenamiento y servicio

Una **variable** (*feature*, también llamada característica) es cada dato de entrada que el modelo usa para predecir: `dias_atraso_prom_6m`, `facturas_tarde_12m`, `reclamos_90d`, `antiguedad_meses`. Casi nunca están listas en una tabla: se calculan a partir de eventos crudos, como pagos, facturas y tickets.

El **sesgo entre entrenamiento y servicio** (*training-serving skew*) es la diferencia entre la variable con que el modelo aprendió y la que recibe cuando predice. El modelo no tiene forma de saberlo: recibe un número y lo usa con todo lo que aprendió para números parecidos.

> **Imagínalo así.** Imagina que aprendiste a cocinar con una receta que dice «una taza de azúcar», y tu taza era de 250 mililitros. En la cocina del restaurante, la taza es de 180. Sigues la receta al pie de la letra y los postres salen menos dulces, todos, todos los días, y nadie sabe por qué, porque «la receta es la misma».

El sesgo aparece por causas muy concretas, casi siempre por tener dos implementaciones de la misma idea:

- **Dos lenguajes.** El pipeline calcula la variable en SQL o pandas; el servicio en línea, en Java o en el lenguaje del backend, reescrita por otro equipo.
- **Vacíos tratados distinto.** pandas ignora los vacíos al promediar; un bucle escrito a mano los cuenta como cero.
- **Ventanas distintas.** «Últimos seis meses» puede ser seis meses de calendario, 180 días o las últimas seis facturas.
- **Relojes distintos.** El pipeline corta el día a medianoche en UTC; el sistema de facturación, en hora local. Un pago de las 9 de la noche cae en días distintos.
- **Datos que llegan tarde.** En el entrenamiento, la tabla histórica ya tiene todo; en producción, los pagos del día llegan con horas de retraso.

*Diagrama: **Dos recetas para la misma variable.** Arriba, el camino del entrenamiento: los eventos de pagos y facturas pasan por el pipeline de SQL, que calcula `dias_atraso_prom_6m` con la receta del cuaderno y alimenta al modelo. Abajo, el camino del servicio: los mismos eventos llegan a la API, que tiene su propia función, escrita en otro lenguaje. Las dos flechas terminan en el mismo modelo con dos números distintos para el mismo cliente, 12,4 y 7,1. La marca roja señala dónde nace el sesgo: en tener dos definiciones, no en el modelo.* ([ver el diagrama](https://aaramirez.github.io/mlops/04-feature-stores.html#04-diagrama-1))

> **Laboratorio interactivo: Encuentra la diferencia**
>
> Un cliente, su historial de seis facturas y dos implementaciones de `dias_atraso_prom_6m`: la del pipeline y la de la API. Activa o corrige cada diferencia (cómo tratan las facturas sin pagar, la ventana y la zona horaria) y mira cómo cambian los dos valores, la probabilidad de mora y la decisión de llamar. Abajo, cuántos clientes de una muestra de mil cambian de decisión.
>
> Se usa en la página: https://aaramirez.github.io/mlops/04-feature-stores.html#04-lab-1

### Práctica (en la terminal): Dos recetas, dos números

Vas a calcular la misma variable con dos recetas razonables y ver que dan números distintos para el mismo cliente. Trabaja en la carpeta `mora-30d`, con su entorno activado. Guarda este programa como `sesgo.py`:

```
import pandas as pd

# Días de atraso de las últimas seis facturas de un cliente (None = todavía sin pagar)
atrasos = [0, 3, 0, 12, None, None]

# Receta del entrenamiento (pandas, en el pipeline): mean() ignora las facturas sin pagar
entrenamiento = pd.Series(atrasos, dtype="float").mean()

# Receta del servicio (reescrita en la API por otro equipo): las sin pagar cuentan como 0
def dias_atraso_prom_6m(lista):
    return sum(d or 0 for d in lista) / len(lista)
servicio = dias_atraso_prom_6m(atrasos)

print(f"entrenamiento: {entrenamiento:.2f} días")
print(f"servicio:      {servicio:.2f} días")
```

```
# Windows
python sesgo.py

# macOS y Linux
python3 sesgo.py
```

1. Corre el programa y anota los dos valores.
2. Cambia la lista a `[0, 3, 0, 12, 20, 25]` (el cliente pagó todo, tarde) y vuelve a correrlo.

**Qué observar:** con dos facturas sin pagar, el pipeline dice 3,75 días y la API 2,50: el mismo cliente se ve un tercio más puntual en producción. Con todas las facturas pagadas, las dos recetas coinciden, y por eso el error pasa las pruebas con datos «limpios». Ninguna de las dos recetas es absurda; el problema es que son dos. Fíjate además en que el cliente con facturas sin pagar es justo el que más importa para un modelo de mora.

## Qué es un feature store: almacén fuera de línea y en línea

Un **feature store** (almacén de variables) es un sistema que guarda la definición de cada variable una sola vez y la entrega calculada a dos clientes muy distintos: al pipeline de entrenamiento, que necesita la historia completa, y al servicio en línea, que necesita el último valor en milisegundos.

> **Imagínalo así.** Piensa en la cocina central de una cadena de restaurantes. La salsa se prepara una vez, con una sola receta, en la cocina central. Una parte se congela en el depósito, con su fecha, para la escuela de cocineros que quiere practicar con la salsa de cualquier semana del año. Otra parte va, fresca, a la heladera de cada local para servir al instante. Nadie hace la salsa por su cuenta en el local.

Por dentro, un feature store tiene cuatro piezas:

- **El registro de definiciones** (*feature registry*): el catálogo de variables, escritas como código con su nombre, su tipo, su entidad (por ejemplo, `cliente`), su fuente y su dueño. Es la «receta única».
- **El almacén fuera de línea** (*offline store*): guarda la historia de cada variable con la fecha en que tomó cada valor. Vive en un almacén de datos o en archivos Parquet, y sirve para construir conjuntos de entrenamiento. Responde en segundos o minutos, con millones de filas.
- **El almacén en línea** (*online store*): guarda solo el valor más reciente de cada variable para cada entidad, en una base de clave y valor como Redis o DynamoDB. Responde en pocos milisegundos para un cliente a la vez.
- **La materialización** (*materialization*): el proceso que calcula las variables y copia los valores nuevos del almacén fuera de línea al en línea, por ejemplo cada hora.

*Diagrama: **La arquitectura de un feature store.** A la izquierda, las fuentes: la tabla de facturas (por lotes) y el flujo de pagos (en streaming). En el centro, el registro con una sola definición de `dias_atraso_prom_6m`, que alimenta los dos almacenes: arriba, el fuera de línea, con la historia y la fecha de cada valor; abajo, el en línea, con el último valor por cliente. A la derecha, quién lee de cada uno: el pipeline de entrenamiento pide la historia con corrección en el tiempo, y la API del modelo pide el último valor en unos 5 ms. La flecha entre los dos almacenes es la materialización.* ([ver el diagrama](https://aaramirez.github.io/mlops/04-feature-stores.html#04-diagrama-2))

Con esta arquitectura, la API del modelo de mora ya no calcula nada: pide `dias_atraso_prom_6m` del cliente 20417 y recibe el mismo número que habría calculado el pipeline. Si la receta cambia, cambia en un solo lugar, recibe una versión nueva y los dos caminos la usan a la vez.

## Corrección en el tiempo: no usar datos del futuro

Para entrenar, necesitas una fila por cada ejemplo: el cliente, la fecha en que se habría hecho la predicción, las variables tal como estaban **ese día** y la etiqueta, que es lo que pasó después (`mora_30d`: si la factura emitida ese día seguía sin pagar 30 días después de su vencimiento, o sea, el día 45). La palabra clave es «ese día». Si la variable `facturas_tarde_12m` se toma de la tabla de hoy, incluye facturas que en la fecha del ejemplo todavía no existían.

Eso es una **fuga de datos** (*data leakage*): información del futuro que se cuela en el entrenamiento. El modelo aprende algo que en producción nunca va a tener, y la métrica fuera de línea sale espectacular y falsa. El capítulo 1 mostró la versión más evidente, con la variable `gestion_cobranza`; la de las uniones es más silenciosa, porque la variable es legítima y solo el momento está mal.

> **Imagínalo así.** Es como evaluar a un pronosticador del tiempo dándole el periódico de mañana. Va a acertar siempre. El día que le quites el periódico, va a pronosticar tan mal como cualquiera, y lo habrás contratado por un récord de mentira.

La solución es la **unión con corrección en el tiempo** (*point-in-time join*): para cada ejemplo, se toma el último valor de cada variable registrado **antes** de la fecha del ejemplo, nunca después. En pandas se hace con `merge_asof`; en SQL, con una condición sobre las fechas y una ventana; en un feature store, la hace la función que arma el conjunto de entrenamiento.

*Diagrama: **Una unión con corrección en el tiempo.** La línea horizontal es el tiempo de un cliente, de enero a diciembre. Los puntos son los momentos en que cambió `facturas_tarde_12m`. La barra vertical es la fecha de la predicción, el 1 de julio, día de emisión de la factura, y la franja sombreada a su derecha son los 45 días en que se decide la etiqueta. La unión correcta toma el último punto a la izquierda de la barra (valor 1). La unión ingenua toma el último punto de toda la línea (valor 3), que incluye las facturas tardías de julio: las mismas que definen la etiqueta. Esa flecha que cruza la barra es la fuga.* ([ver el diagrama](https://aaramirez.github.io/mlops/04-feature-stores.html#04-diagrama-3))

Un detalle más fino: no basta con que el valor sea anterior a la fecha del ejemplo; tiene que haber estado **disponible** a esa hora. Si los pagos del día llegan al almacén con un día de retraso, la lista de las 7 de la mañana no conoce el pago de anoche. Un conjunto de entrenamiento honesto respeta también ese retraso.

> **Laboratorio interactivo: Une con y sin corrección en el tiempo**
>
> Mueve la fecha de la predicción sobre la historia de un cliente y elige el tipo de unión. Mira qué eventos cuenta cada una (los que cruzan la fecha se marcan en rojo) y cómo cambian el AUC fuera de línea y el AUC que tendría el modelo en producción. Después sube el retraso con que llegan los datos y mira qué valor conocía de verdad el sistema a esa hora.
>
> Se usa en la página: https://aaramirez.github.io/mlops/04-feature-stores.html#04-lab-2

### Práctica (en la terminal): La fuga que infla el AUC

Vas a armar el conjunto de entrenamiento del modelo de mora con una unión ingenua y con una unión con corrección en el tiempo, y comparar el AUC. Sigue en la carpeta `mora-30d`, con su entorno activado. Guarda este programa como `punto_en_el_tiempo.py`:

```
import numpy as np, pandas as pd
from sklearn.linear_model import LogisticRegression
from sklearn.metrics import roc_auc_score

rng = np.random.default_rng(3)
N = 3000
riesgo = rng.beta(1.2, 6, N)                     # propensión oculta de cada cliente
# Eventos: cada factura vencida de cada cliente en 2026, con su fecha
eventos = []
for c in range(N):
    for mes in range(1, 13):
        if rng.random() < riesgo[c]:
            eventos.append((c, pd.Timestamp(2026, mes, rng.integers(1, 28))))
ev = pd.DataFrame(eventos, columns=["cliente", "fecha"]).sort_values("fecha")
ev["vencidas_acum"] = ev.groupby("cliente").cumcount() + 1

# Etiquetas: para cada cliente, ¿tuvo una factura vencida en los 30 días siguientes al 1 de julio?
corte = pd.Timestamp(2026, 7, 1)
etiquetas = pd.DataFrame({"cliente": range(N), "fecha": corte})
futuro = ev[(ev.fecha >= corte) & (ev.fecha < corte + pd.Timedelta(days=30))].cliente.unique()
etiquetas["mora"] = etiquetas.cliente.isin(futuro).astype(int)

# Unión ingenua: el total de vencidas que hay hoy en la tabla (incluye el futuro)
total = ev.groupby("cliente").size().rename("vencidas").reset_index()
ingenua = etiquetas.merge(total, on="cliente", how="left").fillna({"vencidas": 0})

# Unión con corrección en el tiempo: el último valor conocido ANTES de la fecha de cada etiqueta
pit = pd.merge_asof(etiquetas.sort_values("fecha"), ev[["cliente", "fecha", "vencidas_acum"]],
                    on="fecha", by="cliente", allow_exact_matches=False, direction="backward")
pit["vencidas"] = pit["vencidas_acum"].fillna(0)

for nombre, tabla in [("ingenua", ingenua), ("punto en el tiempo", pit)]:
    X, y = tabla[["vencidas"]], tabla["mora"]
    p = LogisticRegression().fit(X, y).predict_proba(X)[:, 1]
    print(f"{nombre:20} AUC {roc_auc_score(y, p):.3f}")
```

```
# Windows
python punto_en_el_tiempo.py

# macOS y Linux
python3 punto_en_el_tiempo.py
```

1. Corre el programa y anota los dos AUC.
2. Cambia `corte` al 1 de noviembre (`pd.Timestamp(2026, 11, 1)`) y vuelve a correrlo.

**Qué observar:** la unión ingenua da un AUC cerca de 0,80 y la correcta, cerca de 0,64. La diferencia no es mérito del modelo: la unión ingenua cuenta las facturas vencidas de julio, que son justamente las que definen la etiqueta. En producción, el 1 de julio nadie conoce esas facturas, y el modelo ingenuo rendiría como el correcto o peor. Con el corte en noviembre los dos AUC suben, porque hay más historia antes de la fecha, pero la distancia entre ellos sigue ahí: la fuga no depende de la fecha que elijas. Para simplificar, el programa evalúa con los mismos datos con que entrena; con una sola variable y un modelo lineal, el AUC es casi el mismo que con datos aparte.

## Variables por lotes y en streaming

No todas las variables cambian al mismo ritmo, y eso decide cómo se calculan.

- **Por lotes** (*batch features*): se calculan cada cierto tiempo, por ejemplo cada noche, sobre la historia. `antiguedad_meses`, `facturas_tarde_12m` y `reclamos_90d` cambian poco en un día; recalcularlas cada noche alcanza.
- **En streaming** (*streaming features*): se actualizan con cada evento, en segundos. Para el modelo de mora, la más valiosa es `pago_hoy`: si el cliente pagó a las 8:55, no tiene sentido llamarlo a las 9:00 para recordarle la factura. Esa variable sale del flujo de eventos de pagos, por ejemplo un tema de Kafka, y se escribe en el almacén en línea al instante.
- **Al momento de pedir** (*on-demand features*): se calculan con datos que llegan en la misma petición, como el canal por el que el cliente escribe ahora o la hora del día.

Las variables en streaming son más caras: necesitan un procesador de flujos encendido todo el tiempo, y su corrección en el tiempo es más difícil, porque hay que guardar también su historia para entrenar. La regla práctica es empezar por lotes y pasar a streaming solo la variable cuya frescura cambia una decisión. El streaming como plataforma está en [Ingeniería de datos](https://aaramirez.github.io/ingenieria-de-datos/temario.html).

## Feast y los servicios gestionados como ejemplos

**Feast** es el feature store de código abierto más conocido. No calcula las transformaciones pesadas (eso lo hace tu pipeline de datos o dbt); se encarga del registro, de la unión con corrección en el tiempo, de la materialización y de servir en línea. Las variables se definen en Python, así:

```
from datetime import timedelta
from feast import Entity, FeatureView, Field, FileSource
from feast.types import Float32, Int64

cliente = Entity(name="cliente", join_keys=["cliente_id"])
pagos = FileSource(path="data/historial_pagos.parquet", timestamp_field="fecha_evento")

historial_pagos = FeatureView(
    name="historial_pagos",
    entities=[cliente],
    ttl=timedelta(days=180),
    schema=[Field(name="dias_atraso_prom_6m", dtype=Float32),
            Field(name="facturas_tarde_12m", dtype=Int64)],
    source=pagos,
)
```

Con las definiciones aplicadas (`feast apply`), el pipeline de entrenamiento llama a `get_historical_features` con una tabla de clientes y fechas, y recibe las variables unidas con corrección en el tiempo. El comando `feast materialize` copia los valores recientes al almacén en línea, y la API del modelo llama a `get_online_features` con el `cliente_id`. Las dos llamadas leen la misma definición.

Entre los servicios gestionados, los feature stores de Vertex AI, SageMaker y Databricks hacen lo mismo dentro de su nube; Tecton y Hopsworks son plataformas comerciales dedicadas, con transformaciones en streaming incluidas. La pregunta para elegir no es cuál tiene más funciones, sino dónde viven ya tus datos y quién va a operar el sistema.

> **Un caso real.** **El AUC que bajó al corregir un error.** Un equipo de una empresa de servicios por suscripción tenía un modelo de cancelación con AUC de 0,91 fuera de línea y resultados mediocres en producción. Al migrar sus variables a un feature store, la unión con corrección en el tiempo pasó a ser obligatoria, y el AUC del mismo modelo, con los mismos datos, bajó a 0,78. La primera reacción fue culpar a la herramienta. La revisión encontró que dos variables de reclamos se tomaban de la tabla actual, con reclamos posteriores a la fecha del ejemplo. El 0,78 era el número real; el modelo en producción nunca había rendido 0,91. A partir de ahí, las mejoras que se veían fuera de línea se vieron también en producción.

## Cuándo no hace falta uno

Un feature store es infraestructura: hay que operarlo, pagarlo y enseñarlo. No lo necesitas si:

- **Solo predices por lotes.** Si el modelo corre una vez al mes sobre toda la cartera, el mismo código calcula las variables para entrenar y para predecir. No hay dos caminos, así que no hay sesgo entre ellos.
- **Tienes un solo modelo y pocas variables.** Una librería de funciones de variables, con sus pruebas, que importan el pipeline y la API, resuelve la «receta única» sin servidores nuevos.
- **Nadie más va a reusar las variables.** Buena parte del valor de un feature store es que el modelo de mora y el de cancelación compartan `facturas_tarde_12m` en lugar de reinventarla.

Lo que sí hace falta siempre, con o sin feature store, es la corrección en el tiempo al armar los conjuntos de entrenamiento y una sola definición de cada variable. El feature store es una forma de garantizarlo; la disciplina es otra.

> **En la práctica.** **La receta única del modelo de mora.** Valeria descubrió el 12,4 frente al 7,1 al comparar, para cien clientes, la variable que registraba la API con la que calculaba el pipeline. Como arreglo inmediato para la v2, movió las ocho variables a un paquete `variables_mora`, con pruebas unitarias para cada una, que importan tanto el pipeline como el servicio. Para la v3 fue un paso más allá: las variables pasaron a Feast. El pipeline arma el conjunto de entrenamiento con `get_historical_features`, que hace la unión con corrección en el tiempo, y la API pide el último valor al almacén en línea con `get_online_features`. Al reentrenar así, el AUC fuera de línea quedó igual que el que después se midió en producción, sin sorpresas. La primera variable en streaming, `pago_hoy`, ya tiene dónde vivir.

## La idea clave

*Feature store*: una sola definición de cada variable. El sesgo entre entrenamiento y servicio nace de tener dos recetas; la fuga, de unir con datos del futuro. Un feature store guarda la definición una vez, entrega la historia con corrección en el tiempo para entrenar y el último valor en milisegundos para servir. Si solo predices por lotes o tienes pocas variables, una librería compartida y uniones correctas pueden bastar.

## Pruébate

### Pruébate

- **¿Por qué el modelo no puede «darse cuenta» del sesgo entre entrenamiento y servicio?**
  Respuesta: Porque solo recibe un número; no sabe con qué receta se calculó. Usa lo que aprendió para números parecidos aunque signifiquen otra cosa.
- **¿Qué diferencia hay entre el almacén fuera de línea y el en línea?**
  Respuesta: El fuera de línea guarda la historia de cada variable con sus fechas, para armar conjuntos de entrenamiento; el en línea guarda solo el último valor por entidad y responde en milisegundos al servicio.
- **En una unión con corrección en el tiempo, ¿qué valor de la variable se toma para un ejemplo del 1 de julio?**
  Respuesta: El último valor registrado antes del 1 de julio (y que ya estaba disponible a esa hora), nunca uno posterior.
- **¿Por qué una fuga suele subir la métrica fuera de línea en lugar de bajarla?**
  Respuesta: Porque le da al modelo información del futuro relacionada con la etiqueta; acierta más en la evaluación, pero en producción esa información no existe y rinde peor.
- **El modelo de mora corre solo una vez al mes por lotes. ¿Necesita un feature store para evitar el sesgo?**
  Respuesta: No necesariamente: si el mismo código calcula las variables para entrenar y para predecir, no hay dos recetas. Sigue necesitando uniones con corrección en el tiempo.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la propiedad TTL (*time to live*) de una vista de variables en Feast y qué pasa con un valor más viejo que su TTL?
   Pista: busca «Feast feature view ttl».
2. ¿Qué es la semántica «exactamente una vez» (*exactly-once*) en el procesamiento de flujos y por qué importa para una variable que cuenta pagos?
3. ¿En qué se diferencia una base de clave y valor como Redis de una base relacional, y por qué se usa para servir en línea?
4. ¿Qué es una dimensión de cambio lento de tipo 2 (*slowly changing dimension*) y cómo se relaciona con la corrección en el tiempo?
   Pista: busca «SCD type 2».
5. ¿Cómo se escribe una unión con corrección en el tiempo en SQL estándar, sin `merge_asof`?
   Pista: busca «point-in-time join SQL window function» o «ASOF JOIN».

## Para saber más

### Para saber más

- [Feast: documentación](https://docs.feast.dev/) · feature store de código abierto, en inglés
- [Feast: corrección en el tiempo](https://docs.feast.dev/getting-started/concepts/point-in-time-joins) · concepto, en inglés
- [pandas: merge_asof](https://pandas.pydata.org/docs/reference/api/pandas.merge_asof.html) · referencia, en inglés
- [Rules of Machine Learning (Google)](https://developers.google.com/machine-learning/guides/rules-of-ml) · guía, en inglés
