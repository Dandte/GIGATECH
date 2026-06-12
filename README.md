# GIGATECH

Pagina web corporativa de GIGATECH, empresa de desarrollo de software y ecosistema GigaMovil.

## Ejecutar localmente

```bash
python -m http.server 5173
```

Abrir:

```text
http://127.0.0.1:5173/index.html
```

## Desplegar en Coolify

Configuracion recomendada:

- Build Pack: `Dockerfile`
- Branch: `main`
- Base Directory: `/`
- Dockerfile Location: `/Dockerfile`
- Ports Exposes: `80`

El sitio se sirve con Nginx desde el contenedor definido en `Dockerfile`.
