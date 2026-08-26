<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Manejo de Excepciones</h1>
<h2>Principio de diseño</h2>
<p>Ningún error técnico (SQL, conexión, restricciones de base de datos) debe imprimirse por consola ni llegar como excepción cruda hasta la Vista. Todo error se traduce en un mensaje legible antes de mostrarse al usuario.</p>
<h2>Flujo del manejo de errores</h2>
<pre><code>PostgreSQL (SQLException)
        ↓
DronDAOImpl envuelve el error → ServicioException (conserva el SQLSTATE)
        ↓
DronControlador traduce el error → OperacionFallidaException (mensaje legible)
        ↓
DronVista captura OperacionFallidaException → muestra un Alert al usuario
</code></pre>
<h2>Clases involucradas</h2>

Clase | Rol
-- | --
ServicioException | Envuelve fallos técnicos de JDBC (SQLException), conserva el código SQLSTATE para diagnosticar el tipo de fallo (duplicado, violación de regla, referencia inválida).
OperacionFallidaException | Excepción de negocio, con mensaje ya redactado para el usuario final.
DronControlador.traducir(...) | Convierte ServicioException en OperacionFallidaException, según el código SQLSTATE.
DronVista.mostrarAlerta(...) | Muestra el mensaje en un Alert de JavaFX — el usuario nunca ve una traza técnica.


<h2>Validaciones de negocio (antes de tocar la base de datos)</h2>
<p><code>DronControlador.validarDatosComunes(...)</code> verifica, sin necesidad de llegar a SQL:</p>
<ul>
<li>Serial no vacío.</li>
<li>Modelo no vacío.</li>
<li>Fabricante no vacío.</li>
<li>Peso no negativo.</li>
</ul>

</body>
</html>