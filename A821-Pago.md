### Pago
## Identificación

| Campo| Información|
| -----| ---- |
| Actor | usuario |
| Nombre | Lista |
| Descripción | función donde mostrara el día a pagar a cada estudiante mediante un aviso por correo para mantener al cliente atento a los días establecidos. |
| Datos entrada| N/A|
| Datos salida| Mensaje al correo|
| Requerimiento  base  |[A821]|
| Precondiciones  | Estar registrado|
| Postcondiciones | N/A |
| Mockup| ![image](https://user-images.githubusercontent.com/112134857/193112855-b1efe63f-e396-4dee-b741-f3106062f47a.png)|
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

