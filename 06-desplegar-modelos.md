---
titulo: "Desplegar modelos: *shadow*, canario y pruebas A/B"
curso: "IA en producción (MLOps)"
posicion: "Capítulo 06 de 11"
url: https://aaramirez.github.io/mlops/06-desplegar-modelos.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
