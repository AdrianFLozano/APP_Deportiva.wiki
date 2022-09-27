### Registrarse
## Identificación

| Campo| Información|
| -----| ---- |
| Autor | Adrian Lozano - 22/00/2022 |
| Nombre | Crear usuario-Registrarse |
| Descripción | La aplicación tendrá un apartado para registrarse, el usuario brindara los dato, como nombre, edad, correo y tarjeta o cedula de identidad, así quedara guardado en la base de datos. ) |
| Datos entrada| nombre, identificación, fecha de Nacimiento del estudiante, correo|
| Datos salida| N/A |
| Actor | usuario |
| Requerimiento  base  |
| Precondiciones  | N/A|
| Postcondiciones | N/A |
| Mockup| ![mockupmedicos]([https://user-images.githubusercontent.com/54365595/158921344-39c5005c-25cd-43b2-9d46-83deea3a56ba.png)|](https://user-images.githubusercontent.com/54365595/158921344-39c5005c-25cd-43b2-9d46-83deea3a56ba.png%29%7C)

## Flujo

| Actor | Sistema|
| -----| ---- |
| 1. Registrar los datos entrada |  |
| 2. Hacer click sobre botón "Guardar"| 3. Validar que los datos no estén vacíos  |
| | 4. Validar que la fecha de nacimiento menor a hoy|
| | 5. Validar la fecha de cita sea mayor a hoy|
| | 6. Validar el tipo de fecha según la edad
## Excepciones

| Paso | Solución|
| -----| ---- |
| 3. Los datos no son vacíos | 3.1. No almaceno  |
|  | 3.2. Mensaje en pantalla "Datos vacíos"|
|  | 3.3. Volver a la pantalla de crear cita|