# Secretos y variables de entorno

## Credenciales hardcodeadas

Nunca hardcodees claves de API, tokens, contraseñas o credenciales en el código fuente. Esto incluye:
- Cadenas que parezcan claves de API en archivos fuente
- Connection strings con contraseñas embebidas
- Claves privadas o certificados en el repo

Si un secreto fue commiteado alguna vez al historial de Git, considéralo comprometido — borrar el archivo no lo elimina del historial. La clave debe rotarse de inmediato. Ejecuta `gitleaks detect` para buscar secretos filtrados.

## Prefijos de variables de entorno del lado del cliente

Estos prefijos hacen que las variables de entorno se incluyan directamente en el bundle del cliente durante el build. Todo lo que está en el bundle es visible para cualquiera:

| Framework | Prefijo cliente | Peligro |
|-----------|--------------|--------|
| Next.js | `NEXT_PUBLIC_` | Se incluye en el JS del navegador durante el build |
| Vite | `VITE_` | Se incluye en el JS del navegador durante el build |
| Expo / React Native | `EXPO_PUBLIC_` | Queda embebido en el bundle de la app |
| Create React App | `REACT_APP_` | Se incluye en el JS del navegador durante el build |

**Lo que sí puede ir del lado del cliente:**
- Clave publicable de Stripe (`pk_live_*`, `pk_test_*`)
- Anon key de Supabase
- Configuración del cliente de Firebase (apiKey, authDomain, projectId)
- IDs públicos de analytics

**Lo que NUNCA debe ir del lado del cliente:**
- Clave `service_role` de Supabase (evita todo el RLS)
- Clave secreta de Stripe (`sk_live_*`, `sk_test_*`)
- Cualquier connection string de base de datos
- Cualquier clave secreta de API de terceros
- Secretos de firma de JWT
- Client secrets de OAuth

## .gitignore

Asegúrate de que `.env`, `.env.local`, `.env.*.local`, y cualquier archivo que contenga secretos esté en `.gitignore` **antes del primer commit**. Verifica que los archivos `.env.example` o `.env.sample` contengan solo valores de ejemplo, no claves reales.

## Tips de detección

Al auditar, busca:
- Archivos llamados `.env` que estén trackeados por git (`git ls-files | grep .env`)
- Cadenas que coincidan con patrones comunes de claves: `sk_live_`, `sk_test_`, `AKIA`, `ghp_`, `glpat-`, `xoxb-`, `Bearer `
- `process.env.NEXT_PUBLIC_` o `import.meta.env.VITE_` que referencien algo con "secret", "private", "service" o "key" en el nombre
- URLs hardcodeadas que contengan credenciales (por ejemplo, `postgresql://usuario:contraseña@host`)
