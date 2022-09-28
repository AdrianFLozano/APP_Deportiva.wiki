### Registrarse
## Identificación

| Campo| Información|
| -----| ---- |
| Actor | usuario |
| Nombre | Crear usuario-Registrarse |
| Descripción | La aplicación tendrá un apartado para registrarse, el usuario brindara los dato, como nombre, edad, correo y tarjeta o cedula de identidad, así quedara guardado en la base de datos. ) |
| Datos entrada| nombre, identificación, fecha de Nacimiento del estudiante, correo|
| Datos salida| N/A |
| Requerimiento  base  |[A801]|
| Precondiciones  | N/A|
| Postcondiciones | N/A |
| Mockup| ![Sin título](https://user-images.githubusercontent.com/112134857/192658726-064027d8-ca21-46a1-bd58-3db48a54c1dc.png)|
| Autor | Adrian Lozano - 22/09/2022 |

## Flujo

| Actor | Sistema|
| -----| ---- |
| 1. Registrar los datos entrada |  |
| 2. Hacer click sobre botón "Guardar"| 3. Validar que los datos no estén vacíos  |
| | 4. Validar que la fecha de nacimiento menor a la fecha actual|
| | 5. Validar correo electrónico|
| | 6. Validar la identificación y tipo de identificación
## Excepciones

| Paso | Solución|
| -----| ---- |
| 3. campos vacíos | 3.1. Mensaje en pantalla "Datos vacíos"  |
|  | 3.2. Volver a la pantalla de crear cita|
| 4.Fecha errónea | 4.1. Mensaje en pantalla "Digite bien la fecha" |
| 5.Correo invalido | 5.1. Mensaje en pantalla "Digite bien el correo" |
| 5.Identificacion incorrecta | 5.1. Mensaje en pantalla "Digite bien la identificación" |
|  | 5.2. Escoja el tipo de identificación|