# Práctica de contenedores

Este proyecto levanta MySQL, phpMyAdmin, dos instancias PostgreSQL y pgAdmin con Docker Compose.

## Requisitos

- Docker Desktop (Windows/macOS) o Docker Engine con el complemento Docker Compose (Linux).
- Git.

## Iniciar

1. Clona el repositorio en la otra computadora.
2. Copia `.env.example` a `.env` y ajusta las credenciales si lo necesitas.
3. Desde esta carpeta ejecuta:

   ```sh
   docker compose up -d
   ```

## Accesos locales

- phpMyAdmin: <http://localhost:8080> (servidor: `mysql`)
- PostgreSQL: `localhost:5432`
- PostgreSQL réplica/práctica: `localhost:5433`
- pgAdmin: <http://localhost:5050>

Las credenciales de demostración están en `.env.example`. Cambia esas credenciales antes de exponer los servicios fuera de tu computadora.

Los datos persistentes de las bases de datos se guardan localmente y no se incluyen en Git. En la otra PC, los contenedores crearán bases de datos nuevas. Si necesitas transferir los datos actuales, exporta e importa respaldos SQL por separado.

Para detener los contenedores sin borrar sus datos:

```sh
docker compose down
```
