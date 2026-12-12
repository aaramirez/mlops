---
titulo: "Reentrenamiento y gobierno del modelo"
curso: "IA en producción (MLOps)"
posicion: "Capítulo 08 de 11"
url: https://aaramirez.github.io/mlops/08-reentrenamiento.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
