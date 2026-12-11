# Hola Mundo - Práctica DevOps

App web "Hola Mundo" en Node.js, empaquetada con Docker.

En cada push a `main`, GitHub Actions:

1. Construye la imagen y la sube a Docker Hub (`latest`, SHA corto del commit y fecha).
2. Dispara el despliegue en Render.com con su API.

Imagen en Docker Hub: https://hub.docker.com/r/alexgomezpp/hola-mundo

## Secrets necesarios en GitHub

| Secret | Valor |
| --- | --- |
| `DOCKER_USERNAME` | Usuario de Docker Hub |
| `DOCKER_PASSWORD` | Access Token de Docker Hub |
| `RENDER_API_KEY` | API Key de Render |
| `RENDER_SERVICE_ID` | ID del servicio en Render (`srv-...`) |

## Correr local

```bash
docker run -p 3000:3000 alexgomezpp/hola-mundo:latest
```
