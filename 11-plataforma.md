---
titulo: "La plataforma de MLOps y el proyecto integrador"
curso: "IA en producción (MLOps)"
posicion: "Capítulo 11 de 11"
url: https://aaramirez.github.io/mlops/11-plataforma.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# La plataforma de MLOps y el proyecto integrador

*Una plataforma de MLOps no es un producto que se instala: es el conjunto de piezas que hace que el ciclo de vida de un modelo dé la vuelta sin depender de una persona. Este capítulo ordena esas piezas, compara comprarlas, armarlas o alquilarlas, reparte los roles y recorre una vez más, de punta a punta, el modelo de mora, del dato a la alerta de deriva y al modelo que lo reemplaza.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mlops/11-plataforma.html.

Un año después de las vacaciones de Andrés, la directora de operaciones hizo la pregunta del principio, pero al revés: «¿Ya tenemos una plataforma de MLOps?». Valeria no respondió con un nombre de producto. Abrió el registro de modelos y mostró cuatro versiones de `mora-30d`, cada una con sus datos, su código, sus métricas y la fecha en que entró y salió de producción. Abrió el tablero y mostró la alerta de deriva del mes 7, la tarea de reentrenamiento que abrió y la aprobación de la gerente de Cobranzas para que la v4 reemplazara a la v3. «Esto es la plataforma», dijo. «Ahora falta que el segundo modelo no tenga que construirla de nuevo».

Este capítulo cierra el curso. Junta en un solo mapa las piezas que aparecieron capítulo por capítulo, discute cómo elegirlas, dice quién hace qué y recorre otra vez el modelo de mora completo, esta vez sin saltos.

## Las piezas: datos, experimentos, registro, pipelines, servicio y monitoreo

> **Imagínalo así.** Una cocina industrial no es un horno grande. Es una despensa con inventario, recetas escritas y probadas, una línea donde cada estación hace su parte, un pase donde se revisa el plato antes de salir y alguien que recorre las mesas para saber si la comida sigue gustando. Puedes comprar los equipos a distintos proveedores; lo que la hace funcionar es que las estaciones se pasan el trabajo sin perder nada en el camino.

Una **plataforma de MLOps** (*MLOps platform*) es el conjunto de herramientas y acuerdos que cubre cada etapa del ciclo de vida para todos los modelos de una organización, no solo para uno. Cada pieza responde una pregunta concreta:

| Pieza | La pregunta que responde | Capítulo | Ejemplos del mercado |
|---|---|---|---|
| Datos versionados | ¿Con qué datos exactos se entrenó esto? | 2 | DVC, lakeFS, tablas con historia (Delta Lake, Apache Iceberg) |
| Almacén de variables | ¿Se calcula igual al entrenar y al predecir? | 4 | Feast, el almacén de variables de cada nube |
| Seguimiento de experimentos | ¿Qué probamos y qué salió? | 2 | MLflow Tracking, Weights & Biases |
| Registro de modelos | ¿Qué versión está en producción y quién la aprobó? | 2 y 8 | MLflow Model Registry, el registro de cada nube |
| Pipelines y orquestador | ¿Se puede repetir sin la persona que lo hizo? | 3 | Kubeflow Pipelines, Airflow, Dagster, Prefect |
| Servicio y despliegue | ¿Cómo responde y cómo se cambia sin riesgo? | 5 y 6 | FastAPI, BentoML, KServe, Seldon Core |
| Monitoreo | ¿Sigue acertando? | 7 | Evidently, NannyML, Prometheus y Grafana |

Las piezas no viven sueltas: se pasan **artefactos** (*artifacts*), cada uno con su identificador. El pipeline lee una versión de datos y deja un modelo en el registro; el servicio carga del registro la versión con el alias `campeon` y anota esa versión en cada predicción; el monitoreo lee el registro de predicciones y, cuando algo se desvía, abre una tarea que vuelve a disparar el pipeline. Si un artefacto cruza de una pieza a otra sin identificador (un archivo copiado a mano, una tabla «la de siempre»), el linaje se corta ahí.

*Diagrama: **La plataforma del modelo de mora.** De izquierda a derecha, las piezas en el orden en que se pasan el trabajo, cada una con el color de su etapa: los datos versionados y el almacén de variables (ámbar), el pipeline con su seguimiento de experimentos y el registro de modelos (verde), el servicio por lotes y en línea (azul) y el monitoreo (morado). Debajo de cada pieza, el artefacto que entrega a la siguiente, con su identificador. La flecha de abajo, en rosa, es la que cierra el ciclo: el monitoreo abre una tarea de reentrenamiento que vuelve al pipeline, y una persona aprueba antes de mover el alias.* ([ver el diagrama](https://aaramirez.github.io/mlops/11-plataforma.html#11-diagrama-2))

Dos piezas quedan fuera de la tabla porque son de otros cursos y la plataforma las usa: la integración y la entrega continuas que construyen y prueban el código del pipeline y del servicio, en [DevOps](https://aaramirez.github.io/devops/temario.html), y los pipelines de datos que llenan las tablas de origen, en [Ingeniería de datos](https://aaramirez.github.io/ingenieria-de-datos/temario.html).

## Comprar, armar con código abierto o usar un servicio gestionado

> **Imagínalo así.** Para tener donde vivir puedes comprar una casa hecha, construir la tuya eligiendo cada material o arrendar un departamento amoblado. La casa hecha se habita rápido, pero cambiarle algo es caro. La construida queda a tu medida y te cobra tiempo y mantenimiento para siempre. El arriendo es cómodo hasta que quieres mudarte y descubres cuánto de tu vida quedó atado al edificio.

Hay tres caminos, y casi todas las organizaciones terminan con una mezcla:

- **Comprar una plataforma integral.** Un solo producto comercial cubre casi todo el ciclo, con interfaz, permisos y soporte. Se avanza rápido y se paga por licencia. El riesgo es la **dependencia del proveedor** (*vendor lock-in*): los modelos, los pipelines y los hábitos del equipo quedan escritos en su formato.
- **Armar con código abierto.** MLflow, DVC, Feast, un orquestador y Evidently, unidos por el equipo. No hay licencia y cada pieza se cambia sin tocar las demás, pero alguien tiene que instalar, actualizar, asegurar y operar todo. El costo no desaparece: se mueve a horas de personas.
- **Usar los servicios gestionados de una nube.** Los servicios de aprendizaje automático de los grandes proveedores de nube (Amazon SageMaker, Google Vertex AI o Azure Machine Learning, como ejemplos del mercado) ofrecen cada pieza ya operada. Encaja si la empresa ya vive en esa nube; ata a ella si no.

Las preguntas que deciden son más organizacionales que técnicas. ¿Cuántos modelos habrá en dos años: uno, diez o cien? ¿Cuántas personas pueden operar infraestructura? ¿Dónde están hoy los datos y qué dice la regulación sobre sacarlos? ¿Qué tan caro sería cambiar de camino en tres años? Con un modelo y una ingeniera de ML, una plataforma integral es demasiado; con cuarenta modelos y tres equipos, armar todo a mano es una carga. Y no todas las piezas hacen falta el primer día: un modelo que produce una lista mensual por lotes, con una sola fuente de datos, puede esperar al almacén de variables, como discutió el capítulo 4.

> **Laboratorio interactivo: Arma la plataforma**
>
> Elige, para cada pieza, cómo se resuelve: a mano, con código abierto o con un servicio gestionado, o carga uno de los perfiles. El anillo muestra qué etapas del ciclo quedan cubiertas; las tarjetas, el nivel de madurez que alcanzas, el costo mensual estimado (infraestructura más horas de personas) y qué parte del ciclo queda sin cubrir.
>
> Se usa en la página: https://aaramirez.github.io/mlops/11-plataforma.html#11-lab-1

Fíjate en lo que muestra el lab con el perfil «Todo menos monitoreo»: todas las piezas resueltas menos una, y esa sola deja sin cubrir dos etapas, monitorear y reentrenar, y el ciclo abierto. Un equipo con el mejor pipeline del mundo y sin monitoreo vuelve a la historia de Andrés: el modelo se degrada y nadie se entera hasta que el negocio se queja. Es la misma regla del capítulo 1: el nivel lo marca el eslabón más débil.

## Roles: científico de datos, ingeniero de ML y operación

> **Imagínalo así.** En un restaurante, la chef inventa y prueba los platos, el jefe de cocina diseña la línea para que el plato salga igual cien veces por noche, el equipo de mantenimiento cuida que los hornos y las cámaras de frío no fallen, y el dueño decide qué va en la carta. Si la chef también tiene que arreglar el horno, deja de inventar platos.

Los nombres de los cargos cambian de una empresa a otra; las responsabilidades, no tanto:

- **El científico de datos** (*data scientist*), como Andrés, conoce los datos y el negocio. Formula el problema, explora, elige las variables y el algoritmo, y propone la versión retadora.
- **El ingeniero de aprendizaje automático** (*ML engineer*), como Valeria, convierte el experimento en un sistema: el pipeline, el registro, el servicio, el despliegue y el monitoreo. Es el dueño técnico del modelo en producción.
- **La operación o el equipo de plataforma** (*platform team*) cuida la infraestructura compartida: el clúster, el orquestador, los permisos, las copias de seguridad y la guardia. Cuando hay muchos modelos, construye la plataforma para que cada equipo no tenga que hacerlo.
- **La dueña del caso**, como la gerente de Cobranzas, define qué decisión mejora el modelo, aprueba la entrada de una versión nueva y recibe el reporte de su desempeño en el negocio.
- Alrededor, el **ingeniero de datos** (*data engineer*) mantiene las tablas de origen, y las áreas de riesgo y cumplimiento revisan los modelos que afectan a clientes, con las políticas de [IA responsable](https://aaramirez.github.io/ia-responsable/temario.html).

*Diagrama: **Quién hace qué en cada etapa.** Las filas son las etapas del ciclo con su color; las columnas, los cuatro roles. En cada celda, la palabra dice el tipo de participación: «hace» (ejecuta el trabajo), «decide» (aprueba y responde por el resultado) o «apoya» (aporta o revisa). Lee una columna para ver el trabajo de un rol en todo el ciclo, y una fila para ver quién tiene que estar en la sala en cada etapa. Fíjate en la última fila: la decisión de reemplazar un modelo no es de quien lo entrenó.* ([ver el diagrama](https://aaramirez.github.io/mlops/11-plataforma.html#11-diagrama-3))

La falla de roles más común no es que falte alguien, sino que una persona tenga todos los sombreros sin decirlo. El modelo de Andrés funcionó un año así: era a la vez el científico, el ingeniero, la operación y el único que sabía que existía. Repartir los roles no siempre exige más personas; exige escribir quién decide cada cosa, como en el registro de aprobaciones del capítulo 8.

## Proyecto: el modelo de mora, del dato a la alerta de deriva

Ahora el modelo da la vuelta completa, en orden y sin saltos. El curso empezó con una figura que repartía los capítulos en una ruta, cada uno con el color de su etapa. Esta es la misma ruta, recorrida: en cada capítulo, lo que dejó en el modelo de mora, y una flecha que la convierte en un círculo.

*Diagrama: **La ruta del curso, cerrada.** Es la figura de la ruta del capítulo 1, con las mismas cuatro partes, los mismos capítulos y los mismos colores por etapa, pero cada capítulo tiene ahora su marca y, debajo, lo que dejó: la ficha sin la variable con fuga, los datos con huella y las versiones en el registro, el pipeline, la receta única de cada variable, la lista y la API con la versión en cada predicción, el canario con reversión, las alertas con dueño y la v4 que entró con aprobación mientras la v2 se retiraba. La flecha rosa de la derecha sale del reentrenamiento (capítulo 08) y vuelve a la primera parte, a los datos, al registro y al pipeline: la ruta no termina, da otra vuelta. La parte 4, con borde punteado, cruza todo el ciclo.* ([ver el diagrama](https://aaramirez.github.io/mlops/11-plataforma.html#11-diagrama-1))

> **Laboratorio interactivo: Proyecto: el año del modelo de mora**
>
> Avanza paso a paso por el ciclo completo: del problema y los datos del mes 0 al retador que reemplaza al campeón. En cada paso se enciende la etapa del ciclo, aparece el artefacto que queda (con su versión) y la gráfica muestra el AUC mes a mes y la deriva de las entradas. Fíjate en qué paso detecta cada cambio del mundo y en cuál solo la etiqueta lo revela.
>
> Se usa en la página: https://aaramirez.github.io/mlops/11-plataforma.html#11-lab-2

El recorrido tiene cinco momentos, cada uno con la pieza que lo sostiene:

1. **Datos con versión.** El generador del capítulo 1 produce los clientes de cada mes con semilla fija; cada mes es una versión, con su huella. El modelo nunca lee «la tabla»: lee la versión del mes.
2. **Entrenar y registrar.** El pipeline valida los datos (y rechaza `gestion_cobranza`), entrena, evalúa contra el mínimo de 0,75 y registra la versión con sus parámetros y sus métricas. No mueve el alias: eso lo decide una persona.
3. **Servir.** La lista mensual y la API cargan la versión del alias `campeon`. Cada predicción queda con su versión: es lo que después permite medir y comparar.
4. **Monitorear.** Cada mes se calcula el PSI de cada variable contra la referencia del entrenamiento y, cuando llega la etiqueta, el AUC. Los dos miran cosas distintas: el PSI ve la billetera y el alza de tarifas en cuanto ocurren; el cambio de relación del mes 6 no mueve ninguna entrada, y solo el AUC lo ve, tarde.
5. **Reentrenar y gobernar.** Una alerta abre un retador entrenado con datos recientes. El retador se compara con el campeón en un mes que ninguno de los dos vio y entra solo si gana. Al entrar, el campeón anterior queda de reserva y el más viejo se retira, con su ficha archivada.

### Práctica (en la terminal): Corre el proyecto completo: un año del modelo de mora con MLflow

Vas a correr en tu computadora el ciclo completo del modelo de mora durante doce meses simulados: entrenamiento, registro con alias, predicción, deriva, reentrenamiento y campeón contra retador. Trabaja en la carpeta `mora-30d` del capítulo 1, con su entorno activado y su `generar_datos.py`. Instala MLflow, que pesa unos cientos de megabytes:

```
pip install "mlflow>=3.1"
```

Guarda este programa como `proyecto.py`:

```
"""Proyecto integrador: el modelo mora-30d da la vuelta completa al ciclo.

Entrena y registra con MLflow, predice la lista de cada mes con la versión del alias
campeon, mide la deriva (PSI) y el AUC cuando llega la etiqueta, y reentrena un
retador que solo entra si le gana al campeón.
Uso: python proyecto.py --hasta 12
"""
import argparse
import warnings

import mlflow
import numpy as np
import pandas as pd
from mlflow import MlflowClient
from sklearn.compose import ColumnTransformer
from sklearn.linear_model import LogisticRegression
from sklearn.metrics import roc_auc_score
from sklearn.pipeline import make_pipeline
from sklearn.preprocessing import OneHotEncoder, StandardScaler

from generar_datos import generar

warnings.filterwarnings("ignore")
NOMBRE, SEMILLA, AUC_MIN, PSI_ALERTA = "mora-30d", 42, 0.75, 0.2
NUMERICAS = ["antiguedad_meses", "precio_plan", "dias_atraso_prom_6m", "facturas_tarde_12m",
             "reclamos_90d", "bajo_plan_3m", "pago_parcial_3m"]
mlflow.set_tracking_uri("sqlite:///proyecto.db")   # aparte del registro del capítulo 2
mlflow.set_experiment(NOMBRE)
cliente = MlflowClient()

def datos(mes):
    return generar(mes, 20000, SEMILLA)

def entrenar(df, meses):
    """Entrena, registra una versión nueva y la devuelve (sin moverle el alias)."""
    prep = ColumnTransformer([("num", StandardScaler(), NUMERICAS),
                              ("cat", OneHotEncoder(handle_unknown="ignore"), ["metodo_pago"])])
    modelo = make_pipeline(prep, LogisticRegression(max_iter=1000)).fit(df, df.mora_30d)
    with mlflow.start_run(run_name=f"meses-{meses}"):
        mlflow.log_params({"meses": meses, "semilla": SEMILLA, "filas": len(df)})
        info = mlflow.sklearn.log_model(modelo, name="modelo", registered_model_name=NOMBRE,
                                        input_example=df[NUMERICAS + ["metodo_pago"]].head(3))
    return str(info.registered_model_version), modelo

def psi(ref, act, columna):
    """PSI de una columna: tramos por cuantiles, o una categoría por valor si hay pocos."""
    if ref[columna].nunique() <= 6:
        r = ref[columna].astype(str).value_counts(normalize=True)
        a = act[columna].astype(str).value_counts(normalize=True)
        r, a = r.reindex(r.index.union(a.index), fill_value=0), a.reindex(r.index.union(a.index), fill_value=0)
    else:
        cortes = np.unique(np.quantile(ref[columna], np.linspace(0, 1, 11)[1:-1]))
        r = np.bincount(np.searchsorted(cortes, ref[columna], side="right"), minlength=len(cortes) + 1) / len(ref)
        a = np.bincount(np.searchsorted(cortes, act[columna], side="right"), minlength=len(cortes) + 1) / len(act)
    r, a = np.clip(np.asarray(r, float), 1e-4, None), np.clip(np.asarray(a, float), 1e-4, None)
    return float(np.sum((a - r) * np.log(a / r)))

p = argparse.ArgumentParser()
p.add_argument("--hasta", type=int, default=12)
args = p.parse_args()

referencia = datos(0)
version, campeon = entrenar(referencia, "0")
cliente.set_registered_model_alias(NOMBRE, "campeon", version)
print(f"Mes 0: v{version} entrenada con el mes 0 y con el alias campeon")
retador, alertas_seguidas = None, 0

for mes in range(1, args.hasta + 1):
    df = datos(mes)
    prob = campeon.predict_proba(df)[:, 1]
    lista = (prob >= 0.30).mean()
    deriva = {c: psi(referencia, df, c) for c in NUMERICAS + ["metodo_pago"]}
    peor = max(deriva, key=deriva.get)
    alertas_seguidas = alertas_seguidas + 1 if deriva[peor] > PSI_ALERTA else 0
    auc = roc_auc_score(df.mora_30d, prob)   # en la vida real se conoce 45 días después
    linea = (f"Mes {mes:2}: v{version} | lista {lista:5.1%} | PSI máx {deriva[peor]:5.2f} ({peor})"
             f" | AUC {auc:.3f}")
    if retador:   # campeón contra retador con los datos de un mes que ninguno vio
        auc_r = roc_auc_score(df.mora_30d, retador[1].predict_proba(df)[:, 1])
        if auc_r >= auc + 0.01:   # la retadora debe superar al campeón por 0,01
            cliente.set_registered_model_alias(NOMBRE, "campeon", retador[0])
            linea += f" -> retador v{retador[0]} gana ({auc_r:.3f}): pasa a campeon"
            version, campeon, referencia = retador[0], retador[1], datos(mes - 1)
        else:
            linea += f" -> retador v{retador[0]} no gana ({auc_r:.3f}): se archiva"
        retador = None
    elif auc < AUC_MIN or alertas_seguidas >= 2:
        motivo = "AUC bajo el mínimo" if auc < AUC_MIN else "deriva dos meses seguidos"
        recientes = pd.concat([datos(mes - 1), df])
        retador = entrenar(recientes, f"{mes - 1}-{mes}")
        cliente.set_registered_model_alias(NOMBRE, "retador", retador[0])
        linea += f" -> {motivo}: se entrena el retador v{retador[0]}"
    print(linea)

print("\nVersiones registradas:", [m.version for m in cliente.search_model_versions(f"name='{NOMBRE}'")])
print("Alias campeon ->", cliente.get_model_version_by_alias(NOMBRE, "campeon").version)
```

```
python proyecto.py
mlflow ui --backend-store-uri sqlite:///proyecto.db
```

1. Corre `python proyecto.py` (tarda menos de un minuto). Entre las líneas de MLflow que anuncian cada versión nueva, lee el informe de cada mes.
2. Anota en qué mes salta la primera alerta de deriva y qué variable la produce, qué pasa con el primer retador y qué dispara al segundo.
3. Abre `http://127.0.0.1:5000` con el segundo comando y busca el modelo `mora-30d` en la sección de modelos: mira sus versiones, el alias `campeon` y los parámetros de cada corrida. Detén el servidor con Ctrl+C al terminar.
4. Cambia `PSI_ALERTA` a 0,5 o `AUC_MIN` a 0,70, borra `proyecto.db` y córrelo de nuevo: ¿cuándo se reentrena ahora y cuánto tiempo pasa el modelo por debajo del mínimo?

**Qué observar:** el PSI de `metodo_pago` cruza 0,2 en el mes 4 por la billetera, y la segunda alerta seguida, en el mes 5, entrena un retador con los meses 4 y 5. Ese retador no gana en el mes 6: la relación entre el historial y la mora acaba de cambiar, y un modelo entrenado justo antes del cambio no sirve después. En el mes 7 el AUC queda bajo 0,75 (además, el alza de tarifas dispara el PSI de `precio_plan`); el retador entrenado con los meses 6 y 7 le gana al campeón en el mes 8 y pasa a producción, y la referencia de la deriva se renueva con él. Es el ciclo completo del curso en un minuto: la deriva de datos se ve enseguida, la de concepto solo con la etiqueta, y ningún modelo entra sin ganarle al que está. El script calcula el AUC del mes en el acto para que el año quepa en un minuto; en la vida real esa cifra llega 45 días después. Los decimales pueden variar un poco con otras versiones de scikit-learn.

> **Un caso real.** **Una plataforma para que cada equipo no reinvente el ciclo.** En 2017, Uber describió públicamente Michelangelo, la plataforma interna de aprendizaje automático que había construido después de ver que cada equipo armaba por su cuenta, y de forma distinta, la manera de preparar datos, entrenar, desplegar y vigilar sus modelos, con sistemas difíciles de mantener y de escalar. La plataforma unió esas etapas en un flujo común, con un almacén de variables compartido entre equipos, un registro de modelos y el monitoreo de las predicciones. Lo que enseña no es la escala de Uber: es que la plataforma nace cuando el costo de que cada modelo repita el trabajo supera el de construir las piezas una vez.

## Lista de verificación antes de salir a producción

El capítulo anterior terminó con una lista para revisar el código que entrega un asistente. Esta es otra cosa: la lista que firma el equipo antes de que un modelo, cualquiera, empiece a decidir en serio. Cada punto tiene un dueño y una evidencia.

> **Imagínalo así.** Antes de despegar, los pilotos recorren una lista en voz alta, aunque hayan volado mil veces. No es desconfianza en su memoria: es reconocer que el día que se olvida un punto es justo el día que hacía falta.

| Etapa | Pregunta | Evidencia | Dueño |
|---|---|---|---|
| Problema | ¿Qué decisión mejora y con qué métrica se sabrá? | Ficha con la métrica, el mínimo y el umbral | Dueña del caso |
| Datos | ¿Los datos de entrenamiento tienen versión y pasan la validación? | Huella de los datos y reporte de validación | Científico de datos |
| Datos | ¿Hay alguna variable que no exista en el momento de predecir? | Lista de variables prohibidas revisada | Científico de datos |
| Entrenar | ¿El entrenamiento se repite con el mismo resultado? | Dos corridas con la misma métrica | Ingeniera de ML |
| Entrenar | ¿Supera el mínimo, también por tramo de clientes? | Métricas por tramo en el experimento | Científico de datos |
| Servir | ¿Cada predicción lleva su versión y queda registrada? | Una predicción rastreada hasta sus datos | Ingeniera de ML |
| Servir | ¿La entrada se valida y hay tiempo límite? | Peticiones mal formadas con su 422 | Ingeniera de ML |
| Desplegar | ¿Hay sombra o canario con condiciones de reversión escritas? | Plan de despliegue y comando de reversión probado | Ingeniera de ML |
| Monitorear | ¿Cada alerta tiene umbral, dueño y acción? | Alerta de prueba que llegó a su dueño | Operación |
| Reentrenar | ¿Qué dispara un reentrenamiento y quién aprueba el retador? | Política escrita y registro de aprobación | Dueña del caso |
| Gobierno | ¿Hay tarjeta de modelo y fecha de revisión? | Tarjeta publicada en el registro | Ingeniera de ML |
| Gobierno | ¿Qué pasa si hay que apagar el modelo hoy? | Regla de respaldo sin modelo, acordada con el negocio | Dueña del caso |

La última pregunta es la que más se olvida. Si mañana el modelo tuviera que apagarse, ¿Cobranzas se queda sin lista o tiene una regla simple de respaldo, como «clientes con dos facturas tarde en el año»? Un modelo sin plan de apagado no está listo, aunque todo lo demás esté en verde.

> **En la práctica.** **La plataforma del segundo modelo.** Con la v4 en producción, Cobranzas pidió un segundo modelo: qué acuerdo de pago ofrecer a cada cliente en mora. Valeria midió el éxito de la plataforma con una sola cifra: cuánto tardó el segundo modelo en llegar a producción. El de mora había tardado cinco meses; el de acuerdos, cinco semanas, porque los datos versionados, el pipeline, el registro, la plantilla del servicio y el monitoreo ya existían. Lo único nuevo fueron sus variables, su ficha y su política de reentrenamiento. Andrés lo resumió en la reunión de cierre: «El primer modelo construyó la cocina; el segundo solo trajo su receta».

## La idea clave

MLOps como un ciclo cerrado. Una plataforma no es un producto, sino las piezas que se pasan artefactos con identificador (datos con versión, modelos registrados, predicciones con su versión, alertas con dueño) para que el ciclo de vida dé la vuelta sin depender de una persona. Se arma con una mezcla de compra, código abierto y servicios gestionados según los modelos, las personas y los datos de cada organización, con los roles escritos, y se juzga por una sola pregunta: cuando el mundo cambia, ¿el modelo se entera, se renueva con control y vuelve a empezar?

## Pruébate

### Pruébate

- **¿Qué tiene que pasar entre dos piezas de la plataforma para que el linaje no se corte?**
  Respuesta: Que se pasen artefactos con identificador: una versión de datos, una versión de modelo, una predicción con su versión. Un archivo copiado a mano o «la tabla de siempre» corta el linaje.
- **Un equipo tiene datos versionados, pipeline, registro y servicio impecables, pero ningún monitoreo. ¿Por qué su ciclo sigue abierto?**
  Respuesta: Porque nadie ve cuándo el modelo se degrada, así que nada dispara el reentrenamiento: el modelo falla en silencio hasta que el negocio se queja.
- **¿Cuándo conviene armar con código abierto en lugar de comprar una plataforma integral?**
  Respuesta: Cuando hay personas para operar la infraestructura y se quiere evitar la dependencia de un proveedor o cambiar piezas por separado; el costo se mueve de la licencia a las horas del equipo.
- **En el proyecto, ¿por qué el primer retador no le gana al campeón?**
  Respuesta: Porque se entrenó con los meses 4 y 5, justo antes de que cambiara la relación entre el historial y la mora en el mes 6; después del cambio no predice mejor que el campeón.
- **¿Por qué la decisión de reemplazar un modelo no la toma quien lo entrenó?**
  Respuesta: Porque quien entrena tiene interés en su versión; la decisión la toma la dueña del caso con la evidencia de campeón contra retador, y queda registrada para auditoría.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es una plataforma interna de desarrollo (*internal developer platform*) y qué tiene en común con una plataforma de MLOps?
   Pista: busca «platform engineering».
2. ¿Qué es OpenLineage y cómo se usa para registrar el linaje entre herramientas distintas?
3. ¿Qué es el costo total de propiedad (*total cost of ownership*, TCO) y qué partidas suelen olvidarse al comparar una plataforma comprada con una armada?
4. ¿Qué son las matrices RACI y cómo se usan para repartir responsabilidades en un proyecto?
5. ¿Qué es un modelo de respaldo con reglas (*rule-based fallback*) y cómo se decide cuándo pasar a él de forma automática?

## Para saber más

### Para saber más

- [Meet Michelangelo: Uber's Machine Learning Platform](https://www.uber.com/blog/michelangelo-machine-learning-platform/) · artículo de Uber Engineering, 2017, en inglés
- [MLOps: continuous delivery and automation pipelines in machine learning](https://cloud.google.com/architecture/mlops-continuous-delivery-and-automation-pipelines-in-machine-learning) · los niveles de madurez de Google, en inglés
- [Documentación de MLflow](https://mlflow.org/docs/latest/) · seguimiento de experimentos, registro de modelos y prompts, en inglés
- [Documentación de Evidently](https://docs.evidentlyai.com/) · monitoreo de modelos de código abierto, en inglés
