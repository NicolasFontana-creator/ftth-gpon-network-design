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
