---
titulo: "Servir modelos: por lotes, en línea y en el borde"
curso: "IA en producción (MLOps)"
posicion: "Capítulo 05 de 11"
url: https://aaramirez.github.io/mlops/05-servir-modelos.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Servir modelos: por lotes, en línea y en el borde

*Un modelo registrado todavía no ayuda a nadie: alguien tiene que pedirle predicciones y recibirlas a tiempo. Este capítulo pone a responder la v2 del modelo de mora de dos maneras, una lista mensual por lotes y una API en línea para el CRM, y compara esas formas con el streaming y el borde en latencia, frescura y dinero.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mlops/05-servir-modelos.html.

La v2 del modelo de mora salió del pipeline con su semilla, su validación y su versión en el registro. Ese día, dos personas le pidieron cosas distintas a Valeria. La gerente de Cobranzas quería «la lista»: los clientes con probabilidad de 0,30 o más, el día que se emite la factura, para llamarlos antes del vencimiento. Hasta ese mes, la lista era el Excel que Andrés mandaba por correo. La líder de atención quería otra cosa: que el agente vea el riesgo del cliente en el CRM mientras habla con él, para ofrecerle un plan de pago antes de que pida la baja.

Es el mismo modelo con dos formas de servirlo. La primera es una tarea que corre una vez al mes sobre 150.000 clientes; la segunda, un servicio que tiene que responder en menos de un segundo, a cualquier hora, a un cliente a la vez. **Servir** (*serving*) un modelo es entregar sus predicciones a quien las usa, y la forma correcta depende de cuándo se necesita la respuesta.

## Por lotes: predicciones programadas

La **inferencia por lotes** (*batch inference*) calcula las predicciones de muchos casos a la vez, en un horario, y las guarda en una tabla o un archivo para que otro sistema las lea después.

> **Imagínalo así.** Es la panadería que hornea de madrugada. A las 6 de la mañana el pan ya está en los estantes, y cada cliente lo recibe al instante. Pero es el pan de la madrugada: si alguien quiere uno recién salido a las 5 de la tarde, tendrá que esperar al día siguiente.

Para la lista de Cobranzas, la tarea corre el día de emisión de la factura: lee las variables de toda la cartera, carga la v2 desde el registro, calcula la probabilidad de mora de cada cliente y escribe una tabla con el cliente, la probabilidad, si entra en la lista, la versión del modelo y la fecha. El sistema de cobranza lee esa tabla. En un computador común, puntuar los 150.000 clientes tarda menos de un segundo; en producción, con la lectura de datos y la escritura, unos minutos.

Las ventajas son grandes: es barato (la máquina se enciende solo durante la tarea), fácil de reintentar si falla y fácil de auditar, porque toda la lista queda guardada. La desventaja es la **frescura** (*freshness*): la predicción tiene la edad de la última corrida. Si un cliente paga al día siguiente, la lista no se entera hasta el mes próximo.

## En línea: el modelo como servicio con su API

La **inferencia en línea** (*online inference*) calcula la predicción en el momento en que alguien la pide. El modelo vive dentro de un servicio que recibe peticiones por la red, casi siempre por una **API REST** (*Representational State Transfer*, un estilo de API sobre HTTP), y responde en milisegundos.

> **Imagínalo así.** Es la cocina de un restaurante a la carta. Cada plato se prepara cuando alguien lo pide, con lo que hay en la heladera en ese momento. Es más fresco y más flexible que el pan de la madrugada, pero la cocina tiene que estar encendida y con gente todo el día, haya clientes o no.

Para el CRM, el servicio expone `POST /v1/predecir`. El CRM manda el identificador del cliente, el servicio pide sus variables (al almacén en línea del capítulo anterior, o las recibe en la petición), las valida, llama al modelo y responde con la probabilidad y **la versión del modelo que la calculó**. Esa versión en cada respuesta no es un adorno: es lo que permite, semanas después, saber qué modelo tomó cada decisión.

*Diagrama: **Una predicción en línea, paso a paso.** Los participantes están arriba y el tiempo corre hacia abajo. ① El agente abre la ficha del cliente en el CRM; ② el CRM llama a `POST /v1/predecir` con el `cliente_id`; ③ el servicio valida la petición contra su esquema; ④ pide las variables al almacén en línea y las recibe en unos 5 ms; ⑤ el modelo calcula la probabilidad en unos 3 ms; ⑥ el servicio responde con la probabilidad (0,31: entra en la lista), la versión `mora-v2` y el tiempo; ⑦ escribe un registro de la predicción para el monitoreo. A la derecha, el presupuesto de tiempo de cada fase: casi todo se va en la red y en buscar variables, no en el modelo.* ([ver el diagrama](https://aaramirez.github.io/mlops/05-servir-modelos.html#05-diagrama-1))

Un servicio de modelos en producción hace mucho más que llamar a `predict`:

- **Valida la entrada** con un esquema: tipos, rangos y columnas obligatorias. Si llega una columna con otro nombre o un valor imposible, responde con un error claro en vez de predecir con basura.
- **Tiene un tiempo límite** (*timeout*): si el almacén de variables tarda demasiado, responde con un valor por defecto acordado y lo registra, para no colgar la pantalla del agente.
- **Expone su salud**: un punto como `/salud` que el balanceador consulta para saber si la réplica está viva y con el modelo cargado.
- **Registra cada predicción** con sus entradas, su salida y su versión, que es la materia prima del monitoreo del capítulo 7.

En Python, **FastAPI** con **uvicorn** es la combinación más común para escribirlo; **BentoML**, **Ray Serve**, **KServe** y **Seldon Core** son ejemplos de plataformas que agregan empaquetado, escalado y despliegue. Cómo se diseña una API en general (versiones, errores, autenticación) es tema de [Backend y APIs](https://aaramirez.github.io/backend/temario.html).

### Práctica (en la terminal): El modelo de mora como servicio

Vas a servir la v2 que dejó el pipeline del capítulo 3 con una API de FastAPI, enviarle una petición buena y tres malas, y medir su latencia frente a la de puntuar toda la cartera por lotes. Trabaja en la carpeta `mora-30d`, con el entorno activado y con `registro/mora-30d-v2.joblib` ya creado por `pipeline.py`. En producción el servicio carga `models:/mora-30d@campeon` del registro de MLflow, como en el capítulo 2; aquí lee el archivo que dejó el pipeline para que la práctica no dependa de un servidor. Agrega FastAPI:

```
pip install fastapi uvicorn
```

Guarda este programa como `servicio.py`:

```
"""API de mora.

Valida la entrada y responde con la probabilidad y la versión.
"""
import json, time
from pathlib import Path
from typing import Literal
import joblib, pandas as pd
from fastapi import FastAPI
from pydantic import BaseModel, Field

MODELO = joblib.load("registro/mora-30d-v2.joblib")
LINAJE = json.loads(Path("registro/mora-30d-v2.json").read_text())
app = FastAPI(title="Servicio del modelo de mora")

class Cliente(BaseModel):
    antiguedad_meses: int = Field(ge=1, le=120)
    precio_plan: float = Field(ge=10, le=100)
    metodo_pago: Literal["debito", "tarjeta", "efectivo", "transferencia", "billetera"]
    dias_atraso_prom_6m: float = Field(ge=0, le=60)
    facturas_tarde_12m: int = Field(ge=0)
    reclamos_90d: int = Field(ge=0, le=10)
    bajo_plan_3m: Literal[0, 1]
    pago_parcial_3m: Literal[0, 1]

@app.post("/v1/predecir")
def predecir(c: Cliente):
    t0 = time.perf_counter()
    p = float(MODELO.predict_proba(pd.DataFrame([c.model_dump()]))[0, 1])
    return {"prob_mora": round(p, 4), "en_lista": p >= 0.30,
            "version_modelo": f"mora-{LINAJE['version']}",
            "ms": round((time.perf_counter() - t0) * 1000, 2)}

@app.get("/salud")
def salud():
    return {"estado": "ok", "version_modelo": f"mora-{LINAJE['version']}", "auc": LINAJE["auc"]}
```

Guarda también `probar.py`, que manda cuatro peticiones:

```
import json, urllib.request, urllib.error

URL = "http://127.0.0.1:8000/v1/predecir"
BIEN = {"antiguedad_meses": 14, "precio_plan": 30.0, "metodo_pago": "efectivo",
        "dias_atraso_prom_6m": 9.5, "facturas_tarde_12m": 3, "reclamos_90d": 1,
        "bajo_plan_3m": 0, "pago_parcial_3m": 1}
PEDIDOS = {"bien": BIEN,
           "días en horas": {**BIEN, "dias_atraso_prom_6m": 228},
           "método nuevo": {**BIEN, "metodo_pago": "cripto"},
           "columna cambió": {k if k != "precio_plan" else "precio": v for k, v in BIEN.items()}}
if __name__ == "__main__":
    for nombre, cuerpo in PEDIDOS.items():
        pedido = urllib.request.Request(URL, data=json.dumps(cuerpo).encode(),
                                        headers={"Content-Type": "application/json"})
        try:
            with urllib.request.urlopen(pedido) as r:
                print(f"{nombre:15} {r.status} {r.read().decode()}")
        except urllib.error.HTTPError as e:
            print(f"{nombre:15} {e.code} {json.loads(e.read())['detail'][0]['msg']}")
```

Y `medir.py`, que compara 200 peticiones en línea con un lote del tamaño de la cartera:

```
import json, statistics, time, urllib.request
import joblib, pandas as pd
from probar import URL, BIEN

def llamar():
    pedido = urllib.request.Request(URL, data=json.dumps(BIEN).encode(),
                                    headers={"Content-Type": "application/json"})
    t0 = time.perf_counter()
    urllib.request.urlopen(pedido).read()
    return (time.perf_counter() - t0) * 1000

tiempos = sorted(llamar() for _ in range(200))
print(f"en línea, de a una: p50 {statistics.median(tiempos):.1f} ms · p95 {tiempos[189]:.1f} ms")

cartera = pd.concat([pd.read_csv("datos/clientes-m00.csv")] * 8).head(150_000)  # 150.000 clientes
modelo = joblib.load("registro/mora-30d-v2.joblib")
t0 = time.perf_counter()
p = modelo.predict_proba(cartera)[:, 1]
print(f"por lotes, 150.000 clientes de una vez: {(time.perf_counter() - t0) * 1000:.0f} ms en total")
```

Levanta el servicio en una terminal y déjalo corriendo:

```
python -m uvicorn servicio:app --port 8000
```

En otra terminal, en la misma carpeta y con el entorno activado:

```
# Windows
python probar.py
python medir.py

# macOS y Linux
python3 probar.py
python3 medir.py
```

1. Mira las cuatro respuestas de `probar.py`: el código HTTP y el mensaje.
2. Abre `http://127.0.0.1:8000/docs` en el navegador: FastAPI arma la documentación con el esquema. Prueba `/salud` desde ahí.
3. Corre `medir.py` y compara el p95 en línea con el total del lote.
4. Detén el servicio con Ctrl+C en su terminal.

**Qué observar:** la petición buena responde 200 con la probabilidad, si el cliente entra en la lista (umbral 0,30) y `mora-v2`. Las tres malas responden 422 sin predecir: los días en horas pasan de 60, `cripto` no es un método de pago conocido y falta `precio_plan` porque llegó con otro nombre. Sin el esquema, la primera habría dado una probabilidad absurda sin ningún error, y la última habría fallado con un error 500 poco claro. En `medir.py`, cada petición en línea tarda unos pocos milisegundos, casi todo de red y de HTTP, mientras el lote puntúa 150.000 clientes en menos de un segundo. Los números dependen de tu computador, pero la proporción se repite: por lotes, el costo por predicción es mínimo; en línea, pagas por la respuesta inmediata.

## En streaming: predecir sobre eventos

Entre el lote mensual y la petición en línea hay una tercera forma: la **inferencia en streaming** (*streaming inference*). El modelo no espera a que alguien le pregunte ni a que llegue el horario: escucha un flujo de eventos y predice con cada uno que importa.

Para el modelo de mora, el evento útil es un **pago rechazado**. Cuando el débito automático de un cliente falla, el evento llega a un tema de Kafka; un consumidor lo lee, pide las variables del cliente, recalcula su probabilidad y, si pasa el umbral, publica un evento nuevo, «riesgo alto», que dispara un mensaje con un enlace de pago. Nadie tuvo que abrir una ficha ni esperar a fin de mes.

El streaming tiene la frescura de la inferencia en línea sin que haya una persona esperando la respuesta, y por eso tolera unos segundos de demora. A cambio, exige operar el flujo de eventos y pensar en lo que en un lote no pasa: eventos repetidos, eventos fuera de orden y qué hacer si el consumidor se cae una hora. Kafka y el procesamiento de flujos están en [Ingeniería de datos](https://aaramirez.github.io/ingenieria-de-datos/temario.html).

## En el borde: el modelo dentro del teléfono o del equipo

La **inferencia en el borde** (*edge inference*) corre el modelo en el dispositivo donde se usa: un teléfono, una cámara, un router, una máquina de una fábrica. La predicción no viaja por la red.

Se elige por cuatro razones: **latencia** (un teclado predictivo no puede esperar a un servidor), **conexión** (el técnico en una zona sin señal), **privacidad** (los datos no salen del dispositivo) y **costo** (millones de predicciones sin pagar servidores). Para el modelo de mora, una versión pequeña podría vivir en la aplicación del cliente y sugerir un plan de pago aunque no haya conexión; con un modelo tabular tan liviano, y con datos que de todas formas están en el servidor, la ganancia es pequeña. El borde brilla con modelos de visión, voz y texto en el teléfono.

El precio del borde es el control. Actualizar el modelo exige publicar una versión nueva de la aplicación o descargar un archivo a millones de dispositivos, y siempre habrá teléfonos con la versión de hace seis meses. Las predicciones no se registran solas: si quieres monitorearlas, el dispositivo tiene que mandarlas de vuelta.

*Diagrama: **Cuatro formas de servir el mismo modelo.** Las columnas son por lotes, en línea, en streaming y en el borde. Las filas comparan qué dispara la predicción, dónde corre el modelo, la latencia típica, la frescura de la predicción, cómo crece el costo, cómo se actualiza el modelo y el uso en el modelo de mora. En rojo, lo que más cuesta de cada forma. Ninguna columna gana en todas las filas: se elige por la decisión que hay que tomar y cuándo.* ([ver el diagrama](https://aaramirez.github.io/mlops/05-servir-modelos.html#05-diagrama-2))

## Modelo como servicio o como librería

Hay una decisión más, de arquitectura: ¿el modelo vive en su propio servicio, o se carga como una **librería** (*library*) dentro de la aplicación que lo usa?

- **Como servicio** (*model as a service*): el modelo tiene su propia API, su propio despliegue y su propio equipo. El CRM, la app y cobranza lo llaman por la red. Se actualiza sin tocar a quienes lo usan, se escala por separado y se monitorea en un solo lugar. Cuesta un salto de red en cada predicción y un servicio más que operar.
- **Como librería** (*embedded model*): el archivo del modelo se empaqueta dentro de la aplicación y se llama como una función. No hay salto de red ni servicio extra, pero cada cambio de modelo obliga a desplegar la aplicación completa, y si tres aplicaciones lo usan, puede haber tres versiones distintas en producción.

La regla práctica: como servicio cuando lo usan varios sistemas o cambia seguido; como librería cuando lo usa un solo sistema, la latencia de red importa mucho o el modelo corre en el borde. El modelo de mora es un servicio, porque lo usan el CRM, cobranza y, pronto, la aplicación.

## Optimizar: ONNX, cuantización y lotes dinámicos

Cuando el servicio es lento o caro, antes de agregar máquinas conviene hacer el modelo más eficiente. Tres técnicas son las más comunes:

- **ONNX** (*Open Neural Network Exchange*, intercambio abierto de redes neuronales): un formato estándar para guardar modelos. Un modelo de scikit-learn, PyTorch o TensorFlow se convierte a ONNX (con `skl2onnx`, por ejemplo) y se ejecuta con **ONNX Runtime**, un motor optimizado que no necesita la librería original. El servicio queda más liviano y, muchas veces, más rápido.
- **Cuantización** (*quantization*): guardar los pesos del modelo con menos bits, por ejemplo enteros de 8 bits en lugar de decimales de 32. El modelo ocupa hasta cuatro veces menos y corre más rápido, con una pérdida de exactitud pequeña que hay que medir. Es clave en el borde y en los modelos grandes; cómo funciona por dentro está en [Modelos de IA](https://aaramirez.github.io/modelos-de-ia/temario.html).
- **Lotes dinámicos** (*dynamic batching*): el servidor junta las peticiones que llegan en una ventana de pocos milisegundos y las pasa al modelo de una vez. Una GPU procesa 32 casos casi en el mismo tiempo que uno, así que el rendimiento se multiplica a cambio de unos milisegundos de espera. Servidores como NVIDIA Triton, TorchServe y BentoML lo traen incorporado.

## Escalar y medir: latencia, rendimiento y costo

Un servicio en línea se mide con tres números, y conviene no mezclarlos:

- **Latencia** (*latency*): cuánto tarda una petición. No se reporta el promedio, sino los **percentiles**: el p50 (la mitad de las peticiones tarda menos), el p95 y el p99. Un p50 de 20 ms con un p99 de 900 ms significa que uno de cada cien agentes espera casi un segundo.
- **Rendimiento** (*throughput*): cuántas peticiones por segundo atiende el servicio sin degradarse.
- **Costo**: lo que cuesta mantenerlo encendido, que conviene expresar por cada mil predicciones para compararlo con el lote.

> **Imagínalo así.** Piensa en las cajas de un supermercado. La latencia es cuánto esperas tú en la fila; el rendimiento, cuántos clientes por hora atiende el supermercado. Abrir más cajas sube el rendimiento y baja la espera, pero cada caja abierta cuesta un cajero, haya clientes o no.

Cada copia del servicio es una **réplica** (*replica*), y un **balanceador de carga** (*load balancer*) reparte las peticiones entre ellas. Cuando una réplica se acerca a su capacidad, las peticiones empiezan a hacer fila y la latencia se dispara mucho antes de llegar al 100 %. Por eso se escala antes: un **autoescalador** (*autoscaler*), como el de Kubernetes, agrega réplicas cuando el uso pasa de un objetivo, por ejemplo el 70 %, y las quita cuando baja. La orquestación de contenedores y su autoescalado están en [DevOps](https://aaramirez.github.io/devops/temario.html).

*Diagrama: **El servicio de mora escalado.** A la izquierda, quienes llaman: el CRM y la aplicación. En el centro, el balanceador reparte las peticiones entre tres réplicas idénticas, cada una con la v2 cargada desde el registro. Arriba, el autoescalador mira el uso de las réplicas y agrega o quita copias según el objetivo del 70 %. Abajo, el almacén de variables en línea y el registro de predicciones. A la derecha, lo que se vigila: latencia p95, rendimiento, costo por mil predicciones y errores.* ([ver el diagrama](https://aaramirez.github.io/mlops/05-servir-modelos.html#05-diagrama-3))

> **Laboratorio interactivo: Sube el tráfico**
>
> Mueve las peticiones por segundo, el tiempo que tarda el modelo en cada petición y cuántas peticiones atiende cada réplica a la vez. Con el autoescalador apagado, fija tú las réplicas y mira cómo se dispara la latencia p95 cuando el uso se acerca al 100 %. Enciéndelo y mira cuántas réplicas pide y cuánto cuesta al mes.
>
> Modelo simplificado de colas: cada réplica atiende varias peticiones a la vez; cuando el uso se acerca al 100 %, la espera en la fila crece muy rápido. Precio de ejemplo: US$ 0,20 por réplica y hora, 730 horas al mes, más 10 ms de red en cada petición.
>
> Se usa en la página: https://aaramirez.github.io/mlops/05-servir-modelos.html#05-lab-2

Para decidir entre lotes, en línea y borde, ayuda poner los números lado a lado con el mismo volumen. El laboratorio siguiente lo hace para la cartera de 150.000 clientes.

> **Laboratorio interactivo: Calculadora: lotes, en línea o borde**
>
> Elige cuántas predicciones necesitas al mes, qué fracción de ellas se usa de verdad, la hora pico y el precio de una máquina. Compara las tres formas de servir: latencia, frescura de la predicción, costo mensual y costo por mil predicciones usadas. Prueba con la lista mensual (150.000 predicciones) y con el CRM (consultas cuando un agente abre una ficha).
>
> Supuestos: el lote usa una máquina 4 veces más grande, 10 minutos de arranque y 2 ms por cliente con la lectura de datos; el servicio en línea atiende 50 peticiones por segundo por réplica al 70 %, con mínimo 2 réplicas encendidas todo el mes (730 h) y una hora pico 3 veces el promedio de 10 horas hábiles; el borde paga la descarga del modelo de 5 MB una vez al mes (US$ 0,09 por GB) y la recepción de las predicciones para monitorearlas. Son números de ejemplo para comparar órdenes de magnitud.
>
> Se usa en la página: https://aaramirez.github.io/mlops/05-servir-modelos.html#05-lab-1

> **Un caso real.** **La API que no necesitaba existir.** Un equipo de una empresa de servicios montó un servicio en línea con cuatro réplicas para su modelo de propensión a comprar, porque «en línea es lo moderno». Al revisar el registro de predicciones descubrieron que el 97 % de las llamadas venía de una sola tarea nocturna que pedía, una por una, la predicción de cada cliente para armar una campaña. Pasaron esa tarea a un lote que escribe una tabla, y el servicio en línea quedó para las pocas consultas reales de la web: una réplica en lugar de cuatro, y el lote, que antes tardaba tres horas por la red, terminaba en minutos.

> **En la práctica.** **La v2, servida dos veces.** El modelo de mora quedó con dos caminos que cargan el mismo artefacto del registro. La lista mensual es una tarea por lotes que corre el día de emisión de la factura y escribe `predicciones_mora` con el cliente, la probabilidad, `version_modelo = mora-v2` y la fecha; cobranza la lee a las 7 de la mañana. La API en línea, con FastAPI, dos réplicas y un tiempo límite de 300 ms, responde al CRM con un p95 de 40 ms. Las dos usan el paquete `variables_mora` del capítulo anterior, y las dos registran cada predicción con su versión. Cuando llegue la v3, el capítulo siguiente la pondrá al lado de la v2 sin apagar ninguna de las dos.

## La idea clave

Entrenamiento y servicio separados. El mismo modelo registrado se sirve de la forma que pide la decisión: por lotes cuando basta una predicción programada (barato y auditable), en línea cuando alguien espera la respuesta (fresco y caro), en streaming cuando un evento debe disparar una acción y en el borde cuando la red, la latencia o la privacidad lo exigen. Cada predicción lleva su versión, cada entrada se valida y el servicio se mide por percentiles de latencia, rendimiento y costo por mil predicciones.

## Pruébate

### Pruébate

- **¿Cuál es la principal desventaja de la inferencia por lotes para el modelo de mora?**
  Respuesta: La frescura: la predicción tiene la edad de la última corrida, así que un cliente que paga o deja de pagar después no cambia en la lista hasta la siguiente.
- **¿Por qué el servicio en línea devuelve la versión del modelo en cada respuesta?**
  Respuesta: Para poder saber después qué modelo tomó cada decisión: es la base del linaje, del monitoreo y de comparar versiones durante un despliegue.
- **¿Qué gana y qué pierde el modelo cuando corre en el borde?**
  Respuesta: Gana latencia, funcionamiento sin conexión, privacidad y costo por predicción; pierde control: actualizarlo es difícil, conviven versiones viejas y las predicciones no se registran solas.
- **¿Por qué se reporta la latencia con percentiles y no con el promedio?**
  Respuesta: Porque el promedio esconde las esperas largas: un p99 alto significa que una de cada cien peticiones tarda mucho aunque el promedio se vea bien.
- **¿Por qué un autoescalador agrega réplicas al 70 % de uso y no al 100 %?**
  Respuesta: Porque la latencia crece muy rápido cuando una réplica se acerca a su capacidad: las peticiones hacen fila mucho antes de llegar al 100 %.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el arranque en frío (*cold start*) de un servicio y por qué es más grave en un servicio de modelos que en uno común?
   Pista: busca «model server cold start» y «scale to zero».
2. ¿Qué es gRPC y por qué algunos servidores de inferencia lo ofrecen además de REST?
3. ¿Qué es la ley de Little y cómo relaciona la concurrencia, el rendimiento y la latencia de un servicio?
   Pista: busca «Little's law».
4. ¿Qué operadores de scikit-learn no se pueden convertir a ONNX y qué se hace con ellos?
   Pista: mira la lista de convertidores compatibles de `skl2onnx`.
5. ¿Qué es TensorFlow Lite (hoy LiteRT) y cómo se usa un modelo dentro de una aplicación móvil?

## Para saber más

### Para saber más

- [FastAPI: documentación](https://fastapi.tiangolo.com/) · framework para APIs en Python, en inglés
- [ONNX Runtime](https://onnxruntime.ai/) · motor de inferencia, en inglés
- [BentoML en GitHub](https://github.com/bentoml/BentoML) · plataforma para servir modelos, en inglés
- [KServe](https://kserve.github.io/website/) · servir modelos sobre Kubernetes, en inglés
