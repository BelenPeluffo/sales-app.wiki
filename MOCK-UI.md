# Flujo de UI
## 0. Ingresar a pantalla de inicio, sólo botón de loggeo
<img width="364" height="301" alt="image" src="https://github.com/user-attachments/assets/d9cc94d7-37cb-4a51-801e-684d40a1d573" />

## 1. Loggearse con user de cajero, formulario de nombre y contraseña
<img width="487" height="361" alt="image" src="https://github.com/user-attachments/assets/ff51751b-9e1a-4fe0-9305-932caad8b970" />

Agregar el check "Recordarme" bajo el campo de contraseña.

Dudas:
- ¿Cómo se implementa ésto? ¿Qué significa a nivel de negocio "recordar" a un user?

## 2. Pantalla de inicio ya loggeado, botón de desloggear y botón de abrir caja
Igual al de inicio desloggeado pero que diga "Bienvenidx, {nombre user}", con los botones de "Cerrar sesión" y "Abrir caja"

<img width="471" height="177" alt="image" src="https://github.com/user-attachments/assets/93ac3fd7-2a90-43a9-a0d8-2d86dbf3fc27" />


## 3. Abrir caja, formulario con monto en efectivo inicial
Agregar también cotizaciones del día según el BCRA
<img width="463" height="310" alt="image" src="https://github.com/user-attachments/assets/a6c22b85-90fa-481a-9d9b-d6ed2f5016f6" />

## 3. Pantalla inicio ya loggeado y caja abierta
### 3.1 Botón ingreso transacción
En el header tendremos:
- en el extremo izquierdo: Nombre del cajero, monto inicial, fecha y hora actual
- en el extremo derecho: botón cierre de sesión

<img width="465" height="275" alt="image" src="https://github.com/user-attachments/assets/8866339f-6f92-44ec-b0e8-b108c1763818" />

### 3.1 Tabla de transacciones del día
Columnas: hora, monto total, columna de acciones (editar, ver y eliminar)
Header de la sección de la tabla:
- extremo izquierdo: "Transacciones del día"
- extremo derecho: botones de acción, 1ero "Ingresar transacción" y luego "Ver resumen"

<img width="488" height="308" alt="image" src="https://github.com/user-attachments/assets/ac79f1ce-def6-4d94-a656-3735b66b6507" />

### 3.2 Botón para acceder a resumen
## 4. Pantalla de resumen
![alt](https://copilot.microsoft.com/th/id/BCO.5782e70a-d6c7-42e1-bec5-20a7febf7fee.png)

## 5. Fromulario ALTA/MODIFICACIÓN
Se podrá agregar más de un ítem, por lo que cada transacción corresponderá a una venta.
Cada ítem responde a un medio de pago.
Si se elige alguno de los métodos en efectivo, se renderizará una tabla con las columnas: denominación, cantidad, sub-total. Debajo de esta tabla, con alineación a la derecha, estará el monto total en esa moneda.
<img width="961" height="1175" alt="image" src="https://github.com/user-attachments/assets/af3a338b-7965-4b46-90ca-0dbd96083e10" />
