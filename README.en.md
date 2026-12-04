# Underground FTTH/GPON access network in Paraná

[Español](README.md)

**Academic design · Telephony · Electronic Engineering, UTN Facultad Regional Paraná · Nicolás Nahuel Fontana**

A survey of eight city blocks identified 223 homes and 23 businesses or warehouses. The proposed underground network serves this potential demand without adding overhead cables. Each GPON port feeds four cascaded distribution terminals. The first three divert part of the incoming power to local customers and carry the remainder towards the next terminal.

![One feeder fibre serving four cascaded terminals with local distribution and expansion branches](assets/diagramas/arquitectura.svg)

The design uses a TP-Link DS-P7001-08 OLT, C+ optical modules and XC220-G3v V2 subscriber ONTs. At full take-up, four ports provide 256 potential connections for 246 premises. Coverage scenarios and received powers are design estimates. MATLAB was used to plot the calculated levels. The field survey concerns existing infrastructure.

**Technical documentation in Spanish**

- [Demand, port sizing and deployment sequence](docs/metodologia.md)
- [Equipment, passive network and splitter architecture](docs/arquitectura.md)
- [Bidirectional optical power budget and arithmetic checks](docs/presupuesto-optico.md)
- [Underground routes, chambers and service drops](docs/infraestructura-subterranea.md)
- [Project sources and standards by design decision](docs/referencias.md)

[View the project in Engineering Portfolio](https://nicolasfontana-creator.github.io/engineering-portfolio/en/projects/ftth-gpon/)
