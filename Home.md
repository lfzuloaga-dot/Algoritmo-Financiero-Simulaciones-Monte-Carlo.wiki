
# Simulación Monte Carlo de Pérdidas por Aviones no Registrados

## Propósito

 Estimar pérdidas económicas por aviones no registrados, incorporando costos base, tasas financieras diarias (inflación y costo de oportunidad) y estacionalidad mensual, mediante simulación Monte Carlo.

## Índice

* Visión General

* Fundamentos Matemáticos

* Parámetros del Modelo

* Flujo del Algoritmo

* Pseudocódigo

* Complejidad Computacional

* Suposiciones y Alcances

* Validación y Calidad de Resultados

* Reproducibilidad

* Extensiones Sugeridas

* FAQ

## Visión General
El algoritmo utiliza simulación Monte Carlo para modelar pérdidas económicas por mes. Para cada mes, se ejecutan múltiples corridas donde se sortean días de atraso (5–30), se aplican ajustes financieros diarios (inflación y costo de oportunidad), y se pondera por un índice estacional mensual.
Salidas principales:

* Tabla de estadísticas por mes: mean, std, min, max, CV (%).
* Visualización boxplot por mes (distribución de pérdidas).

## Fundamentos Matemáticos

* Conversión de tasas anuales a diarias
rd=(1+rinflacioˊn)1365−1r_d = (1 + r_{\text{inflación}})^{\frac{1}{365}} - 1rd​=(1+rinflacion​)3651​−1
id=(1+rretorno)1365−1i_d = (1 + r_{\text{retorno}})^{\frac{1}{365}} - 1id​=(1+rretorno​)3651​−1

* Componentes financieros por simulación (para ddd días)

* Ajuste por inflación: Ainfl(d)=(1+rd)dA_{\text{infl}}(d) = (1 + r_d)^dAinfl​(d)=(1+rd​)d

* Costo de oportunidad (rendimiento dejado de percibir): Aoport(d)=(1+id)d−1A_{\text{oport}}(d) = (1 + i_d)^d - 1Aoport​(d)=(1+id​)d−1

* Pérdida por simulación

Sea Ctotal=Cr+CmC_{\text{total}} = C_r + C_mCtotal​=Cr​+Cm​, NNN el número de aviones, y ImesI_{\text{mes}}Imes​ el índice estacional:
* Perdida=N⋅Ctotal⋅(Ainfl(d)+Aoport(d))⋅Imes\text{Pérdida} = N \cdot C_{\text{total}} \cdot \big(A_{\text{infl}}(d) + A_{\text{oport}}(d)\big) \cdot I_{\text{mes}}Peˊrdida=N⋅Ctotal​⋅(Ainfl​(d)+Aoport​(d))⋅Imes​

## Parámetros del Modelo


* Costos base:

Cr (USD): costo de repuestos por avión.
Cm (USD): costo de mano de obra por avión.
N: número de aviones no registrados.

* Tasas anuales:

inflacion_anual (ej. 0.027 = 2.7%).
retorno_anual (ej. 0.053 = 5.3%).

* Estacionalidad:

iem_dict: diccionario {Mes: índice}.

*Simulación:

n_simulaciones: número de corridas por mes (ej. 1000).
días: valor entero sorteado en [5,30][5, 30][5,30].

## Pseudo-Codigo


INPUT: Cr, Cm, N, inflacion_anual, retorno_anual, iem_dict, n_simulaciones
CALC: rd = (1 + inflacion_anual)^(1/365) - 1
      id = (1 + retorno_anual)^(1/365) - 1
INIT: resultados = []

FOR each (mes, iem) in iem_dict:
    REPEAT n_simulaciones times:
        dias ← RandomInteger(5, 30)
        costo_total ← Cr + Cm
        A_infl ← (1 + rd)^dias
        A_oport ← (1 + id)^dias - 1
        factor_total ← A_infl + A_oport
        perdida ← N * costo_total * factor_total * iem
        resultados.APPEND({Mes: mes, Días: dias, Pérdida: perdida})

df_resultados ← DataFrame(resultados)
estadisticas ← GroupBy(df_resultados, Mes).Agg(mean, std, min, max)
estadisticas["CV (%)"] ← (std / mean) * 100
SORT estadisticas BY mean DESC
PLOT boxplot df_resultados (x=Mes, y=Pérdida)

## Suposiciones y Alcances

* Los días de atraso se modelan con distribución uniforme discreta en [5,30][5, 30][5,30].
* El impacto financiero se asume aditivo entre ajuste por inflación y costo de oportunidad.
* La estacionalidad se aplica como un factor multiplicativo independiente del tiempo.
* El modelo no incorpora correlaciones entre meses ni cambios estructurales de mercado.

## Validación y Calidad de Resultados

* Reproducibilidad: fijar semilla np.random.seed(42) antes de sortear días.
* Estabilidad estadística: aumentar n_simulaciones hasta que la media y el CV converjan.
* Sanidad de estadísticas: evitar CV extremadamente altos sin justificación; revisar outliers por mes.
* Backtesting básico: comparar medias estimadas con pérdidas observadas históricas por mes (si están disponibles).

# Reproducibilidad 

Cr: 20000
Cm: 800
N: 2
inflacion_anual: 0.027
retorno_anual: 0.053
n_simulaciones: 1000
dias_min: 5
dias_max: 30
seed: 42

# FAQ
* ¿Por qué sumar inflación y costo de oportunidad?
Representan dos fuentes de encarecimiento independientes: el precio relativo (inflación) y el rendimiento dejado de percibir (oportunidad).
* ¿Qué significa el CV (%)?
El coeficiente de variación mide la variabilidad relativa: CV=σμ×100\text{CV} = \frac{\sigma}{\mu} \times 100CV=μσ​×100. Útil para comparar dispersión entre meses con diferentes medias.
* ¿Cuántas simulaciones son suficientes?
Depende de la estabilidad de tus métricas. Comienza con 1000 y aumenta hasta que la media por mes cambie marginalmente (p.ej., <1%).
* ¿Cómo interpreto el boxplot?
Observa mediana, rango intercuartílico y outliers. Meses con mayor mediana y dispersión son más riesgosos.

