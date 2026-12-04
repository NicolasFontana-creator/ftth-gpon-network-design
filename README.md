# Red de acceso FTTH/GPON en Paraná

[English](README.en.md)

**Diseño académico · Telefonía · Ingeniería Electrónica, UTN Facultad Regional Paraná · Nicolás Nahuel Fontana**

En ocho manzanas se relevaron **223 viviendas y 23 comercios o galpones**. Para atender la demanda sin aumentar la ocupación aérea, el proyecto propone una planta externa subterránea con distribución óptica asimétrica. La decisión central es cuánto derivar en cada esquina para atender a los abonados locales y cuánta potencia conservar para los siguientes.

![Recorrido de una fibra desde la OLT hasta cuatro CTO, con una NAP inicial y otra de expansión por caja](assets/diagramas/arquitectura.svg)

**Cómo leer el esquema.** Seguí la línea de continuidad entre cajas. Los porcentajes se aplican a la potencia que llega a cada divisor. Por ejemplo, en CTO3 sigue el 55 % hacia CTO4 y el 45 % alimenta la división local. La misma ODN transporta el tráfico ascendente en sentido inverso.

| Pregunta de diseño | Documento |
|---|---|
| ¿Dónde empezar y cuándo ampliar? | [Demanda, puertos y secuencia de despliegue](docs/metodologia.md) |
| ¿Qué equipos y elementos componen un recorrido? | [OLT, ODN, ONU/ONT y arquitectura](docs/arquitectura.md) |
| ¿Qué margen queda en cada sentido? | [Presupuesto óptico por CTO](docs/presupuesto-optico.md) |
| ¿Dónde ubicar cámaras, ductos y acometidas? | [Diseño subterráneo](docs/infraestructura-subterranea.md) |
| ¿Qué decisión respalda cada recomendación? | [Fuentes y normas por sección](docs/referencias.md) |

**Método y alcance.** El trabajo combina relevamiento visual, planos de cobertura, dimensionamiento por escenarios y cálculo de pérdidas por rama. MATLAB se utilizó para representar los niveles calculados (TP, pp. 56–57). La infraestructura observada pertenece al relevamiento; el nuevo trazado, los equipos y los niveles de potencia corresponden a la propuesta académica. El presupuesto documenta cálculos, sin atribuirles carácter de medición o simulación de campo.

[Ver el trabajo en Engineering Portfolio](https://nicolasfontana-creator.github.io/engineering-portfolio/proyectos/ftth-gpon/)
