# 📊 Homarr: Dashboard autoalojado en Docker

[![GitHub](https://img.shields.io/badge/GitHub-Repositorio-blue)](https://github.com/JLalib/homarr-docker)
[![Docker](https://img.shields.io/badge/Docker-Imagen-blue)](https://ghcr.io/homarr-labs/homarr)
[![License](https://img.shields.io/badge/Licencia-MIT-green)](https://github.com/JLalib/homarr-docker/blob/main/LICENSE)

## 📋 Descripción general

Homarr es un dashboard autoalojado (self-hosted) diseñado para centralizar el acceso y la gestión de tus servicios autoalojados desde una única interfaz web. Todo en un solo lugar, accesible desde tu navegador.

## ✨ Características principales

- **Panel de Control Centralizado**: Accede a todas tus aplicaciones desde una única interfaz web.
- **Integración de Widgets**: Muestra información en tiempo real de servicios populares como clientes Torrent, media servers (Sonarr/Radarr), y más.
- **Gestión de Docker**: La configuración incluida permite iniciar, detener y reiniciar tus contenedores Docker directamente desde el dashboard.
- **Personalización**: Interfaz modular y altamente configurable.

## 📋 Requisitos del sistema

- Docker y Docker Compose instalados
- Sistema operativo basado en Linux
- Conexión a internet para descargar las imágenes
- Puerto 7575 disponible (para acceder a la aplicación)
- Al menos 256MB de RAM disponibles

## 🐳 Instalación

### Docker Compose (Recomendado)

Crea un archivo `docker-compose.yml` con el siguiente contenido:

```yaml
version: '3.8'

services:
  homarr:
    image: ghcr.io/homarr-labs/homarr:latest
    container_name: homarr
    restart: unless-stopped
    ports:
      - '7575:7575'
    environment:
      # SECRET_ENCRYPTION_KEY: generada_por_ti  # Clave de encriptación para datos sensibles (generar con openssl rand -hex 32)
    volumes:
      - ./config:/app/config
      - /var/run/docker.sock:/var/run/docker.sock:ro

volumes:
  config:
```

Luego, inicia el servicio:

```bash
docker compose up -d
```

## ⚙️ Configuración

### Variables de entorno principales

| Variable | Valor por defecto / Ejemplo | Descripción |
|----------|----------------------------|-------------|
| `SECRET_ENCRYPTION_KEY` | *generada por ti* | Clave de encriptación para datos sensibles del dashboard (generar con `openssl rand -hex 32`) |

### Configuración avanzada

- **Volúmenes persistentes**: Los datos de Homarr se almacenan en el volumen nombrado `config`. El socket de Docker se monta como solo lectura (`:ro`) por razones de seguridad.
- **Puertos externos**: El puerto `7575` del host se mapea al puerto `7575` del contenedor. Cambia el primer número si ya lo usas (ej. `8080:7575`).
- **Redes personalizadas**: Define redes Docker específicas para aislar el servicio si lo deseas.
- **Límites de recursos**: Añade límites de CPU y memoria bajo `deploy.resources` si usas Docker Swarm o Kubernetes.

## 🚀 Primeros pasos

1. **Levantar el contenedor**
   ```bash
   docker compose up -d
   ```

2. **Verificar que está funcionando**
   ```bash
   docker compose logs -f
   ```
   Deberías ver mensajes indicando que:
   - Homarr se ha iniciado correctamente
   - Está escuchando en el puerto 7575 del contenedor

3. **Acceder a la aplicación**
   - Abre tu navegador en `http://localhost:7575` (o el puerto que hayas configurado)
   - En el primer acceso, serás guiado a través de la configuración inicial para establecer tu usuario y contraseña

4. **Personalizar la configuración**
   - Edita el archivo `docker-compose.yml` para ajustar las variables de entorno según tus necesidades (especialmente `SECRET`SECRET_ENCRYPTION_KEY`).
   - Después de cambiar la configuración, reinicia el servicio:
     ```bash
     docker compose up -d
     ```

## 💡 Casos de uso

- **Centralización de servicios**: Accede a todos tus contenedores y aplicaciones desde una sola interfaz.
- **Monitoreo en tiempo real**: Visualiza el estado de tus servidores de descarga, medios y más mediante widgets interactivos.
- **Gestión de contenedores**: Inicia, detén y reinicia contenedores Docker directamente desde el dashboard sin usar la terminal.
- **Personalización avanzada**: Ajusta temas, layouts y widgets según tus necesidades específicas.
- **Acceso remoto seguro**: Combina con un proxy inverso para acceso seguro desde fuera de tu red local.

## 🔒 Acceso remoto seguro (opcional)

Si deseas acceder a Homarr desde fuera de tu red local de forma segura, puedes usar un proxy inverso como Caddy o Nginx para obtener un certificado gratuito de Let's Encrypt.

### Configuración Caddyfile (ejemplo)
```caddy
homarr.tudominio.com {
    reverse_proxy localhost:7575
    encode gzip
}
```

> **⚠️ Importante**: Homarr no incluye autenticación incorporada más allá del registro de usuarios. Si expones el servicio públicamente, considera:
> 1. Usar contraseñas fuertes para todas las cuentas de usuario.
> 2. Añadir autenticación en tu proxy inverso (Caddy/Nginx) como capa adicional.
> 3. Limitar el acceso por IP o rango de IPs si solo accedes desde ubicaciones conocidas.
> 4. Usar HTTPS obligatoriamente (como se muestra arriba).
> 5. Siempre mantener el sistema y las imágenes de Docker actualizados.

### Acceso remoto seguro
1. Configura Caddy/Nginx con tu dominio
2. HTTPS se habilita automáticamente con Let's Encrypt
3. Accede desde cualquier lugar: `https://homarr.tudominio.com`
4. Usa esta URL en tus marcadores o herramientas de monitoreo

## 🛠️ Gestión y mantenimiento

### Ver registros
```bash
docker compose logs -f
```

### Copia de seguridad de configuración
```bash
# Solo necesitas respaldar el docker-compose.yml y .env si lo usas
cp docker-compose.yml /ruta/de/backup/
# Para respaldar los datos reales de Homarr (historial, configuración):
cp -r config /ruta/de/backup/  # o respeta el volumen nombrado
```

### Actualizar a la última versión
```bash
docker compose pull
docker compose up -d
```

### Reiniciar servicios
```bash
docker compose restart
```

### Ver estado de salud
```bash
docker compose ps
```

### Ver contenedores monitoreados
Revisa los logs para ver qué contenedores está rastreando Homarr:
```bash
docker compose logs homarr | grep -i "started\|listening"
```

### Forzar una verificación inmediata
Puedes forzar una revisión de actualizaciones reiniciando el contenedor:
```bash
docker compose restart homarr
```

## 📝 Licencia

Este proyecto se basa en [Homarr](https://github.com/homarr-labs/homarr) que está licenciado bajo la [MIT License](https://github.com/homarr-labs/homarr/blob/main/LICENSE). La configuración y documentación proporcionada aquí está bajo la [MIT License](https://github.com/JLalib/homarr-docker/blob/main/LICENSE).

---

> ✨ **Nota**: Este repositorio contiene la configuración Docker y documentación extraída del tutorial de Genbyte: [Dashboard Homarr con Docker Compose | Nueva versión Homarr](https://genbyte.blogspot.com/2025/10/dashboard-homarr-con-docker-compose.html)