# Patrón Builder — Construcción de Drones

## Ubicación en el proyecto

```
co.edu.poli.sw2.servicios.DronBuilder
```

## Objetivo

Construir un `Dron` paso a paso, mediante llamadas con nombre, en lugar de un constructor con múltiples parámetros posicionales.

## ¿Por qué se necesita?

`Dron` tiene siete datos, pero no todos aplican a todos los subtipos (por ejemplo, `capacidadTanque` solo es de `Agricultura`). Un constructor con la lista completa de parámetros es fácil de equivocar: basta con intercambiar dos cadenas contiguas (`modelo` y `fabricante`) para guardar el dato en el campo equivocado, sin que el compilador lo detecte. El Builder reemplaza esa lista por métodos como `conSerial(...)`, `conModelo(...)`, `conPeso(...)`, donde cada dato se ve junto a su significado.

## Dónde se usa

* **Alta de un dron nuevo desde la Vista:** el formulario de registro arma el `Dron` llamando a los métodos `con...()` en el orden que el usuario va llenando, y termina con `build()`.
* **`build()` delega en `AgriculturaFactory` o `VigilanciaFactory`** según el `TipoDron` indicado — el Builder no construye ninguna subclase por su cuenta, solo reúne y valida los datos.
* **`validar()`** se ejecuta dentro de `build()` antes de instanciar nada, así nunca existe un dron a medio construir.

## Beneficio concreto en este proyecto

Si se agrega un dato nuevo a `Dron` (por ejemplo `numeroSerieMotor`), solo se agrega un método `con...()` más al Builder. El código que ya usa `DronBuilder` para los datos existentes no se rompe, porque cada dato se fija con su propio método y no por posición.

---

# Patrón Prototype — Duplicación de Drones

## Ubicación en el proyecto

```
co.edu.poli.sw2.servicios.DronPrototypeManager
```

## Objetivo

Permitir duplicar un `Dron` ya existente — o una configuración guardada como plantilla — sin tener que rellenar el formulario de alta desde cero ni conocer los detalles internos del subtipo que se