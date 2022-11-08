### Ingresar
## Identificación

| Campo| Información|
| -----| ---- |
| Actor | usuario |
| Nombre | Ingresar |
| Descripción | El usuario tendrá que ingresar con su respectiva contraseña y correo|
| Datos entrada| Correo y contraseña|
| Datos salida| Nombre, edad y categoria |
| Requerimiento  base  |[A843]|
| Precondiciones  | Estar registrados|
| Postcondiciones | N/A |
| Mockup| ![super_login](https://user-images.githubusercontent.com/112134857/200695761-e7fb07ac-518b-4ee1-8d02-660e4f7582ec.png) |
| Autor | Adrian Lozano - 22/09/2022 |

## Flujo

| Actor | Sistema|
| -----| ---- |
| 1. Ingresar los datos requeridos |  |
| 2. Hacer click sobre botón "Registrar"| 3. Validar correo y contraseña |
| | 4. Validar espacios en blanco|


## Excepciones

| Paso | Solución|
| -----| ---- |
| 3. Contraseña o correo invalido | 3.1. Mensaje en pantalla "Datos erroneos"  |
|  | 3.2. Volver a la pantalla de listado|
| 4.espacios en blanco | 4.1. Mensaje en pantalla "Por favor digite su correo o contraseña" |