# CRUD de Dron — Evidencia Funcional

La aplicación permite gestionar drones de tipo **Agricultura** y **Vigilancia** desde una interfaz JavaFX conectada a PostgreSQL, con las 4 operaciones básicas: Crear, Leer, Actualizar y Eliminar.

## Interfaz de usuario

<img width="753" height="531" alt="image" src="https://github.com/user-attachments/assets/be8dba5b-e85c-49d5-87ce-2b95dcaaceed" />

## 1. Agregar (Create)

Se completa el formulario, se elige el tipo (Agricultura/Vigilancia) — los campos específicos (Tanque / Detección térmica) aparecen dinámicamente según el tipo — y se presiona **Agregar**.

<img width="756" height="526" alt="image" src="https://github.com/user-attachments/assets/5941d9c6-05f9-4e70-98e8-66cd4f1a462d" />

<img width="751" height="525" alt="image" src="https://github.com/user-attachments/assets/c95b50cd-5920-42a0-8332-5330221c93a3" />

## 2. Listar (Read)

Al iniciar la aplicación, o después de cualquier operación, la tabla se actualiza automáticamente mostrando todos los drones registrados en la base de datos.

<img width="428" height="429" alt="image" src="https://github.com/user-attachments/assets/109c57a3-5238-4329-8586-cce83e384f11" />

## 3. Actualizar (Update)

Se selecciona un dron de la tabla (esto carga sus datos en el formulario), se modifica algún campo y se presiona **Actualizar**.
<img width="746" height="488" alt="image" src="https://github.com/user-attachments/assets/cbc6fe92-d139-41a0-8d31-4433d053c031" />

<img width="753" height="496" alt="image" src="https://github.com/user-attachments/assets/6d00c0a2-a3de-4614-ba08-53e889fad141" />

## 4. Eliminar (Delete)

Se selecciona un dron y se presiona **Eliminar**. El sistema pide confirmación antes de borrar el registro.

<img width="752" height="532" alt="image" src="https://github.com/user-attachments/assets/ff2ccc8e-5eab-49a4-9c65-ef8fc2836e68" />

<img width="749" height="525" alt="image" src="https://github.com/user-attachments/assets/6f717679-941f-4c4f-b3f5-58f57cd2f17d" />

## Validaciones y manejo de errores en la vista

El sistema no permite guardar datos inválidos y muestra el error directamente en la interfaz (ver [[Manejo de Excepciones]]):

- Serial duplicado.
- Campos obligatorios vacíos.
- Peso negativo.

<img width="748" height="520" alt="image" src="https://github.com/user-attachments/assets/d9231eee-f8d7-4881-9c29-bb9c81f29b3a" />