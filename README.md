# Api-Gateway: Planes Alimentarios y Recetas

## Description

El siguiente proyecto tiene por objetivo la integracion de api-gateway

## Herramientas

### Docker

Se requiere de tener instalado docker

### Servicio de autenticacion

Para le /api/login se realizo un servicio-rest que se comunica con el cliente de Keycloak 
Repositorio: https://gitlab.com/djmenecesz-nur/arq-microservice/str-auth-back

## Consumo de los servicios

### Paso 1: Clonar el repositorio

```shell script
git clone https://github.com/nur-university/modulo-6-actividad-1-DavidMeneces.git
```

### Paso 2: Correr el Docker-Compose

```shell script
docker compose up -d
```

### Paso 3: Uso de servicios

Dentro del directorio **/docs** se encuentra la coleccion de postaman **(nur-apigategay.postman_collection.json)** con los servicios expuestos por el apigateway. 