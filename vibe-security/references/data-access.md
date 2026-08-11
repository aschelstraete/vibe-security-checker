# Acceso a datos y validación de entradas

## Inyección SQL

Usa siempre consultas parametrizadas o métodos del ORM. Nunca concatenes entrada del usuario en strings SQL:

```typescript
// MAL: inyección SQL vía concatenación de strings
const result = await db.query(`SELECT * FROM users WHERE id = '${userId}'`);

// BIEN: consulta parametrizada
const result = await db.query('SELECT * FROM users WHERE id = $1', [userId]);
```

## Seguridad del ORM (Prisma)

Incluso con un ORM, la inyección es posible:

- **Valida los tipos de entrada con Zod antes de pasarlos a Prisma.** `findFirst` y métodos similares son vulnerables a inyección de operadores si se pasan objetos sin validar como valores de filtro. Un atacante puede enviar `{ "email": { "contains": "" } }` para que coincida con todos los registros.

```typescript
// MAL: el cuerpo de la request crudo se pasa directo a Prisma
const user = await prisma.user.findFirst({ where: req.body });

// BIEN: valida con Zod primero
const schema = z.object({ email: z.string().email() });
const parsed = schema.parse(req.body);
const user = await prisma.user.findFirst({ where: { email: parsed.email } });
```

- **Nunca uses `$queryRawUnsafe` o `$executeRawUnsafe` con entradas provistas por el usuario.** Esto evita por completo la parametrización de Prisma.

```typescript
// MAL: SQL crudo con entrada del usuario
const results = await prisma.$queryRawUnsafe(
  `SELECT * FROM users WHERE name = '${name}'`
);

// BIEN: usa la consulta raw segura con parámetros
const results = await prisma.$queryRaw`
  SELECT * FROM users WHERE name = ${name}
`;
```

## Validación de entradas

Valida toda entrada externa en los límites del sistema usando un validador de schema en runtime (Zod, Yup, Joi, etc.):

- Route handlers de API
- Server Actions
- Handlers de webhooks
- Envíos de formularios
- Parámetros de URL y query strings

No confíes solo en los tipos de TypeScript — solo existen en tiempo de compilación y no existen en runtime. Un atacante que envía una request malformada evita todos los chequeos de TypeScript.

```typescript
// El tipo de TypeScript NO da ninguna protección en runtime
type CreateUserInput = { name: string; email: string };

// El schema de Zod da una validación REAL en runtime
const CreateUserSchema = z.object({
  name: z.string().min(1).max(100),
  email: z.string().email(),
});
```

## Mass Assignment

No hagas spread del cuerpo de la request directamente en operaciones de base de datos. Un atacante puede agregar campos inesperados:

```typescript
// MAL: el atacante puede agregar { isAdmin: true, credits: 99999 }
await db.users.update({ where: { id }, data: req.body });

// BIEN: selecciona solo los campos permitidos
const { name, email } = validated.data;
await db.users.update({ where: { id }, data: { name, email } });
```
