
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