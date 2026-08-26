# Patrón Singleton — Conexión a Base de Datos
### Ubicación en el proyecto
`co.edu.poli.sw2.Config.ConexionBD`

### Objetivo
Garantizar que exista una única instancia de conexión
## Cómo se implementó
1. Constructor privado: nadie puede instanciar ConexionBD directamente con new.
1. Instancia estática privada: private static ConexionBD instancia;
1. Configuración externa: la URL, usuario y contraseña se leen desde un archivo .env.
### Evidencia de prueba

Se verificó con una prueba de integración JUnit `(ConexionBDTest)` que:

La conexión obtenida no es nula y está abierta.
Dos llamadas consecutivas a getInstancia() devuelven la misma instancia, confirmando que el patrón Singleton funciona correctamente.
<img width="916" height="146" alt="image" src="https://github.com/user-attachments/assets/8342abac-9d8d-460c-92a6-32175337394c" />
