# Reserva de horas médicas · Proyecto DevOps (DEVPS1301)

Web estática de simulación, servida con Nginx (`nginx:alpine`) en Docker.

## Requisitos
Git, Docker Desktop iniciado y un navegador.

## Instalación y ejecución
```bash
git clone <URL-DEL-REPOSITORIO>
cd proyecto-devops
cp .env.example .env      # opcional, permite cambiar el puerto
docker compose up -d --build
```
Abrir http://localhost:8080

Si el puerto 8080 está ocupado, define `APP_PORT` en `.env` (por ejemplo `APP_PORT=8090`) y abre ese puerto.

## Verificación y monitoreo
```bash
docker compose ps
docker logs reserva-horas
docker stats --no-stream reserva-horas
```

## Detención
```bash
docker compose down
```

## Estructura
- `src/`: `index.html` y `styles.css`
- `Dockerfile`, `docker-compose.yml`: imagen y servicio
- `.env.example`, `.gitignore`, `.dockerignore`: configuración y exclusiones
- `.github/workflows/devops-automation.yml`: validación automática

## Flujo de trabajo
Rama `feature/*`, commits descriptivos, pull request hacia `main`, revisión y fusión.

## Seguridad
- No se versionan `.env`, claves ni certificados.
- El formulario no envía ni almacena datos. No usar datos personales reales.
