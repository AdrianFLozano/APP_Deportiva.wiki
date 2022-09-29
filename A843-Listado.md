### Listado
## Identificación

| Campo| Información|
| -----| ---- |
| Actor | usuario |
| Nombre | Lista |
| Descripción | El usuario tendrá un filtro por edades para el estudiante, así el resultado saldrá en una tabla, mostrando cada estudiante en la categoría escogida, con su informacion correspondiente como, nombre, edad etc. ) |
| Datos entrada| Edad|
| Datos salida| Nombre, edad y categoria |
| Requerimiento  base  |[A843]|
| Precondiciones  | Tener estudiastes ya registrados|
| Postcondiciones | N/A |
| Mockup| ![image](https://user-images.githubusercontent.com/112134857/193103241-16af223c-d9db-4fa4-9bfe-7bce1170d1f0.png)|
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
| 6.Identificacion incorrecta | 6.1. Mensaje en pantalla "Digite bien la identificación" |
|  | 6.2. Escoja el tipo de identificación|