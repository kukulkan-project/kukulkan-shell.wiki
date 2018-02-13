En esta sección se describen los principales elementos que conforman a un generador, utilizando la arquitectura de implementación kukulkan.

Un generador, está compuesto de dos elementos principales:

1. Código del generador.
2. Plantillas del generador.

El diagrama lógico de la arquitectura se muestra a continuación:


La estructura de un proyecto estándar, para la implementación de un generador,se muestra a continuación.

```
├───.mvn
│   └───wrapper
└───src
    ├───main
    │   ├───java
    │   │   └───mx
    │   │       └───infotec
    │   │           └───dads
    │   │               └───kukulkan
    │   │                   └───shell
    │   │                       ├───commands
    │   │                       ├───config
    │   │                       ├───generator
    │   │                       ├───template
    │   │                       └───util
    │   └───resources
    │       └───templates
    │           └───<templateNameRoot>
    └───test
        └───resources
```
El componente está conformado por cinco capas; commands, config, generator, útil y template. A continuación, se describe cada una de ellas y los elementos que los conforman: