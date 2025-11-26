# Despliegue con Docker

## Levantar el proyecto

```bash
docker-compose up -d --build
```

## Ver estado de los servicios

```bash
docker-compose ps
```

## Detener todo

```bash
docker-compose down
```

## Servicios

- **MySQL**: puerto 3306
- **Authorization Server**: puerto 9000
- **Resource Server**: puerto 8080
- **Frontend**: puerto 4200

## Notas

El authorization-server necesita credenciales de Google OAuth2 para funcionar completamente.
Para configurarlas, modificar el archivo `.env` con:

```
GOOGLE_CLIENT_ID=tu-client-id
GOOGLE_CLIENT_SECRET=tu-client-secret
```
