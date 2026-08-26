# Patrón Factory — Creación de Drones

## Ubicación en el proyecto

```
co.edu.poli.sw2.Servicio.DronFactory
```

## Objetivo

Centralizar la construcción de las subclases concretas de `Dron` (`Agricultura`, `Vigilancia`), de modo que ninguna otra capa del sistema (Vista, Controlador, DAO) necesite conocer directamente esas subclases ni decidir cuál instanciar con `new`.

## ¿Por qué se necesita?

`Dron` es una clase **abstracta**. El Controlador o el DAO reciben un `TipoDron` (enum: `AGRICULTURA`, `VIGILANCIA`) y necesitan obtener el objeto concreto correspondiente, sin acoplarse a `Agricultura` o `Vigilancia` directamente.


## Dónde se usa

- **`DronControlador.registrarDron(...)`**: construye el objeto antes de guardarlo, según el tipo elegido en la Vista.
- **`DronDAOImpl.mapearDron(ResultSet rs)`**: al leer una fila de la base de datos, la columna discriminadora `tipo` determina qué subclase reconstruir — el DAO nunca hace `new Agricultura(...)` directamente, siempre delega en la fábrica.

## Beneficio concreto en este proyecto

Si en el futuro se agrega un nuevo tipo de dron (por ejemplo `Transporte`), solo se modifica `DronFactory` y la clase nueva — el DAO, el Controlador y la Vista no cambian su lógica de creación.
