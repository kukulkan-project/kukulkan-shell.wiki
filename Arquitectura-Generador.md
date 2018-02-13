En esta sección se describen los principales elementos que conforman a un generador, utilizando la arquitectura de implementación kukulkan.

Un generador, está compuesto de dos elementos principales:

1. Código del generador.
2. Plantillas del generador.

### La arquitectura Lógica del componente

La arquitectura lógica se representa con dos vista, mismas que corresponden al código del generador y las plantillas del generador.

#### Código del generador
![Código fuente](https://github.com/kukulkan-project/resources/blob/master/plugin-source-code.png)

#### Plantillas del generador
![login-model](https://github.com/kukulkan-project/resources/blob/master/plugin-resources.png)

### Arquitectura Física del componente

La arquitectura física del componente, se representa con una vista de carpetas, misma que representa la estructura de un proyecto estándar:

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