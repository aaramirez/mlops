---
titulo: "Tabla de contenido"
curso: "IA en producción (MLOps)"
url: https://aaramirez.github.io/mlops/temario.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
