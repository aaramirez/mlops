---
titulo: "Monitoreo: deriva de datos y de concepto"
curso: "IA en producción (MLOps)"
posicion: "Capítulo 07 de 11"
url: https://aaramirez.github.io/mlops/07-monitoreo.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
