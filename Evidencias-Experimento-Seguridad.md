Se usó el servicio Cloud Engine de GCP para la ejecución del experimento. Se utilizó una instancia con las siguientes características

<img width="941" alt="image" src="https://github.com/user-attachments/assets/65a6e528-2d22-4f23-ac5b-c6edbb85b387" />

<img width="823" alt="image" src="https://github.com/user-attachments/assets/7a076c73-1211-417e-aef7-925d931e2e4e" />

<img width="1024" alt="image" src="https://github.com/user-attachments/assets/2bafc045-a42b-4252-b2a9-bc87196200e3" />

Mediante el SSH se realizó la conexión a la máquina, para posteriormente instalar Docker, Docker Compose y clonar el repositorio del proyecto.
Posterior a esto se siguieron las instrucciones dispuestas en el README de la carpeta experimento-seguridad de este repositorio para levantar los servicios usando docker compose. 

<img width="896" alt="1-levantando-compose" src="https://github.com/user-attachments/assets/0cb7774f-77ae-49f1-b398-a76097bc0f1d" />

Se ejecutó manualmente el Logger (descrito en el README) para empezar a hacer peticiones a los dos servicios y guardar los resultados con el comando

docker exec -it Logger python /app/app.py

![Ejecucion-experimento](https://github.com/user-attachments/assets/09d28941-e1b0-4bd0-a613-c632358ca7e5)

Y se finalizó el experimento guardando los resultados en el archivo log_experimento.json

<img width="884" alt="3-resultados-ejecucion" src="https://github.com/user-attachments/assets/71469de4-dda8-4d48-a77d-96aded7f6e1c" />

Para visualizarlos finalmente en la instancia

<img width="896" alt="image" src="https://github.com/user-attachments/assets/8eaf0f25-80ef-42f4-9cbd-f0b901da871b" />

A continuación se presentan ejemplos de respuesta de los experimentos.

**Ejemplo de respuesta autenticación fallida - sin token autenticación**

```json
{
    "msg": "Missing 'Bearer' type in 'Authorization' header. Expected 'Authorization: Bearer <JWT>'"
}
```


**Ejemplo de respuesta autenticación token expirado**


```json
{
    "msg": "Token has expired"
}
```

**Ejemplo de respuesta autenticación token incorrecto**


```json
{
    "msg": "Bad Authorization header. Expected 'Authorization: Bearer <JWT>'"
}
```
**Ejemplo de respuesta autenticación token correcto - sin nivel de acceso(rol) requerido para consulta inventarios**


```json
{
    "mensaje": "El usuario no cuenta con el nivel de acceso requerido"
}
```

**Ejemplo de respuesta autenticación token correcto - con nivel de acceso(rol) requerido para consulta inventarios**


```json
[
    {
        "descripcion_producto": "Sport partner no take foreign bag.",
        "inventario": 80,
        "nombre": "necessary",
        "producto_id": 1,
        "sku": "1214140130735",
        "ubicacion_inventario": "USS Cobb\nFPO AP 55871"
    },
    {
        "descripcion_producto": "Current discussion wish two think mission.",
        "inventario": 13,
        "nombre": "those",
        "producto_id": 2,
        "sku": "0965701706821",
        "ubicacion_inventario": "818 Woods Forge Suite 782\nMeganfort, PR 92518"
    },
    {
        "descripcion_producto": "Life agent letter address.",
        "inventario": 55,
        "nombre": "hospital",
        "producto_id": 3,
        "sku": "1555765621810",
        "ubicacion_inventario": "144 Anderson Walk\nPort Brittany, MD 99654"
    },
    {
        "descripcion_producto": "Between blood public person focus.",
        "inventario": 78,
        "nombre": "start",
        "producto_id": 4,
        "sku": "1154293884171",
        "ubicacion_inventario": "360 Kendra Dam\nNew Shelleyshire, MH 40022"
    },
    {
        "descripcion_producto": "Begin write response term task five property page.",
        "inventario": 23,
        "nombre": "seven",
        "producto_id": 5,
        "sku": "8245285689973",
        "ubicacion_inventario": "516 Nichole Valley Apt. 268\nCharlesview, DE 30164"
    }
]
```



