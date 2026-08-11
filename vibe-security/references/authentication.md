# Autenticación y autorización

## Manejo de JWT

- **Usa `jwt.verify()`, nunca `jwt.decode()` solo.** `decode` lee el payload sin verificar la firma — un atacante puede forjar cualquier payload.
- **Rechaza explícitamente `"alg": "none"`.** Algunas librerías de JWT aceptan tokens sin firmar si el algoritmo está configurado como `"none"`. Tu verificación debe rechazar esto.
- **Valida el issuer, el audience y la expiración** — no solo la firma.

```typescript
// MAL: lee el token sin verificar la firma
const payload = jwt.decode(token);

// BIEN: verifica la firma, rechaza tokens manipulados
const payload = jwt.verify(token, secret, {
  algorithms: ['HS256'],
  issuer: 'your-app',
});
```

## El middleware de Next.js no es suficiente

El middleware de Next.js corre en el edge y es conveniente para chequeos de auth, pero **no es una capa de autenticación confiable por sí sola**. El CVE-2025-29927 demostró que el middleware podía evitarse por completo mediante un header `x-middleware-subrequest` falsificado.

Siempre vuelve a verificar la autenticación en:
- Server Actions
- Route Handlers (`app/api/`)
- Funciones de acceso a datos / consultas a la base de datos

El middleware debería ser una capa de conveniencia, no el único muro entre un atacante y tus datos.

## Las Server Actions son endpoints públicos

Las Server Actions se compilan en endpoints POST públicos. Cualquiera puede llamarlas con `curl`. Los asistentes de IA generan frecuentemente Server Actions asumiendo que solo la UI las va a llamar:

```typescript
// MAL: sin chequeo de auth, sin validación de entrada
'use server';
export async function deleteItem(id: string) {
  await db.items.delete({ where: { id } });
}

// BIEN: valida la entrada, autentica y autoriza
'use server';
export async function deleteItem(input: unknown) {
  const parsed = schema.safeParse(input);
  if (!parsed.success) return { error: 'Invalid input' };

  const session = await auth();
  if (!session?.user) redirect('/login');

  // Autoriza: verifica la propiedad, no solo el login
  await db.items.deleteMany({
    where: { id: parsed.data.id, userId: session.user.id }
  });
}
```

Cada Server Action necesita tres cosas al principio:
1. **Validación de entrada** (Zod o un schema de runtime similar)
2. **Autenticación** (verificar que el usuario esté logueado)
3. **Autorización** (verificar que el usuario sea dueño del recurso)

## API Route Handlers

Las mismas reglas aplican a los route handlers de `app/api/`. Cada route handler es un endpoint público. Autentica y autoriza al principio de cada handler.

## Filtración de datos a Client Components

Nunca pases objetos completos de la base de datos a Client Components. Pueden contener campos sensibles (contraseñas hasheadas, IDs internos, flags de admin). Selecciona solo los campos que el cliente necesita:

```typescript
// MAL: filtra todos los campos al cliente
const user = await db.users.findUnique({ where: { id } });
return <UserProfile user={user} />;

// BIEN: selecciona solo los campos necesarios
const user = await db.users.findUnique({
  where: { id },
  select: { name: true, avatarUrl: true }
});
return <UserProfile user={user} />;
```

Usa `import 'server-only'` al principio de los módulos de acceso a datos para evitar que se importen accidentalmente en Client Components.

## Almacenamiento de sesión y tokens

- Guarda los tokens en cookies `HttpOnly + Secure + SameSite=Lax`, **no en localStorage**.
- localStorage es accesible por cualquier JavaScript en la página — una sola vulnerabilidad XSS expone todos los tokens.
- Las cookies `HttpOnly` son invisibles para JavaScript y el navegador las envía automáticamente.
