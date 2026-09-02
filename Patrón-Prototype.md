# Patrón Prototype — Duplicación de Drones

## Ubicación en el proyecto

```
co.edu.poli.sw2.servicios.DronPrototypeManager
```

## Objetivo

Permitir duplicar un `Dron` ya existente — o una configuración guardada como plantilla — sin tener que rellenar el formulario de alta desde cero ni conocer los detalles internos del subtipo que se está copiando.

## ¿Por qué se necesita?

Es común dar de alta un dron muy parecido a uno que ya existe (por ejemplo, "otro dron de vigilancia nocturna igual al de siempre"). Copiar los datos manualmente en la Vista implicaría conocer todos los atributos de cada subtipo. `DronPrototypeManager` centraliza esa copia en un solo lugar, y garantiza que ciertos datos **nunca** se arrastren de forma incorrecta: el `id` (pertenece a la fila original en la base de datos) y el piloto asignado (la columna `piloto_id` es `UNIQUE`, así que copiarla le robaría el piloto al original).

## Dónde se usa

* **`obtenerClon(clave)`:** entrega una copia de una plantilla registrada previamente (por ejemplo, "fumigador estándar"), lista para editar y guardar como dron nuevo.
* **`clonar(dron)`:** usado por la Vista para duplicar directamente el dron seleccionado en la tabla, sin necesidad de que esté registrado como plantilla.
* **`registrar(clave, dron)`:** guarda una configuración base para reutilizarla más adelante; internamente también usa `clonar(...)`, así que la plantilla guardada nunca se ve afectada si el dron original cambia después.

## Beneficio concreto en este proyecto

Si se agrega un nuevo subtipo de dron (por ejemplo `Transporte`), solo se actualiza el `switch` de `copiarAtributos()` dentro de `DronPrototypeManager` para incluir sus atributos propios. La Vista y el Controlador que llaman a `clonar(...)` u `obtenerClon(...)` no cambian: siguen recibiendo un `Dron` copiado sin saber de qué subtipo concreto se trata.