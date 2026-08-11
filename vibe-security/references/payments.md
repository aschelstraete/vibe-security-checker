# Seguridad de pagos (Stripe)

## Nunca confíes en precios enviados por el cliente

La vulnerabilidad de pagos #1 en apps vibe-coded: el precio viene del cliente. Un atacante puede fijar cualquier monto, incluyendo $0.

```typescript
// MAL: el precio viene del cuerpo de la request
const session = await stripe.checkout.sessions.create({
  line_items: [{
    price_data: {
      currency: 'usd',
      unit_amount: req.body.price, // el atacante controla esto
      product_data: { name: req.body.name },
    },
    quantity: 1,
  }],
});

// BIEN: busca el precio del lado del servidor
const product = await db.products.findUnique({ where: { id: req.body.productId } });
if (!product) return new Response('Not found', { status: 404 });

const session = await stripe.checkout.sessions.create({
  line_items: [{ price: product.stripePriceId, quantity: 1 }],
});
```

Usa Price IDs de Stripe (creados vía el dashboard o la API de Stripe) en vez de construir precios a partir de tu base de datos. De esta forma, los precios se definen en Stripe y no pueden manipularse.

## Verificación de firma de webhooks

Los webhooks de Stripe deben tener su firma verificada. Esto requiere el **cuerpo crudo de la request** — parsear el cuerpo como JSON primero destruye la firma.

```typescript
// Express: la ruta del webhook DEBE usar express.raw() ANTES de express.json()
app.post('/webhook', express.raw({ type: 'application/json' }), (req, res) => {
  const sig = req.headers['stripe-signature'];
  const event = stripe.webhooks.constructEvent(req.body, sig, webhookSecret);
  // ... manejar el evento
});

// Next.js App Router: usa request.text(), NO request.json()
export async function POST(request: Request) {
  const body = await request.text();
  const sig = request.headers.get('stripe-signature')!;
  const event = stripe.webhooks.constructEvent(body, sig, webhookSecret);
  // ... manejar el evento
}
```

## Validación del estado de suscripción

Verifica el estado de la suscripción **del lado del servidor en cada request protegida** usando tu base de datos (mantenida en sincronía vía webhooks). No confíes en:
- Un valor de sesión cacheado desde el momento del login
- Un flag del lado del cliente
- Un claim de JWT que se fijó al crear el token y nunca se refrescó

Las suscripciones pueden cancelarse, expirar o cambiar de plan en cualquier momento. Tu base de datos (actualizada vía webhooks) es la fuente de verdad.

## Metadata de la sesión de checkout

Valida que la metadata de la sesión de checkout (ID de usuario, plan, etc.) se haya fijado **del lado del servidor** al crear la sesión, no que venga del cliente. Si la metadata viene del cliente, un atacante puede hacerse pasar por otro usuario o elegir un plan distinto.
