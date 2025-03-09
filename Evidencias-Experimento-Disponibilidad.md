## Evidencias de resultados experimento Disponibilidad

Link al servidor en GCP (Cloud Engine) donde se puede visualizar la respuesta de los microservicios:
http://35.239.230.106:3002/monitor
http://35.239.230.106:3001/inventario

El contenedor con Redis está expuesto en el puerto 6379. Si tiene redis-cli:
redis-cli -h 35.239.230.106 -p 6379

<img width="1117" alt="Screenshot 2025-03-09 at 3 37 04 PM" src="https://github.com/user-attachments/assets/66fc5e46-794a-4be9-bd89-b9b7409e8a7f" />

<img width="1052" alt="Screenshot 2025-03-09 at 3 37 17 PM" src="https://github.com/user-attachments/assets/c29e8886-44e0-467b-9ade-0c3f397e941e" />

<img width="1082" alt="Screenshot 2025-03-09 at 3 37 35 PM" src="https://github.com/user-attachments/assets/c48b7458-678a-42ed-ad45-b9b54fae7d74" />



Ejemplo respuesta del componente Monitor
```
{
  "estado_inventario": "InventarioService responde correctamente - OK"
}
```

Ejemplo respuesta de componente InventarioService
```
[
  {
    "id": 1, 
    "nombre": "Producto1", 
    "stock": 100
  }, 
  {
    "id": 2, 
    "nombre": "Producto2", 
    "stock": 100
  }, 
  {
    "id": 3, 
    "nombre": "Producto3", 
    "stock": 100
  }, 
  {
    "id": 4, 
    "nombre": "Producto4", 
    "stock": 100
  }, 
  {
    "id": 5, 
    "nombre": "Producto5", 
    "stock": 100
  }, 
  {
    "id": 6, 
    "nombre": "Producto6", 
    "stock": 100
  }, 
  {
    "id": 7, 
    "nombre": "Producto7", 
    "stock": 100
  }, 
  {
    "id": 8, 
    "nombre": "Producto8", 
    "stock": 100
  }, 
  {
    "id": 9, 
    "nombre": "Producto9", 
    "stock": 100
  }, 
  {
    "id": 10, 
    "nombre": "Producto10", 
    "stock": 100
  }, 
  {
    "id": 11, 
    "nombre": "Producto11", 
    "stock": 100
  }, 
  {
    "id": 12, 
    "nombre": "Producto12", 
    "stock": 100
  }, 
  {
    "id": 13, 
    "nombre": "Producto13", 
    "stock": 100
  }, 
  {
    "id": 14, 
    "nombre": "Producto14", 
    "stock": 100
  }, 
  {
    "id": 15, 
    "nombre": "Producto15", 
    "stock": 100
  }, 
  {
    "id": 16, 
    "nombre": "Producto16", 
    "stock": 100
  }, 
  {
    "id": 17, 
    "nombre": "Producto17", 
    "stock": 100
  }, 
  {
    "id": 18, 
    "nombre": "Producto18", 
    "stock": 100
  }, 
  {
    "id": 19, 
    "nombre": "Producto19", 
    "stock": 100
  }, 
  {
    "id": 20, 
    "nombre": "Producto20", 
    "stock": 100
  }
]
```

## Análisis de los resultados.

Pruebas de Carga con **Locust**:

Configuración:

**Número de usuarios concurrentes (Number of users):**
Este valor representa la cantidad máxima de usuarios simultáneos que interactuarán con los microservicios. Para propósitos del experimento usaremos 100 usuarios simultaneos.

**Tasa de incremento (Ramp up) - Usuarios iniciados por segundo:**
Este parámetro define la velocidad a la que nuevos usuarios se añaden al sistema al inicio de la prueba. Una tasa de incremento adecuada es crucial para simular escenarios realistas y evitar sobrecargar el sistema de manera abrupta.

Para simular un escenario realista de acuerdo al número de usuarios ya configurados, tomaremos 10 usuarios por segundo.
<img width="1430" alt="Screenshot 2025-03-09 at 3 19 55 PM" src="https://github.com/user-attachments/assets/63c35c98-caad-4e65-bfd0-9c0fafbc59d7" />

Se inicia el test y no se evidencian fallas, y una latencia máxim de 198ms para el servicio Inventarios y 229ms para el Servicio Monitor, lo que está bastante lejos de los 2,000ms máximos en la hipótesis del experimento:

<img width="1511" alt="Screenshot 2025-03-09 at 3 21 39 PM" src="https://github.com/user-attachments/assets/1cc5cd69-33dc-45fb-bb2e-555d06c4c351" />

<img width="1484" alt="Screenshot 2025-03-09 at 3 22 06 PM" src="https://github.com/user-attachments/assets/d42cdb12-81c3-45f5-820c-17d47589a519" />

<img width="1512" alt="Screenshot 2025-03-09 at 3 22 20 PM" src="https://github.com/user-attachments/assets/02b99698-4163-4b04-97d2-2600115b3f6d" />

Haremos una segunda prueba con valores mas altos:

**Número de usuarios concurrentes: 50**
Este valor representa la cantidad máxima de usuarios simultáneos que interactuarán con los microservicios. Para propósitos del experimento usaremos 100 usuarios simultáneos.

**Tasa de incremento - Usuarios iniciados por segundo: 200**

En el siguiente reporte de nuevo se evidencia que se cumple la hipótesis con una latencia máxima de 336ms para el servicio de Inventario, 418ms para el servicio de Monitor:
[reporte-2.pdf](https://github.com/user-attachments/files/19152091/reporte-2.pdf)


**Redis Insights:**
estas imágenes muestran la aplicación Redis Insights  conectada a la IP del experimiento corriendo en GCP.
A pesar de que el servidor se configuró con una instancia muy pequeña: Debian, 2GB de memoria y 1 CPU, no se evidencia problemas de memoria o congestión en los datos.

<img width="1473" alt="Screenshot 2025-03-09 at 2 45 34 PM" src="https://github.com/user-attachments/assets/98825f7f-09db-4743-8792-86026a73ec45" />

<img width="1007" alt="Screenshot 2025-03-09 at 2 47 57 PM" src="https://github.com/user-attachments/assets/3d1cd443-e03f-4786-9b9c-57f19059dabf" />


Ejemplos de registros tomados de Redis insights:

```
{"status": "SUCCESS", "result": "InventarioService responde correctamente - OK", "traceback": null, "children": [], "date_done": "2025-03-09T18:49:06.049946", "task_id": "000da467-1c5a-4cd9-9fa8-740d2ac06893"}

{"status": "SUCCESS", "result": "InventarioService responde correctamente - OK", "traceback": null, "children": [], "date_done": "2025-03-09T18:55:44.866977", "task_id": "0013a346-a73d-4306-ac32-7b11e23b75d6"}

{"status": "SUCCESS", "result": "InventarioService responde correctamente - OK", "traceback": null, "children": [], "date_done": "2025-03-09T19:06:21.399430", "task_id": "0024f80d-b625-4542-9b23-12d022595fc5"}

{"status": "SUCCESS", "result": "InventarioService responde correctamente - OK", "traceback": null, "children": [], "date_done": "2025-03-09T19:40:02.742685", "task_id": "0019d6c8-9dec-403f-b573-158fe0e9a69e"}

{"status": "SUCCESS", "result": "InventarioService responde correctamente - OK", "traceback": null, "children": [], "date_done": "2025-03-09T19:19:10.893334", "task_id": "001c5737-b3f5-447f-a637-956870bb07cf"}

{"status": "SUCCESS", "result": "InventarioService responde correctamente - OK", "traceback": null, "children": [], "date_done": "2025-03-09T19:06:21.399430", "task_id": "0024f80d-b625-4542-9b23-12d022595fc5"}

{"status": "SUCCESS", "result": "InventarioService responde correctamente - OK", "traceback": null, "children": [], "date_done": "2025-03-09T19:15:40.399384", "task_id": "0026a681-888c-4704-a1df-1062265a36da"}

```

Finalmente se revisan algunas gráficas de Observabilidad en GCP.
En el segundo test se evidencia un pico considerable en la CPU, a pesar de que no hubo una latencia de mas de 418ms en ninguno de los microservicios. Esto no afecta nuestra decisión de rquitectura ya que para propósitos del experimento y limitaciones académicas, la máquina configurada solo tiene RAM de 2GB y 1 CPU

<img width="784" alt="Screenshot 2025-03-09 at 3 38 15 PM" src="https://github.com/user-attachments/assets/0910e7b0-1b5b-4c24-a0a2-c9d2066a2509" />

