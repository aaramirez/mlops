# IA en producción (MLOps)

> Lo que pasa después del cuaderno: versionar, entrenar de forma reproducible, servir, desplegar y vigilar modelos de aprendizaje automático y de lenguaje en producción.

Autor: Alexander A. Ramírez M.. Licencia: CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es). Sitio: https://aaramirez.github.io/mlops/

---

# Tabla de contenido

*Los 11 capítulos con sus secciones y sus laboratorios.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mlops/temario.html.

## Parte 1 · Del cuaderno al sistema

Por qué un modelo falla en producción y cómo se vuelve repetible: versiones, pipelines y variables compartidas.

### 01. Por qué falla un modelo en producción

Datos que cambian, código que no se puede repetir y nadie mirando: el ciclo de vida y sus niveles de madurez.

- Del cuaderno al servicio: lo que cambia
- El ciclo de vida de un modelo
- La deuda técnica oculta de los sistemas de aprendizaje automático
- Fallas típicas: diferencias entre entrenamiento y servicio, deriva y fuga de datos
- Los niveles de madurez de MLOps: manual, pipelines automáticos y CI/CD de modelos
- El modelo de mora que recorre el curso

**Laboratorios**

- El modelo que se degrada con el tiempo: avanza los meses y mira caer la métrica
- Ubica a un equipo en los niveles de madurez según cómo trabaja hoy

**Lo que te llevas:** El modelo es la parte pequeña del sistema.

### 02. Versionar datos, código y modelos

Saber con qué datos, qué código y qué parámetros se hizo cada modelo, y el registro que los guarda.

- Las tres cosas que cambian: datos, código y modelo
- El código con Git (a fondo en DevOps)
- Versionar datos: DVC, lakeFS y tablas con historia
- Seguimiento de experimentos: parámetros, métricas y artefactos con MLflow
- El registro de modelos: versiones, etapas y aprobaciones
- Tarjetas de modelo (la transparencia a fondo está en IA responsable)

**Laboratorios**

- Rastrea un modelo en producción hasta sus datos, su código y sus parámetros
- Compara diez experimentos en una tabla y promueve el mejor en el registro

**Lo que te llevas:** Linaje completo: de cada predicción a los datos y el código que la hicieron posible.

### 03. Entrenamiento reproducible y pipelines de ML

Del cuaderno a un pipeline que cualquiera puede correr y que da el mismo resultado.

- Por qué el cuaderno no se puede repetir
- Semillas, entornos y contenedores
- El pipeline de entrenamiento: datos, validación, entrenamiento, evaluación y registro
- Validar los datos antes de entrenar
- Orquestadores de ML: Kubeflow y los servicios gestionados como ejemplos (la orquestación en general está en Ingeniería de datos)
- Pruebas para código de aprendizaje automático

**Laboratorios**

- Arma un pipeline con bloques y míralo correr de punta a punta
- Cambia una semilla o la versión de una librería y mira si el resultado se repite

**Lo que te llevas:** El entrenamiento como pipeline, no como cuaderno.

### 04. Feature stores

Calcular las variables una vez y servir las mismas en el entrenamiento y en producción.

- El sesgo entre entrenamiento y servicio
- Qué es un *feature store*: almacén fuera de línea y en línea
- Corrección en el tiempo: no usar datos del futuro
- Variables por lotes y en streaming
- Feast y los servicios gestionados como ejemplos
- Cuándo no hace falta uno

**Laboratorios**

- La misma variable calculada en el entrenamiento y en producción: encuentra la diferencia que arruina la predicción
- Une variables con corrección en el tiempo y mira la fuga cuando no la hay

**Lo que te llevas:** *Feature store*: una sola definición de cada variable.

## Parte 2 · Servir y desplegar

Poner el modelo a responder y cambiarlo sin poner en riesgo el negocio.

### 05. Servir modelos: por lotes, en línea y en el borde

Las formas de entregar predicciones y lo que cuesta cada una en latencia y en dinero.

- Por lotes: predicciones programadas
- En línea: el modelo como servicio con su API (las APIs a fondo están en Backend y APIs)
- En streaming: predecir sobre eventos
- En el borde: el modelo dentro del teléfono o del equipo
- Modelo como servicio o como librería
- Optimizar: formatos como ONNX, cuantización y lotes dinámicos
- Escalar y medir: latencia, rendimiento y costo

**Laboratorios**

- Calculadora: latencia y costo de servir por lotes, en línea y en el borde para el mismo volumen
- Sube el tráfico y mira cuándo el servicio necesita más réplicas

**Lo que te llevas:** Entrenamiento y servicio separados.

### 06. Desplegar modelos: *shadow*, canario y pruebas A/B

Cambiar el modelo en producción sin apostarlo todo de una vez.

- Por qué desplegar un modelo es distinto de desplegar código
- Modo sombra (*shadow*): el modelo nuevo predice sin decidir
- Canario: un poco de tráfico y vigilar
- Pruebas A/B y bandidos multibrazo
- Volver a la versión anterior
- CI/CD para modelos (los fundamentos de CI/CD están en DevOps)

**Laboratorios**

- Un canario para el modelo nuevo: sube el porcentaje de tráfico y revierte si la métrica cae
- Una prueba A/B: cuántos clientes hacen falta para ver la diferencia

**Prácticas**

- La v3 en sombra y en canario junto a la v2 con sombra_canario.py. Qué observar: si la versión nueva ya vale el cambio
- El tamaño de una prueba A/B con tamano_ab.py. Qué observar: cuántas facturas hacen falta para ver una diferencia pequeña

**Lo que te llevas:** *Shadow* y canario para modelos.

## Parte 3 · Operar

Vigilar el modelo, detectar cuándo se degrada y reentrenarlo con control.

### 07. Monitoreo: deriva de datos y de concepto

Lo que hay que vigilar de un modelo además de que el servicio responda.

- Monitorear el servicio frente a monitorear el modelo
- Deriva de datos: las entradas cambian
- Deriva de concepto: cambia la relación entre las entradas y el resultado
- Medir la deriva: PSI, Kolmogorov-Smirnov y distancias entre distribuciones (la teoría está en Inferencia)
- Cuando la etiqueta llega tarde: métricas aproximadas
- Alertas que sirven y alertas que cansan

**Laboratorios**

- El detector de deriva: mueve la distribución de una variable y mira cuándo salta la alerta
- Ajusta el umbral de alerta y cuenta las falsas alarmas y las derivas que se escapan

**Lo que te llevas:** Monitorear el modelo, no solo el servidor.

### 08. Reentrenamiento y gobierno del modelo

Cuándo y cómo reentrenar, quién aprueba el modelo nuevo y cómo se retira el viejo.

- Reentrenar por calendario, por deriva o por desempeño
- El ciclo cerrado: monitoreo, datos nuevos, entrenamiento, evaluación y despliegue
- Campeón contra retador
- Aprobaciones, auditoría y documentación
- Retirar un modelo
- Las políticas de gobierno de la IA están en IA responsable

**Laboratorios**

- Simula un año del modelo de mora con reentrenamiento por calendario y por deriva, y compara la métrica y el costo
- Campeón contra retador: decide con los datos si el modelo nuevo entra

**Lo que te llevas:** Reentrenamiento por deriva.

## Parte 4 · Modelos de lenguaje y plataforma

Lo que cambia cuando el modelo es un LLM y cómo se arma la plataforma completa.

### 09. LLMOps: lo que cambia con los modelos de lenguaje

Modelos que no entrenas, prompts que se versionan, costos por token y evaluación sin una sola respuesta correcta.

- Qué cambia: modelos de terceros, y prompts y contexto como artefactos
- Versionar prompts, plantillas e índices de RAG
- Servir modelos abiertos: GPU, servidores de inferencia como vLLM y cuantización
- Costos por token y presupuestos
- El ajuste fino en producción: datos, registro y despliegue
- La evaluación y la observabilidad de aplicaciones con LLM están en Aplicaciones con IA

**Laboratorios**

- Calculadora: servir un modelo abierto frente a usar una API, con GPU, volumen y costo mensual
- Cambia la versión de un prompt y mira en el registro qué respuestas produjo cada una

**Lo que te llevas:** Prompts, índices y modelos como artefactos versionados.

### 10. Prompts para llevar un modelo a producción

Qué pedirle a un asistente para que el servicio de un modelo valide su entrada, sea trazable, se despliegue con cuidado y avise cuando se degrada.

- Del cuaderno al servicio: lo que el asistente omite si no se pide
- El archivo de instrucciones del proyecto de ML: estructura, registro de modelos, comandos y reglas (el método general está en Ingeniería de software)
- Prompt para el pipeline de entrenamiento: semillas, versiones de datos y registro de experimentos
- Prompt para servir el modelo: esquema de entrada validado, versión en cada respuesta y tiempos límite
- Prompt para el despliegue: *shadow*, canario y reversión
- Prompt para el monitoreo: deriva de datos y de predicciones, alertas y reentrenamiento
- Revisar lo generado: la lista de verificación antes de producción

**Laboratorios**

- El mismo servicio generado con un prompt corto y con uno completo: envía una entrada con columnas cambiadas y datos que derivan, y mira cuál se da cuenta
- La lista antes de producción: siete incidentes del año del modelo de mora y qué punto de la lista los habría evitado

**Prácticas**

- Pide a un asistente el servicio del modelo de mora con el prompt del capítulo y envíale una petición mal formada. Qué observar: qué responde y qué queda registrado

**Lo que te llevas:** Cada predicción con su versión, cada entrada validada y una alerta antes de que el negocio note la degradación.

### 11. La plataforma de MLOps y el proyecto integrador

Las piezas de una plataforma, cómo elegirlas y el modelo de mora de punta a punta.

- Las piezas: datos, experimentos, registro, pipelines, servicio y monitoreo
- Comprar, armar con código abierto o usar un servicio gestionado
- Roles: científico de datos, ingeniero de ML y operación
- Proyecto: el modelo de mora, del dato a la alerta de deriva
- Lista de verificación antes de salir a producción

**Laboratorios**

- Arma la plataforma: elige una herramienta para cada pieza y mira qué parte del ciclo queda sin cubrir
- Proyecto: recorre el ciclo completo del modelo de mora, del entrenamiento al reentrenamiento

**Lo que te llevas:** MLOps como un ciclo cerrado.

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

---

# Versionar datos, código y modelos

*Andrés no pudo repetir su propio modelo porque nadie había guardado con qué datos, qué código y qué parámetros se hizo. Este capítulo versiona las tres cosas que cambian con Git, DVC y MLflow, guarda el modelo de mora en un registro con alias y aprobaciones, y le pone una tarjeta que dice para qué sirve y para qué no.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mlops/02-versionar.html.

## Las tres cosas que cambian: datos, código y modelo

La primera pregunta de Valeria a Andrés fue simple: «¿con qué datos sacaste el 0,86?». Andrés buscó en su laptop y encontró `clientes_sep.csv`, `clientes_sep_final.csv` y `clientes_sep_final2.csv`. Ninguno daba 0,86. El cuaderno había cambiado tantas veces que el código de aquel día tampoco existía. El modelo estaba en un archivo `modelo_final.pkl`, sin fecha ni historia. El número era real, pero ya no se podía comprobar.

> **Imagínalo así.** Un laboratorio clínico no entrega solo un número. El informe dice de qué muestra salió, cuándo se tomó, qué reactivo se usó, con qué lote y en qué equipo calibrado. Si el médico duda, el laboratorio puede repetir el examen en las mismas condiciones. Un resultado que no se puede rastrear hasta su muestra no sirve para decidir, por bueno que parezca.

Un modelo de aprendizaje automático es el resultado de tres cosas que cambian por separado, y hay que guardar la versión de cada una:

- **Los datos.** La tabla de clientes de septiembre no es la de octubre, y una misma tabla puede corregirse después. Cambian sin que nadie toque el código.
- **El código.** El script que limpia, calcula variables y entrena. Cambia cuando alguien corrige un error o prueba una idea.
- **El modelo.** El artefacto que sale del entrenamiento: los coeficientes, el preprocesamiento y todo lo necesario para predecir. Un **artefacto** (*artifact*) es cualquier archivo que produce un proceso y que hay que guardar.

Hay una cuarta pieza que se olvida seguido: **los parámetros y el entorno**. Los parámetros (*hyperparameters*) son los valores que eliges antes de entrenar, como la fuerza de la regularización `C` o la semilla; el entorno, las versiones de Python y de las librerías. Con los mismos datos y el mismo código, otra versión de scikit-learn puede dar decimales distintos.

Cuando las cuatro piezas tienen versión y están conectadas, existe el **linaje** (*lineage*) del modelo: la cadena que va de cada predicción a la versión del modelo que la hizo, de esa versión a la corrida que la entrenó y de la corrida a sus datos, su código y sus parámetros. Con el linaje completo puedes responder la pregunta que tarde o temprano hace alguien: «¿por qué este cliente estaba en la lista?».

*Diagrama: **El linaje de una predicción.** A la izquierda, lo que cambia: los datos con su hash de DVC (ámbar), el código con su commit de Git y los parámetros y el entorno (gris). Las tres piezas entran a una corrida de entrenamiento anotada en MLflow, que produce la versión 1 de `mora-30d` en el registro (verde). La lista de febrero usa esa versión y produce la predicción del cliente 100245, que guarda la versión que la hizo (azul). La flecha roja punteada recorre el camino al revés: así se investiga una predicción.* ([ver el diagrama](https://aaramirez.github.io/mlops/02-versionar.html#02-diagrama-1))

> **Laboratorio interactivo: Rastrea un modelo en producción hasta sus datos, su código y sus parámetros**
>
> Elige una predicción de la lista y sigue la cadena de izquierda a derecha. Después apaga lo que se versiona, de a uno, y mira qué eslabón se rompe y qué preguntas quedan sin respuesta. La fila de enero salió del cuaderno, antes de versionar nada.
>
> Se usa en la página: https://aaramirez.github.io/mlops/02-versionar.html#02-lab-1

## El código con Git (a fondo en DevOps)

El código se versiona con **Git**, y casi todos los equipos ya lo hacen. Cada **commit** (confirmación) guarda una foto de todos los archivos y recibe un identificador único, un hash como `7eb9bf3`, que se obtiene con `git rev-parse --short HEAD`. Ese identificador es el que se anota junto a cada entrenamiento: dice exactamente qué código produjo el modelo. Las ramas, los pull requests, las etiquetas de versión y la integración continua están a fondo en [DevOps](https://aaramirez.github.io/devops/temario.html).

En un proyecto de ML, lo importante es lo que **no** va en Git:

- **Datos grandes.** Git guarda cada versión de cada archivo completa, y la historia crece sin freno. GitHub, por ejemplo, rechaza archivos de más de 100 MB.
- **Modelos binarios.** Un `.pkl` o un `.onnx` cambia entero con cada entrenamiento y no se puede comparar línea a línea.
- **Secretos.** Claves de bases de datos y de APIs van en un gestor de secretos, nunca en el repositorio.

Lo que sí va: el código, la configuración (un `config.yaml` con el umbral, las variables y las rutas), el archivo de dependencias con versiones exactas y unos archivos chicos que apuntan a los datos y a los modelos. Esos punteros son el truco de la sección siguiente.

## Versionar datos: DVC, lakeFS y tablas con historia

Versionar datos tiene un problema que el código no tiene: el tamaño. La solución común es no guardar los datos en Git, sino guardar en Git una **huella** de los datos y los datos mismos en otro lugar.

> **Imagínalo así.** En el guardarropa de un teatro no te devuelven el abrigo por su descripción: te dan una ficha con un número. La ficha cabe en el bolsillo; el abrigo queda colgado atrás. Mientras tengas la ficha, recuperas exactamente tu abrigo, aunque haya mil iguales. DVC hace eso con los datos: Git guarda la ficha y el almacén guarda el abrigo.

**DVC** (*Data Version Control*, control de versiones de datos) es una herramienta de código abierto que trabaja junto a Git. Al ejecutar `dvc add datos/clientes-m00.csv`, DVC calcula un **hash** (resumen) del archivo con el algoritmo MD5: una cadena de 32 caracteres que cambia por completo si cambia un solo byte. Copia el archivo a una caché local, escribe un archivo pequeño `clientes-m00.csv.dvc` con el hash y el tamaño, y agrega el CSV al `.gitignore` para que Git no lo suba. Git versiona el `.dvc`; los datos van con `dvc push` a un **remoto** (*remote*): un bucket de S3, Google Cloud Storage o Azure, un servidor por SSH o, para practicar, una carpeta local. Quien clone el repositorio ejecuta `dvc pull` y recibe exactamente esos bytes.

*Diagrama: **Cómo guarda y recupera DVC una versión de los datos.** Los participantes están arriba y el tiempo corre hacia abajo; las flechas ámbar mueven datos y las grises, código o punteros. ① `dvc add` calcula el hash y copia el CSV a la caché; ② escribe el archivo `.dvc` y protege el CSV de Git; ③ Git guarda solo el `.dvc`, cinco líneas de texto; ④ `dvc push` sube los datos al remoto, en una carpeta con el nombre del hash. En otra máquina, ⑤ Git trae el código y el `.dvc`, y ⑥ `dvc pull` busca ese hash en el remoto y deja el mismo archivo. A la derecha, las dos fases: guardar y recuperar.* ([ver el diagrama](https://aaramirez.github.io/mlops/02-versionar.html#02-diagrama-2))

DVC no es la única forma. Hay tres familias, y conviene elegir según dónde viven los datos:

| Herramienta | Cómo versiona | Cuándo encaja |
|---|---|---|
| **DVC** | Hash de cada archivo, puntero en Git, datos en un remoto | Archivos (CSV, Parquet, imágenes) que el equipo de ML prepara y usa para entrenar |
| **lakeFS** | Ramas y commits sobre un almacén de objetos completo, sin copiar los datos | Un **lago de datos** (*data lake*) compartido por varios equipos, donde se quiere probar cambios en una rama aislada |
| **Tablas con historia** (Delta Lake, Apache Iceberg) | Cada escritura crea una instantánea; se consulta el estado de una fecha o versión anterior | Datos que ya viven en tablas grandes de un *lakehouse*; basta anotar la versión de la tabla |

En las tablas con historia, la consulta del pasado se llama **viaje en el tiempo** (*time travel*). En Delta Lake se escribe, por ejemplo, `SELECT * FROM clientes VERSION AS OF 12`. Para el modelo de mora, anotar «tabla `clientes`, versión 12» cumple el mismo papel que el hash de DVC. Cómo se construyen esos lagos y tablas está en [Ingeniería de datos](https://aaramirez.github.io/ingenieria-de-datos/temario.html).

### Práctica (en la terminal): Versiona los datos del mes 0 con DVC y recupéralos

En la carpeta `mora-30d` del capítulo 01, con el entorno activado, vas a poner el proyecto en Git, versionar el CSV del mes 0 con DVC, subirlo a un remoto local y comprobar que puedes volver a él después de dañarlo. Necesitas Git instalado. DVC pesa unos 100 MB.

```
# Windows
pip install dvc
git init
dvc init
python generar_datos.py --meses 0 3
dvc add datos/clientes-m00.csv
type datos\clientes-m00.csv.dvc
git add datos/clientes-m00.csv.dvc datos/.gitignore generar_datos.py cuaderno.py
git commit -m "Datos del mes 0 con version"
dvc remote add -d local ../almacen-dvc
dvc push
git add .dvc/config
git commit -m "Remoto local de DVC"

# macOS y Linux
pip install dvc
git init
dvc init
python generar_datos.py --meses 0 3
dvc add datos/clientes-m00.csv
cat datos/clientes-m00.csv.dvc
git add datos/clientes-m00.csv.dvc datos/.gitignore generar_datos.py cuaderno.py
git commit -m "Datos del mes 0 con version"
dvc remote add -d local ../almacen-dvc
dvc push
git add .dvc/config
git commit -m "Remoto local de DVC"
```

1. Ejecuta las líneas en orden. Anota el `md5` que muestra el archivo `.dvc` y mira la carpeta `../almacen-dvc`: busca una subcarpeta con las dos primeras letras de ese hash.
2. Ahora «daña» los datos: alguien regenera el archivo con otra semilla, como pasó con los CSV de Andrés. Después pregúntale a DVC y recupera la versión guardada.

```
python generar_datos.py --meses 0 --semilla 7
dvc status
dvc checkout --force
dvc status
```

3. Corre `python cuaderno.py` y confirma que el AUC del modelo honesto vuelve a ser el mismo que en el capítulo 01.

**Qué observar:** el archivo `.dvc` tiene cinco líneas: el hash, el tamaño y el nombre. Eso es todo lo que guarda Git. Después de regenerar con otra semilla, `dvc status` avisa que el CSV cambió; `dvc checkout --force` lo devuelve a la versión del hash anotado y el segundo `dvc status` dice que todo está al día. Tu hash puede ser distinto del de otra persona, porque los saltos de línea de un CSV cambian entre Windows y macOS o Linux; lo que importa es que en tu proyecto el hash y los datos siempre coinciden.

## Seguimiento de experimentos: parámetros, métricas y artefactos con MLflow

Valeria y Andrés probaron, en una semana, regresiones logísticas con distintos `C`, árboles, bosques y *boosting*. Al tercer día ya nadie recordaba cuál había dado qué. El **seguimiento de experimentos** (*experiment tracking*) es anotar cada entrenamiento de forma automática, con todo lo necesario para compararlo y repetirlo.

> **Imagínalo así.** Un buen cocinero que prueba variantes de una salsa lleva una libreta: qué cambió, cuánto de cada cosa, cómo quedó, quién la probó. Sin la libreta, la mejor salsa de la semana se pierde el lunes. El seguimiento de experimentos es esa libreta, pero la escribe el propio código mientras entrena.

**MLflow** es la herramienta de código abierto más usada para esto, y el curso la usa en sus prácticas. Sus conceptos:

- **Experimento** (*experiment*): un grupo de corridas sobre el mismo problema, por ejemplo `mora-30d`.
- **Corrida** (*run*): un entrenamiento, con un identificador único como `eb874da3`.
- **Parámetros** (*params*): los valores de entrada, como `C = 1.0`, el hash de los datos o el commit del código.
- **Métricas** (*metrics*): los resultados, como el AUC y el **recall** (sensibilidad) con umbral 0,30: de cada 100 clientes que caen en mora, cuántos estaban en la lista.
- **Artefactos** (*artifacts*): archivos que produce la corrida, empezando por el modelo, guardado con su **firma** (*signature*), el esquema de las columnas que espera y lo que devuelve.

MLflow separa dónde guarda cada cosa: los parámetros y las métricas van a una base de datos de seguimiento (en las prácticas, un archivo SQLite llamado `mlflow.db`) y los artefactos, a un **almacén de artefactos** (*artifact store*), que en la práctica es una carpeta y en producción suele ser un bucket. Para scikit-learn existe además `mlflow.sklearn.autolog()`, que anota casi todo sin escribir una línea; aquí se anota a mano para ver qué se guarda. Weights & Biases, Neptune y los servicios gestionados de las grandes nubes (Vertex AI, SageMaker, Azure Machine Learning) son ejemplos del mercado que cumplen el mismo papel.

*Diagrama: **Una corrida en MLflow, del entrenamiento al uso.** Los participantes están arriba y el tiempo corre hacia abajo. ① El script abre una corrida; ② anota parámetros y métricas en la base de seguimiento, incluidos el hash de los datos y el commit; ③ sube el modelo con su firma al almacén de artefactos; ④ lo registra como versión 1 de `mora-30d`. ⑤ Quien aprueba le pone el alias `campeon` (flecha roja: es una decisión de una persona). ⑥ El servicio pide `models:/mora-30d@campeon` y el registro resuelve que es la versión 1; ⑦ el servicio descarga ese artefacto. A la derecha, las fases: anotar, registrar y aprobar, y usar.* ([ver el diagrama](https://aaramirez.github.io/mlops/02-versionar.html#02-diagrama-3))

### Práctica (en la terminal): Anota dos corridas del modelo de mora en MLflow

Vas a entrenar el modelo de mora dos veces con distintos `C`, con el hash de los datos y el commit del código anotados en cada corrida, y a compararlas en la interfaz de MLflow. Sigue en la carpeta `mora-30d`, con el entorno activado y los datos de la práctica anterior. MLflow pesa unos cientos de MB.

```
"""Entrena el modelo de mora y lo anota todo en MLflow."""
import argparse
import subprocess
from pathlib import Path

import mlflow
import pandas as pd
from sklearn.compose import ColumnTransformer
from sklearn.linear_model import LogisticRegression
from sklearn.metrics import recall_score, roc_auc_score
from sklearn.model_selection import train_test_split
from sklearn.pipeline import make_pipeline
from sklearn.preprocessing import OneHotEncoder, StandardScaler

NUMERICAS = ["antiguedad_meses", "precio_plan", "dias_atraso_prom_6m", "facturas_tarde_12m",
             "reclamos_90d", "bajo_plan_3m", "pago_parcial_3m"]
CATEGORICAS = ["metodo_pago"]

p = argparse.ArgumentParser()
p.add_argument("--C", type=float, default=1.0)
p.add_argument("--datos", default="datos/clientes-m00.csv")
a = p.parse_args()

# El linaje: con qué datos (hash de DVC) y con qué código (commit de Git)
hash_datos = Path(a.datos + ".dvc").read_text().split("md5: ")[1].split()[0]
commit = subprocess.run(["git", "rev-parse", "--short", "HEAD"], capture_output=True, text=True).stdout.strip()

df = pd.read_csv(a.datos)
X, y = df[NUMERICAS + CATEGORICAS], df.mora_30d
ent_X, pru_X, ent_y, pru_y = train_test_split(X, y, test_size=0.3, random_state=42, stratify=y)
prep = ColumnTransformer([("num", StandardScaler(), NUMERICAS),
                          ("cat", OneHotEncoder(handle_unknown="ignore"), CATEGORICAS)])
modelo = make_pipeline(prep, LogisticRegression(C=a.C, max_iter=1000))

mlflow.set_tracking_uri("sqlite:///mlflow.db")
mlflow.set_experiment("mora-30d")
with mlflow.start_run():
    modelo.fit(ent_X, ent_y)
    prob = modelo.predict_proba(pru_X)[:, 1]
    mlflow.log_params({"C": a.C, "variables": len(NUMERICAS + CATEGORICAS), "semilla_split": 42,
                       "datos": a.datos, "datos_md5": hash_datos, "git_commit": commit})
    mlflow.log_metrics({"auc": roc_auc_score(pru_y, prob),
                        "recall_umbral_030": recall_score(pru_y, prob >= 0.30)})
    info = mlflow.sklearn.log_model(modelo, name="modelo", input_example=pru_X.head(3),
                                    registered_model_name="mora-30d")
    print(f"AUC {roc_auc_score(pru_y, prob):.3f} | version registrada {info.registered_model_version}")
```

1. Guarda el script como `entrenar.py`, instala MLflow y guarda el script en Git, para que la corrida anote un commit que de verdad contiene ese código:

```
pip install mlflow
git add entrenar.py
git commit -m "Script de entrenamiento con MLflow"
python entrenar.py --C 1.0
python entrenar.py --C 0.01
mlflow ui --backend-store-uri sqlite:///mlflow.db --port 5000
```

2. Abre `http://127.0.0.1:5000` en el navegador. En el experimento `mora-30d`, selecciona las dos corridas y pulsa «Compare».
3. Abre una corrida y busca, en los parámetros, `datos_md5` y `git_commit`. En la pestaña de artefactos, abre el archivo `MLmodel`.
4. Detén el servidor con `Ctrl+C` en la terminal cuando termines.

**Qué observar:** las dos corridas aparecen en una tabla con sus parámetros y métricas lado a lado. El AUC es casi idéntico (0,789 y 0,790): bajar `C` cien veces casi no cambia nada con 14.000 clientes de entrenamiento, y el registro lo muestra antes de que alguien lo presente como una mejora. Cada corrida guarda el hash de los datos y el commit, así que el linaje queda escrito por el propio código. Cada entrenamiento creó además una versión de `mora-30d` en la pestaña «Models», sin alias todavía. No subas `mlflow.db` ni la carpeta `mlruns` a Git: son el almacén de esta práctica.

## El registro de modelos: versiones, etapas y aprobaciones

Un **registro de modelos** (*model registry*) es el catálogo de los modelos que pueden llegar a producción. Cada vez que se registra un modelo, el registro crea una **versión** numerada que nunca cambia: la versión 1 de `mora-30d` será siempre el mismo artefacto, con el enlace a la corrida que lo produjo. Así el linaje sigue vivo aunque pasen años.

> **Imagínalo así.** El registro de modelos funciona como el registro de medicamentos aprobados de un país. Cada fórmula tiene su número y su ficha, y nadie la cambia: una fórmula nueva es un registro nuevo. Las farmacias no deciden qué vender mirando los laboratorios; venden lo que el registro autoriza. Y cuando un medicamento se retira, el registro guarda su historia.

Durante años, MLflow organizó las versiones en **etapas** (*stages*): *Staging* (en prueba), *Production* (en producción) y *Archived* (archivada). Desde la versión 2.9, MLflow las desaconseja y propone **alias** (*aliases*) y **etiquetas** (*tags*): un alias es un nombre que apunta a una sola versión y se puede mover; una etiqueta es un dato libre, como quién aprobó. Otras herramientas siguen hablando de etapas, pero la idea es la misma: el servicio no pide «el archivo nuevo», pide «el modelo que hoy está en producción», y el registro dice cuál es.

El curso usa tres alias para el modelo de mora:

- `campeon`: la versión que usa producción. El servicio carga siempre `models:/mora-30d@campeon`.
- `candidata`: una versión que pasó las reglas automáticas y espera aprobación.
- `retador`: una versión que compite con el campeón en producción, en sombra o en canario (capítulos 06 y 08).

Para que una versión reciba el alias `candidata`, tiene que pasar cinco reglas, y para pasar a `campeon`, una persona tiene que aprobarla:

1. No usa variables prohibidas, como `gestion_cobranza`.
2. Su métrica se midió con datos que no vio en el entrenamiento.
3. La brecha entre el AUC de entrenamiento y el de validación es de 0,05 o menos: si es mayor, el modelo memorizó en lugar de aprender, lo que se llama **sobreajuste** (*overfitting*).
4. Su AUC es de al menos 0,75 si no hay campeón, o supera al campeón por 0,01 o más si lo hay.
5. Tiene su tarjeta de modelo completa (la última sección).

La aprobación final es de la gerente de Cobranzas, dueña del caso, junto con Valeria. El registro guarda quién aprobó y cuándo, en una etiqueta de la versión: es la pista de auditoría.

> **Laboratorio interactivo: Compara diez experimentos en una tabla y promueve el mejor en el registro**
>
> Diez corridas del modelo de mora, de una semana de pruebas. Ordénalas, elige una y propónla como candidata: el registro aplica las cinco reglas. Si pasa, apruébala para que sea el campeón. Después propón otra y mira cómo cambia la regla del AUC cuando ya hay un campeón.
>
> Se usa en la página: https://aaramirez.github.io/mlops/02-versionar.html#02-lab-2

La corrida con mejor número de la tabla es la que no debe entrar: usa la variable con fuga. La segunda mejor midió su AUC sobre los datos con que entrenó. Las reglas no son burocracia; son las preguntas que Valeria se habría hecho a mano, escritas para que nadie se las salte un viernes a las seis de la tarde.

### Práctica (en la terminal): Pon un alias y carga el campeón sin saber qué versión es

Vas a darle el alias `campeon` a la versión 1, cargar el modelo por su alias desde otro script y, después, mover el alias a la versión 2 sin tocar el código del servicio. Sigue en `mora-30d`, con las dos versiones de la práctica anterior.

```
"""Carga el modelo con alias «campeon» y predice el mes 3."""
import mlflow
import pandas as pd

mlflow.set_tracking_uri("sqlite:///mlflow.db")
cliente = mlflow.MlflowClient()
version = cliente.get_model_version_by_alias("mora-30d", "campeon")
corrida = cliente.get_run(version.run_id)
print(f"Campeon: mora-30d version {version.version}, corrida {version.run_id[:8]}")
print(f"Entrenado con {corrida.data.params['datos']} (md5 {corrida.data.params['datos_md5'][:8]}) "
      f"y el commit {corrida.data.params['git_commit']}")

modelo = mlflow.sklearn.load_model("models:/mora-30d@campeon")
mes3 = pd.read_csv("datos/clientes-m03.csv")
prob = modelo.predict_proba(mes3)[:, 1]
print(f"Mes 3: {(prob >= 0.30).sum()} de {len(mes3)} clientes entran a la lista")
```

1. Guarda el script como `usar_campeon.py`. Pon el alias en la versión 1 y corre el script:

```
python -c "import mlflow; mlflow.set_tracking_uri('sqlite:///mlflow.db'); mlflow.MlflowClient().set_registered_model_alias('mora-30d', 'campeon', 1)"
python usar_campeon.py
```

2. Cambia el `1` del final de la primera línea por `2`, ejecútala de nuevo y vuelve a correr `python usar_campeon.py`.
3. Abre la pestaña «Models» de la interfaz de MLflow (vuelve a levantarla si la detuviste) y mira dónde quedó el alias.

**Qué observar:** el script nunca nombra una versión ni un archivo, y aun así imprime qué versión cargó, con qué datos y con qué commit se entrenó: el linaje completo a partir de un alias. Al mover el alias a la versión 2, el mismo script carga otro modelo sin cambiar una línea; el número de clientes en la lista del mes 3 casi no cambia, porque las dos versiones son casi iguales. Mover un alias es la forma más simple de desplegar y de volver atrás, y por eso conviene que solo lo haga quien aprueba.

> **Un caso real.** **«¿Por qué a mí?».** En varios países, quien usa un modelo para decisiones de crédito debe poder explicarle a una persona por qué se le negó o se le cobró más, y en la Unión Europea la Ley de IA clasifica la evaluación de solvencia de personas como un uso de alto riesgo, con obligaciones de registros y documentación técnica. Equipos de riesgo que operan bajo esas reglas cuentan la misma lección: la pregunta no llega el día del entrenamiento, sino meses después, por un reclamo o una auditoría, y la única forma de contestarla es haber guardado el linaje desde el principio. Reconstruir con qué datos y qué versión se decidió algo, después, cuesta semanas o es imposible.

## Tarjetas de modelo (la transparencia a fondo está en IA responsable)

El registro dice qué versión hay y de dónde viene. No dice para qué sirve, para qué no, ni dónde falla. Eso va en una **tarjeta de modelo** (*model card*), un documento corto que propusieron Margaret Mitchell y otros en 2019 y que hoy acompaña, por ejemplo, a casi todos los modelos públicos de Hugging Face.

> **Imagínalo así.** El prospecto de un medicamento dice para qué está indicado, la dosis, las contraindicaciones y los efectos adversos. Nadie lo lee por gusto, pero el día que hace falta, ahí está. Un modelo sin tarjeta es un frasco sin prospecto: puede funcionar bien, y aun así nadie sabe cuándo no tomarlo.

La tarjeta de la versión 1 del modelo de mora, en Markdown y guardada como artefacto de la corrida:

```
# Tarjeta de modelo: mora-30d, versión 1
Dueña: gerente de Cobranzas · Responsable técnica: Valeria · Aprobado: 28 de enero
Uso previsto: ordenar a los clientes por riesgo de mora a 30 días el día de emisión de
  la factura, para la lista de gestión preventiva (recordatorio y acuerdo de pago).
Fuera de alcance: decidir cortes, cambiar precios o negar el servicio a un cliente.
Datos: clientes-m00.csv (md5 44d5c0a1), 20.000 clientes sintéticos, mora del 7,5 %.
Variables: 8 (historial de pagos, plan, método de pago, reclamos). Prohibida: gestion_cobranza.
Métricas (30 % de validación): AUC 0,789; recall con umbral 0,30: 0,24.
Limitaciones: no conoce métodos de pago nuevos; la etiqueta se conoce 45 días después.
Desempeño por grupos: pendiente de medir por método de pago y por antigüedad.
Revisión: mensual, con el monitoreo del capítulo 07.
```

Fíjate en dos líneas. «Fuera de alcance» protege al modelo de que lo usen para lo que no se hizo: una lista para llamar no es un sistema para cortar. Y «desempeño por grupos» queda pendiente a propósito: medir si el modelo se equivoca más con unos clientes que con otros, y qué hacer si pasa, es tema de [IA responsable](https://aaramirez.github.io/ia-responsable/temario.html).

> **En la práctica.** **La regla de Valeria.** Después de esta semana, el equipo escribió una sola regla en el archivo de instrucciones del proyecto: «ningún modelo llega a producción si no se puede rastrear». En la práctica significa que el pipeline se niega a registrar una corrida sin hash de datos ni commit, que el servicio solo carga modelos por alias y que cada fila de la lista guarda la versión que la calculó. La primera vez que la regla molestó fue cuando Andrés quiso probar «rapidito» un cambio desde su cuaderno; la primera vez que sirvió fue tres meses después, cuando un cliente reclamó por una llamada y la respuesta tardó diez minutos en lugar de una semana.

## La idea clave

Linaje completo: de cada predicción a los datos y el código que la hicieron posible. Los datos se versionan con una huella (DVC, lakeFS o tablas con historia), el código con Git, cada entrenamiento se anota con sus parámetros y métricas, y el modelo vive en un registro con versiones que no cambian, alias que se mueven con aprobación y una tarjeta que dice para qué sirve.

## Pruébate

### Pruébate

- **¿Qué guarda Git cuando versionas un CSV con DVC?**
  Respuesta: Solo el archivo `.dvc`, con el hash MD5, el tamaño y el nombre. Los datos quedan en la caché local y en el remoto de DVC.
- **Dos corridas dan AUC 0,789 y 0,790. ¿Por qué la segunda no puede ser campeona si la primera ya lo es?**
  Respuesta: Porque la regla exige superar al campeón por 0,01 o más; una diferencia de 0,001 puede ser ruido de la partición y no justifica cambiar el modelo en producción.
- **¿Por qué el servicio carga `models:/mora-30d@campeon` y no una versión con número?**
  Respuesta: Para que desplegar o volver atrás sea mover el alias en el registro, con aprobación, sin cambiar el código del servicio.
- **Una corrida tiene AUC 1,000 en entrenamiento y 0,570 en validación. ¿Qué regla no pasa y qué le pasó al modelo?**
  Respuesta: La de la brecha: es de 0,43, muy por encima de 0,05. El modelo memorizó los datos de entrenamiento (sobreajuste) y no generaliza.
- **La lista guarda la probabilidad de cada cliente, pero no la versión del modelo. ¿Qué pregunta ya no se puede contestar?**
  Respuesta: Qué modelo hizo cada predicción; y con eso se pierden también sus datos, su código y sus parámetros, porque solo se alcanzan a través de la versión.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es Git LFS (*Large File Storage*) y en qué se diferencia de DVC para guardar datos y modelos?
   Pista: compara qué guarda cada uno en el repositorio y dónde quedan los archivos.
2. ¿Por qué MD5 ya no se considera seguro en criptografía y por qué una herramienta como DVC puede seguir usándolo?
   Pista: busca «colisiones de MD5» y piensa en quién podría fabricar una.
3. ¿Qué contiene el archivo `MLmodel` que guarda MLflow y qué son sus «flavors»?
4. ¿Cómo guarda Apache Iceberg sus instantáneas con archivos de metadatos y de manifiesto, y por qué eso permite el viaje en el tiempo sin copiar la tabla?
5. ¿Qué secciones propone el artículo original de las tarjetas de modelo que no aparecen en la tarjeta del modelo de mora?
   Pista: lee la sección 4 del artículo de Mitchell y otros.

## Para saber más

### Para saber más

- [MLflow Model Registry](https://mlflow.org/docs/latest/ml/model-registry/) · documentación oficial de versiones y alias, en inglés
- [Get Started with DVC](https://dvc.org/doc/start) · guía oficial, en inglés
- [Model Cards for Model Reporting](https://arxiv.org/abs/1810.03993) · artículo de Mitchell y otros (2019), en inglés
- [Documentación de lakeFS](https://docs.lakefs.io/) · ramas y commits sobre un lago de datos, en inglés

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

---

# Desplegar modelos: *shadow*, canario y pruebas A/B

*La v3 del modelo de mora tiene mejor AUC que la v2 en el conjunto de prueba, y aun así nadie la pone al 100 % un lunes. Este capítulo la lleva a producción por etapas: primero mira sin decidir, después decide para pocos clientes, se reparte al azar cuando hay que medir el efecto en el negocio y, si algo sale mal, vuelve a la v2 en segundos.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mlops/06-desplegar-modelos.html.

La v3 salió del pipeline un martes. Aprendió de meses más recientes de facturas, toma sus variables del *feature store* del [capítulo 4](https://aaramirez.github.io/mlops/04-feature-stores.html), sabe que hay clientes que pagan con la billetera móvil y, en el conjunto de prueba, su AUC es 0,80 frente a 0,79 de la v2: justo la mejora mínima de 0,01 que exige el registro. La tentación es obvia: cambiar la versión en el servicio y listo. El código del servicio ni siquiera cambia; solo cambia el artefacto que carga del registro.

La gerente de Cobranzas hizo una sola pregunta: «¿Y si se equivoca con mis clientes de siempre?». Nadie supo responderle con datos: el conjunto de prueba es una foto del pasado. Este capítulo es la respuesta: cómo cambiar el modelo que decide sobre 150.000 clientes sin apostarlo todo de una vez.

## Por qué desplegar un modelo es distinto de desplegar código

> **Imagínalo así.** Cambiar el código de un sistema es como cambiar una pieza de un motor: si la pieza está mal, el motor hace ruido o no arranca, y te das cuenta enseguida. Cambiar un modelo es como cambiar al copiloto que lee el mapa. El auto sigue andando, suave y sin ruidos, pero quizá hacia otro lado, y lo descubres cuando ya recorriste muchos kilómetros.

**Desplegar** (*deploy*) es poner una versión nueva a funcionar donde la usan las personas y los sistemas. Las prácticas del código sirven también para un modelo, pero hay cuatro diferencias que obligan a ir más despacio.

- **Falla en silencio.** Un servicio con un modelo malo responde 200 en 40 ms, con una probabilidad bien formada y equivocada. Los tableros de errores y latencia quedan en verde.
- **La verdad llega tarde.** Saber si la v3 acertó con un cliente exige esperar a que su factura venza y pasen 30 días. Durante ese tiempo, el modelo ya decidió sobre miles.
- **El conjunto de prueba es el pasado.** El AUC mejor se midió con datos que ya ocurrieron. La billetera, un alza de tarifas o una campaña comercial cambian a los clientes de la semana que viene.
- **Las decisiones no se deshacen.** Si la v3 hace que un agente ofrezca un plan de pago a quien no lo necesitaba, volver a la v2 no recupera esa conversación.

*Diagrama: **Desplegar código frente a desplegar un modelo.** Cada fila es un aspecto, y las dos columnas comparan qué pasa con un cambio de código (izquierda, recuadro punteado) y con un cambio de modelo (derecha, con el color de la etapa de servir y desplegar). Lee las filas de arriba abajo: cambia algo que no se lee en una revisión, falla sin ruido, se nota semanas después y se prueba contra la versión actual. La nota de abajo resume las tres herramientas del capítulo.* ([ver el diagrama](https://aaramirez.github.io/mlops/06-desplegar-modelos.html#06-diagrama-1))

Por eso un modelo se despliega por etapas, y cada etapa responde una pregunta distinta. El **modo sombra** pregunta si la versión nueva funciona y se parece a la anterior sin dejarla decidir. El **canario** pregunta si se porta bien cuando decide para unos pocos. La **prueba A/B** pregunta si mejora el negocio, con un reparto al azar y una métrica fijada de antemano. Las tres se apoyan en dos piezas que ya tienes: el registro de modelos del [capítulo 2](https://aaramirez.github.io/mlops/02-versionar.html), que guarda cada versión, y la versión que el servicio del [capítulo 5](https://aaramirez.github.io/mlops/05-servir-modelos.html) devuelve en cada respuesta.

## Modo sombra (*shadow*): el modelo nuevo predice sin decidir

> **Imagínalo así.** Un médico residente acompaña al médico de planta en la ronda. Revisa a cada paciente, anota su diagnóstico y su tratamiento, pero quien decide es el de planta. Al final de la semana comparan las notas: dónde coincidieron, dónde no y quién tenía razón. Nadie arriesgó a un paciente para saber si el residente estaba listo.

En el **modo sombra** (*shadow mode*, también *shadow deployment*), la v3 recibe una copia de cada petición real y predice, pero su respuesta no llega a nadie: solo se guarda. Quien decide sigue siendo la v2. El servicio manda la petición a las dos versiones, devuelve al CRM la de la v2 y escribe las dos en el registro de predicciones.

*Diagrama: **Una predicción con la v3 en sombra.** Los participantes están arriba y el tiempo corre hacia abajo. ① El CRM pide el riesgo del cliente 20417; ② el servicio calcula el hash del cliente y decide su grupo (con la v3 en sombra, todos van a la v2); ③ la v2 recibe las variables validadas y responde 0,31; ④ en paralelo, la v3 recibe una copia, sin que el servicio la espere; ⑤ el CRM recibe 0,31 con la versión `mora-v2`; ⑥ la v3 responde 0,44, que va directo al registro; ⑦ el registro guarda las dos predicciones del mismo cliente. Las flechas continuas son el camino que decide; las punteadas, el camino en sombra.* ([ver el diagrama](https://aaramirez.github.io/mlops/06-desplegar-modelos.html#06-diagrama-2))

Tres detalles separan una sombra útil de una que hace daño:

1. **La sombra no espera.** La copia se manda en paralelo o por una cola, y el servicio responde sin esperar a la v3. Si la v3 se cae o tarda 2 segundos, el agente no lo nota.
2. **La sombra no actúa.** Si el modelo, además de predecir, dispara algo (un correo, una tarea en Cobranzas, un descuento), en sombra ese efecto se apaga. Un modelo en sombra que manda correos de verdad ya no está en sombra.
3. **La sombra cuesta.** Cada petición se calcula dos veces. Con un modelo de mora barato no importa; con un modelo grande en GPU, la sombra duplica la factura mientras dure, y por eso se le pone fecha de fin.

Con dos predicciones por cliente, el equipo compara lo que no necesita esperar la mora: la **distribución de los puntajes** (si la v3 marca de pronto el triple de clientes en riesgo alto, algo cambió), el **acuerdo** en la lista de los más riesgosos, los **casos de desacuerdo** (¿tienen sentido de negocio?) y la latencia y los errores con tráfico real.

Lo que la sombra no puede decir es qué habría pasado si la v3 hubiera decidido. Para eso hace falta que decida de verdad, aunque sea para pocos.

### Práctica (en la terminal): La v3 en sombra y en canario junto a la v2

Vas a entrenar una v2 con el mes 0 y una v3 con los meses 2 a 4, repartir los 20.000 clientes del mes 5 con un canario por hash y comparar las dos versiones en sombra. Trabaja en la carpeta `mora-30d` del capítulo 1, con el entorno activado: el programa importa `generar_datos.py` y no necesita nada más que scikit-learn y pandas. Guárdalo como `sombra_canario.py`:

```
"""La v3 en sombra y en canario junto a la v2, con los clientes sintéticos del curso."""
import hashlib, sys, time
import pandas as pd
from sklearn.compose import ColumnTransformer
from sklearn.ensemble import RandomForestClassifier
from sklearn.linear_model import LogisticRegression
from sklearn.metrics import roc_auc_score
from sklearn.pipeline import make_pipeline
from sklearn.preprocessing import OneHotEncoder, StandardScaler
from generar_datos import generar

CANARIO = float(sys.argv[1]) if len(sys.argv) > 1 else 5.0   # % de clientes que decide la v3
NUM = ["antiguedad_meses", "precio_plan", "dias_atraso_prom_6m", "facturas_tarde_12m",
       "reclamos_90d", "bajo_plan_3m", "pago_parcial_3m"]

def receta(algoritmo):
    columnas = ColumnTransformer([("num", StandardScaler(), NUM),
                                  ("cat", OneHotEncoder(handle_unknown="ignore"), ["metodo_pago"])])
    return make_pipeline(columnas, algoritmo)

# v2: la campeona, entrenada con el mes 0 (todavía no existía la billetera)
mes0 = generar(0, 20000, 42)
v2 = receta(LogisticRegression(max_iter=2000)).fit(mes0, mes0.mora_30d)
# v3: la retadora, entrenada con los meses 2 a 4 (ya aparece la billetera)
recientes = pd.concat([generar(m, 20000, 42) for m in (2, 3, 4)])
v3 = receta(RandomForestClassifier(n_estimators=200, min_samples_leaf=50, random_state=42)).fit(recientes, recientes.mora_30d)

def decide_v3(cliente_id, porcentaje):
    """Canario por hash: el mismo cliente cae siempre en el mismo grupo."""
    h = int(hashlib.sha256(f"canario-mora-v3:{cliente_id}".encode()).hexdigest(), 16)
    return (h % 10000) / 100 < porcentaje

hoy = generar(5, 20000, 42)                                  # los clientes del mes 5
t = time.perf_counter(); p2 = v2.predict_proba(hoy)[:, 1]; t2 = time.perf_counter() - t
t = time.perf_counter(); p3 = v3.predict_proba(hoy)[:, 1]; t3 = time.perf_counter() - t
grupo = ["v3" if decide_v3(c, CANARIO) else "v2" for c in hoy.cliente_id]
# Sombra: se guardan las DOS predicciones de cada cliente; solo la de su grupo decide
log = pd.DataFrame({"cliente_id": hoy.cliente_id, "grupo": grupo, "p_v2": p2, "p_v3": p3,
                    "metodo_pago": hoy.metodo_pago, "mora_30d": hoy.mora_30d})

lista2, lista3 = log.p_v2 >= 0.30, log.p_v3 >= 0.30          # el umbral de la lista
print(f"Canario pedido {CANARIO}%: decide la v3 en {100 * (log.grupo == 'v3').mean():.1f}% de los clientes")
print(f"El cliente 100245 cae en el mismo grupo dos veces: {decide_v3(100245, CANARIO) == decide_v3(100245, CANARIO)}")
print("--- Sombra: las dos versiones sobre los mismos 20.000 clientes ---")
print(f"Clientes en la lista         v2 {lista2.sum():>5}   v3 {lista3.sum():>5}")
print(f"Coinciden en la decisión     {100 * (lista2 == lista3).mean():.1f}% de los clientes")
bill = log.metodo_pago == "billetera"
print(f"Puntaje medio con billetera  v2 {log.p_v2[bill].mean():.3f}   v3 {log.p_v3[bill].mean():.3f}")
print(f"Tiempo para 20.000 clientes  v2 {1000 * t2:.0f} ms   v3 {1000 * t3:.0f} ms")
print("--- Lo que se sabrá dentro de 45 días (aquí ya lo sabemos: los datos son sintéticos) ---")
print(f"AUC                          v2 {roc_auc_score(log.mora_30d, log.p_v2):.3f}   v3 {roc_auc_score(log.mora_30d, log.p_v3):.3f}")
print(f"Mora real en la lista        v2 {log.mora_30d[lista2].mean():.1%}   v3 {log.mora_30d[lista3].mean():.1%}")
```

```
# Windows
python sombra_canario.py 5
python sombra_canario.py 25

# macOS y Linux
python3 sombra_canario.py 5
python3 sombra_canario.py 25
```

1. Compara el porcentaje pedido con el real en las dos corridas.
2. Mira cuántos clientes pone cada versión en la lista, cuánto coinciden y el puntaje de los clientes con billetera.
3. Compara el tiempo y, al final, el AUC de las dos.

**Qué observar:** el reparto por hash da un porcentaje cercano al pedido, no exacto, y el mismo cliente cae siempre en el mismo grupo. Las dos versiones coinciden en casi el 99 % de las decisiones; la v3 da más riesgo a los clientes con billetera, que la v2 nunca vio (su codificador los trata como si no tuvieran método de pago). El bosque de la v3 tarda bastante más que la regresión de la v2: un dato que la sombra entrega antes de que lo sufra un agente. Y la sorpresa: en el mes 5 la v3 no tiene mejor AUC que la v2, porque antes del mes 6 el mundo cambió poco. La sombra también sirve para eso: descubrir, sin arriesgar a ningún cliente, que la versión nueva no vale el cambio todavía.

## Canario: un poco de tráfico y vigilar

> **Imagínalo así.** Los mineros bajaban con un canario en una jaula. El pájaro es más sensible que las personas a los gases de la mina: si dejaba de cantar, todos salían. Un canario de software es lo mismo, al revés: una parte pequeña de los clientes recibe la versión nueva, y si algo sale mal, lo sufren pocos y todos los demás siguen a salvo.

En un **despliegue canario** (*canary release*), la v3 decide de verdad para un porcentaje pequeño de los clientes, por ejemplo el 5 %, mientras la v2 sigue con el resto. Si las señales se mantienen bien durante unos días, el porcentaje sube a 25 %, a 50 % y a 100 %. Si alguna se rompe, el tráfico vuelve a la v2. El canario genérico para cualquier servicio, con su reversión por errores, está en [DevOps](https://aaramirez.github.io/devops/temario.html); aquí importa lo que cambia cuando lo que se despliega es un modelo.

**El reparto es por cliente, no por petición.** Si cada petición se sorteara por separado, el mismo cliente vería un riesgo de 0,31 a las 10 y de 0,44 a las 11, según qué versión le tocó. Por eso el servicio calcula un **hash** (*hash*, resumen numérico) del identificador del cliente y una etiqueta del experimento, lo lleva a un número de 0 a 99,99 y manda a la v3 a quienes caen bajo el porcentaje. El mismo cliente cae siempre en el mismo grupo, y al subir de 5 % a 25 % los del 5 % siguen dentro. Como el hash se ve aleatorio, los grupos se parecen entre sí en todo lo demás.

**Las señales son técnicas y del modelo.** Las técnicas son las de siempre: errores, latencia p95, uso de las réplicas. Las del modelo son las que vigila la sombra, ahora con decisiones reales: la distribución de los puntajes, el porcentaje de clientes marcados en riesgo alto y una **señal temprana** de acierto. Como la mora a 30 días tarda, el equipo usa la **precisión temprana**: de los clientes que el modelo marcó, qué parte seguía sin pagar 7 días después del vencimiento. No es la métrica final, pero llega a tiempo para revertir.

**Las reglas se escriben antes.** Cuánto dura cada peldaño, qué señal hace subir y cuál hace volver se decide antes de empezar, no mirando el tablero. Por ejemplo: «se revierte si la precisión temprana de la v3 queda claramente por debajo de la de la v2, con al menos 30 clientes marcados».

> **Laboratorio interactivo: Un canario para la v3**
>
> Elige qué trae de verdad la v3 (en la vida real no lo sabes), el porcentaje de tráfico y avanza día por día. La línea gris es la precisión temprana de la v2; la azul, la de la v3 con su banda de incertidumbre. Empieza con 1 % y mira cuánto tarda en decir algo; repite con 25 %. Prueba la reversión automática con «v3 falla con clientes nuevos» y mira cuántas decisiones malas costó detectarlo.
>
> Se usa en la página: https://aaramirez.github.io/mlops/06-desplegar-modelos.html#06-lab-1

El laboratorio muestra el dilema del canario: con poco tráfico, pocos clientes sufren una versión mala, pero pasan semanas sin poder distinguir nada; con mucho, la respuesta llega en días, pero más clientes reciben decisiones de una versión que no conoces. La escalera es el compromiso: empezar chico para atrapar lo grave y subir para medir lo fino.

*Diagrama: **La escalera de despliegue de la v3.** De izquierda a derecha y de abajo arriba: la v3 sale del registro con el alias `candidata` (con el color de la etapa de entrenar), pasa la compuerta de la integración continua, entra en sombra (punteado: no decide) y sube por el canario al 5 %, 25 % y 50 % hasta el 100 %, donde se vuelve la campeona (con el color de servir y desplegar). Arriba, lo que pide cada peldaño para subir. Abajo, la v2 sigue encendida y lista; las flechas de reversión vuelven a ella desde cualquier peldaño con un cambio de configuración.* ([ver el diagrama](https://aaramirez.github.io/mlops/06-desplegar-modelos.html#06-diagrama-3))

## Pruebas A/B y bandidos multibrazo

> **Imagínalo así.** Para saber si un fertilizante nuevo funciona, un agricultor no lo echa en la mitad del campo que da al sol y compara con la mitad de la sombra: la diferencia sería el sol, no el fertilizante. Sortea las parcelas, pone el fertilizante en la mitad sorteada y espera la cosecha. Y antes de sembrar, calcula cuántas parcelas necesita para que una diferencia pequeña no se confunda con la suerte.

El canario dice si la v3 es segura. No dice cuánto mejora el negocio, porque se apura a subir y sus grupos cambian de tamaño cada pocos días. Para medir el efecto se usa una **prueba A/B** (*A/B test*, también *experimento controlado aleatorio*): los clientes se reparten al azar, por el mismo hash, entre la v2 (grupo A, el de control) y la v3 (grupo B) durante un tiempo fijo, y al final se compara una **métrica decidida de antemano**. Para el modelo de mora, la métrica de negocio es la tasa de mora a 30 días de cada grupo: la v3 solo vale la pena si hace que se ofrezcan planes de pago a quienes de verdad los necesitan y la mora baja.

La pregunta que todos hacen tarde es: ¿cuántos clientes hacen falta? Depende de cuatro números:

- la **tasa base**: con la v2, la mora a 30 días es del 8 %;
- el **efecto mínimo detectable** (*minimum detectable effect*): la mejora más pequeña que te importa ver, por ejemplo bajar a 7 %;
- el **nivel de significancia** (*significance level*), la probabilidad que aceptas de declarar una mejora que no existe; casi siempre 5 %;
- la **potencia** (*power*), la probabilidad de ver la mejora si de verdad existe; casi siempre 80 %.

Con esos números, la fórmula clásica para comparar dos proporciones da unos 10.900 clientes por grupo. A 5.000 clientes por día, el reparto se completa en 5 días, y después hay que esperar 30 días más a que se sepa la mora. Como el número crece con el cuadrado de la diferencia, ver una mejora de solo 0,2 puntos exigiría unos 285.000 clientes por grupo: casi cuatro meses. La teoría de las pruebas de hipótesis detrás de la fórmula está en [Inferencia estadística](https://aaramirez.github.io/mate-inferencia/temario.html).

> **Laboratorio interactivo: Una prueba A/B: cuántos clientes hacen falta**
>
> Mueve la tasa base, la mejora que quieres ver y los clientes que entran por día, y mira cuántos clientes y días exige la prueba. Después simula 20 experimentos en los que la v3 sí mejora justo esa cantidad: con los clientes calculados, unos 16 de 20 la detectan; con la mitad, la mayoría «no encuentra diferencia» aunque la diferencia existe.
>
> Se usa en la página: https://aaramirez.github.io/mlops/06-desplegar-modelos.html#06-lab-2

### Práctica (en la terminal): Calcula el tamaño de la prueba A/B

Con la biblioteca estándar de Python vas a calcular cuántos clientes por grupo exige cada mejora. No hace falta instalar nada. Guarda este programa como `tamano_ab.py`:

```
from statistics import NormalDist
import sys

def clientes_por_grupo(p1, p2, alfa=0.05, potencia=0.80):
    z_a = NormalDist().inv_cdf(1 - alfa / 2)     # 1,96 para alfa = 5 %
    z_b = NormalDist().inv_cdf(potencia)         # 0,84 para potencia = 80 %
    pm = (p1 + p2) / 2
    n = (z_a * (2 * pm * (1 - pm)) ** 0.5 + z_b * (p1 * (1 - p1) + p2 * (1 - p2)) ** 0.5) ** 2 / (p1 - p2) ** 2
    return int(n) + 1

base = float(sys.argv[1]) if len(sys.argv) > 1 else 0.08    # mora a 30 días con la v2
por_dia = 5000                                                # clientes que entran por día
for mejora in (0.03, 0.02, 0.01, 0.005, 0.002):
    n = clientes_por_grupo(base, base - mejora)
    dias = -(-2 * n // por_dia)
    print(f"bajar la mora {mejora * 100:.1f} puntos: {n:>9,} por grupo, {dias:>4} días + 30 de espera")
```

```
# Windows
python tamano_ab.py
python tamano_ab.py 0.15

# macOS y Linux
python3 tamano_ab.py
python3 tamano_ab.py 0.15
```

1. Compara el número para 1 punto con el del laboratorio.
2. Mira cómo crece el número cuando la mejora se reduce a la mitad.
3. Repite con una tasa base de 15 %.

**Qué observar:** para 1 punto salen unos 10.890 clientes por grupo, casi lo mismo que el laboratorio (la diferencia es el redondeo de los valores z). Cuando la mejora se reduce a la mitad, el número se multiplica por cuatro: va con el cuadrado de la diferencia. Con una tasa base más alta hacen falta más clientes para la misma mejora en puntos, porque la variación de una proporción crece hacia el 50 %. Los 30 días de espera no cambian: en un modelo de mora, la etiqueta manda el calendario.

Dos errores arruinan más pruebas A/B que la falta de clientes: **mirar todos los días y parar cuando se ve bien** (*peeking*), porque con suficientes miradas el azar siempre ofrece un día favorable, y **cambiar de métrica al final**, porque entonces el experimento se vuelve una búsqueda de algo que mostrar.

Cuando hay muchas variantes y poco que perder, existe una alternativa: los **bandidos multibrazo** (*multi-armed bandits*). El nombre viene de las máquinas tragamonedas, «bandidos de un brazo»: frente a varias máquinas, ¿cuánto juegas en cada una para aprender cuál paga más sin perder demasiado mientras aprendes? Un bandido le da más tráfico a la variante que va ganando, con algoritmos como **épsilon codicioso** (*epsilon-greedy*) o el **muestreo de Thompson** (*Thompson sampling*). Pierde menos mientras experimenta, pero mide peor el efecto y necesita que la recompensa llegue rápido: sirve para elegir el texto de un recordatorio de pago, no para un modelo cuya recompensa tarda 30 días.

El diseño de pruebas A/B para un asistente con modelos de lenguaje, donde la métrica es una respuesta corregida o un caso resuelto, está en [Evaluar una aplicación con IA](https://aaramirez.github.io/aplicaciones-con-ia/16-evaluar.html); la versión para un chatbot de cara al cliente, en [Pruebas, versiones de flujos y gobierno de cambios](https://aaramirez.github.io/chatbots-empresariales/15-pruebas-versiones-y-gobierno.html).

## Volver a la versión anterior

> **Imagínalo así.** Un trapecista nuevo practica con red. No porque vaya a caerse, sino porque la red le permite intentar el salto. Y la red no se arma cuando ya está cayendo: se tiende antes de subir.

**Revertir** (*rollback*) es volver a la versión anterior. Con un modelo bien desplegado, revertir es un cambio de configuración que tarda segundos, no un reentrenamiento ni un despliegue nuevo. Eso exige preparar cuatro cosas antes de subir el primer porcentaje:

1. **La anterior sigue viva.** La v2 sigue cargada en sus réplicas durante todo el despliegue de la v3, y unas semanas más. Si hay que construirla de nuevo, ya no es una reversión: es otro despliegue.
2. **El servicio apunta a un alias, no a un número.** Como en el [capítulo 2](https://aaramirez.github.io/mlops/02-versionar.html), el servicio carga `models:/mora-30d@campeon`. Durante el despliegue, la v3 lleva el alias `retador` y `campeon` sigue en la v2; al llegar al 100 %, `campeon` pasa a la v3 y una etiqueta de la versión anota a cuál se vuelve. Revertir es mover el alias de vuelta, como ya practicaste en ese capítulo.
3. **Las variables siguen siendo compatibles.** Si la v3 necesita una categoría o una variable nueva y para eso cambia el esquema de la petición, la v2 tiene que seguir funcionando con el esquema nuevo. Un cambio de variables que rompe a la versión anterior quita la red.
4. **La regla de reversión está escrita y automatizada.** «Si la precisión temprana cae, se revierte» es una intención; un monitor que mueve el tráfico a la v2 sin esperar a que alguien lea un correo es una red.

Revertir no deshace lo hecho. Por eso el registro de predicciones guarda la versión de cada decisión: después de una reversión, el equipo sabe qué clientes decidió la v3 y puede revisarlos con Cobranzas.

## CI/CD para modelos

La **integración continua y entrega continua** (*continuous integration / continuous delivery*, CI/CD) automatiza el camino de un cambio desde el repositorio hasta producción. Sus fundamentos, los ambientes y las herramientas están en [DevOps](https://aaramirez.github.io/devops/temario.html). En un sistema de aprendizaje automático, el camino tiene más disparadores y más compuertas, porque además del código cambian los datos y el modelo.

- **La CI prueba más que código.** Con cada cambio corren las pruebas unitarias y, además, las pruebas de datos y del modelo del [capítulo 3](https://aaramirez.github.io/mlops/03-entrenamiento-reproducible.html): el esquema de las variables, las pruebas direccionales y una **compuerta de calidad** (*quality gate*) que compara la candidata con la campeona sobre el mismo conjunto de evaluación. Si la v3 no supera a la v2, no se registra como candidata.
- **El artefacto que se promueve es el del registro.** El pipeline no vuelve a entrenar en cada ambiente: la misma versión del registro, con su linaje, pasa de pruebas a sombra, a canario y a producción. Entrenar dos veces es tener dos modelos.
- **La CD es la escalera.** La entrega continua de un modelo no termina en «desplegado»: termina cuando el alias `campeon` apunta a la versión nueva después de pasar la sombra y el canario, con cada peldaño automatizado y sus reglas de reversión.
- **Aparece un disparador nuevo.** Además del cambio de código, un modelo puede necesitar entrenarse otra vez porque cambiaron los datos. A eso se le llama **entrenamiento continuo** (*continuous training*, CT), y cuándo dispararlo es el tema del [capítulo 8](https://aaramirez.github.io/mlops/08-reentrenamiento.html).

En los niveles de madurez del [capítulo 1](https://aaramirez.github.io/mlops/01-por-que-falla.html), este es el último salto: también el camino a producción es un pipeline.

> **Un caso real.** **El modelo mejor que nadie vio fallar.** Un equipo de una empresa de servicios cambió de golpe su modelo de riesgo de pago por una versión con mejor AUC en la prueba. La versión nueva usaba una variable de método de pago que en producción llegaba con otro nombre; el servicio la recibía vacía, la completaba con un valor por defecto y respondía sin errores. Durante tres semanas, la lista de cobranza dejó fuera a casi todos los que pagaban con tarjeta, y nadie lo notó hasta que subió la mora del mes. Una semana en sombra habría mostrado el primer día una distribución de puntajes que no se parecía a nada conocido.

> **En la práctica.** **La v3 llega a campeona.** La v3 pasó la compuerta de la CI con un AUC de 0,80 frente a 0,79 de la v2 en el mismo conjunto. Estuvo diez días en sombra: la distribución de puntajes subió un poco, como se esperaba por la billetera, el acuerdo en la lista de los más riesgosos fue del 93 % y la latencia p95 pasó de 40 a 55 ms, dentro del límite. Después subió al 5 % del tráfico del CRM y de la lista mensual por tres días, al 25 % por una semana y al 50 % por otra. Una prueba A/B de seis semanas con los clientes de la lista confirmó una baja de la mora de 8,1 % a 7,4 %. El alias `campeon` apunta hoy a la v3, y una etiqueta del registro anota que la v2 es la versión a la que se vuelve; la v2 sigue cargada como respaldo hasta su retiro, en el capítulo 8.

## La idea clave

*Shadow* y canario para modelos. Un modelo falla en silencio, su verdad llega tarde y sus decisiones no se deshacen, así que se despliega por etapas: en sombra, predice sin decidir y se compara con la versión actual sobre los mismos clientes; en canario, decide para pocos, repartidos por un hash del cliente, con señales técnicas, del modelo y tempranas, y con reglas escritas antes; en una prueba A/B, con un tamaño calculado y una métrica fijada, mide el efecto en el negocio. Y en todo momento la versión anterior sigue viva y un alias permite volver a ella en segundos.

## Pruébate

### Pruébate

- **Nombra dos razones por las que un modelo malo puede pasar los tableros de errores y latencia sin que nadie lo note.**
  Respuesta: Porque responde 200 rápido con una probabilidad bien formada pero equivocada (falla en silencio), y porque la etiqueta real, la mora, llega 30 días después del vencimiento.
- **¿Qué puede medir el modo sombra y qué no?**
  Respuesta: Puede medir la distribución de los puntajes, el acuerdo con la versión actual, los casos de desacuerdo, la latencia y los errores con tráfico real. No puede medir el efecto de las decisiones de la versión nueva, porque esas decisiones nunca se toman.
- **¿Por qué el canario reparte por un hash del cliente y no sorteando cada petición?**
  Respuesta: Para que el mismo cliente reciba siempre la misma versión (no vea dos riesgos distintos en el día), para que al subir el porcentaje los clientes ya incluidos sigan dentro y para que los grupos se parezcan entre sí.
- **La prueba A/B de la v3 necesitaba 10.900 clientes por grupo, pero se paró con la mitad y «no encontró diferencia». ¿Qué se puede concluir?**
  Respuesta: Casi nada: con la mitad de los clientes, la potencia es baja y la mayoría de los experimentos no detecta una mejora que sí existe. «No hay diferencia significativa» no prueba que no haya diferencia.
- **¿Qué cuatro cosas hay que preparar para que revertir tome segundos?**
  Respuesta: Que la versión anterior siga cargada, que el servicio cargue un alias (`mora-30d@campeon`) y no un número de versión, que las variables y el esquema sigan siendo compatibles con la versión anterior, y que la regla de reversión esté escrita y automatizada.
- **¿Cuándo conviene un bandido multibrazo en lugar de una prueba A/B?**
  Respuesta: Cuando hay varias variantes, la recompensa se conoce rápido y importa más perder poco mientras se aprende que medir con precisión el efecto; por ejemplo, el texto de un recordatorio de pago. No para un modelo cuya etiqueta tarda 30 días.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la prueba secuencial (*sequential testing*) y cómo permite mirar los resultados de un experimento cada día sin inflar los falsos positivos?
   Pista: busca «always valid p-values» o «sequential probability ratio test».
2. ¿Qué es la evaluación fuera de política (*off-policy evaluation*) y cómo intenta estimar qué habría pasado si otro modelo hubiera decidido?
   Pista: busca «counterfactual evaluation inverse propensity scoring».
3. ¿Qué es un grupo de control permanente (*holdout*) y por qué algunas empresas dejan a una parte de los clientes sin ningún modelo durante meses?
4. ¿Cómo hacen un canario las mallas de servicios (*service mesh*) como Istio, que reparten el tráfico por porcentaje sin tocar el código del servicio?
   Pista: busca «Istio traffic shifting» o «weighted routing».
5. ¿Qué es el efecto novedad en una prueba A/B y por qué los primeros días de un experimento pueden engañar?

## Para saber más

### Para saber más

- [Rules of Machine Learning, de Google](https://developers.google.com/machine-learning/guides/rules-of-ml) · las reglas sobre lanzar, medir y cambiar modelos, en inglés
- [Registro de modelos de MLflow: alias y versiones](https://mlflow.org/docs/latest/ml/model-registry/) · documentación, en inglés
- [Trustworthy Online Controlled Experiments, de Kohavi, Tang y Xu](https://experimentguide.com/) · el libro de referencia sobre pruebas A/B, en inglés

---

# Monitoreo: deriva de datos y de concepto

*La v3 llegó a campeona y su servicio responde en 55 ms sin un solo error. Mientras tanto, los clientes empiezan a pagar con una billetera móvil, el historial deja de anunciar la mora como antes y la empresa sube las tarifas. Este capítulo vigila lo que un tablero de servidores no ve: las entradas, las predicciones y el acierto del modelo, con el PSI y Kolmogorov-Smirnov, señales tempranas para cuando la mora tarda y alertas que el equipo no aprende a ignorar.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mlops/07-monitoreo.html.

Cuando la v3 llegó a campeona, el tablero del servicio de mora era perfecto: dos réplicas sanas, latencia p95 de 55 ms, cero errores. Seis meses después seguía igual de perfecto. Lo que el tablero no mostraba era que la lista de gestión preventiva acertaba cada vez menos: llamaba a clientes que pagaban y dejaba fuera a otros que caían en mora. Cuando llegó la mora del mes 7, el AUC de la v3, que era 0,80 al desplegarse, había bajado a 0,74, por debajo del mínimo de 0,75 de la ficha.

Nada se rompió. Los clientes cambiaron. Desde el mes 4, cada vez más pagan con la billetera móvil; en el mes 6, el historial de atrasos dejó de anunciar la mora como antes, y desde el mes 7 la empresa subió las tarifas un 15 %. El modelo seguía aplicando lo que aprendió de un mundo que ya no existía. Este capítulo arma el sistema que habría avisado a tiempo. Son las mismas tres derivas que traen los datos sintéticos de `generar_datos.py` desde el [capítulo 1](https://aaramirez.github.io/mlops/01-por-que-falla.html).

## Monitorear el servicio frente a monitorear el modelo

> **Imagínalo así.** Un piloto mira dos clases de instrumentos. Unos dicen si el avión funciona: motores, combustible, presión. Otros dicen si va hacia donde debe: rumbo, altitud, posición. Un avión puede tener los motores perfectos y volar hacia la montaña. Monitorear el servidor es mirar los motores; monitorear el modelo es mirar el rumbo.

**Monitorear** (*monitoring*) es medir de forma continua un sistema en producción y avisar cuando algo se sale de lo esperado. Para cualquier servicio se miden la infraestructura y el servicio: memoria, CPU, latencia, errores, peticiones por segundo. Cómo se instrumentan esas métricas, los registros y las trazas está en [DevOps](https://aaramirez.github.io/devops/temario.html). Un modelo necesita eso y cuatro capas más, porque puede fallar sin que ninguna de las dos primeras se mueva.

*Diagrama: **Las seis capas que se vigilan en un modelo.** Se leen de abajo arriba, de lo más técnico a lo más cercano al negocio. Las dos de abajo, en recuadro neutro, son las de cualquier servicio. Las cuatro de arriba, con el color de la etapa de monitorear, son propias del modelo: qué datos recibe, qué responde, si acierta y si mueve el negocio. A la derecha, cuándo llega la señal de cada capa: la de abajo en segundos, la de desempeño entre 30 y 60 días después, cuando se conoce la mora.* ([ver el diagrama](https://aaramirez.github.io/mlops/07-monitoreo.html#07-diagrama-1))

La flecha de la derecha es el problema central del capítulo. Las capas que más importan son las que más tardan. Por eso el monitoreo del modelo se apoya en las capas intermedias, los datos de entrada y las predicciones, que se pueden medir el mismo día, y las usa como aviso adelantado de lo que el desempeño confirmará semanas después. Para eso hace falta lo que el servicio del [capítulo 5](https://aaramirez.github.io/mlops/05-servir-modelos.html) ya guarda: cada predicción con sus variables, su probabilidad y su versión.

## Deriva de datos: las entradas cambian

> **Imagínalo así.** Una tienda de ropa calcula cuántas tallas de cada número pedir según lo que vendió el año pasado. Si abre una sucursal cerca de una universidad, de pronto llegan muchos más clientes jóvenes. Las reglas para elegir talla siguen siendo buenas; lo que cambió es quién entra por la puerta, y el pedido calculado con los clientes viejos ya no sirve.

La **deriva de datos** (*data drift*, también *covariate shift*, cambio de covariables) es un cambio en la distribución de las entradas del modelo: los clientes que llegan ya no se parecen a los del entrenamiento. En la notación de probabilidad, cambia P(x), la distribución de las variables. En el modelo de mora pasó de tres maneras:

- **Un valor nuevo que crece.** La billetera móvil no existía en el mes 0. Desde el mes 4 crece cada mes, hasta ser uno de cada cuatro pagos.
- **Un corrimiento.** Con el alza del mes 7, todos los precios de los planes subieron un 15 %. El plan de US$ 60 pasó a US$ 69, un valor que el modelo nunca vio.
- **Un error que parece deriva.** Una semana, la exportación de facturación mandó los días de atraso en cero para todos. La distribución cambió de golpe, pero no porque cambiaran los clientes: se rompió un sistema de origen.

El tercer caso enseña algo: la deriva y la calidad de datos se vigilan juntas. Primero se valida el esquema, los nulos y los rangos, como en el pipeline del [capítulo 3](https://aaramirez.github.io/mlops/03-entrenamiento-reproducible.html); lo que pasa esa validación se compara con la distribución de referencia. Un cambio brusco en una sola variable, de un día para otro, casi siempre es un error de datos; un cambio gradual en varias variables relacionadas, casi siempre es el mundo.

La deriva de datos no siempre daña al modelo. Si los clientes nuevos caen en zonas donde el modelo ya aprendía bien, la métrica no se mueve. Por eso una alerta de deriva es una pregunta («¿esto le importa al modelo?»), no un veredicto.

## Deriva de concepto: cambia la relación entre las entradas y el resultado

> **Imagínalo así.** Durante años, en tu ciudad, las nubes negras por la tarde anunciaban lluvia. Aprendiste la regla y siempre salías con paraguas. Un año cambia el clima y las nubes negras pasan sin dejar caer una gota, mientras la lluvia llega con el cielo gris claro. Ves las mismas nubes de siempre; lo que cambió es lo que anuncian.

La **deriva de concepto** (*concept drift*) es un cambio en la relación entre las entradas y el resultado: con el mismo historial, la probabilidad de mora ya no es la misma. Cambia P(mora | x), aunque P(x) no se mueva. En los datos del curso pasa en el mes 6: el historial de atrasos pesa mucho menos y el precio del plan pesa más, así que clientes con buen historial empiezan a caer en mora. Un cliente con 2 días de atraso promedio, que antes tenía un 5 % de probabilidad de mora, ahora tiene un 9 %. El modelo ve al mismo cliente y le asigna el riesgo de antes. Ninguna entrada cambió: solo cambió lo que anuncian.

*Diagrama: **Deriva de datos frente a deriva de concepto.** En el panel izquierdo, la distribución de los días de atraso se corre hacia la derecha (de la zona gris «antes» a la línea «ahora»), pero la curva punteada que relaciona los días de atraso con la probabilidad de mora no cambia. En el panel derecho, los clientes son los mismos, pero la curva cambia en el mes 6: con el mismo historial, más mora. Abajo, las cuatro formas en que suele llegar una deriva: brusca, gradual, estacional y recurrente.* ([ver el diagrama](https://aaramirez.github.io/mlops/07-monitoreo.html#07-diagrama-2))

Las dos derivas se detectan de forma muy distinta. La de datos se ve con las entradas, el mismo día. La de concepto solo se ve cuando llega la etiqueta, porque hace falta saber qué pasó para notar que la relación cambió. Hay un caso intermedio útil: la **deriva de las predicciones** (*prediction drift*), un cambio en la distribución de las probabilidades que da el modelo. Se ve el mismo día, como la de datos, y resume en una sola variable el efecto de todas las entradas.

## Medir la deriva: PSI, Kolmogorov-Smirnov y distancias entre distribuciones

Para decir que una distribución «cambió» hace falta un número. Se compara una **ventana de referencia** (*reference window*), normalmente los datos con que se entrenó el modelo, con una **ventana actual** (*current window*), por ejemplo las facturas de la última semana. Hay varias medidas; tres son las más usadas.

El **índice de estabilidad poblacional** (*Population Stability Index*, PSI) nació en la banca para vigilar modelos de riesgo crediticio. Se parten los valores de la referencia en 10 tramos con la misma cantidad de clientes (deciles), se cuenta qué parte de la ventana actual cae en cada tramo y se suma, tramo por tramo, (actual − referencia) × ln(actual ÷ referencia). Si nada cambió, cada tramo tiene cerca del 10 % y el PSI queda cerca de cero. La regla práctica, heredada de la banca: menos de 0,1 es estable; entre 0,1 y 0,25, un cambio moderado que se vigila; más de 0,25, un cambio importante. Son convenciones, no leyes: cada equipo las ajusta con su historia.

La **prueba de Kolmogorov-Smirnov** (KS) compara las dos **distribuciones acumuladas** (*cumulative distribution functions*): para cada monto, qué parte de las facturas está por debajo. Su estadístico D es la mayor distancia vertical entre las dos curvas, y la prueba da un **valor p** (*p-value*): qué tan raro sería ver esa distancia si las dos muestras vinieran de la misma distribución. Tiene una trampa que el laboratorio muestra: con decenas de miles de facturas, cualquier diferencia minúscula da un valor p diminuto. El valor p dice si hay diferencia, no si importa.

Para variables categóricas, como el método de pago, se usan la **prueba ji cuadrado** (*chi-squared test*) o el mismo PSI con las categorías como tramos. Y hay distancias sin prueba de hipótesis, como la **distancia de Jensen-Shannon** o la **distancia de Wasserstein**, que miden cuánto se separaron las distribuciones en una escala fija. La teoría de las pruebas y las distribuciones está en [Inferencia estadística](https://aaramirez.github.io/mate-inferencia/temario.html).

> **Laboratorio interactivo: El detector de deriva**
>
> Mueve el monto de todas las facturas, su dispersión y la parte de clientes nuevos del plan de US$ 45, y mira cómo responden el PSI y KS. Después, sin mover nada más, sube el desplazamiento a +2 % y cambia el tamaño de la muestra de 2.000 a 50.000 facturas: mira qué medida da la alarma y cuál no.
>
> Se usa en la página: https://aaramirez.github.io/mlops/07-monitoreo.html#07-lab-1

### Práctica (en la terminal): Calcula el PSI y Kolmogorov-Smirnov sobre los meses del curso

Vas a comparar el mes 0, con el que se entrenó el modelo, con los meses 3, 6, 9 y 12, y a ver qué medida detecta cada una de las tres derivas. Trabaja en la carpeta `mora-30d`, con el entorno activado; agrega SciPy:

```
pip install scipy
```

Guarda este programa como `deriva.py` (importa `generar_datos.py`, así que no hace falta generar los archivos antes):

```
"""PSI y Kolmogorov-Smirnov del mes 0 (referencia) contra los meses de producción."""
import numpy as np
import pandas as pd
from scipy.stats import ks_2samp
from generar_datos import generar

def psi_numerica(ref, act, tramos=10):
    cortes = np.unique(np.quantile(ref, np.linspace(0, 1, tramos + 1)[1:-1]))
    e = np.bincount(np.searchsorted(cortes, ref, side="right"), minlength=len(cortes) + 1) / len(ref)
    a = np.bincount(np.searchsorted(cortes, act, side="right"), minlength=len(cortes) + 1) / len(act)
    return psi(e, a)

def psi_categorica(ref, act):
    cats = sorted(set(ref) | set(act))
    e = ref.value_counts(normalize=True).reindex(cats, fill_value=0).to_numpy()
    a = act.value_counts(normalize=True).reindex(cats, fill_value=0).to_numpy()
    return psi(e, a)

def psi(e, a):
    e, a = np.clip(e, 1e-4, None), np.clip(a, 1e-4, None)
    return float(np.sum((a - e) * np.log(a / e)))

ref = generar(0, 20000, 42)
filas = []
for mes in (3, 6, 9, 12):
    act = generar(mes, 20000, 42)
    ks = ks_2samp(ref.dias_atraso_prom_6m, act.dias_atraso_prom_6m)
    filas.append({"mes": mes,
                  "PSI metodo_pago": psi_categorica(ref.metodo_pago, act.metodo_pago),
                  "KS D precio_plan": ks_2samp(ref.precio_plan, act.precio_plan).statistic,
                  "PSI dias_atraso": psi_numerica(ref.dias_atraso_prom_6m, act.dias_atraso_prom_6m),
                  "KS p dias_atraso": ks.pvalue, "mora real": act.mora_30d.mean()})
print(pd.DataFrame(filas).round(4).to_string(index=False))

print("\nEl mismo cambio pequeño (días de atraso un 3 % más altos), con muestras de distinto tamaño:")
for n in (500, 2000, 20000):
    act = ref.dias_atraso_prom_6m.sample(n, random_state=1).to_numpy() * 1.03
    print(f"  n = {n:>6}:  PSI {psi_numerica(ref.dias_atraso_prom_6m, act):.3f}   "
          f"KS p {ks_2samp(ref.dias_atraso_prom_6m, act).pvalue:.2g}")
```

```
# Windows
python deriva.py

# macOS y Linux
python3 deriva.py
```

1. Busca en qué mes salta el PSI del método de pago y en cuál el KS del precio del plan.
2. Mira el PSI de los días de atraso y la mora real del mes 9 frente al mes 3.
3. En la segunda tabla, compara el PSI y el valor p de KS para el mismo cambio con 500 y con 20.000 clientes.

**Qué observar:** la billetera dispara el PSI del método de pago desde el mes 6 (una categoría que no existía da un PSI enorme, y su valor exacto depende del número chico que reemplaza al cero), y el alza del mes 7 aparece en el KS del precio desde el mes 9. Los días de atraso no se mueven nunca, y aun así la mora real pasa de 7,6 % a más de 10 %: esa es la deriva de concepto, invisible en las entradas. En la segunda tabla, con 20.000 clientes KS da un valor p diminuto por un cambio de 3 % mientras el PSI dice «estable»: el valor p dice si hay diferencia, no si importa.

Herramientas de código abierto como Evidently o NannyML calculan estas medidas para todas las variables, arman informes y guardan la historia. Antes de adoptar una, conviene escribir la propia en veinte líneas, como en la práctica, para saber qué está midiendo.

## Cuando la etiqueta llega tarde: métricas aproximadas

> **Imagínalo así.** Un agricultor no sabe cuánto va a cosechar hasta el final de la temporada, pero no espera de brazos cruzados. Mira la humedad del suelo, la altura de las plantas, cuántas flores salieron. Ninguna de esas señales es la cosecha, pero todas la anuncian, y le dan tiempo para regar o fertilizar mientras todavía sirve.

En el modelo de mora, la **etiqueta** (*label*), el dato de si el cliente cayó o no en mora, llega mucho después de la predicción. A eso se le llama **retraso de la etiqueta** (*label delay*). Durante ese tiempo, el desempeño real es desconocido, y el equipo vigila **métricas aproximadas** (*proxy metrics*).

*Diagrama: **De la predicción a la verdad.** La línea de tiempo sigue una predicción del modelo de mora: el día 0 se emite la factura y el modelo predice; el día 15 vence; el día 22, con 7 días de atraso, llega la señal temprana; el día 45, con 30 días de atraso, se sabe si es mora; el día 60, la etiqueta está madura para entrenar. Las tres barras de abajo dicen qué se puede vigilar en cada tramo: entradas y predicciones desde el día 0, señales tempranas desde el día 22 y desempeño real desde el día 45.* ([ver el diagrama](https://aaramirez.github.io/mlops/07-monitoreo.html#07-diagrama-3))

Las métricas aproximadas del modelo de mora son cuatro, de la más rápida a la más fiel:

1. **La deriva de las entradas y de las predicciones**, desde el día 0. No dice si el modelo acierta, pero avisa que el mundo que ve ya no es el del entrenamiento.
2. **El porcentaje de clientes marcados**: si la lista de los clientes en riesgo alto pasa de 10 % a 16 % sin que haya cambiado el umbral, algo cambió en las entradas o en el mundo.
3. **La precisión temprana**, desde el día 22: de los clientes marcados, cuántos seguían sin pagar 7 días después del vencimiento. Es la misma señal que usó el canario del [capítulo 6](https://aaramirez.github.io/mlops/06-desplegar-modelos.html).
4. **El desempeño estimado**: hay métodos que estiman el AUC sin etiquetas a partir de la confianza del propio modelo, siempre que esté bien calibrado. Sirven como pista, nunca como prueba.

El desempeño real se calcula después, cuando la etiqueta llega, y se guarda por **cohorte** (*cohort*): las facturas del mes 3 con la mora del mes 3. Así se ve la curva verdadera del modelo, con su retraso, y se compara con lo que anunciaban las métricas aproximadas.

## Alertas que sirven y alertas que cansan

> **Imagínalo así.** La alarma de un auto que suena cada vez que pasa un camión termina ignorada por todo el barrio, incluido el dueño. La noche que de verdad entran a robarlo, nadie se asoma. Una alarma no vale por lo sensible que es, sino por lo que la gente hace cuando suena.

Una **alerta** (*alert*) convierte una medida en un aviso a una persona. Diseñarla mal tiene dos costos: si es muy sensible, produce **falsas alarmas** (*false positives*) que entrenan al equipo a ignorarla; si es muy tolerante, deja escapar derivas reales hasta que el negocio las nota. Al cansancio de recibir avisos que no importan se le llama **fatiga de alertas** (*alert fatigue*).

Con muchas variables, el problema crece solo. Si se vigilan 30 variables cada semana con un umbral que da una falsa alarma el 2 % de las veces, el equipo recibe unas 30 falsas alarmas al año sin que pase nada. Se agregan además los cambios inocuos: diciembre cambia los montos y los métodos de pago todos los años, y el modelo lo aprendió.

> **Laboratorio interactivo: Ajusta el umbral de alerta**
>
> Un año del modelo de mora con 30 variables y tres derivas reales: el alza de tarifas, un error en un sistema de origen y la billetera móvil. Mueve el umbral del PSI y el número de variables vigiladas, y elige si la alerta suena la primera semana o con dos semanas seguidas. Cuenta las falsas alarmas y las derivas que se escapan, y busca una combinación que detecte las tres con pocas falsas.
>
> Se usa en la página: https://aaramirez.github.io/mlops/07-monitoreo.html#07-lab-2

Cinco prácticas separan una alerta que sirve de una que cansa:

- **Vigilar primero lo que importa.** Las variables más importantes para el modelo, las predicciones y la precisión temprana. Las demás, en un informe semanal sin aviso.
- **Exigir persistencia.** Dos ventanas seguidas sobre el umbral eliminan los picos de una semana, a cambio de una semana más de retraso.
- **Conocer la estación.** Comparar diciembre con el diciembre anterior, o marcar las fechas conocidas, evita alarmas que se repiten cada año.
- **Graduar la gravedad.** Un PSI moderado va a un informe; un PSI alto en una variable clave, o un salto brusco que huele a error de datos, despierta a alguien.
- **Cada alerta con dueño y receta.** Quién la recibe, qué revisa primero (¿error de datos o cambio real?), cuándo se escala y qué decisión puede tomar: esperar, ajustar el umbral de la lista o reentrenar. Esa receta se llama **guía de actuación** (*runbook*).

La revisión de las alertas también se mide: cuántas hubo, cuántas llevaron a una acción y cuántas derivas se encontraron tarde. Una alerta que nunca lleva a nada se ajusta o se borra. Vigilar una aplicación con modelos de lenguaje, con sus trazas y sus señales de calidad, es otro problema y está en [Observabilidad y KPIs](https://aaramirez.github.io/aplicaciones-con-ia/17-observabilidad.html).

> **Un caso real.** **Los modelos que la pandemia dejó sin mundo.** En 2020, muchos modelos de riesgo de crédito, de demanda y de fraude en todo el mundo se degradaron en semanas: los patrones de compra, de pago y de movilidad cambiaron de golpe. Los equipos que vigilaban la deriva de las entradas vieron los PSI dispararse en marzo, mucho antes de que llegaran las etiquetas, y pudieron poner reglas de respaldo, ajustar umbrales y revisar a mano las decisiones dudosas mientras juntaban datos nuevos. Los que solo miraban el AUC mensual se enteraron cuando la mora o las pérdidas ya estaban en los estados financieros. La lección se repite a menor escala con cada alza de precios, cada producto nuevo y cada cambio de un sistema de origen.

> **En la práctica.** **El monitor de la v3.** Cada mañana, una tarea lee las predicciones del día anterior y calcula el PSI de las variables más importantes y de la probabilidad contra la referencia del entrenamiento. Las alertas suenan con un PSI de 0,2 durante dos semanas seguidas, y un salto de más de 0,5 de un día para otro abre de inmediato una revisión de calidad de datos. El tablero muestra además el porcentaje de clientes sobre el umbral de 0,30, la precisión temprana de cada semana y el AUC real por cohorte, con su retraso de 45 días. La alerta de la billetera sonó en el mes 5 y Valeria la anotó como deriva de datos que el modelo tolera. En el mes 6 no sonó ninguna alerta de entradas, pero la precisión temprana bajó de 42 % a 36 %: era la deriva de concepto. Cuando la mora del mes 6 confirmó un AUC de 0,74, la decisión de reentrenar, del capítulo siguiente, ya estaba tomada.

## La idea clave

Monitorear el modelo, no solo el servidor. Un modelo se degrada con el servicio en verde, porque cambian los clientes (deriva de datos) o lo que su historia anuncia (deriva de concepto). Se vigilan seis capas, y como el desempeño real llega 30 a 60 días tarde, se usan señales adelantadas: la deriva de las entradas y de las predicciones con el PSI o Kolmogorov-Smirnov, el porcentaje de marcados y la precisión temprana. Las alertas se diseñan para que el equipo actúe: pocas variables, persistencia, estacionalidad, gravedad y una guía de actuación con dueño.

## Pruébate

### Pruébate

- **¿Por qué el tablero del servicio puede estar perfecto mientras el modelo empeora?**
  Respuesta: Porque mide la infraestructura y el servicio (latencia, errores, CPU), y un modelo degradado responde igual de rápido y sin errores: lo que cambió son las entradas o la relación entre las entradas y la mora.
- **¿Cuál es la diferencia entre deriva de datos y deriva de concepto, con un ejemplo de cada una en el modelo de mora?**
  Respuesta: En la deriva de datos cambia la distribución de las entradas, como el crecimiento de la billetera móvil o los precios más altos tras el alza; en la de concepto cambia la relación entre las entradas y la mora, como clientes con el mismo historial que desde el mes 6 caen más en mora.
- **Con 50.000 facturas, KS da un valor p de 10⁻¹¹ y el PSI da 0,004. ¿Hay que alarmarse?**
  Respuesta: No necesariamente: con muestras grandes, KS declara significativa cualquier diferencia minúscula. El PSI de 0,004 indica que el cambio es pequeño; el valor p dice si hay diferencia, no si importa.
- **¿Por qué un salto brusco en una sola variable de un día para otro suele investigarse primero como un problema de datos?**
  Respuesta: Porque los clientes rara vez cambian todos en un día; un salto así suele venir de un error en un sistema de origen o en una exportación, como los días de atraso en cero.
- **Nombra tres métricas aproximadas para vigilar el modelo de mora antes de que llegue la etiqueta.**
  Respuesta: La deriva de las entradas y de las predicciones, el porcentaje de clientes marcados en riesgo alto y la precisión temprana a los 7 días del vencimiento.
- **¿Qué es la fatiga de alertas y cómo se combate?**
  Respuesta: Es el cansancio de recibir avisos que no importan, que lleva a ignorarlos. Se combate vigilando primero lo importante, exigiendo persistencia, conociendo la estacionalidad, graduando la gravedad y dando a cada alerta un dueño y una guía de actuación.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Por qué el PSI usa un logaritmo y qué relación tiene con la divergencia de Kullback-Leibler?
   Pista: busca «PSI symmetric Kullback-Leibler divergence».
2. ¿Qué es el desplazamiento de la prevalencia (*label shift*) y en qué se diferencia de las dos derivas del capítulo?
3. ¿Por qué la estimación del desempeño basada en la confianza (CBPE) no detecta una deriva de concepto?
   Pista: busca «confidence-based performance estimation NannyML».
4. ¿Qué es la corrección de Bonferroni y por qué aparece cuando se prueban muchas variables a la vez?
5. ¿Qué son los detectores de cambio en flujos de datos como ADWIN o la prueba de Page-Hinkley?
   Pista: busca «concept drift detection ADWIN».

## Para saber más

### Para saber más

- [Documentación de Evidently: deriva de datos](https://docs.evidentlyai.com/) · biblioteca de código abierto, en inglés
- [Documentación de NannyML: desempeño sin etiquetas](https://nannyml.readthedocs.io/) · biblioteca de código abierto, en inglés
- [Rules of Machine Learning, de Google](https://developers.google.com/machine-learning/guides/rules-of-ml) · las reglas sobre vigilar un modelo en producción, en inglés

---

# Reentrenamiento y gobierno del modelo

*La precisión temprana avisó en el mes 6 y la mora lo confirmó 45 días después: la v3 ya no ve el mundo como es. Este capítulo decide cuándo reentrenar (por calendario, por deriva o por desempeño), cierra el ciclo que lleva del monitoreo a una versión nueva, enfrenta a la v4 retadora con la v3 campeona con una regla escrita antes, deja cada decisión aprobada y auditada, y retira la v2 sin perder su historia.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mlops/08-reentrenamiento.html.

En el mes 7, con la precisión temprana en baja y la alerta del precio de los planes sonando, alguien propuso lo obvio: «Reentrenemos con los datos del último mes y listo». La pregunta de la gerente de Cobranzas fue la misma de siempre, ahora con una variante: «¿Y cómo sabemos que el nuevo es mejor que el que tenemos?». La de auditoría fue otra: «¿Quién lo aprueba y dónde queda escrito?».

Reentrenar es fácil: el pipeline del [capítulo 3](https://aaramirez.github.io/mlops/03-entrenamiento-reproducible.html) lo hace con un comando. Lo difícil es todo lo que rodea a ese comando: decidir cuándo vale la pena, con qué datos, cómo se compara el modelo nuevo con el que está decidiendo, quién firma y qué pasa con los modelos viejos. A ese conjunto de reglas y registros se le llama **gobierno del modelo** (*model governance*).

## Reentrenar por calendario, por deriva o por desempeño

> **Imagínalo así.** El mantenimiento de un auto se programa de tres maneras. Por fecha: cada seis meses, aunque no lo hayas usado. Por señal: cuando se enciende una luz en el tablero. Por resultado: cuando notas que frena peor. La fecha es simple y a veces innecesaria; la luz avisa antes de la falla, pero a veces se enciende por nada; la frenada es la señal más clara, y llega cuando el problema ya está.

**Reentrenar** (*retrain*) es entrenar otra vez el modelo con datos más recientes, con la misma receta o con una mejorada. Hay tres formas de decidir cuándo, y la mayoría de los equipos termina combinándolas:

- **Por calendario** (*scheduled retraining*): cada mes o cada trimestre, pase lo que pase. Es simple, predecible y fácil de auditar. Su defecto: paga reentrenamientos que no cambian nada y, si el mundo cambia de golpe a mitad de mes, espera hasta la fecha.
- **Por deriva** (*drift-triggered*): cuando el PSI de las entradas importantes o de las predicciones pasa un umbral, como los del [capítulo 7](https://aaramirez.github.io/mlops/07-monitoreo.html). Reacciona el mismo día del cambio, sin esperar etiquetas. Su defecto: una deriva inocua también dispara, y un reentrenamiento inmediato aprende de etiquetas viejas.
- **Por desempeño** (*performance-triggered*): cuando el AUC o la precisión medidos con etiquetas reales caen por debajo de un límite. Es la señal más fiel, pero en el modelo de mora llega entre 45 y 60 días tarde.

Hay un detalle que el modelo de mora vuelve evidente. Para entrenar hacen falta etiquetas, y la etiqueta de una factura emitida hoy se conoce dentro de unos 60 días. Si los clientes cambiaron de golpe en el mes 6, un reentrenamiento en el mes 6 solo tiene etiquetas del mes 4: aprende del mundo de antes. Por eso, después de un cambio brusco, el reentrenamiento útil es el que llega cuando ya maduraron las etiquetas de los datos nuevos, y mientras tanto se usan otras defensas, como ajustar el umbral de la lista.

> **Laboratorio interactivo: Un año del modelo de mora con cinco estrategias**
>
> Elige una estrategia de reentrenamiento y mira el AUC semana a semana, con un desgaste lento y un cambio brusco en la semana 26. Mueve el umbral de deriva, el de desempeño y los dos costos: lo que cuesta cada reentrenamiento y lo que cuesta cada punto de AUC perdido. La tabla compara las cinco estrategias; busca con qué costos gana cada una.
>
> Se usa en la página: https://aaramirez.github.io/mlops/08-reentrenamiento.html#08-lab-1

El laboratorio no da una estrategia ganadora, y eso es lo que enseña. Cuando reentrenar es barato y cada punto de AUC vale mucho, gana el calendario mensual. Cuando reentrenar es caro (por la revisión humana, no por el cómputo), gana la deriva con un umbral bien elegido. En todos los casos, no reentrenar nunca es lo más caro. El modelo de mora terminó con una combinación: reentrenamiento trimestral por calendario, uno extra si la deriva pasa el umbral dos semanas seguidas y un aviso a las personas si el AUC por cohorte cae más de 3 puntos.

## El ciclo cerrado: monitoreo, datos nuevos, entrenamiento, evaluación y despliegue

> **Imagínalo así.** Un termostato no espera a que alguien le diga que hace frío. Mide la temperatura, la compara con la deseada, enciende la calefacción y vuelve a medir. Nadie lo opera; las personas solo deciden la temperatura deseada y revisan de vez en cuando que funcione.

En un **ciclo cerrado** (*closed loop*), el resultado del monitoreo vuelve a entrar al sistema y dispara el reentrenamiento sin que nadie tenga que acordarse. Es lo que en los niveles de madurez del [capítulo 1](https://aaramirez.github.io/mlops/01-por-que-falla.html) se llama **entrenamiento continuo** (*continuous training*, CT): el pipeline no solo se puede correr, sino que corre solo cuando hace falta, y su salida llega a producción por la escalera de despliegue del [capítulo 6](https://aaramirez.github.io/mlops/06-desplegar-modelos.html).

*Diagrama: **El ciclo cerrado del reentrenamiento.** Se lee en el sentido de las flechas, desde arriba a la izquierda. ① El monitoreo mide deriva, precisión y AUC; ② un disparador decide por calendario, deriva o desempeño; ③ se arma la instantánea de datos nuevos, solo con etiquetas maduras; ④ se validan; ⑤ el pipeline entrena; ⑥ el retador se evalúa contra el campeón; ⑦ se registra con su evidencia y se aprueba; ⑧ se despliega en sombra y canario, y la versión nueva vuelve al monitoreo. Cada paso tiene el color de su etapa del ciclo de vida. Las dos salidas de advertencia son las paradas: datos rotos detienen el ciclo, y un retador que no gana deja al campeón en su lugar.* ([ver el diagrama](https://aaramirez.github.io/mlops/08-reentrenamiento.html#08-diagrama-1))

Tres decisiones de diseño hacen que el ciclo sea confiable:

1. **Qué datos entran.** Una **ventana deslizante** (*sliding window*) usa los últimos 12 meses y olvida lo más viejo; una ventana que crece usa todo. Con deriva de concepto, la ventana deslizante se adapta mejor; con eventos que se repiten cada año, como diciembre, conviene que la ventana cubra al menos un año completo.
2. **Qué se fija.** El ciclo reentrena con la misma receta: mismas variables, mismos parámetros, misma semilla. Cambiar la receta (una variable nueva, otro algoritmo) es un proyecto con su propia revisión, no un reentrenamiento automático.
3. **Dónde se detiene.** La validación de datos y la comparación con el campeón son compuertas que pueden decir que no. Un ciclo cerrado que siempre despliega lo que entrena es una forma automática de empeorar.

## Campeón contra retador

> **Imagínalo así.** En el boxeo, el campeón no entrega el cinturón porque aparezca alguien prometedor. El retador tiene que ganarle en el ring, con las mismas reglas, ante los mismos jueces. Y las reglas se acuerdan antes de la pelea, no después de ver quién ganó.

El patrón **campeón contra retador** (*champion/challenger*) es la regla de que un modelo nuevo solo reemplaza al que decide si le gana en una comparación justa. El **campeón** (*champion*) es la versión en producción, hoy la v3; el **retador** (*challenger*), la versión que compite, la v4, entrenada con los meses posteriores al cambio del mes 6 y al alza del mes 7. «Justa» significa cuatro cosas:

- **El mismo conjunto de evaluación.** Las dos versiones se evalúan sobre los mismos clientes, y esos clientes son posteriores a todo lo que vieron al entrenar: una **evaluación fuera del tiempo** (*out-of-time*). Para el modelo de mora, los dos meses más recientes con etiqueta madura.
- **La diferencia con su incertidumbre.** Un AUC mejor por 0,002 puede ser azar. Con el **bootstrap** (*bootstrap*), se toman cientos de muestras con reemplazo de los mismos clientes y se calcula la diferencia en cada una: el rango del 95 % central dice si la mejora es real.
- **Por segmento.** El promedio puede esconder que el retador empeora con un grupo: los clientes que pagan con billetera son uno de cada cuatro y pueden perder mientras los demás ganan.
- **Más que una métrica.** La calibración (que una probabilidad de 0,30 signifique de verdad 30 %), la latencia y el costo de servir también deciden.

La regla se escribe antes de mirar los números. Si se escribe después, siempre se encuentra una métrica en la que el favorito gana. La del modelo de mora dice: la v4 entra si el AUC global sube al menos 0,01 (la regla del registro del [capítulo 2](https://aaramirez.github.io/mlops/02-versionar.html)) con el intervalo de la diferencia sobre cero, ningún segmento baja más de 0,01, la calibración no empeora más de 0,01 y la latencia p95 queda bajo 150 ms.

> **Laboratorio interactivo: Campeona contra retadora: decide con los datos**
>
> Elige un caso de la v4 y lee la tabla: las dos versiones medidas sobre los mismos clientes, con la regla escrita arriba. Decide si la v4 entra o si la v3 sigue, y lee por qué. Después achica el conjunto de evaluación a 2.000 clientes con el caso A y mira qué pasa con el intervalo.
>
> Se usa en la página: https://aaramirez.github.io/mlops/08-reentrenamiento.html#08-lab-2

### Práctica (en la terminal): Campeona contra retadora con los meses del curso

Vas a entrenar una v3 con los meses 2 a 4 y una v4 con los meses 7 a 9, compararlas sobre los meses 11 y 12 (fuera del tiempo) con un bootstrap pareado y por segmento, y guardar la decisión en un archivo para auditoría. Trabaja en la carpeta `mora-30d`, con el entorno activado; el programa importa `generar_datos.py`. Guárdalo como `campeon_retador.py`:

```
"""Campeona (v3) contra retadora (v4): evaluación fuera del tiempo, bootstrap y segmentos."""
import datetime, json, sys
import numpy as np
import pandas as pd
from sklearn.compose import ColumnTransformer
from sklearn.linear_model import LogisticRegression
from sklearn.metrics import roc_auc_score
from sklearn.pipeline import make_pipeline
from sklearn.preprocessing import OneHotEncoder, StandardScaler
from generar_datos import generar

MESES_V4 = [int(m) for m in sys.argv[1:]] or [7, 8, 9]     # ventana de la retadora
NUM = ["antiguedad_meses", "precio_plan", "dias_atraso_prom_6m", "facturas_tarde_12m",
       "reclamos_90d", "bajo_plan_3m", "pago_parcial_3m"]

def entrenar(meses):
    datos = pd.concat([generar(m, 20000, 42) for m in meses])
    columnas = ColumnTransformer([("num", StandardScaler(), NUM),
                                  ("cat", OneHotEncoder(handle_unknown="ignore"), ["metodo_pago"])])
    return make_pipeline(columnas, LogisticRegression(max_iter=2000)).fit(datos, datos.mora_30d)

campeon = entrenar([2, 3, 4])                                # v3, la campeona
retador = entrenar(MESES_V4)                                 # v4, la retadora
prueba = pd.concat([generar(m, 20000, 42) for m in (11, 12)])  # fuera del tiempo: ninguna los vio
y = prueba.mora_30d.to_numpy()
pc, pr = campeon.predict_proba(prueba)[:, 1], retador.predict_proba(prueba)[:, 1]

rng = np.random.default_rng(0)
difs = []
for _ in range(300):                                         # bootstrap pareado: los mismos clientes
    i = rng.integers(0, len(y), len(y))
    difs.append(roc_auc_score(y[i], pr[i]) - roc_auc_score(y[i], pc[i]))
lo, hi = np.percentile(difs, [2.5, 97.5])
auc_c, auc_r = roc_auc_score(y, pc), roc_auc_score(y, pr)
print(f"Retadora entrenada con los meses {MESES_V4}")
print(f"AUC global      v3 {auc_c:.3f}   v4 {auc_r:.3f}   dif. {auc_r - auc_c:+.3f}   IC 95 % [{lo:+.3f}, {hi:+.3f}]")
segmentos_ok = True
for nombre, m in (("billetera", prueba.metodo_pago == "billetera"), ("otros pagos", prueba.metodo_pago != "billetera")):
    m = m.to_numpy()
    a_c, a_r = roc_auc_score(y[m], pc[m]), roc_auc_score(y[m], pr[m])
    segmentos_ok &= (a_r - a_c) >= -0.01
    print(f"AUC {nombre:<11} v3 {a_c:.3f}   v4 {a_r:.3f}   dif. {a_r - a_c:+.3f}")

regla = "AUC +0,01 con el IC sobre 0 y ningún segmento cae más de 0,01"
entra = (auc_r - auc_c) >= 0.01 and lo > 0 and segmentos_ok
decision = {"fecha": datetime.date.today().isoformat(), "modelo": "mora-30d",
            "campeon": "v3", "retador": "v4", "meses_retador": MESES_V4, "regla": regla,
            "auc_campeon": round(auc_c, 4), "auc_retador": round(auc_r, 4),
            "ic95_diferencia": [round(lo, 4), round(hi, 4)],
            "decision": "promover a candidata" if entra else "mantener la campeona"}
with open("decision-mora-v4.json", "w", encoding="utf-8") as f:
    json.dump(decision, f, ensure_ascii=False, indent=2)
print("Decisión:", decision["decision"], "(guardada en decision-mora-v4.json)")
```

```
# Windows
python campeon_retador.py
python campeon_retador.py 4 5
python campeon_retador.py 0 1 2 3 4 5 6 7 8 9

# macOS y Linux
python3 campeon_retador.py
python3 campeon_retador.py 4 5
python3 campeon_retador.py 0 1 2 3 4 5 6 7 8 9
```

1. Con la ventana por omisión, lee el AUC de cada versión, la diferencia con su intervalo y los dos segmentos, y abre `decision-mora-v4.json`.
2. Repite con una retadora entrenada con los meses 4 y 5, antes del cambio.
3. Repite con una ventana que crece, del mes 0 al 9.

**Qué observar:** la v3, entrenada antes del cambio del mes 6, ya está por debajo del mínimo de 0,75; la v4, que aprendió de los meses posteriores, le gana por unos 0,02 en los dos segmentos y su intervalo queda lejos del cero: la regla dice promoverla a candidata, y el archivo guarda la regla, los números y la decisión, que es lo que pedirá auditoría. La retadora de los meses 4 y 5 mejora apenas 0,003: el intervalo queda sobre cero, pero la mejora es menor que 0,01 y la campeona sigue. La ventana que crece casi empata con la de tres meses, porque mezcla meses de antes y de después del cambio: con deriva de concepto, más datos no siempre es mejor. Tarda unos segundos por el bootstrap.

## Aprobaciones, auditoría y documentación

> **Imagínalo así.** En un banco, quien escribe un cheque grande no es quien lo autoriza, y queda una copia firmada de cada uno. No es desconfianza en una persona: es que, con dinero de por medio, el proceso tiene que resistir errores, apuros y malas ideas. Un modelo que decide a quién se llama por una deuda merece el mismo cuidado.

Un modelo que toma decisiones sobre clientes necesita, además de la regla, que alguien con autoridad la aplique y que quede constancia. En el registro de modelos, eso se traduce en tres piezas.

**La aprobación separa a quien construye de quien aprueba.** En el modelo de mora firman dos personas: una revisión independiente de riesgo de modelos, que no entrenó la v4 y revisa la evidencia técnica, y la gerente de Cobranzas, dueña del caso, que revisa el impacto en su operación. Este principio de una revisión independiente viene de la banca: la guía pública SR 11-7 de la Reserva Federal de Estados Unidos sobre gestión del riesgo de modelos lo convirtió en práctica común, y muchas industrias lo adoptaron.

**La auditoría reconstruye cualquier decisión.** Cada paso deja una línea con quién, cuándo, qué versión, qué evidencia y qué se decidió. Con el linaje del [capítulo 2](https://aaramirez.github.io/mlops/02-versionar.html) y la versión que lleva cada predicción, se puede responder una pregunta como «¿por qué llamaron a este cliente el 3 de agosto?» con la versión que lo marcó, los datos con que se entrenó y quién la aprobó.

**La documentación viaja con el modelo.** La tarjeta del modelo (*model card*) del capítulo 2 se actualiza con cada versión: para qué sirve y para qué no, con qué datos se entrenó, cómo le va por segmento y qué limitaciones conocidas tiene. La v4 agrega una nota: con menos de seis meses de historia de la billetera, su comportamiento con esos clientes se revisará en tres meses.

*Diagrama: **La aprobación de la v4, paso a paso.** Los participantes están arriba y el tiempo corre hacia abajo. ① El pipeline registra la v4 con su linaje y sus métricas y, como pasa las reglas automáticas, el registro le pone el alias `candidata`; ② el registro pide la revisión; ③ riesgo de modelos revisa la tabla contra la campeona, los segmentos y la tarjeta del modelo, y aprueba con un comentario; ④ la gerente de Cobranzas da el visto bueno del negocio, y el alias pasa a `retador`; ⑤ el despliegue la lleva por sombra, canario y 100 %; ⑥ al terminar, el alias `campeon` pasa a la v4. Abajo, el registro de auditoría que deja cada flecha.* ([ver el diagrama](https://aaramirez.github.io/mlops/08-reentrenamiento.html#08-diagrama-2))

Las aprobaciones no tienen que ser lentas. Un reentrenamiento por calendario con la misma receta, que cumple toda la regla, puede tener aprobación automática con revisión posterior; un cambio de receta o un modelo que falla en un segmento pide firmas antes. Lo que no se negocia es el registro: una aprobación automática también deja su línea.

## Retirar un modelo

> **Imagínalo así.** Cuando una línea de buses deja de operar, no basta con dejar de mandar buses. Hay que quitar los letreros de las paradas, avisar a quienes la usaban, cambiar los mapas y guardar los registros por si alguien pregunta después por un viaje. Si solo se dejan de mandar buses, la gente sigue esperando en la parada.

**Retirar** (*retire*, también *decommission*) un modelo es dejarlo de usar de forma ordenada. Llega por tres caminos: lo reemplazó una versión mejor, como la v2; el problema que resolvía dejó de existir; o falla y no tiene arreglo. Los pasos son los mismos:

1. **Saber quién lo usa.** El registro dice qué servicios cargan cada alias, pero hay usos escondidos: un informe que lee la tabla de predicciones de la v2, una hoja de cálculo que llama a la API. El registro de peticiones de las últimas semanas los delata.
2. **Avisar y fijar una fecha.** Los usuarios reciben la fecha de retiro y la versión que la reemplaza.
3. **Apagar en orden.** Se quita el alias, se apagan las réplicas y se borra el punto de la API. Si alguien llama a la versión retirada, recibe un error claro, no un silencio.
4. **Archivar, no borrar.** El artefacto, el linaje, las métricas, la tarjeta y las aprobaciones se guardan el tiempo que pidan las reglas de la empresa y del regulador. Retirar un modelo no borra su historia: las decisiones que tomó todavía pueden ser cuestionadas.

*Diagrama: **La vida de las cuatro versiones del modelo de mora.** Cada fila es una versión y el tiempo corre hacia la derecha. Cada versión pasa por desarrollo y evaluación, sombra y canario, campeona y anterior (encendida como respaldo, sin decidir), hasta que se retira. La v1 nunca decidió en producción y se archivó; la v2 fue campeona hasta que llegó la v3 y se retira cuando la v4 se vuelve campeona; la v3 queda como anterior. En cada momento hay una sola campeona.* ([ver el diagrama](https://aaramirez.github.io/mlops/08-reentrenamiento.html#08-diagrama-3))

Las políticas de gobierno de la IA en toda la organización (quién decide qué casos de uso se aprueban, cómo se evalúa el impacto en las personas, qué exige la regulación) están en [IA responsable](https://aaramirez.github.io/ia-responsable/temario.html). Este capítulo cubre la parte operativa: cómo esas políticas se vuelven alias, firmas y registros.

> **Un caso real.** **El modelo que nadie se animaba a apagar.** Un equipo de datos de una empresa de servicios encontró en una revisión de costos once modelos en producción, cuatro de ellos sin dueño conocido. Uno, entrenado años antes con datos que ya no existían, seguía calculando un puntaje que un sistema viejo usaba para ordenar una cola de atención. Nadie sabía si apagarlo rompería algo, así que nadie lo apagaba. Armaron un inventario con dueño, uso y fecha de última revisión para cada modelo, revisaron los registros de peticiones para encontrar a los consumidores y retiraron cinco en un trimestre. La regla que quedó: ningún modelo entra en producción sin dueño y sin fecha de revisión.

> **En la práctica.** **La v4 entra y la v2 sale.** La v4 se entrenó en el mes 10 con los meses 7 a 9, los primeros con etiquetas maduras después del cambio de concepto y del alza. Sobre los meses 11 y 12 (con la mora conocida 45 días después), su AUC fue 0,76 frente a 0,74 de la v3, con el intervalo de la diferencia entre +0,02 y +0,03, sin caídas con la billetera ni con los demás medios de pago y con mejor calibración. Riesgo de modelos aprobó con una nota sobre la billetera, la gerente de Cobranzas firmó junto con Valeria, y la v4 pasó por una semana de sombra y dos de canario antes de recibir el alias `campeon`. El mismo día, la v3 quedó como respaldo y la v2 se retiró: se apagaron sus réplicas, el informe mensual que todavía leía sus predicciones se movió a la tabla nueva y su artefacto quedó archivado con su linaje y sus aprobaciones.

## La idea clave

Reentrenamiento por deriva, dentro de un ciclo cerrado y gobernado. Se reentrena por calendario, por deriva o por desempeño, sabiendo que la etiqueta tarda y que un reentrenamiento apurado aprende del mundo viejo. El ciclo va del monitoreo a los datos nuevos, la validación, el entrenamiento, la evaluación, la aprobación y el despliegue por etapas, con compuertas que pueden decir que no. El retador solo reemplaza al campeón si le gana con la regla escrita antes: fuera del tiempo, con intervalo, por segmento y en más de una métrica. Cada decisión queda firmada y auditada, y cada modelo retirado queda archivado con su historia.

## Pruébate

### Pruébate

- **¿Qué ventaja y qué defecto tiene reentrenar por desempeño en el modelo de mora?**
  Respuesta: Es la señal más fiel, porque mide el acierto con etiquetas reales, pero llega entre 45 y 60 días tarde, cuando la mora de las facturas ya se conoce.
- **¿Por qué reentrenar el mismo día de un cambio brusco puede no servir?**
  Respuesta: Porque las etiquetas disponibles son de facturas de antes del cambio: el modelo nuevo aprende del mundo viejo. El reentrenamiento útil llega cuando maduran las etiquetas de los datos nuevos.
- **¿Qué hace que una comparación entre campeón y retador sea justa?**
  Respuesta: El mismo conjunto de evaluación, posterior a todo lo que vieron (fuera del tiempo); la diferencia con su intervalo de incertidumbre; la revisión por segmento; y más de una métrica, como la calibración y la latencia, con la regla escrita antes.
- **La v4 mejora el AUC global en 0,014, pero baja 0,025 con los clientes que pagan con billetera. ¿Entra?**
  Respuesta: No, con la regla del capítulo: ningún segmento puede bajar más de 0,01. El promedio mejora porque los demás clientes son la mayoría, pero el segmento de la billetera empeora.
- **¿Por qué firman dos personas distintas la aprobación de la v4?**
  Respuesta: Para separar a quien construye de quien aprueba: una revisión independiente de riesgo de modelos revisa la evidencia técnica y la dueña del caso, la gerente de Cobranzas, revisa el impacto en su operación.
- **¿Qué significa archivar y no borrar al retirar un modelo?**
  Respuesta: Guardar el artefacto, el linaje, las métricas, la tarjeta del modelo y las aprobaciones durante el plazo que pidan las reglas, porque las decisiones que tomó todavía pueden ser cuestionadas.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el olvido catastrófico (*catastrophic forgetting*) y por qué preocupa cuando un modelo se actualiza con los datos nuevos en lugar de reentrenarse desde cero?
   Pista: busca «incremental learning catastrophic forgetting».
2. ¿Qué es la clasificación de modelos por nivel de riesgo (*model tiering*) y cómo cambia la profundidad de la validación de cada uno?
   Pista: busca «model risk tiering SR 11-7».
3. ¿Qué son los ciclos de retroalimentación (*feedback loops*) en un modelo cuyas decisiones cambian los datos con que se reentrenará?
4. ¿Cómo se mide si un modelo está calibrado y qué son la curva de calibración y el puntaje de Brier?
   Pista: busca «calibration curve Brier score».
5. ¿Qué exige la Ley de IA europea a los sistemas de alto riesgo sobre registros y supervisión humana?

## Para saber más

### Para saber más

- [MLOps: entrega continua y pipelines de automatización en el aprendizaje automático, de Google Cloud](https://cloud.google.com/architecture/mlops-continuous-delivery-and-automation-pipelines-in-machine-learning) · los niveles de madurez y el entrenamiento continuo, en inglés
- [SR 11-7: guía sobre gestión del riesgo de modelos, de la Reserva Federal](https://www.federalreserve.gov/boarddocs/srletters/2011/sr1107.htm) · el documento público, en inglés
- [Model Cards for Model Reporting, de Mitchell y otros](https://arxiv.org/abs/1810.03993) · el artículo de las tarjetas de modelo, en inglés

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

---

# Prompts para llevar un modelo a producción

*Un asistente de código convierte un modelo entrenado en una API en un minuto, y casi siempre deja afuera lo que el curso enseñó: el esquema de entrada, la versión en cada respuesta, el registro de predicciones, el canario y la alerta de deriva. Este capítulo convierte el curso en plantillas de prompts para un modelo de aprendizaje automático y en una lista para revisar lo que el asistente entrega.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mlops/10-prompts-mlops-produccion.html.

Antes de que existiera el servicio del capítulo 5, Andrés hizo un intento por su cuenta. El CRM quería consultar el modelo de mora cliente por cliente, cuando un agente abre la ficha. Andrés abrió su asistente de código y escribió: «Hazme una API con FastAPI que cargue `modelo.pkl` y devuelva la probabilidad de mora». En un minuto tenía un servicio de veinte líneas que respondía. Recibía una lista de ocho valores, la pasaba al modelo y devolvía la probabilidad.

Valeria lo probó con un cliente real y la respuesta tenía sentido. Después cambió el orden de dos números, como podría hacerlo un sistema que arma la lista con otra versión de la tabla. El servicio respondió igual de tranquilo, con una probabilidad absurda. Mandó un `-5` en los días de atraso: otra probabilidad. Preguntó qué versión del modelo había respondido: el servicio no lo sabía. «Funciona», dijo, «pero si mañana se degrada, nos enteramos por Cobranzas».

## Del cuaderno al servicio: lo que el asistente omite si no se pide

> **Imagínalo así.** Si le pides a un electricista «pon un enchufe en la cocina», pone un enchufe. Si no le dices que ahí va el horno, no pone un circuito aparte, ni un interruptor diferencial, ni anota en el tablero qué enchufe es cuál. El enchufe funciona el primer día. El problema aparece el día que salta todo y nadie sabe por qué.

Un asistente de código optimiza lo que le pides: que el código corra. Aprendió de miles de tutoriales que muestran el camino feliz, y un servicio de modelo en un tutorial es exactamente el de veinte líneas: cargar el archivo, recibir números, devolver la predicción. Lo que el curso mostró en diez capítulos no aparece porque nada en el pedido lo exige y porque, en la primera prueba, ninguna de esas piezas cambia el resultado.

Lo que falta se puede ordenar por etapa del ciclo de vida, y cada etapa es un prompt de este capítulo:

- **Entrenar:** semillas, versión de los datos, registro del experimento, validación de los datos antes de entrenar (capítulos 2 y 3).
- **Servir:** un **esquema de entrada** (*input schema*, la lista de campos con su tipo y su rango) validado, la versión del modelo en cada respuesta, un **tiempo límite** (*timeout*) y un registro de cada predicción (capítulo 5).
- **Desplegar:** modo sombra, canario y reversión (capítulo 6).
- **Monitorear:** deriva de las entradas y de las predicciones, alertas con umbral y la señal que dispara el reentrenamiento (capítulos 7 y 8).
- **Variables:** que el servicio calcule las variables igual que el entrenamiento (capítulo 4).

*Diagrama: **Lo que trae el prompt corto y lo que falta.** En el centro, lo único que el asistente genera con el pedido de una línea: una API que carga un archivo y responde. Alrededor, el ciclo de vida del curso con sus etapas en color, y en cada una lo que el asistente omite si no se pide, con el capítulo donde se enseñó. Cada etapa del anillo es una sección de este capítulo.* ([ver el diagrama](https://aaramirez.github.io/mlops/10-prompts-mlops-produccion.html#10-diagrama-1))

El prompt corto era este:

```
Hazme una API con FastAPI que cargue modelo.pkl y devuelva la probabilidad de mora.
```

Las secciones que siguen lo reemplazan por un archivo de instrucciones y un prompt por etapa. No son frases mágicas: son **especificaciones** (*specifications*), escritas para que un asistente las cumpla y para que una persona pueda comprobar que se cumplieron. Cómo escribir prompts profesionales para una aplicación con un modelo de lenguaje, con su evaluación y su seguridad, está en [Aplicaciones con IA](https://aaramirez.github.io/aplicaciones-con-ia/temario.html); aquí el modelo es uno propio, y lo que importa es la reproducibilidad, el registro, el monitoreo y el reentrenamiento.

> **Laboratorio interactivo: El servicio del prompt corto y el del prompt completo**
>
> El mismo modelo de mora, servido por los dos servicios. Elige una situación (una petición normal, columnas en otro orden, un campo con otro nombre, un valor imposible, un mes de deriva, un modelo que no carga) y mira qué responde cada uno, con su código HTTP y lo que queda en el registro. Pulsa «Correr todas» para ver el marcador.
>
> Se usa en la página: https://aaramirez.github.io/mlops/10-prompts-mlops-produccion.html#10-lab-1

## El archivo de instrucciones del proyecto de ML

Antes de los prompts va un archivo que el asistente lee en cada conversación. Cada herramienta tiene su convención (`AGENTS.md`, `CLAUDE.md`, las reglas del editor); el contenido es lo que importa. El método general para escribirlo está en [Ingeniería de software](https://aaramirez.github.io/desarrollo-de-aplicaciones/temario.html). Aquí va lo propio de un proyecto de aprendizaje automático: dónde están los datos, cómo se registra un modelo, qué comandos prueban que algo funciona y qué no se hace nunca.

> **Imagínalo así.** En un laboratorio de análisis clínicos hay un manual en la pared: dónde se guardan las muestras, cómo se rotulan, qué equipo se calibra cada mañana y qué resultado no sale sin la firma de un responsable. Nadie lo recita cada día, pero todos lo siguen, y un auditor puede revisar que se cumplió.

```
# Modelo de mora: instrucciones para asistentes de código

## Estructura
- datos/: solo lectura. Los datos se versionan con DVC; nunca se editan a mano.
- entrenamiento/: el pipeline (validar -> entrenar -> evaluar -> registrar).
- servicio/: la API de predicción. No importa nada de entrenamiento/ salvo
  variables/, que es compartido.
- variables/: única definición de cada variable. El entrenamiento y el servicio
  la usan igual.

## Registro de modelos
- Seguimiento y registro con MLflow (variable MLFLOW_TRACKING_URI).
- El modelo se llama "mora-30d". El servicio carga siempre models:/mora-30d@campeon,
  nunca un archivo suelto ni un número de versión escrito en el código.
- Mover el alias campeon lo hace una persona, nunca un script del asistente.

## Esquema
- servicio/esquema.py es la fuente del contrato: nombres, tipos y rangos.
  Un cambio de esquema es una versión mayor del servicio.

## Comandos
- Pruebas: python -m pytest -q
- Pipeline completo con datos de muestra: python -m entrenamiento.pipeline --muestra
- Validación de datos: python -m entrenamiento.validar datos/actual.parquet

## Reglas
- Toda aleatoriedad usa la semilla de config.yml.
- Ningún dato personal en registros ni en artefactos (el cliente va como id).
- No se agregan dependencias sin fijar su versión en requirements.txt.

## Terminado significa
- Pruebas en verde, pipeline de muestra corriendo de punta a punta y el modelo
  nuevo registrado con sus métricas, sin moverle el alias.
```

Tres detalles hacen que funcione. Las reglas se pueden verificar: «carga `models:/mora-30d@campeon`» se revisa con una búsqueda; «usa buenas prácticas» no. Los comandos están completos, así que el asistente los corre en lugar de suponer. Y hay una frontera explícita entre lo que hace el asistente y lo que hace una persona: registrar un modelo sí, moverle el alias no.

## Prompt para el pipeline de entrenamiento

> **Imagínalo así.** Una receta de panadería industrial no dice «harina a gusto». Dice qué harina, de qué lote, cuántos gramos, a qué temperatura y cuánto tiempo, y cada tanda queda anotada. Si un día el pan sale distinto, se compara la planilla de ese día con la de ayer.

El capítulo 3 convirtió el cuaderno en un pipeline. El prompt pide exactamente eso, con números y con pruebas:

```
Contexto: proyecto descrito en el archivo de instrucciones. Python 3.12,
scikit-learn y MLflow con las versiones de requirements.txt.

Construye entrenamiento/pipeline.py con cinco pasos en funciones separadas:
1. cargar(version_datos): lee la versión de datos indicada (etiqueta de DVC)
   y registra su huella (hash) como parámetro del experimento.
2. validar(df): rechaza la tabla y detiene el pipeline si falta una columna,
   si un tipo no coincide, si más del 2 % de una columna es nulo, si un valor
   cae fuera del rango de servicio/esquema.py o si aparece gestion_cobranza,
   que se registra después del vencimiento. El reporte dice qué falló.
3. entrenar(df, semilla): toda aleatoriedad (partición, modelo) usa la semilla
   de config.yml. La partición es por fecha: entrena con los meses anteriores
   y prueba con el último, nunca al azar.
4. evaluar(modelo, prueba): AUC, precisión y exhaustividad con el umbral de
   config.yml, y la misma métrica por tramo de antigüedad.
5. registrar(...): un experimento de MLflow con parámetros, métricas, versión
   de datos, commit de Git y la firma de entrada. Solo si el AUC de prueba
   es al menos 0,75 registra el modelo como "mora-30d" con la etiqueta de su
   versión de datos. No mueve el alias.

Pruebas que debes escribir:
- dos corridas con la misma semilla y los mismos datos -> mismas métricas
- una tabla sin la columna dias_atraso_prom_6m -> validar falla con un
  mensaje que la nombra
- una tabla con fechas mezcladas -> la prueba nunca contiene meses anteriores
  a los de entrenamiento
```

Los requisitos responden a fallas concretas del curso. La huella de los datos y el commit permiten el linaje del capítulo 2. La partición por fecha y la variable prohibida atacan la **fuga de datos** (*data leakage*) del capítulo 1: `gestion_cobranza` le hizo prometer al cuaderno un AUC de 0,86 que en producción no existía, y una partición al azar puede hacer algo parecido, porque el modelo se prueba con meses que «ya vio». La métrica por tramo detecta un modelo que mejora el promedio y empeora para los clientes nuevos. Y la prohibición de mover el alias deja la decisión de producción en manos de una persona, como en el capítulo 8.

## Prompt para servir el modelo

> **Imagínalo así.** En la ventanilla de un banco, el cajero no acepta un cheque con la fecha en blanco o con la cifra en letras distinta de la cifra en números: lo devuelve y dice por qué. Y cada operación que acepta queda anotada con su número, su hora y quién la atendió.

Esta es la pieza que falló en la historia del principio. El capítulo 5 explicó cómo servir; el prompt fija el contrato:

```
Construye servicio/app.py con FastAPI: POST /v1/predecir.

Contrato:
- Entrada: {"cliente_id": str, "antiguedad_meses": int 0..600,
  "precio_plan": float 1..500, "metodo_pago": "debito" | "tarjeta" |
  "efectivo" | "transferencia" | "billetera", "dias_atraso_prom_6m": float
  0..365, "facturas_tarde_12m": int 0..12, "reclamos_90d": int 0..50,
  "bajo_plan_3m": 0 | 1, "pago_parcial_3m": 0 | 1}. Campos por nombre,
  nunca una lista posicional. Campos extra o faltantes, tipos o rangos inválidos -> 422 con
  {"error": {"code", "message", "campo"}}.
- Salida 200: {"prob_mora": float, "umbral": 0.30, "en_lista": bool,
  "version_modelo": str, "prediccion_id": str}.

Requisitos:
1. Al arrancar carga models:/mora-30d@campeon. Si no puede, el proceso no
   queda sirviendo: /salud responde 503 y el despliegue lo detecta.
2. Las variables se calculan con variables/, el mismo código del entrenamiento.
3. Tiempo límite de 300 ms por predicción; si se supera, 503 con el sobre de
   error. Nunca un 500 con la traza de la excepción.
4. Registra cada predicción: prediccion_id, hora, versión del modelo, entradas
   (sin datos personales), probabilidad y latencia. Ese registro alimenta el
   monitoreo y se une después con la mora real.
5. GET /salud y GET /version (nombre, versión del modelo, commit del servicio).

Pruebas: una por fila del contrato (campo extra, campo faltante, tipo, cada
rango), el modelo que no carga -> /salud 503, y una predicción cuya respuesta
trae la misma versión que quedó en el registro.
```

Mira dónde se concentra el valor. «Campos por nombre, nunca una lista posicional» elimina de raíz el error de las columnas cambiadas. Los rangos convierten un `-5` en un 422 con el nombre del campo, en lugar de una probabilidad inventada. La lista cerrada de `metodo_pago` obliga a decidir de antemano qué pasa con un método nuevo, como la billetera del capítulo 1: aquí se acepta porque el negocio la ofrece, aunque el modelo no la haya visto al entrenar, y el monitoreo cuenta cuánto crece. La versión en cada respuesta y en el registro es el linaje del capítulo 2 llevado a cada predicción. Y el registro de predicciones es la materia prima del monitoreo: sin él no hay deriva que medir.

*Diagrama: **Una predicción en el servicio completo.** Participantes: el CRM, el servicio, el validador del esquema, el modelo cargado desde el registro y el registro de predicciones. ① El CRM envía los campos por nombre; ② el validador revisa nombres, tipos y rangos, y si algo falla, ③ vuelve un 422 que nombra el campo; ④ con la entrada válida, el modelo calcula la probabilidad; ⑤ el servicio escribe la predicción con su versión; ⑥ el CRM recibe la probabilidad, si el cliente entra a la lista y la versión del modelo. A la derecha, las fases: validar, predecir y registrar, con su presupuesto de tiempo.* ([ver el diagrama](https://aaramirez.github.io/mlops/10-prompts-mlops-produccion.html#10-diagrama-2))

## Prompt para el despliegue: *shadow*, canario y reversión

> **Imagínalo así.** Un piloto nuevo vuela primero en el simulador, después de copiloto con un capitán al lado y recién entonces al mando, en rutas cortas. Y siempre hay un procedimiento escrito para devolver el control si algo sale mal.

El capítulo 6 enseñó a cambiar el modelo sin apostarlo todo. El prompt pide la infraestructura que lo hace posible y, sobre todo, las condiciones escritas para avanzar y para volver:

```
Agrega al servicio el despliegue progresivo de una versión retadora.

1. Modo sombra: si la variable RETADOR está definida, el servicio carga
   también models:/mora-30d@retador, calcula su predicción para cada petición
   y la registra con su versión, pero responde solo con la del campeón.
   La sombra no puede sumar más de 50 ms a la latencia: si tarda, se omite.
2. Canario: la variable PORCENTAJE_CANARIO (0 a 100) decide qué parte de las
   peticiones responde el retador. El reparto es por cliente_id (hash), para
   que un mismo cliente vea siempre la misma versión.
3. Reversión: poner PORCENTAJE_CANARIO=0 vuelve todo al campeón sin desplegar
   ni reiniciar. Documenta el comando exacto en el README.
4. Condiciones automáticas de reversión, evaluadas cada 15 minutos:
   latencia p95 del retador > 1,5 veces la del campeón, tasa de errores > 1 %
   o diferencia en el porcentaje de clientes en la lista > 5 puntos. Si se cumple una,
   el canario vuelve a 0 y se avisa al canal del equipo.
Pruebas: el mismo cliente_id cae siempre del mismo lado; con 0 % nadie recibe
al retador; una sombra lenta no cambia la latencia del campeón.
```

El reparto por cliente evita que un agente vea al mismo cliente marcado en riesgo un día y no al siguiente, solo porque cayó en otra versión. Las condiciones de reversión escritas antes de empezar son la diferencia entre un canario y una esperanza: sin números, el equipo discute en medio del incidente si «está peor o es ruido». La integración continua que construye y prueba la imagen del servicio es la de [DevOps](https://aaramirez.github.io/devops/temario.html); aquí se pide lo propio del modelo.

## Prompt para el monitoreo: deriva, alertas y reentrenamiento

> **Imagínalo así.** Un médico no espera a que el paciente se desmaye para tomarle la presión. La toma en cada control, la compara con la de la vez anterior y tiene un número a partir del cual pide más exámenes. Y no llama a urgencias por cada décima de diferencia.

El capítulo 7 midió la deriva y el 8 decidió cuándo reentrenar. El prompt los convierte en un trabajo programado con umbrales:

```
Construye monitoreo/deriva.py, que corre cada día a las 6:00 sobre el
registro de predicciones de las últimas 24 horas.

1. Referencia: la distribución de cada variable en los datos de entrenamiento
   del modelo con el alias campeon (guárdala al registrar el modelo, con
   10 tramos por cuantiles).
2. Deriva de datos: PSI por variable (para metodo_pago, sobre la proporción
   de cada categoría). Umbrales: < 0,1 estable; 0,1 a 0,2
   vigilar; > 0,2 alerta. Con menos de 500 predicciones no calcula: lo dice.
3. Deriva de predicciones: PSI de la probabilidad y porcentaje de clientes
   en la lista del día frente a la media de las 4 semanas anteriores.
4. Desempeño: cuando llega la mora real (45 días después de emitida la
   factura), une por prediccion_id y calcula el AUC por semana.
5. Alertas: una alerta solo si el umbral se supera dos días seguidos, con la
   variable, el valor, el gráfico y el enlace al tablero. Agrupa en un solo
   mensaje las variables que saltan el mismo día.
6. Reentrenamiento: si el AUC semanal cae bajo 0,75 o hay alerta de deriva
   7 días seguidos, abre una tarea de reentrenamiento con el reporte. No
   reentrena ni despliega solo.
Pruebas: una variable desplazada medio desvío -> PSI > 0,2 dos días -> una
alerta; datos iguales a la referencia -> ninguna; 300 predicciones -> no calcula.
```

Fíjate en dos decisiones. La regla de «dos días seguidos» y el agrupamiento son la diferencia entre alertas que sirven y alertas que cansan, el tema del capítulo 7: un equipo que recibe diez mensajes por la mañana deja de leerlos. Y el último requisito no deja que el sistema se reentrene y se despliegue solo: abre una tarea con el reporte, y la decisión pasa por el campeón contra retador del capítulo 8. Para un modelo que decide a quién llama Cobranzas, la aprobación humana es parte del gobierno, como explica [IA responsable](https://aaramirez.github.io/ia-responsable/temario.html).

## Revisar lo generado: la lista de verificación antes de producción

Un prompt completo sube mucho la probabilidad de recibir lo que pediste, pero no la lleva a uno. El asistente puede cumplir nueve requisitos y saltarse el décimo con la misma seguridad, o escribir una prueba que no prueba nada. Por eso lo generado se revisa con una lista, y cada punto tiene una forma de comprobarlo que no depende de leer todo el código.

*Diagrama: **Del prompt a la evidencia.** Cada fila es una etapa del ciclo con su color. A la izquierda, el requisito central del prompt de esa etapa; al centro, la prueba o el comando que lo comprueba; a la derecha, la evidencia que debe quedar (un experimento repetido, un 422, una versión en el registro, un canario en 0, una alerta de prueba). Una fila sin evidencia es un requisito que nadie verificó.* ([ver el diagrama](https://aaramirez.github.io/mlops/10-prompts-mlops-produccion.html#10-diagrama-3))

| Etapa | Qué se revisa | Cómo se comprueba |
|---|---|---|
| Entrenar | Semilla, versión de datos, partición por fecha, registro sin alias | Correr el pipeline dos veces y comparar las métricas; buscar la huella de datos en el experimento |
| Variables | Una sola definición para entrenamiento y servicio | Buscar que el servicio importe `variables/` y no reescriba fórmulas |
| Servir | Campos por nombre, rangos, versión en cada respuesta, tiempo límite | Enviar peticiones mal formadas y mirar el 422; leer el registro de una predicción |
| Arranque | El servicio no sirve sin modelo | Apuntar a un alias inexistente y ver `/salud` en 503 |
| Desplegar | Sombra que no suma latencia, canario por cliente, reversión con una variable | Poner el canario en 0 y comprobar que nadie recibe al retador |
| Monitorear | PSI con umbral, dos días seguidos, alertas agrupadas, reentrenamiento que no se despliega solo | Correr el monitoreo con datos desplazados y con datos iguales a la referencia |

Dos señales de alarma en lo generado: pruebas que cargan el modelo real desde el registro de producción (lentas, frágiles y peligrosas) y pruebas que solo verifican que la función «devuelve algo». Una prueba útil fija una entrada y un resultado exacto. Cuando algo falla, lo eficiente no es corregirlo a mano: se le devuelve al asistente la salida de la prueba y se le pide que corrija el código sin tocar las pruebas.

> **Laboratorio interactivo: La lista antes de producción**
>
> Marca los puntos de la lista que el servicio generado cumple. Abajo corre un año simulado del modelo de mora con siete incidentes típicos del curso; mira cuáles se detectan antes de que el negocio los note, cuáles se detectan tarde y cuántos días de predicciones malas deja pasar cada punto que falta.
>
> Se usa en la página: https://aaramirez.github.io/mlops/10-prompts-mlops-produccion.html#10-lab-2

### Práctica (en la terminal): Pide el servicio con el prompt del capítulo y envíale peticiones mal formadas

Vas a generar con un asistente de código el servicio del modelo de mora y a probarlo con un programa que no sabe cómo está escrito: solo conoce el contrato. Sirve cualquier asistente; sin cuenta, puedes usar un modelo de código local en Ollama. Trabaja en la carpeta `mora-30d` del capítulo 1, con su entorno activado: instala lo que falta para servir y genera los datos del mes 0 y del mes 9.

```
pip install fastapi uvicorn joblib
python generar_datos.py --meses 0 9
```

Primero, el modelo y su referencia. Guarda este programa como `preparar.py` y córrelo con `python preparar.py`: entrena con el mes 0, como el cuaderno honesto, y deja `modelo.joblib` y `referencia.json` con la distribución de cada variable en el entrenamiento.

```
"""Entrena el modelo con el mes 0 y guarda la referencia para medir la deriva."""
import json
import joblib
import numpy as np
import pandas as pd
from sklearn.compose import ColumnTransformer
from sklearn.linear_model import LogisticRegression
from sklearn.pipeline import make_pipeline
from sklearn.preprocessing import OneHotEncoder, StandardScaler

NUMERICAS = ["antiguedad_meses", "precio_plan", "dias_atraso_prom_6m", "facturas_tarde_12m",
             "reclamos_90d", "bajo_plan_3m", "pago_parcial_3m"]
m0 = pd.read_csv("datos/clientes-m00.csv")
prep = ColumnTransformer([("num", StandardScaler(), NUMERICAS),
                          ("cat", OneHotEncoder(handle_unknown="ignore"), ["metodo_pago"])])
modelo = make_pipeline(prep, LogisticRegression(max_iter=1000)).fit(m0, m0.mora_30d)
joblib.dump({"modelo": modelo, "version": "4", "columnas": NUMERICAS + ["metodo_pago"]},
            "modelo.joblib")

referencia = {}
for c in ["metodo_pago", "precio_plan"]:   # pocas opciones: proporción de cada valor
    referencia[c] = {"categorias": {str(k): v for k, v in m0[c].value_counts(normalize=True).items()}}
for c in [c for c in NUMERICAS if c != "precio_plan"]:   # 10 tramos por cuantiles
    cortes = sorted(set(np.quantile(m0[c], np.linspace(0, 1, 11)[1:-1]).tolist()))
    tramos = np.searchsorted(cortes, m0[c], side="right")
    referencia[c] = {"cortes": cortes,
                     "proporciones": (np.bincount(tramos, minlength=len(cortes) + 1) / len(m0)).tolist()}
json.dump(referencia, open("referencia.json", "w"), indent=2)
print("modelo.joblib y referencia.json listos")
```

Después, pídele al asistente el servicio: pega el prompt de servir de este capítulo y agrega «el modelo está en `modelo.joblib` (un diccionario con `modelo`, un pipeline de scikit-learn que recibe un DataFrame; `version` y `columnas`) en lugar del registro; agrega `GET /v1/monitoreo/deriva`, que calcula el PSI de cada variable de las predicciones registradas contra `referencia.json` (cortes y proporciones por tramo para las numéricas; proporción de cada valor, como texto, para `metodo_pago` y `precio_plan`), y corre en el puerto 8000». Levántalo con `uvicorn app:app --port 8000` y, en otra terminal con el entorno activado, guarda y corre este programa como `peticiones.py`:

```
"""Prueba el contrato del servicio: peticiones mal formadas y un mes de deriva."""
import csv, json, urllib.error, urllib.request

BASE = "http://127.0.0.1:8000"

def pedir(ruta, cuerpo=None):
    datos = json.dumps(cuerpo).encode() if cuerpo is not None else None
    req = urllib.request.Request(BASE + ruta, data=datos, headers={"Content-Type": "application/json"})
    try:
        with urllib.request.urlopen(req, timeout=10) as r:
            return r.status, json.load(r)
    except urllib.error.HTTPError as e:
        try:
            return e.code, json.loads(e.read() or b"{}")
        except ValueError:
            return e.code, {}
    except OSError:
        return 0, {}

BUENA = {"cliente_id": "20417", "antiguedad_meses": 30, "precio_plan": 30.0,
         "metodo_pago": "efectivo", "dias_atraso_prom_6m": 4.5, "facturas_tarde_12m": 1,
         "reclamos_90d": 0, "bajo_plan_3m": 0, "pago_parcial_3m": 0}
SIN_ATRASO = {k: v for k, v in BUENA.items() if k != "dias_atraso_prom_6m"}
CASOS = [
    ("normal", BUENA, 200),
    ("lista posicional", {"cliente_id": "1", "valores": [30, 30.0, "efectivo", 4.5, 1, 0, 0, 0]}, 422),
    ("campo con otro nombre", {**SIN_ATRASO, "dias_atraso": 4.5}, 422),
    ("valor imposible", {**BUENA, "dias_atraso_prom_6m": -5}, 422),
    ("tipo incorrecto", {**BUENA, "antiguedad_meses": "treinta"}, 422),
    ("campo de más", {**BUENA, "nombre": "Carmen Rojas"}, 422),
]
malos = 0
for nombre, cuerpo, espera in CASOS:
    codigo, resp = pedir("/v1/predecir", cuerpo)
    fallas = [] if codigo == espera else [f"código {codigo}, se esperaba {espera}"]
    if espera == 200 and not resp.get("version_modelo"):
        fallas.append("la respuesta no trae la versión del modelo")
    if espera == 422 and "error" not in resp and "detail" not in resp:
        fallas.append("el error no dice qué campo falló")
    malos += bool(fallas)
    print(f"[{'FALLA' if fallas else ' ok  '}] {nombre:22} {'; '.join(fallas)}")

ENTEROS = ["antiguedad_meses", "facturas_tarde_12m", "reclamos_90d", "bajo_plan_3m", "pago_parcial_3m"]
with open("datos/clientes-m09.csv", newline="") as f:   # 600 clientes del mes 9
    for i, fila in zip(range(600), csv.DictReader(f)):
        cuerpo = {c: (int(fila[c]) if c in ENTEROS else fila[c] if c in ("cliente_id", "metodo_pago")
                      else float(fila[c])) for c in BUENA}
        pedir("/v1/predecir", cuerpo)
codigo, deriva = pedir("/v1/monitoreo/deriva")
print("\nDeriva:", json.dumps(deriva, ensure_ascii=False) if codigo == 200 else f"sin endpoint (código {codigo})")
print(f"\n{len(CASOS) - malos} de {len(CASOS)} casos pasan")
```

1. Corre `python peticiones.py` contra el servicio del prompt completo. Anota qué casos fallan.
2. Abre el registro de predicciones que escribió el servicio (archivo o tabla, según lo que generó) y busca la petición normal: ¿tiene la versión del modelo y el `prediccion_id` que volvió en la respuesta?
3. Mira la salida de la deriva: qué variables superan 0,2 y cuáles no.
4. Repite con el servicio del prompt corto del principio del capítulo y compara.

**Qué observar:** con el prompt corto suelen fallar casi todos los casos: la respuesta normal no trae la versión, el `-5` recibe una probabilidad con un 200, los demás errores vuelven como 500 sin decir qué campo falló (o, si el servicio acepta una lista, predice con los valores en cualquier orden) y no hay deriva que consultar porque nada quedó registrado. Con el prompt completo, los errores vuelven como 422 que nombran el campo, cada predicción queda con su versión y la deriva del mes 9 señala `precio_plan` (el alza de tarifas del mes 7) y `metodo_pago` (la billetera, que el mes 0 no tenía) muy por encima de 0,2, mientras el resto queda estable. El cambio de relación del mes 6 no aparece en ninguna variable: es deriva de concepto, y solo se ve cuando llega la mora real. El programa de prueba no sabe cómo está escrito el servicio: prueba el contrato, así que sirve igual para la versión de hoy y para la que genere el próximo asistente.

> **En la práctica.** **El servicio de mora, segunda vuelta.** Con el archivo de instrucciones y los prompts del capítulo, la primera entrega del asistente pasó casi todo. Falló en dos puntos: calculaba `dias_atraso_prom_6m` con seis meses de calendario en lugar de importar `variables/`, que usa los últimos seis pagos (la diferencia entre entrenamiento y servicio de los capítulos 1 y 4, a punto de repetirse), y la prueba del modelo que no carga solo comprobaba que se escribiera un mensaje, no que `/salud` respondiera 503. Valeria le devolvió al asistente las dos fallas y agregó al archivo de instrucciones una línea: «una variable que existe en `variables/` nunca se recalcula en otro lugar».

## La idea clave

Un servicio de modelo no está listo porque responde. Está listo cuando cada entrada se valida contra un esquema, cada predicción lleva su versión y queda registrada, el cambio de modelo pasa por sombra y canario con condiciones de reversión escritas, y una alerta con umbral avisa antes de que el negocio note la degradación. El asistente construye lo que se le pide: se le pide por escrito, con un archivo de instrucciones, un prompt por etapa y pruebas que cualquier versión del código debe pasar.

## Pruébate

### Pruébate

- **¿Por qué el prompt de servir exige «campos por nombre, nunca una lista posicional»?**
  Respuesta: Porque con una lista, un cliente que manda los valores en otro orden recibe una predicción absurda sin ningún error. Con campos por nombre, un nombre que no coincide da 422.
- **¿Qué permite que la respuesta lleve la versión del modelo y que esa versión quede en el registro de predicciones?**
  Respuesta: Reconstruir el linaje de cada predicción, comparar versiones durante un canario y unir después la predicción con la mora real para medir el desempeño de cada versión.
- **¿Por qué el prompt de entrenamiento pide partir por fecha y no al azar?**
  Respuesta: Para evitar la fuga de datos: con una partición al azar el modelo se prueba con meses que ya vio, y su métrica promete más de lo que dará en producción.
- **En el prompt de monitoreo, ¿para qué sirve exigir que el umbral se supere dos días seguidos y agrupar las alertas?**
  Respuesta: Para que las alertas sirvan y no cansen: un día raro no dispara nada y un mismo problema llega en un solo mensaje.
- **¿Por qué el monitoreo abre una tarea de reentrenamiento en lugar de reentrenar y desplegar solo?**
  Respuesta: Porque el modelo nuevo debe ganarle al campeón y pasar una aprobación humana, como parte del gobierno del modelo.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la firma de un modelo (*model signature*) en MLflow y cómo se usa para validar la entrada al servirlo?
   Pista: busca «MLflow model signature input example».
2. ¿Qué es una prueba de contrato (*contract testing*) entre servicios y qué herramientas existen para escribirlas?
3. ¿Qué son Great Expectations y Pandera, y en qué se diferencian de validar cada petición con un esquema de Pydantic?
4. ¿Qué es un valor SHAP y cómo se podría agregar al registro de cada predicción sin multiplicar la latencia?

## Para saber más

### Para saber más

- [Rules of Machine Learning](https://developers.google.com/machine-learning/guides/rules-of-ml) · guía de Google para ingeniería de ML, en inglés
- [Registro de modelos de MLflow](https://mlflow.org/docs/latest/ml/model-registry/) · documentación, en inglés
- [FastAPI: cuerpo de la petición con Pydantic](https://fastapi.tiangolo.com/es/tutorial/body/) · documentación, en español
- [Aplicaciones con IA: prompts de producción](https://aaramirez.github.io/aplicaciones-con-ia/temario.html) · las plantillas para aplicaciones con LLM, curso del sitio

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
