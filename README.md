# AdGuard Home - Docker Deployment

Guía simple para desplegar **AdGuard Home** en Docker.

## ¿Qué es AdGuard Home?

AdGuard Home es un bloqueador de anuncios a nivel de red DNS. Funciona como un servidor DNS que filtra peticiones publicitarias y de rastreo antes de que lleguen a tus dispositivos.

## Requisitos

- Docker instalado
- Docker Compose (opcional, pero recomendado)
- Puerto 53 (DNS) disponible
- Puerto 3000 (interfaz web) disponible durante configuración inicial

## Opción 1: Docker Run (Simple)

```bash
docker run -d \
  --name adguard \
  --restart unless-stopped \
  -p 53:53/tcp \
  -p 53:53/udp \
  -p 3000:3000/tcp \
  -p 80:80/tcp \
  -p 443:443/tcp \
  -v adguard_work:/opt/adguardhome/work \
  -v adguard_conf:/opt/adguardhome/conf \
  adguard/adguardhome:latest
```

**Explicación:**
- `-d`: Ejecuta en background
- `--restart unless-stopped`: Reinicia automáticamente si falla
- `-p 53:53`: Puerto DNS (TCP y UDP)
- `-p 3000:3000`: Interfaz web (solo durante setup)
- `-p 80/443`: HTTP/HTTPS (opcional, para redirecciones)
- `-v`: Volúmenes persistentes para configuración y datos

## Opción 2: Docker Compose (Recomendado)

Crea un archivo `docker-compose.yml`:

```yaml
version: '3.8'

services:
  adguard:
    image: adguard/adguardhome:latest
    container_name: adguard
    restart: unless-stopped
    ports:
      - "53:53/tcp"
      - "53:53/udp"
      - "3000:3000/tcp"
      - "80:80/tcp"
      - "443:443/tcp"
    volumes:
      - adguard_work:/opt/adguardhome/work
      - adguard_conf:/opt/adguardhome/conf
    networks:
      - adguard_net

volumes:
  adguard_work:
  adguard_conf:

networks:
  adguard_net:
    driver: bridge
```

Luego ejecuta:

```bash
docker-compose up -d
```

## Acceso a la interfaz web

1. Abre tu navegador: `http://localhost:3000`
2. Sigue el asistente de configuración inicial
3. Establece usuario y contraseña
4. Configura los DNS upstreams (Cloudflare, Quad9, etc.)
5. Una vez completado, accede a `http://localhost:80` (o por IP:80)

## Detener/Reiniciar

```bash
# Detener
docker stop adguard

# Reiniciar
docker restart adguard

# Ver logs
docker logs -f adguard

# Con compose
docker-compose down
docker-compose up -d
```

## Configurar dispositivos para usar AdGuard

En tu router o dispositivo cliente:
- Servidor DNS primario: IP de la máquina con AdGuard
- Servidor DNS secundario: 8.8.8.8 (Google) o 1.1.1.1 (Cloudflare)

## Troubleshooting

**Puerto 53 ya en uso:**
```bash
sudo lsof -i :53
# O cambiar el mapeo a otro puerto:
# -p 5353:53
```

**AdGuard no inicia:**
```bash
docker logs adguard
```

**Permisos:**
```bash
# Si hay errores de permisos, asegúrate que Docker tiene acceso
docker ps
```

## Links útiles

- [Documentación oficial](https://adguard.com/en/adguard-home/overview.html)
- [GitHub AdGuard Home](https://github.com/AdguardTeam/AdGuardHome)
- [DockerHub](https://hub.docker.com/r/adguard/adguardhome)

---

**Creado:** 2026-06-16
**Última actualización:** 2026-06-16
