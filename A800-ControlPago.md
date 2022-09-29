### Control
## Identificación

| Campo| Información|
| -----| ---- |
| Actor | usuario |
| Nombre | Control |
| Descripción | función donde se controle el pago, cuando se falte el pago se mandara un aviso(Multa) al correo por no pagar. |
| Datos entrada| N/A|
| Datos salida| Mensaje al correo|
| Requerimiento  base  |[A821]|
| Precondiciones  | Estar registrado|
| Postcondiciones | N/A |
| Mockup| ![image](https://user-images.githubusercontent.com/112134857/193119773-e25856e8-75bd-4872-a109-fd0b05ee3350.png)|
| Autor | Adrian Lozano - 22/09/2022 |

## Flujo

| Actor | Sistema|
| -----| ---- |
| 1. Registrarse |  |
| 2. matricularse| 3. Validar el correo|
| | 4. Enviar mensaje al correo|


## Excepciones

| Paso | Solución|
| -----| ---- |
| 3. validar correo | 3.1. Mensaje en pantalla "no es posible encontrar la direccion email"  |

