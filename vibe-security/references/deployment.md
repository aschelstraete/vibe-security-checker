# Seguridad de deployment

## Configuración de producción

- **Deshabilita el modo debug** en producción. Las páginas de debug suelen filtrar stack traces, variables de entorno y paths internos.
- **Deshabilita los source maps** en producción. Los source maps exponen todo tu código fuente a cualquiera que abra DevTools.
- **Verifica que el directorio `.git` no sea accesible** en producción. Si `https://tusitio.com/.git/HEAD` devuelve contenido, todo tu código fuente y el historial de commits (incluyendo cualquier secreto commiteado alguna vez) quedan expuestos.

## Separación de entornos

Usa variables de entorno separadas para cada entorno en Vercel (o equivalente):

| Entorno | Propósito |
|-------------|---------|
| Producción | Usuarios reales, claves reales |
| Preview | Previews de PRs, deberían usar claves de test/staging |
| Desarrollo | Desarrollo local, usa claves locales/de test |

Los despliegues de preview **nunca** deberían usar claves de API de producción, credenciales de base de datos ni claves de pago. Un despliegue de preview suele ser accesible para cualquiera que tenga la URL.

## Headers de seguridad

Configura estos headers en todas las respuestas:

```
Content-Security-Policy: default-src 'self'; script-src 'self'
Strict-Transport-Security: max-age=31536000; includeSubDomains
X-Frame-Options: DENY
X-Content-Type-Options: nosniff
Referrer-Policy: strict-origin-when-cross-origin
Permissions-Policy: camera=(), microphone=(), geolocation=()
```

Ajusta `Content-Security-Policy` según las necesidades de tu app (por ejemplo, si usas estilos inline o cargas scripts desde CDNs), pero empieza restrictivo y afloja según se necesite — no al revés.

## Chequeos antes de desplegar

Antes de desplegar:
- Ejecuta `gitleaks detect` en tu repo para buscar secretos filtrados en el historial de git
- Verifica que los archivos `.env` estén en `.gitignore`
- Confirma que el modo debug / el logging verboso estén deshabilitados
- Revisa que las páginas de error no filtren stack traces
- Verifica que CORS esté configurado para permitir solo tus dominios, no `*`

## Configuración de CORS

- Nunca uses `Access-Control-Allow-Origin: *` en endpoints autenticados
- Pon en whitelist solo tus propios dominios
- Ten cuidado con `Access-Control-Allow-Credentials: true` — debe combinarse con orígenes específicos, no con wildcards
