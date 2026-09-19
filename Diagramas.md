# DIAGRAMA DE CLASES APLICACIÓN DE GESTIÓN DE DRONES

### Quinto diagrama UML (actividad 6)

<img width="1000" height="1273" alt="as drawio" src="https://github.com/user-attachments/assets/d6d1e023-1f3f-4d0f-9e36-aadf7578187b" />

### Cuarto diagrama UML (actividad 5)

<img width="1000" height="1273" alt="UMLL drawio" src="https://github.com/user-attachments/assets/5f3085d5-2ad3-4ffc-8559-2384b3a02141" />

# Diagrama de Clases — Modelo y Servicios

El sistema está organizado principalmente en los paquetes `modelo` y `servicios`.
Las clases del paquete `modelo` representan las entidades principales del sistema, mientras que `servicios` contiene la lógica para crear, construir, clonar y gestionar los drones, además de los patrones de diseño implementados.

---

## 1. Paquete `co.edu.poli.sw2.modelo`

El paquete `modelo` contiene las clases que representan los elementos principales del sistema: drones, misiones, pilotos y sensores.

### Dron

`Dron` es la clase base de los diferentes tipos de drones del sistema. Es una clase abstracta que contiene los atributos y comportamientos comunes de los drones.

`Agricultura` y `Vigilancia` heredan de `Dron`, por lo que cada una representa un tipo especializado de dron y agrega sus propias características.

- **Agricultura** → hereda de `Dron` y agrega `capacidadTanque`.
- **Vigilancia** → hereda de `Dron` y agrega `deteccionTermica`.

### Mision — Dron

Existe una relación de **composición** entre `Mision` y `Dron`.

Una misión está compuesta por uno o varios drones. Los drones forman parte de la misión y se gestionan desde ella mediante una lista de drones.

```
Mision *-- Dron
```

### Dron — Sensor

Existe una relación de **composición** entre `Dron` y `Sensor`.

Un dron puede tener varios sensores, los cuales forman parte de su configuración.

```
Dron *-- Sensor
```

### Piloto — Dron

Existe una **asociación** entre `Piloto` y `Dron`.

El piloto puede tener un dron asignado y el dron mantiene la referencia al piloto que lo controla.

```
Piloto -- Dron
```

### Dron — ControlDron

`Dron` mantiene una relación con la interfaz `ControlDron`, que permite separar el dron de la forma en que se realiza su control.

Esta relación es utilizada por el **patrón Bridge**, permitiendo que un dron pueda trabajar con diferentes mecanismos de control.

---

## 2. Paquete `co.edu.poli.sw2.servicios`

El paquete `servicios` contiene la lógica de negocio y los patrones de diseño utilizados para la creación, construcción, clonación y gestión de los drones.

Dentro de este paquete la implementación está organizada en diferentes subcarpetas.

### 2.1. Carpeta `factory`

En esta carpeta se implementa el **patrón Factory**.

#### DronFactory

`DronFactory` es la fábrica base encargada de definir la creación de los drones.

A partir de ella existen dos fábricas concretas:

- `AgriculturaFactory`
- `VigilanciaFactory`

#### AgriculturaFactory — DronFactory

`AgriculturaFactory` hereda de `DronFactory` y se encarga exclusivamente de crear objetos `Agricultura`.

```
AgriculturaFactory --|> DronFactory
AgriculturaFactory ..> Agricultura
```

#### VigilanciaFactory — DronFactory

`VigilanciaFactory` hereda de `DronFactory` y se encarga exclusivamente de crear objetos `Vigilancia`.

```
VigilanciaFactory --|> DronFactory
VigilanciaFactory ..> Vigilancia
```

De esta manera, cada tipo de dron tiene su propia fábrica y se evita concentrar la creación de todos los drones en una sola clase.

### 2.2. Carpeta `builder`

En esta carpeta se implementa el **patrón Builder** mediante la clase `DronBuilder`.

#### DronBuilder — Dron

`DronBuilder` se encarga de construir un objeto `Dron` de manera progresiva.

El Builder permite establecer los diferentes atributos del dron mediante métodos como serial, modelo, fabricante, peso y otras características antes de generar el objeto final mediante `build()`.

```
DronBuilder ..> Dron
```

#### DronBuilder — DronFactory

El Builder delega la creación final del dron a la Factory correspondiente.

Esto permite que el Builder se encargue de configurar el objeto, mientras que Factory se encarga de crear el tipo concreto de dron.

```
DronBuilder ..> DronFactory
```

De esta forma, ambos patrones trabajan conjuntamente, pero mantienen responsabilidades diferentes.

### 2.3. Carpeta `prototype`

En esta carpeta se implementa el **patrón Prototype** mediante `DronPrototypeManager`.

#### DronPrototypeManager — Dron

El `DronPrototypeManager` mantiene un registro de drones que pueden utilizarse como prototipos.

```
DronPrototypeManager o-- Dron
```

La relación permite almacenar los drones utilizados como modelos para realizar posteriormente copias.

#### DronPrototypeManager — DronFactory

Para generar los clones, el administrador utiliza las fábricas correspondientes.

```
DronPrototypeManager ..> DronFactory
```

De esta manera, Prototype permite crear nuevos drones a partir de drones existentes, evitando tener que construir completamente el objeto desde cero.

### 2.4. Carpeta `dao`

En esta carpeta se encuentran las clases encargadas del acceso a la base de datos y se implementa el **patrón Singleton**.

#### DronDAOImpl — GenericDAO

`DronDAOImpl` implementa la interfaz genérica `GenericDAO`, proporcionando las operaciones necesarias para guardar, eliminar, buscar, listar y actualizar drones.

```
DronDAOImpl ..|> GenericDAO
```

#### DronDAOImpl — ConexionBD

`DronDAOImpl` utiliza `ConexionBD` para obtener y administrar la conexión con la base de datos.

```
DronDAOImpl ..> ConexionBD
```

#### ConexionBD — ConexionBD

`ConexionBD` implementa el **patrón Singleton**.

Su constructor es privado y posee una instancia estática. El método `getInstancia()` controla el acceso a dicha instancia y retorna siempre la misma instancia de `ConexionBD`.

```
ConexionBD --> ConexionBD
```

Esto garantiza que el sistema trabaje con una única instancia para administrar la conexión a la base de datos.

### 2.5. Carpeta `bridge`

En esta carpeta se implementa el **patrón Bridge**.

#### ControlDron

`ControlDron` define las operaciones de control que puede realizar un dron.

Existen dos implementaciones concretas:

- `ControlBasico`
- `ControlAutonomo`

#### ControlBasico — ControlDron

`ControlBasico` implementa la interfaz `ControlDron` y proporciona una forma básica de controlar el dron.

```
ControlBasico ..|> ControlDron
```

#### ControlAutonomo — ControlDron

`ControlAutonomo` también implementa `ControlDron`, pero proporciona un mecanismo de control autónomo.

```
ControlAutonomo ..|> ControlDron
```

#### Dron — ControlDron

`Dron` mantiene una referencia a `ControlDron`, permitiendo cambiar el mecanismo de control sin modificar la estructura principal de `Dron`.

Esto permite separar la abstracción del dron de su implementación de control.

### 2.6. Carpeta `decorator`

En esta carpeta se implementa el **patrón Decorator**.

#### ComponenteDron

`ComponenteDron` define la operación común utilizada para representar la descripción del dron.

#### DronBase — ComponenteDron

`DronBase` implementa `ComponenteDron` y representa el componente concreto inicial sobre el cual se pueden agregar funcionalidades.

```
DronBase ..|> ComponenteDron
```

Además, `DronBase` mantiene una referencia a un objeto `Dron`.

```
DronBase --> Dron
```

#### BateriaAdicional — ComponenteDron

`BateriaAdicional` implementa `ComponenteDron` y funciona como un decorador que permite agregar información o funcionalidad adicional al dron.

```
BateriaAdicional ..|> ComponenteDron
```

El decorador mantiene una referencia al componente que está envolviendo.

```
BateriaAdicional o-- ComponenteDron
```

Esto permite agregar funcionalidades al dron de forma dinámica sin modificar directamente la clase original.

---

## Resumen de relaciones

| Paquete | Clase origen | Relación | Clase destino |
|---|---|---|---|
| Modelo | Agricultura | Herencia | Dron |
| Modelo | Vigilancia | Herencia | Dron |
| Modelo | Mision | Composición | Dron |
| Modelo | Dron | Composición | Sensor |
| Modelo | Piloto | Asociación | Dron |
| Modelo | Dron | Asociación | ControlDron |
| Factory | AgriculturaFactory | Herencia | DronFactory |
| Factory | VigilanciaFactory | Herencia | DronFactory |
| Factory | AgriculturaFactory | Creación | Agricultura |
| Factory | VigilanciaFactory | Creación | Vigilancia |
| Builder | DronBuilder | Dependencia | Dron |
| Builder | DronBuilder | Dependencia | DronFactory |
| Prototype | DronPrototypeManager | Agregación | Dron |
| Prototype | DronPrototypeManager | Dependencia | DronFactory |
| DAO | DronDAOImpl | Implementación | GenericDAO |
| DAO | DronDAOImpl | Dependencia | ConexionBD |
| Singleton | ConexionBD | Autoasociación | ConexionBD |
| Bridge | ControlBasico | Implementación | ControlDron |
| Bridge | ControlAutonomo | Implementación | ControlDron |
| Decorator | DronBase | Implementación | ComponenteDron |
| Decorator | BateriaAdicional | Implementación | ComponenteDron |
| Decorator | BateriaAdicional | Agregación | ComponenteDron |
| Decorator | DronBase | Asociación | Dron |

### Tercer diagrama UML
<img width="1430" height="1577" alt="Diagrama uml 3 drawio" src="https://github.com/user-attachments/assets/dda66184-114b-46ff-8f03-65f40ad7bfa9" />

### Segundo diagrama UML

<img width="895" height="654" alt="Diagrama sin título-Página-2 drawio" src="https://github.com/user-attachments/assets/5f6c34e8-33f0-47db-a4d5-dacaf48026ce" />

### Primer diagrama UML de clases

<img width="599" height="381" alt="diagrama c" src="https://github.com/user-attachments/assets/ed4176cc-0f64-440e-88ee-45c3dc179605" />