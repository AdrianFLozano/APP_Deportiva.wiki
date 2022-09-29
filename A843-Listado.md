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
| 1. Registrar la categoría escogida |  |
| 2. Hacer click sobre botón "filtrar"| 3. Validar que se haya escogido una opción  |
| | 4. Validar que hayan estudiantes en la categoría escogida|


## Excepciones

| Paso | Solución|
| -----| ---- |
| 3. opción sin escoger | 3.1. Mensaje en pantalla "Escoja una categoria a buscar"  |
|  | 3.2. Volver a la pantalla de listado|
| 4.Sin estudiantes | 4.1. Mensaje en pantalla "No existen estudiantes en la categoria escogida" |
