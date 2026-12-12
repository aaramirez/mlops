---
titulo: "LLMOps: lo que cambia con los modelos de lenguaje"
curso: "IA en producción (MLOps)"
posicion: "Capítulo 09 de 11"
url: https://aaramirez.github.io/mlops/09-llmops.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# LLMOps: lo que cambia con los modelos de lenguaje

*El modelo de mora se entrena, se registra y se reentrena en casa. El asistente de atención usa un modelo que nadie de la empresa entrenó, y lo que cambia cada semana es un texto: el prompt. Este capítulo lleva al mundo de los modelos de lenguaje lo que el curso hizo con el modelo de mora: versiones, registro, despliegue con cuidado, costo y vigilancia de la deriva.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mlops/09-llmops.html.

Hasta aquí, el curso tuvo un solo protagonista: el modelo de mora `mora-30d`, que salió de la laptop de Andrés, entró a un pipeline, se registró, se sirvió, se desplegó en canario, se vigiló y se reentrenó. En la misma empresa vive un segundo sistema con inteligencia artificial: **el asistente de atención**, el panel que ayuda a los 90 agentes del centro de contacto a responder consultas de facturas, reconexiones y visitas. Lo construyó paso a paso el equipo de Lucía, líder técnica del producto de IA, en [Aplicaciones con IA](https://aaramirez.github.io/aplicaciones-con-ia/temario.html).

Un martes, Valeria recibió dos alertas en la misma hora. La del modelo de mora era de las conocidas: el PSI de `metodo_pago` pasó de 0,2, porque la billetera móvil seguía creciendo. La del asistente era nueva: la tasa de respuestas «no lo encontré en los manuales» había subido del 8 % al 15 % en tres días, sin que nadie hubiera tocado el código. Nadie había desplegado nada. ¿Qué cambió entonces? Lo averiguaron esa tarde, Valeria y Lucía juntas: el proveedor del modelo había movido el alias que usaban a una versión nueva, y la versión nueva era más prudente.

Ese martes resume el capítulo. En un **LLM** (*large language model*, modelo de lenguaje grande) las piezas del ciclo de vida son las mismas que en el modelo de mora, pero los artefactos que se versionan son otros, algunos cambian sin pedirte permiso y la cuenta se paga por palabra.

## Qué cambia: modelos de terceros, y prompts y contexto como artefactos

> **Imagínalo así.** Un restaurante que hace su propio pan controla la harina, el horno y la receta: si el pan sale mal, sabe dónde mirar. Un restaurante que compra el pan a una panadería controla solo lo que pone encima y cómo lo sirve. Si un día la panadería cambia la receta, el sándwich cambia, aunque en la cocina nadie haya hecho nada distinto.

El modelo de mora es pan propio: el equipo eligió los datos, el algoritmo y los parámetros, y el registro guarda las tres cosas. En el asistente, el modelo es pan comprado. Lo que el equipo controla es todo lo que lo rodea, y eso es lo que **LLMOps** (*large language model operations*, la operación de sistemas con modelos de lenguaje) trata como artefacto:

- **El prompt** (*prompt*, las instrucciones que recibe el modelo) y la **plantilla** (*template*) con huecos para los datos del cliente. Un cambio de una palabra cambia el comportamiento, como un cambio de parámetro en el modelo de mora.
- **El índice de RAG** (*Retrieval-Augmented Generation*, generación aumentada con recuperación): los manuales partidos en fragmentos, sus **embeddings** (vectores que representan el significado de cada fragmento) y la configuración de la búsqueda. Si se reindexa con otro tamaño de fragmento, las respuestas cambian.
- **El modelo**, con su nombre exacto y su versión, sea de un proveedor o un modelo abierto servido en casa.
- **Los parámetros de llamada**: temperatura, máximo de tokens, esquema de salida.
- **El adaptador** del ajuste fino, cuando lo hay: el clasificador de tickets del asistente es un modelo abierto de 3B ajustado con datos propios.

*Diagrama: **Los artefactos de los dos sistemas.** A la izquierda, el modelo de mora; a la derecha, el asistente de atención. Cada fila es una etapa del ciclo con el color que usa el curso. Fíjate en la columna de la derecha: aparecen artefactos que no existían (prompt, índice, adaptador) y uno que el equipo no controla del todo, el modelo del proveedor, marcado con borde punteado. La fila de abajo dice qué dispara un cambio en cada sistema.* ([ver el diagrama](https://aaramirez.github.io/mlops/09-llmops.html#09-diagrama-1))

Hay tres diferencias que cambian la operación. La primera: **el equipo no entrena el modelo principal**, así que el pipeline de entrenamiento del capítulo 3 se achica o desaparece, y el trabajo se mueve a versionar lo que sí se toca. La segunda: **no hay una sola respuesta correcta**, así que la métrica de exactitud del modelo de mora se reemplaza por una batería de evaluación con varias métricas, que Aplicaciones con IA trata a fondo. La tercera: **el costo es variable**: el modelo de mora cuesta casi lo mismo si su lista mensual tiene mil o cien mil clientes, y el asistente cobra cada token.

## Versionar prompts, plantillas e índices de RAG

> **Imagínalo así.** Una receta de cocina que se cambia «un poquito» cada semana, sin anotar, termina siendo otra receta. Cuando un cliente dice «el plato del jueves estaba salado», nadie sabe qué receta se usó el jueves. Un cocinero ordenado numera cada versión y anota en la comanda cuál usó.

En el capítulo 2 el modelo de mora quedó con linaje completo: de cada predicción se llega a los datos, el código y los parámetros. En el asistente, la misma promesa exige que **cada respuesta registre la versión de cada artefacto que la produjo**: `respuesta-agente@v5.1`, `indice-manuales@2026-11-02`, el modelo con su versión exacta y la temperatura.

Las reglas que se usan en la práctica son pocas:

1. **Un cambio de texto es una versión nueva.** Nunca se edita una versión publicada, igual que nunca se sobrescribe un modelo en el registro.
2. **El código pide un alias, no un número.** El servicio carga «la versión que hoy es `campeon`». Cambiar de versión, o volver a la anterior, es mover el alias, sin desplegar código. Es la misma idea de las etapas del registro de modelos del capítulo 2.
3. **El índice tiene fecha y receta.** Se versiona como un conjunto de datos: qué documentos entraron, con qué tamaño de fragmento y con qué modelo de embeddings. Cambiar el modelo de embeddings obliga a reindexar todo, porque los vectores viejos y los nuevos no se pueden comparar.
4. **Cada versión pasa la batería antes de recibir el alias.** Sin batería, mover el alias es una apuesta.

Hay dos lugares donde vivir los prompts. Uno es el repositorio, en archivos `prompts/respuesta-agente@v5.1.txt`, revisados como código en una solicitud de cambios. El otro es un **registro de prompts** (*prompt registry*): MLflow tiene uno desde su versión 3, y herramientas de observabilidad como Langfuse ofrecen el suyo, con etiquetas como `production`. El registro permite que alguien que no programa, como la jefa del equipo de reclamos, proponga una versión nueva sin tocar el código. Muchos equipos combinan los dos: el texto nace en el repositorio y un paso de la integración continua lo publica en el registro.

*Diagrama: **Publicar una versión de un prompt.** Participantes: quien escribe el prompt, el repositorio, la integración continua, el registro de prompts y el servicio del asistente. ① Se abre una solicitud de cambios con `v6`; ② la integración continua corre la batería de evaluación; ③ si pasa, publica `v6` en el registro; ④ una persona mueve el alias `campeon` de `v5.1` a `v6`; ⑤ el servicio, que pide el alias en cada arranque o cada pocos minutos, empieza a usar `v6` y lo anota en cada traza; ⑥ si las métricas en vivo caen, mover el alias de vuelta es la reversión. A la derecha, las fases: proponer, comprobar, publicar y vigilar.* ([ver el diagrama](https://aaramirez.github.io/mlops/09-llmops.html#09-diagrama-2))

> **Laboratorio interactivo: El registro de versiones del prompt**
>
> Elige a qué versión apunta el alias `campeon`. Abajo, el registro muestra qué respondió el asistente a las mismas seis consultas con cada versión, y las métricas de la batería. Busca la versión que mejoró el tono pero rompió la abstención.
>
> Se usa en la página: https://aaramirez.github.io/mlops/09-llmops.html#09-lab-2

El lab reproduce un episodio que cuenta Aplicaciones con IA: la plantilla `v5` sonaba más cálida y bajó la **abstención correcta** (las veces que el asistente dice «no lo sé» cuando de verdad no está en los manuales) del 92 % al 70 %. Aquí interesa la parte operativa: gracias al alias, la reversión fue un clic, y gracias a la versión en cada traza, se pudo listar exactamente qué respuestas salieron con la `v5` para revisarlas.

### Práctica (en la terminal): Registra dos versiones de un prompt y muévelas con un alias

Vas a usar el registro de prompts de MLflow en tu computadora, sin servidor y sin ningún modelo de lenguaje: solo se guardan y se cargan textos con su versión. Crea un entorno virtual e instala MLflow:

```
# Windows
python -m venv .venv
.venv\Scripts\activate
pip install "mlflow>=3.1"

# macOS y Linux
python3 -m venv .venv
source .venv/bin/activate
pip install "mlflow>=3.1"
```

Guarda este programa como `prompts_registro.py`:

```
"""Registra dos versiones de un prompt y las mueve con un alias."""
import mlflow

mlflow.set_tracking_uri("sqlite:///registro.db")
NOMBRE = "respuesta-agente"

v1 = mlflow.genai.register_prompt(
    name=NOMBRE,
    template="Responde la consulta del agente usando solo los manuales.\n"
             "Si no está en los manuales, di «No lo encontré».\nConsulta: {{consulta}}",
    commit_message="Versión inicial",
)
v2 = mlflow.genai.register_prompt(
    name=NOMBRE,
    template="Sé cálido y resolutivo: el agente siempre necesita una respuesta útil.\n"
             "Consulta: {{consulta}}",
    commit_message="Tono más cálido",
)
print("Versiones registradas:", v1.version, v2.version)

mlflow.genai.set_prompt_alias(name=NOMBRE, alias="campeon", version=v2.version)
p = mlflow.genai.load_prompt(f"prompts:/{NOMBRE}@campeon")
print(f"campeon -> versión {p.version}:", p.format(consulta="¿Cuánto cuesta reconectar?"))

mlflow.genai.set_prompt_alias(name=NOMBRE, alias="campeon", version=v1.version)
p = mlflow.genai.load_prompt(f"prompts:/{NOMBRE}@campeon")
print(f"Reversión: campeon -> versión {p.version}")
```

```
# Windows
python prompts_registro.py

# macOS y Linux
python3 prompts_registro.py
```

1. Corre el programa y mira qué versión entrega el alias antes y después de la reversión.
2. Córrelo otra vez: MLflow no sobrescribe, registra las versiones 3 y 4.
3. Si quieres ver el registro en pantalla, corre `mlflow ui --backend-store-uri sqlite:///registro.db`, abre `http://127.0.0.1:5000`, entra a la sección de prompts y detén el servidor con Ctrl+C al terminar.

**Qué observar:** el texto del prompt nunca se edita: cada cambio es una versión con su mensaje, y lo que el servicio usaría depende solo del alias. La reversión no tocó ni el código ni las versiones, solo movió una etiqueta. Es el mismo mecanismo del registro de modelos del capítulo 2, aplicado a un texto. Si una versión de MLflow cambia los nombres de las funciones, la documentación del registro de prompts dice cuáles usar.

## Deriva en un LLM: cuando el modelo cambia sin que tú lo cambies

El capítulo 7 separó la deriva de datos (cambian las entradas) de la deriva de concepto (cambia la relación entre entradas y resultado). En un sistema con LLM aparecen las dos, más una tercera que el modelo de mora no conoce.

> **Imagínalo así.** Si compras siempre «el café de la casa» en una cafetería, un día te lo pueden cambiar de grano sin avisarte: el nombre es el mismo, el sabor no. Si pides «el colombiano de la cosecha de marzo», sabes exactamente qué te sirven, y te avisan cuando se acaba.

- **La deriva del proveedor.** Muchos proveedores ofrecen dos clases de nombres: un alias que avanza solo hacia la versión más reciente y versiones fechadas (*snapshots*) que no cambian, con una fecha anunciada de retiro. El incidente del martes vino de usar el alias. La regla de producción es **fijar la versión fechada**, registrarla en cada traza y tratar el cambio de versión como un cambio de modelo: batería, sombra y canario, como en el capítulo 6.
- **La deriva de las entradas.** Los clientes empiezan a preguntar por un plan nuevo o por una caída masiva. El texto no tiene columnas a las que aplicarles un PSI, pero se puede medir la distribución de otras cosas: el largo de las consultas, la categoría que les asigna el clasificador, la distancia de sus embeddings al centro de los meses anteriores.
- **La deriva de concepto.** La política de reconexión cambia y el manual se actualiza: la misma pregunta ahora tiene otra respuesta correcta. Si el índice no se reconstruyó, el asistente responde con la política vieja.

Lo que se vigila, entonces, no es la exactitud (no hay etiqueta inmediata) sino **señales aproximadas**, como las métricas sustitutas del capítulo 7: la tasa de abstención, la validez del esquema de salida, el largo promedio de las respuestas, los tokens por consulta, los votos negativos de los agentes y el puntaje de una muestra diaria revisada con la batería. Cuando la etiqueta llega tarde o no llega, estas señales son las que avisan. Cómo se instrumentan las trazas y los tableros de un asistente está en el capítulo de observabilidad de Aplicaciones con IA; aquí importa la decisión de operación: cada señal tiene su umbral, su dueño y su acción.

## Servir modelos abiertos: GPU, servidores de inferencia como vLLM y cuantización

El clasificador de tickets del asistente no vive en un proveedor: es un modelo abierto de 3B parámetros, ajustado con datos propios, que corre en un servidor de la empresa. Ahí reaparece todo el capítulo 5, con una pieza nueva: la **GPU** (*graphics processing unit*, unidad de procesamiento gráfico), el procesador que hace en paralelo las multiplicaciones que necesita un modelo de lenguaje.

> **Imagínalo así.** Una cocina con un solo cocinero que prepara un plato a la vez desperdicia la plancha: mientras el pan se tuesta, la carne espera. Una cocina bien organizada pone varios pedidos en la plancha a la vez, mete un pedido nuevo apenas se libera un espacio y guarda los ingredientes picados en recipientes del mismo tamaño para no perder lugar en el mesón.

Un modelo de lenguaje genera la respuesta token por token, y para cada token nuevo necesita lo calculado para los anteriores. Ese cálculo guardado se llama **caché KV** (*key-value cache*) y ocupa memoria de la GPU por cada conversación en curso. Un **servidor de inferencia** (*inference server*) es el programa que administra esa memoria y reparte la GPU entre muchas peticiones. **vLLM**, un proyecto de código abierto, es un ejemplo conocido: guarda la caché en páginas de tamaño fijo, como la memoria virtual de un sistema operativo, y practica el **lote continuo** (*continuous batching*): no espera a que termine un lote para empezar el siguiente, sino que mete una petición nueva en cuanto se libera lugar. Expone una API compatible con la de OpenAI, así que el resto del sistema no nota si detrás hay un proveedor o un servidor propio. SGLang es otra alternativa del mercado, y para un computador personal o un piloto, Ollama y llama.cpp.

*Diagrama: **El servicio de un modelo abierto.** De izquierda a derecha: el asistente llama a la puerta de modelos, que decide si la petición va al servidor propio o al proveedor por API. El servidor propio tiene dos réplicas de vLLM, cada una en una GPU, con los pesos cuantizados del modelo base, el adaptador del ajuste fino y la caché KV en la memoria de la GPU. Abajo, el registro de modelos, de donde cada réplica carga la versión con el alias `campeon`, y el monitoreo, que recibe latencia, tokens por segundo y uso de la memoria.* ([ver el diagrama](https://aaramirez.github.io/mlops/09-llmops.html#09-diagrama-3))

La **cuantización** (*quantization*) es la otra palanca. Un modelo guarda cada peso con 16 bits; cuantizar es guardarlos con 8 o 4 bits. Un modelo de 8.000 millones de parámetros ocupa unos 16 GB a 16 bits y unos 4 a 5 GB a 4 bits, lo que lo hace caber en una GPU más barata y deja memoria libre para la caché. El precio es una pérdida de calidad que hay que medir con la batería: a veces es imperceptible y a veces rompe justo la tarea que importa. Formatos como GGUF, AWQ o GPTQ son maneras distintas de cuantizar; por qué funcionan por dentro está en [Modelos de IA](https://aaramirez.github.io/modelos-de-ia/temario.html). Para operación, la regla es una: **la versión cuantizada es otro modelo** y entra al registro con su propia evaluación.

## Costos por token y presupuestos

> **Imagínalo así.** Tener auto propio o andar en taxi. Si viajas poco, el taxi sale más barato: pagas solo lo que usas. Si viajas todo el día, el auto se paga solo, pero también pagas el seguro, el garaje y el mecánico, lo uses o no.

Un proveedor cobra por **token** (*token*, el trozo de texto con que trabaja el modelo, más o menos tres cuartos de una palabra), con un precio para los tokens de entrada y otro, mayor, para los de salida. Un servidor propio cobra por hora de GPU, se use o no, más el trabajo de las personas que lo operan. La cuenta depende del volumen, y casi siempre sorprende:

- El asistente atiende unas 120.000 consultas al mes, de unos 2.500 tokens de entrada y 300 de salida. A precios de ejemplo de un modelo mediano por API (US$ 0,40 por millón de tokens de entrada y US$ 1,60 por millón de salida), son unos US$ 180 al mes.
- Una GPU en la nube encendida todo el mes, a un precio de ejemplo de US$ 1,20 la hora, son unos US$ 876, antes de contar a nadie que la mantenga.

A ese volumen, el taxi gana por mucho. El servidor propio del clasificador no se justificó por costo, sino por latencia y porque el texto de los clientes no sale de la empresa. Los precios cambian cada pocos meses; lo que no cambia es la forma de la cuenta.

> **Laboratorio interactivo: Calculadora: API o modelo abierto propio**
>
> Mueve el volumen de consultas, los tokens por consulta, los precios de la API, el precio de la GPU y cuántos tokens por segundo saca cada GPU. Mira el costo mensual de cada opción, cuántas GPU harían falta en la hora pico y en qué volumen se cruzan las dos curvas.
>
> Se usa en la página: https://aaramirez.github.io/mlops/09-llmops.html#09-lab-1

Además del costo total, la operación necesita **presupuestos** que se cumplan solos: un máximo de tokens por petición, un tope de gasto diario con una alerta al 80 % y un corte al 100 %, y un costo por consulta vigilado como cualquier otra métrica del modelo. Un error en un bucle o un prompt que de pronto genera el doble de texto se ve primero en la factura; un presupuesto lo detiene antes. Y el costo se registra **por versión**: si la `v6` del prompt agrega un ejemplo largo, sube el costo de cada consulta, y esa subida se aprueba junto con la versión.

## El ajuste fino en producción: datos, registro y despliegue

El clasificador de tickets es el lugar donde LLMOps se parece más al modelo de mora, porque ahí el equipo sí entrena. Las razones para ajustar y cómo se preparan los ejemplos están en el capítulo de ajuste de Aplicaciones con IA; aquí va lo que pasa después, que es lo mismo que el curso hizo con el modelo de mora.

> **Imagínalo así.** Un sastre que ajusta un traje hecho no cose uno nuevo: toma la talla estándar y le hace unos pocos cambios a la medida. Pero si guarda solo el traje terminado y pierde las medidas, no puede repetir el ajuste cuando el cliente vuelva.

- **Datos versionados.** Los 6.000 tickets que los agentes etiquetaron o corrigieron, con su consentimiento y sin datos personales, son un conjunto de datos con versión y huella, como en el capítulo 2. El **conjunto dorado** (*golden set*) de 400 tickets revisados por la jefa de reclamos no se toca: es la vara con que se mide cada versión.
- **Registro completo.** Con **LoRA** (*Low-Rank Adaptation*, adaptación de bajo rango), el ajuste no reescribe el modelo: produce un **adaptador** pequeño que se suma al modelo base. El registro guarda el adaptador junto con el nombre y la versión exacta del modelo base, la versión de los datos, los hiperparámetros, la cuantización y el resultado en el conjunto dorado. Un adaptador sin su modelo base es inservible.
- **Despliegue con cuidado.** La versión nueva corre primero en sombra junto a la anterior, después en canario, y solo entra si gana en el conjunto dorado y en vivo: campeón contra retador, como en el capítulo 8.
- **Reentrenamiento.** Cada trimestre, o antes si aparecen categorías nuevas de tickets que el clasificador no conoce, se repite el ciclo con los casos que los agentes corrigieron.

> **En la práctica.** **El adaptador que no cargaba.** Al reentrenar el clasificador en el segundo trimestre, el equipo actualizó también el modelo base a una revisión nueva publicada por su autor. El adaptador nuevo funcionaba; el viejo, que era el plan de reversión, ya no cargaba sobre la base nueva. Desde entonces, el registro trata el par «base y adaptador» como una sola versión, y la reversión apunta al par completo, no solo al adaptador.

## Lo que sigue en Aplicaciones con IA

La evaluación de una aplicación con LLM (conjunto dorado, métricas, jueces, regresiones) y su observabilidad (trazas, costos por usuario, KPIs por nivel) están en [Aplicaciones con IA](https://aaramirez.github.io/aplicaciones-con-ia/temario.html), en sus capítulos de evaluación y de observabilidad. Este capítulo se quedó con la parte de operación que esos capítulos dan por hecha: que cada artefacto tenga versión, que cada versión pase por el registro, que el cambio se pueda revertir y que el costo y la deriva se vigilen como cualquier otra métrica del modelo.

## La idea clave

Un sistema con un modelo de lenguaje se opera con el mismo ciclo que el modelo de mora, pero cambian los artefactos: el prompt, la plantilla, el índice, el modelo con su versión fechada y el adaptador se versionan, pasan una batería y se publican con un alias que se puede mover hacia atrás. El costo es por token y se vigila con presupuestos. Y la deriva incluye una nueva: la del proveedor que cambia el modelo sin avisar, que se evita fijando la versión.

## Pruébate

### Pruébate

- **¿Por qué en un sistema con LLM el prompt se trata como un artefacto con versión, igual que un modelo?**
  Respuesta: Porque un cambio de texto cambia el comportamiento tanto como un cambio de parámetros. Sin versión no se puede saber qué prompt produjo una respuesta ni volver al anterior.
- **¿Qué ventaja tiene que el servicio cargue el prompt por alias (`campeon`) y no por número de versión?**
  Respuesta: Que cambiar de versión o revertir es mover el alias, sin desplegar código, y se hace en segundos.
- **El incidente del martes no vino de ningún despliegue del equipo. ¿De dónde vino y cómo se evita?**
  Respuesta: De un alias del proveedor que avanzó a una versión nueva del modelo. Se evita fijando la versión fechada y tratando su cambio como un cambio de modelo, con batería, sombra y canario.
- **Con 120.000 consultas al mes, ¿por qué la API sale más barata que una GPU propia en el ejemplo del capítulo?**
  Respuesta: Porque la API se paga por uso (unos US$ 180 al mes) y la GPU se paga encendida todo el mes (unos US$ 876), más la operación. El servidor propio conviene a volúmenes mucho mayores o por otras razones, como latencia o privacidad.
- **¿Qué debe guardar el registro de un modelo ajustado con LoRA para que la reversión funcione?**
  Respuesta: El adaptador junto con la versión exacta del modelo base, los datos, los hiperparámetros, la cuantización y su evaluación; el par base y adaptador se trata como una sola versión.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Cuánta memoria ocupa la caché KV de una sola conversación larga y de qué datos del modelo depende su tamaño?
   Pista: busca «KV cache size formula».
2. ¿Qué es la decodificación especulativa (*speculative decoding*) y cómo reduce la latencia de un modelo grande?
3. ¿Qué es el almacenamiento en caché de prompts (*prompt caching*) que ofrecen algunos proveedores y cómo cambia el precio de los tokens de entrada repetidos?
4. ¿Qué diferencia hay entre un modelo de «pesos abiertos» y uno de código abierto según la definición de la Open Source Initiative?
5. ¿Qué es un clasificador de dominio (*domain classifier*) para detectar deriva y cómo se aplica a textos representados con embeddings?
   Pista: busca «embedding drift detection».

## Para saber más

### Para saber más

- [Registro de prompts de MLflow](https://mlflow.org/docs/latest/genai/prompt-registry/) · documentación, en inglés
- [Documentación de vLLM](https://docs.vllm.ai/) · servidor de inferencia de código abierto, en inglés
- [Aplicaciones con IA](https://aaramirez.github.io/aplicaciones-con-ia/temario.html) · evaluación y observabilidad de aplicaciones con LLM, curso del sitio
- [Modelos de IA](https://aaramirez.github.io/modelos-de-ia/temario.html) · cuantización y cómo funciona un modelo por dentro, curso del sitio
