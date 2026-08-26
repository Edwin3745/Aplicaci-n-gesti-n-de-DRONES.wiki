# Patrón Singleton — Conexión a Base de Datos 
### 19/08/2026 - 26/08/2026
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


# conexión con PostgreSQL 
### 12/08/2026 - 19/08/2026
Se presenta la evidencia y documentación de las pruebas realizadas para verificar la conexión de la aplicación con la base de datos PostgreSQL previamente creada. El objetivo es comprobar que la información gestionada desde la interfaz gráfica se almacena, consulta y elimina correctamente directamente en la base de datos.

Para validar el funcionamiento de la conexión y las operaciones CRUD, se realizaron las siguientes pruebas:

## Verificación inicial de la base de datos:
<img width="600" height="143" alt="image" src="https://github.com/user-attachments/assets/ff900769-8d2f-4006-85c6-647718086ba8" />

## Visualización de los datos en la interfaz gráfica:
<img width="600" height="420" alt="image" src="https://github.com/user-attachments/assets/9a30c760-86e2-4a54-b008-2cd843b5f9ff" />

## Prueba de inserción de un nuevo dato:
<img width="600" height="420" alt="image" src="https://github.com/user-attachments/assets/afe143d0-7346-419e-8e86-0477ec09840b" />

## Verificación de la inserción en PostgreSQL:
<img width="600" height="106" alt="image" src="https://github.com/user-attachments/assets/bb6a8fd1-231a-4e43-b14a-5bc1fdb3963f" />

## Prueba de eliminación desde la interfaz gráfica:
<img width="600" height="420" alt="image" src="https://github.com/user-attachments/assets/b21919f4-db23-48ad-9b7f-8f802f5bb475" />

## Verificación de la eliminación en PostgreSQL:
<img width="600" height="100" alt="image" src="https://github.com/user-attachments/assets/68d48d6e-6fd9-4c34-b3c4-128ac1aae19a" />

Estas pruebas permiten comprobar que existe una comunicación correcta entre la aplicación y PostgreSQL, validando las operaciones de consulta, inserción y eliminación de datos