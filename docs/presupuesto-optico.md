# Presupuesto de enlace por recorrido

**Método.** Para cada abonado se suman en dB las pérdidas de las ramas efectivamente atravesadas. Potencia recibida [dBm] = potencia transmitida [dBm] − pérdida del camino [dB]. El margen por sensibilidad es la potencia recibida mínima menos la sensibilidad. La holgura frente a sobrecarga es el umbral de sobrecarga menos la potencia recibida máxima. Marco de interfaces: [UIT-T G.984.2](referencias.md). Método docente: unidad FTTH, «ODN – Cálculo de Enlace», p. PDF 120. Valores de diseño: TP final, pp. 42–56.

| Sentido | Transmisor mín. / máx. | Receptor | Sensibilidad / sobrecarga |
|---|---|---|---|
| Bajada | OLT C+, +3 / +7 dBm | ONT B+ | −27 / −8 dBm |
| Subida | ONT B+, +0,5 / +5 dBm | OLT C+ | −32 / −12 dBm |

El TP usa un coeficiente único de 0,35 dB/km en el feeder en ambos sentidos. El presupuesto no desglosa el coeficiente por longitud de onda. Se omiten las pequeñas longitudes individuales entre CTO. La reserva de diseño exigida es 3 dB; su comprobación en el modelo no sustituye la medición del enlace instalado.

## Pérdidas del modelo

| Elemento | Pérdida adoptada |
|---|---:|
| ODF en central y conexión/fusión del segundo punto | 1 + 1 dB |
| Feeder | 1,66 km × 0,35 dB/km ≈ 0,58 dB |
| Divisor 80/20, salidas 80 y 20 % | 1,3 / 7,4 dB |
| Divisor 70/30, salidas 70 y 30 % | 1,9 / 5,8 dB |
| Divisor 55/45, salidas 55 y 45 % | 3,1 / 4,0 dB |
| Salida 50/50, salida 1×8 y conexión final | 3,6 + 11 + 0,5 dB |

**Ejemplo CTO1:** 1 + 0,58 + 1 + 7,4 + 3,6 + 11 + 0,5 = 25,08 dB. En bajada mínima, +3 − 25,08 = −22,08 dBm. El margen de 4,92 dB supera por 1,92 dB la reserva requerida.

## Resultados recalculados con los supuestos del TP

| CTO | Pérdida (dB) | Bajada mín. / máx. (dBm) | Margen sensibilidad / sobrecarga (dB) | Subida mín. / máx. (dBm) | Margen sensibilidad / sobrecarga (dB) |
|---|---:|---|---|---|---|
| 1 | 25,08 | −22,08 / −18,08 | 4,92 / 10,08 | −24,58 / −20,08 | 7,42 / 8,08 |
| 2 | 24,78 | −21,78 / −17,78 | 5,22 / 9,78 | −24,28 / −19,78 | 7,72 / 7,78 |
| 3 | 24,88 | −21,88 / −17,88 | 5,12 / 9,88 | −24,38 / −19,88 | 7,62 / 7,88 |
| 4 | 23,98 | −20,98 / −16,98 | 6,02 / 8,98 | −23,48 / −18,98 | 8,52 / 6,98 |

**Trazabilidad de dos diferencias.** Para CTO3, el TP informa −24,3 dBm y 7,7 dB en subida mínima (pp. 52 y 54). Su propia suma da −21,8 − 1 − 0,58 − 1 = −24,38 dBm y 7,62 dB. Para CTO4, la p. 56 informa una holgura de 7,98 dB en subida máxima. Con los valores allí indicados, −12 − (−18,98) = 6,98 dB. Ambas correcciones conservan el cumplimiento del criterio académico de 3 dB. CTO1 condiciona la sensibilidad y CTO4 queda más cerca de la sobrecarga en ambos sentidos.

## Interpretación de las gráficas del presupuesto óptico

Cada punto representa el **nivel calculado en el receptor** para el recorrido asociado a una CTO. La curva con círculos corresponde a la potencia mínima de transmisión y la curva con cuadrados, a la máxima. La franja sombreada delimita la ventana del receptor. La separación vertical respecto de cada límite se expresa en dB.

### Bajada · OLT C+ → ONT B+

![Ilustración 46. Potencia calculada en las ONT de CTO1 a CTO4 para una OLT que transmite a +3 y +7 dBm.](../assets/graficas/presupuesto-bajada.png)

Con la OLT a **+3 dBm**, la ONT asociada a **CTO1** recibe el nivel más bajo, **−22,08 dBm**. Queda **4,92 dB** por encima de la sensibilidad de −27 dBm. Al elevar la transmisión a **+7 dBm**, la curva sube 4 dB en todos los recorridos. El punto más próximo a la sobrecarga es la ONT de **CTO4**, con **−16,98 dBm**, todavía **8,98 dB** por debajo del límite de −8 dBm.

### Subida · ONT B+ → OLT C+

![Ilustración 47. Potencia calculada en la OLT al transmitir desde la ONT de cada CTO a +0,5 y +5 dBm.](../assets/graficas/presupuesto-subida.png)

En este sentido el receptor es siempre la **OLT**. El eje horizontal identifica desde qué rama transmite la ONT. A **+0,5 dBm**, la rama de **CTO1** entrega **−24,58 dBm** en la central y deja **7,42 dB** sobre la sensibilidad de −32 dBm. A **+5 dBm**, la rama de **CTO4** entrega el nivel más alto, **−18,98 dBm**, con **6,98 dB** de holgura frente a la sobrecarga de −12 dBm.

En ambas gráficas, CTO4 entrega más potencia que CTO1 pese a ocupar el último lugar de la cascada. La explicación está en los divisores que atraviesa cada recorrido: la pérdida total calculada baja de **25,08 dB** en CTO1 a **23,98 dB** en CTO4. Esa diferencia de **1,10 dB** también se observa entre los extremos de cada curva.
