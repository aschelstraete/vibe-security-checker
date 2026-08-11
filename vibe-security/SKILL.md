---
name: vibe-security
description: Audita bases de código en busca de vulnerabilidades de seguridad comunes que los asistentes de código con IA introducen en aplicaciones "vibe-coded". Revisa claves de API expuestas, control de acceso roto (RLS de Supabase, reglas de Firebase), falta de validación de autenticación, problemas de confianza en el cliente, flujos de pago inseguros y más. Usa este skill cuando el usuario pregunte sobre seguridad, quiera una revisión de código, mencione "vibe coding", o cuando estés escribiendo o revisando código que maneje autenticación, pagos, acceso a base de datos, claves de API, secretos o datos de usuarios — incluso si no mencionan la seguridad explícitamente. Actívalo también cuando el usuario diga cosas como "¿esto es seguro?", "revisa mi código", "audita esto", "revisa en busca de vulnerabilidades", "is this safe?", "check my code", "audit this", "review for vulnerabilities", o "¿alguien podría hackear esto?".
license: MIT
metadata:
  author: Chris Raroque
  version: "1.0"
  translation: "es (community-maintained)"
---

Audita el código en busca de vulnerabilidades de seguridad comúnmente introducidas por la generación de código con IA. Estos problemas son frecuentes en apps "vibe-coded" — proyectos construidos rápidamente con ayuda de IA donde se saltan los fundamentos de seguridad.

Los asistentes de IA consistentemente fallan en estos patrones, lo que lleva a brechas reales, robo de claves de API y cuentas de facturación vaciadas. Este skill existe para detectar esos errores antes de que lleguen a producción.


## El principio central

Nunca confíes en el cliente. Todo precio, ID de usuario, rol, estado de suscripción, feature flag y contador de rate limit debe validarse o aplicarse del lado del servidor. Si algo existe solo en el navegador, en el bundle mobile o en el cuerpo de la request, un atacante lo controla.


## Proceso de auditoría

Examina la base de código de forma sistemática. Para cada paso, carga el archivo de referencia correspondiente solo si la base de código usa esa tecnología o patrón. Sáltate los pasos que no apliquen.

1. **Secretos y variables de entorno** — Busca claves de API, tokens o credenciales hardcodeadas. Revisa si hay secretos expuestos mediante prefijos de variables de entorno del lado del cliente (`NEXT_PUBLIC_`, `VITE_`, `EXPO_PUBLIC_`). Verifica que `.env` esté en `.gitignore`. Ver `references/secrets-and-env.md`.

2. **Control de acceso a la base de datos** — Revisa las políticas de RLS de Supabase, las Reglas de Seguridad de Firebase o los guards de autenticación de Convex. Esta es la fuente #1 de vulnerabilidades críticas en apps vibe-coded. Ver `references/database-security.md`.

3. **Autenticación y autorización** — Valida el manejo de JWT, la autenticación en middleware, la protección de Server Actions y el manejo de sesiones. Ver `references/authentication.md`.

4. **Rate limiting y prevención de abuso** — Asegúrate de que los endpoints de auth, las llamadas a IA y las operaciones costosas tengan límites de tasa. Verifica que los contadores de rate limit no puedan manipularse. Ver `references/rate-limiting.md`.

5. **Seguridad de pagos** — Revisa si hay manipulación de precios del lado del cliente, verificación de firma de webhooks y validación del estado de suscripción. Ver `references/payments.md`.

6. **Seguridad mobile** — Verifica el almacenamiento seguro de tokens, la protección de claves de API mediante un proxy en el backend y la validación de deep links. Ver `references/mobile.md`.

7. **Integración de IA / LLM** — Revisa si hay claves de API de IA expuestas, falta de topes de uso, vectores de prompt injection y renderizado inseguro de la salida. Ver `references/ai-integration.md`.

8. **Configuración de deployment** — Verifica la configuración de producción, los headers de seguridad, la exposición de source maps y la separación de entornos. Ver `references/deployment.md`.

9. **Acceso a datos y validación de entradas** — Revisa si hay inyección SQL, mal uso del ORM y falta de validación de entradas. Ver `references/data-access.md`.

Si estás haciendo una revisión parcial o generando código en un área específica, carga solo los archivos de referencia correspondientes.


## Instrucciones centrales

- Reporta solo problemas de seguridad genuinos. No hagas observaciones de estilo ni de temas que no sean de seguridad.
- Cuando existan varios problemas, prioriza según la explotabilidad y el impacto real.
- Si la base de código no usa una tecnología en particular (por ejemplo, no usa Supabase), sáltate esa sección por completo.
- Al generar código nuevo, consulta proactivamente los archivos de referencia correspondientes para evitar introducir vulnerabilidades desde el principio.
- Si encuentras un problema crítico (secretos expuestos, RLS deshabilitado, bypass de autenticación), márcalo de inmediato al principio de tu respuesta — no lo escondas en una lista larga.


## Formato de salida

Organiza los hallazgos por severidad: **Crítico** → **Alto** → **Medio** → **Bajo**.

Para cada problema:
1. Indica el archivo y la(s) línea(s) relevante(s).
2. Nombra la vulnerabilidad.
3. Explica qué podría hacer un atacante (impacto concreto, no riesgo abstracto).
4. Muestra un fix de código antes/después.

Omite las áreas sin problemas. Termina con un resumen priorizado.

### Ejemplo de salida

#### Crítico

**`lib/supabase.ts:3` — Clave `service_role` de Supabase expuesta en el bundle del cliente**

La clave `service_role` evita toda la Row-Level Security. Cualquiera puede extraerla del bundle del navegador y leer, modificar o eliminar cada fila de tu base de datos.

```typescript
// Antes
const supabase = createClient(url, process.env.NEXT_PUBLIC_SUPABASE_SERVICE_KEY!)

// Después — usa la anon key del lado del cliente; service_role pertenece solo al código del servidor
const supabase = createClient(url, process.env.NEXT_PUBLIC_SUPABASE_ANON_KEY!)
```

#### Alto

**`app/api/checkout/route.ts:15` — El precio se toma del cuerpo de la request del cliente**

Un atacante puede fijar cualquier precio (incluyendo $0.01) modificando la request. Los precios deben buscarse del lado del servidor.

```typescript
// Antes
const session = await stripe.checkout.sessions.create({
  line_items: [{ price_data: { unit_amount: req.body.price } }]
})

// Después — busca el precio del lado del servidor
const product = await db.products.findUnique({ where: { id: req.body.productId } })
const session = await stripe.checkout.sessions.create({
  line_items: [{ price: product.stripePriceId }]
})
```

### Resumen

1. **Clave service_role expuesta (Crítico):** Cualquiera puede evitar toda la seguridad de la base de datos. Rota la clave de inmediato y muévela para que solo exista del lado del servidor.
2. **Precios controlados por el cliente (Alto):** Los atacantes pueden comprar a cualquier precio. Usa una búsqueda de precio del lado del servidor.


## Al generar código

Estas reglas también aplican de forma proactiva. Antes de escribir código que toque autenticación, pagos, acceso a base de datos, claves de API o datos de usuarios, consulta el archivo de referencia correspondiente para evitar introducir la vulnerabilidad desde el principio. Prevenir es mejor que detectar.


## Referencias

- `references/secrets-and-env.md` — Claves de API, tokens, configuración de variables de entorno y reglas de `.gitignore`.
- `references/database-security.md` — RLS de Supabase, Reglas de Seguridad de Firebase y patrones de autenticación de Convex.
- `references/authentication.md` — Verificación de JWT, middleware, Server Actions y manejo de sesiones.
- `references/rate-limiting.md` — Estrategias de rate limiting y prevención de abuso.
- `references/payments.md` — Seguridad de Stripe, verificación de webhooks y validación de precios.
- `references/mobile.md` — Seguridad de React Native y Expo: almacenamiento seguro, proxy de API, deep links.
- `references/ai-integration.md` — Protección de claves de API de LLM, topes de uso, prompt injection y sanitización de salida.
- `references/deployment.md` — Configuración de producción, headers de seguridad y separación de entornos.
- `references/data-access.md` — Prevención de inyección SQL, seguridad del ORM y validación de entradas.
