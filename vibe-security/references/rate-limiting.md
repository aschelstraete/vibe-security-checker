# Rate limiting y prevención de abuso

## Dónde se necesita rate limiting

Cada uno de estos endpoints necesita rate limiting. Los asistentes de IA casi nunca lo agregan:

- **Endpoints de auth** — login, registro, reset de contraseña, verificación de OTP, magic link. Sin límites, los atacantes pueden hacer fuerza bruta de contraseñas o enumerar cuentas.
- **Llamadas a la API de IA** — Cualquier endpoint que llame a OpenAI, Anthropic o similar. Un solo usuario puede vaciar todo tu presupuesto mensual en minutos.
- **Envío de email / SMS** — Los atacantes pueden usar tu app como relay de spam.
- **Procesamiento de archivos** — Subida, resize, conversión. Las operaciones intensivas en CPU sin límites habilitan ataques de denegación de servicio.
- **Endpoints tipo webhook** — Cualquier cosa que acepte entrada externa a gran escala.

## No guardes los rate limits en tablas públicas

Si los contadores de rate limit viven en una tabla pública de Supabase, los usuarios pueden resetear sus propios contadores vía la API REST. Usa:

- **Upstash Redis** — Redis serverless con primitivas de rate limiting incorporadas
- **Tabla en schema privado** — No expuesta vía PostgREST
- **Limiting a nivel de middleware** — En el edge o en el API gateway
- **Almacenes en memoria** — Para despliegues de un solo servidor (Redis para multi-servidor)

## Combina límites por IP y por usuario

- Los límites solo por IP se evitan rotando IPs (trivial con VPNs o botnets)
- Los límites solo por usuario se evitan creando cuentas nuevas
- Usa ambos juntos para una protección efectiva

## Protección de facturación

- Configura alertas de facturación en cada proveedor cloud (AWS, GCP, Vercel, etc.)
- Configura **topes de gasto duros** en los proveedores de API de IA (OpenAI, Anthropic)
- Usa cuotas de uso por usuario con límites duros, no solo advertencias blandas
- Monitorea patrones de uso anómalos (picos repentinos, requests a horas raras)

## Patrón de implementación

```typescript
// Ejemplo: rate limiting con Upstash Redis
import { Ratelimit } from '@upstash/ratelimit';
import { Redis } from '@upstash/redis';

const ratelimit = new Ratelimit({
  redis: Redis.fromEnv(),
  limiter: Ratelimit.slidingWindow(10, '1 m'), // 10 requests por minuto
});

export async function POST(request: Request) {
  const ip = request.headers.get('x-forwarded-for') ?? '127.0.0.1';
  const { success } = await ratelimit.limit(ip);
  if (!success) {
    return new Response('Too many requests', { status: 429 });
  }
  // ... manejar la request
}
```
