# Arquitectura y equipamiento elegido

![Recorrido óptico representativo](../assets/diagramas/arquitectura.svg)

| Tramo | Selección del TP y función |
|---|---|
| Central · OLT | TP-Link DS-P7001-08, ocho puertos GPON. Hasta cuatro se habilitan en el escenario final. Cada puerto activo utiliza un SFP TP-Link DS-PMA-C+ de clase C+. |
| ODN · alimentación | ODF interno de 19 pulgadas con terminación SC/UPC, feeder subterráneo de 12 fibras monomodo y 1,66 km, y segundo punto de distribución SC/APC. A plena cobertura quedan ocho fibras de reserva. |
| ODN · distribución | CTO con divisores 1×2 y cajas NAP independientes con PLC 1×8 y salidas SC/APC. La CTO organiza el reparto troncal/local; la NAP ofrece las salidas para acometidas. |
| Abonado · ONU/ONT | TP-Link XC220-G3v V2, terminal del abonado considerada clase B+ en el cálculo. ONU es el término general y ONT identifica aquí la terminación instalada en la vivienda o comercio. |

**ODN** (*Optical Distribution Network*) designa el conjunto pasivo entre OLT y ONT. La unidad de FTTH incluye distribuidores, cables, splitters, empalmes, conectores y elementos de planta externa (unidad, pp. PDF 128–131). El TP define los equipos concretos (pp. 29–39 y 68–71).

| CTO | Continuidad hacia la siguiente | Derivación |
|---|---:|---|
| 1 | 80 % | 20 % hacia 50/50 local |
| 2 | 70 % | 30 % hacia 50/50 local |
| 3 | 55 % | 45 % hacia 50/50 local |
| 4 | Fin de cascada | Un solo 50/50 terminal hacia las dos NAP |

Los porcentajes son fracciones nominales de la potencia incidente. En el balance se usa la pérdida de inserción real adoptada por salida. Así, aunque CTO4 está al final, su recorrido evita una etapa de derivación asimétrica local y tiene la potencia calculada más alta de los cuatro.

**Normas vinculadas.** L.250 orienta la elección topológica; G.984.1, las características generales GPON; G.984.2, la caracterización de las interfaces ópticas. IEC 60794-3-10 es la referencia de cable exterior citada por el TP, no un modelo comercial. [Fuentes y enlaces](referencias.md).
