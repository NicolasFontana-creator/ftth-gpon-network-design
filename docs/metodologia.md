# Cómo empezar el despliegue

## 1. Partir del territorio y la demanda

El relevamiento visual de ocho manzanas en Paraná identificó acceso por cobre, HFC y fibra, además de ocupación de la infraestructura aérea. Se contaron 246 unidades potenciales. La selección de un trazado subterráneo responde a esas condiciones y a la posibilidad de reservar capacidad de canalización desde la primera obra. Fuentes: TP, §§ 1–2 y 4.1; [L.250 y G.984.1](referencias.md).

## 2. Separar cobertura, puertos activos y altas

| Penetración supuesta | Abonados de diseño, redondeados hacia arriba | Mínimo de puertos a 64 abonados/puerto |
|---|---:|---:|
| 40 % | 99 | 2 |
| 70 % | 173 | 3 |
| 100 % | 246 | 4 |

Se aplica techo dos veces: primero a 246 × penetración y después al cociente entre abonados y 64. Es un dimensionamiento agregado. Cada sector debe disponer de salidas de NAP conectadas a los puertos activos donde se produzcan las altas. La relación 1:64 es una decisión del proyecto. El ancho de banda del puerto se comparte entre abonados (TP, pp. 25–30).

## 3. Diseñar para el escenario final y equipar por sector

Trazar primero los recorridos comunes y las derivaciones a grupos de viviendas. Reservar en los ductos espacio para crecimiento y en las cámaras acceso para empalmes. Elegir la rama de cada divisor y comprobar tanto sensibilidad como sobrecarga antes de fijar el recorrido. Las decisiones físicas y ópticas se revisan en conjunto: cambiar una CTO modifica el tendido y las pérdidas posteriores. [Infraestructura civil](infraestructura-subterranea.md) · [Cálculos](presupuesto-optico.md).

El TP prevé cuatro fibras activas a plena cobertura, 16 CTO y hasta 32 NAP de ocho salidas (256 posiciones). Los planos de penetración distinguen la NAP inicial de la segunda NAP de expansión. En el escenario de 40 %, dos puertos son el mínimo agregado. Para materializarlo hay que distribuir las NAP entre los sectores activos y habilitar suficientes ramas: con solo una NAP por CTO en dos cascadas habría 2 × 4 × 8 = 64 salidas para 99 altas. Los planos de cobertura y la asignación puerto–fibra–CTO–NAP permiten resolver esa secuencia sin confundir posiciones previstas con bocas disponibles. Fuente: TP, pp. 62–72.

## 4. Pasar del diseño a la obra

Como paso ejecutivo, contrastar el trazado con servicios existentes, permisos locales y condiciones de cada cruce. Dimensionar la canalización y proyectar reservas antes de abrir la vía. Después vendrían el tendido, la identificación de fibras y la aceptación óptica por trayecto. Estas son etapas propuestas; la evidencia experimental del proyecto se limita al alcance del relevamiento visual. [Referencias de planta externa](referencias.md).
